# Informe: autorización para modificar una flota

## Alcance y preparación

- **Corte comprobado:** `cf09a6ff793e7bd305c7beef15ae0656dd22eff1`.
- **Ejecución:** instancia local, JDK 25.0.4.1, API en `localhost:8080` y H2 en memoria.
- Se generó una clave JWT aleatoria solo para el proceso local. La máquina no tenía `openssl`; la clave se generó con el generador criptográfico de .NET y no se guardó en el repositorio.
- Se registraron dos cuentas temporales propias. No se incluyen nombres de usuario, contraseñas, tokens ni cabeceras de autenticación.
- Los datos de H2 desaparecen al detener la aplicación.
- La evidencia detallada corresponde a la partida local **id 2**, tablero del creador **3** y tablero del rival **4**, tamaño 8.

## Controles de propiedad

Los cambios positivos y negativos se probaron antes de confirmar las flotas y antes de cualquier ataque. Las lecturas de comprobación se hicieron autenticándose como propietario: la respuesta del rival solo contenía su propia flota y, por tanto, no servía para verificar el estado del barco ajeno.

| Control | Petición | HTTP | Lectura del propietario |
|---|---|---:|---|
| Estado inicial | — | 200 | `Acorazado`, longitud 2, `(0,0)`, horizontal |
| Positivo | Dueño: `PUT`, nombre `Acorazado-Editado`, longitud 3, `(2,2)`, vertical | 200 | Los cuatro campos reflejaron el cambio |
| Positivo | Dueño: `PATCH {"startY":3}` | 200 | `Acorazado-Editado`, longitud 3, `(2,3)`, vertical |
| Negativo | Sin autenticación: `PUT` | 401 | Sin cambios respecto al estado posterior al `PATCH` |
| Negativo | Rival: `PUT` con cuerpo válido | 403 | Sin cambios respecto al estado posterior al `PATCH` |
| Negativo | Rival: `PATCH {"startY":4}` | 403 | Sin cambios respecto al estado posterior al `PATCH` |
| Regla de estado | Dueño: `PATCH` después de confirmar ambas flotas | 409 | El barco siguió en `(2,3)`, vertical |

Así se comprobó el antes y el después de nombre, longitud, posición y orientación; en los intentos rechazados, los cuatro valores persistieron sin cambios. La respuesta enmascarada del rival no se interpretó como prueba de que el barco no hubiera cambiado.

## Recorrido de la partida

El creador y el rival confirmaron sus flotas (ambas peticiones: **200**). Al confirmar el segundo jugador, la partida comenzó con el turno del creador, tablero 3.

| Turno | Jugador | Objetivo | Coordenada | Resultado | Turno siguiente / resultado |
|---:|---|---|---|---|---|
| 1 | Creador (tablero 3) | Rival (tablero 4) | `(2,0)` | Impacto | Tablero 4 |
| 2 | Rival (tablero 4) | Creador (tablero 3) | `(7,7)` | Agua | Tablero 3 |
| 3 | Creador (tablero 3) | Rival (tablero 4) | `(3,0)` | Impacto final | `WON`; ganador: tablero 3 |

Los tres ataques válidos devolvieron **201**. El creador hundió el barco del rival y ganó.

Al consultar el detalle tras la victoria:

| Solicitante | Barcos visibles | Ataques visibles |
|---|---:|---:|
| Sin autenticación | 0 | 0 |
| Jugador A, tablero 3 | 1: `Acorazado-Editado` | 3 |
| Jugador B, tablero 4 | 1: `Patrullera` | 3 |

Cada participante vio su propia flota, no la del contrario. El detalle anónimo ocultó barcos y ataques incluso después de `WON`.

## Análisis del código

### 1. Autenticación, roles y propiedad

En `src/main/java/es/daw2a/bshipalong/config/ApiSecurityConfiguration.java`, método `apiFilterChain`, líneas 91–105:

- `GET /api/games` y `GET /api/games/**` son públicos.
- `DELETE /api/games/{id}` requiere `hasRole("ADMIN")`; otras rutas no públicas requieren `.authenticated()`.
- La autenticación se configura con un punto de entrada Bearer, que responde cuando falta autenticación en una ruta protegida.

`JwtAuthFilter.doFilterInternal` verifica el token y carga las autoridades desde los roles persistidos (`security/JwtAuthFilter.java`, líneas 44–76). Esto identifica y autentica al usuario, pero no relaciona esa identidad con cada barco. En la ejecución, `DELETE` sin autenticación dio **401** y con una cuenta `PLAYER` dio **403**, de acuerdo con la regla de rol.

### 2. Relación barco–tablero–jugador y comprobación de propiedad

`domain/Ship.java`, líneas 20–25, relaciona cada barco con un `Board`. `domain/Board.java`, líneas 17–24, relaciona el tablero con la partida y con un `AppUser` opcional (`player`). Por tanto, la propiedad se obtiene siguiendo **barco → tablero → jugador**, no del mero hecho de tener una cuenta o un token.

En `web/GameController.java`, líneas 89–100, `replaceShip` y `patchShip` delegan en `GameService.replaceShip` y `GameService.patchShip`. Ambos métodos, en `service/GameService.java` (líneas 223–229 y 242–251), localizan el barco y llaman a `ensureShipOwner` antes de cambiarlo. Esa comprobación (líneas 550–557) rechaza con `AccessDeniedException` si no hay usuario autenticado, si el tablero no tiene dueño o si el usuario no coincide con el dueño. Por ello, un tablero heredado sin propietario tampoco permite estas ediciones.

### 3. Reglas de estado distintas de la propiedad

`ensureFleetEditable` (`GameService.java`, líneas 535–538) bloquea la edición cuando la flota está confirmada o la partida ya no está en `PENDING`. Además, `ensureShipEditable` (líneas 559–568) rechaza partidas terminadas/canceladas y cualquier edición después del primer ataque. Son comprobaciones distintas de `ensureShipOwner`.

Por eso el contraste de propiedad se hizo antes de confirmar las flotas: después de confirmarlas, incluso el propietario recibe un conflicto por la regla de estado. En esta ejecución ese intento del dueño devolvió **409**, mientras que los intentos del rival antes de confirmar devolvieron **403**.

### 4. Privacidad de las lecturas y tableros heredados

`GameService.toResponse` (líneas 460–499) busca el tablero que pertenece al usuario autenticado. Si la partida tiene algún tablero con dueño y el solicitante no es uno de sus propietarios, devuelve listas vacías de barcos y ataques. Si participa, proyecta los barcos de su propio tablero y conserva los resultados de ataques.

Una respuesta vacía, por sí sola, **no demuestra** que un cambio no se haya producido: podría ser una respuesta deliberadamente filtrada. La comprobación fiable fue volver a leer el barco con la cuenta propietaria tras cada intento.

La excepción heredada se determina con `playerGame`: si ningún tablero tiene dueño, `toResponse` conserva la respuesta completa del modelo anterior. No es el caso de la partida nueva de esta práctica. `joinGame` (`GameService.java`, líneas 72–99) impide añadir jugadores a una partida que tenga un tablero heredado sin dueño (conflicto).

### 5. Diferenciar rechazo de autenticación, autorización y estado

Los códigos observados se contrastan con sus causas en el código; no se atribuyen causas solo por el número HTTP:

- **Autenticación ausente — 401:** `PUT` sin token devolvió 401. La cadena exige autenticación para la ruta y usa el punto de entrada Bearer (`ApiSecurityConfiguration.java`, líneas 103–105).
- **Rol insuficiente — 403:** `DELETE` con una cuenta `PLAYER` devolvió 403; la regla `hasRole("ADMIN")` se aplica en `ApiSecurityConfiguration.java`, línea 98.
- **Propietario incorrecto — 403:** los `PUT` y `PATCH` del rival devolvieron 403. `ensureShipOwner` lanza `AccessDeniedException`; `GlobalExceptionHandler.forbidden` la convierte en `FORBIDDEN`/403 (`web/GlobalExceptionHandler.java`, líneas 28–35).
- **Regla de estado — 409:** el propietario sí estaba autenticado y era dueño, pero su edición posterior a confirmar devolvió 409. `ensureFleetEditable` lanza `IllegalStateException`; `GlobalExceptionHandler.conflict` la convierte en `CONFLICT`/409 (`GlobalExceptionHandler.java`, líneas 33–35).

## Pruebas automatizadas

También se ejecutó:

```powershell
.\mvnw.cmd "-Dtest=ShipUpdateHttpTest,MultiplayerClosureHttpTest,GamePrivacyHttpTest" test
```

Resultado: **10 pruebas, 0 fallos, 0 errores, 0 omitidas**.

Referencias relevantes del corte:

- `src/test/java/es/daw2a/bshipalong/web/ShipUpdateHttpTest.java`: `nonOwnersCannotUpdateShip` (líneas 128–153) comprueba PUT/PATCH del rival y que el barco almacenado no cambie; `editAfterAttackReturns409ThroughHttp` (líneas 93–112) comprueba el bloqueo por estado.
- `src/test/java/es/daw2a/bshipalong/web/MultiplayerClosureHttpTest.java`: `twoPlayersConfirmAlternateAndKeepFleetsPrivateThroughVictory` (líneas 50–106) recorre turnos, victoria y privacidad final.
- `src/test/java/es/daw2a/bshipalong/web/GamePrivacyHttpTest.java`: líneas 58–99 contrasta lecturas anónimas y de cuentas no participantes.
- `docs/guia-tableros-y-privacidad.md`: pasos de operación, modelo y explicación de privacidad.

El informe registra la ejecución local observada y complementa las pruebas; no se modificó el código de seguridad de la aplicación.
