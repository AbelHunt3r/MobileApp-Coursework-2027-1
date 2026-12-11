# Five Nights at ESCOM — Intruso (Noche 2) y pila de batería coleccionable

**Proyecto de equipo / profesor:** [gabrielhuav/Five-Nights-at-ESCOM](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) · GameMaker Studio 2 (GML)
**Aportación:** individual, dentro de un proyecto de equipo (Jose Abel Reyes Castellanos, [@AbelHunt3r](https://github.com/AbelHunt3r))
**PRs:**
- [#4 — Feature/night 2 and Intruso added](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/4) · fusionado el 29/10/2026
- [#13 — feat: add minute battery pickup collectible to camera system](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/13) · fusionado el 09/12/2026

## Español

### Propósito

Agregué dos mecánicas distintas al juego, en dos entregas separadas del semestre:

1. **`obj_Intruso` (Noche 2).** Un enemigo nuevo que se mueve entre las cámaras de vigilancia con el tiempo. Si el jugador lo está viendo justo en la cámara donde se encuentra, retrocede una cámara; si no, avanza. Si llega a la última cámara sin ser detenido, se dispara un jumpscare y termina la partida.
2. **Pila de batería coleccionable (sistema de cámaras).** Cada cierto tiempo aparece un ícono de batería en una cámara aleatoria. Si el jugador la toca mientras la está viendo, recupera batería. Si nadie la recoge a tiempo, desaparece y vuelve a aparecer en otra cámara.

### Mi aportación

| Elemento | Enlace |
|---|---|
| PR #4 (Intruso, Noche 2) | [gabrielhuav/Five-Nights-at-ESCOM#4](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/4), fusionado |
| Mi parte en el PR #4 | `obj_Intruso` (objeto completo: mecánica de vigilancia por cámara) y el `case 2` en `obj_GOManager` (jumpscare); el resto de la sala N2, guardado y menú fue trabajo de mis compañeros |
| Equipo del PR #4 | Ximena Moreno Noguerón ([@xime-ngrn](https://github.com/xime-ngrn)) — sala N2 y sistema de cámaras; Jonathan Chávez Romero ([@jony-cr26](https://github.com/jony-cr26)) — guardado y botón "Continuar" |
| PR #13 (pila de batería) | [gabrielhuav/Five-Nights-at-ESCOM#13](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/13), fusionado (squash) |
| Rama | `feature/camera-battery-pickup` |
| Revisión QA del PR #13 | [@xime-ngrn detectó que la pila nunca expiraba de verdad](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/13) y subió correcciones (encadenar las alarmas de aparición/expiración, limitar a 3 apariciones por noche, 10s de visibilidad, aviso en pantalla); aprobado por [@gabrielhuav](https://github.com/gabrielhuav) ("QA Complete") |

Archivos principales que agregué: `objects/obj_Intruso/`, el `case 2` dentro de `objects/obj_GOManager/`, `objects/obj_PilaCamara/`, `sprites/spr_PilaCamara/`, y las instancias correspondientes en `rooms/N2/N2.yy` y `rooms/Culturales1/Culturales1.yy`.

### Tecnología y plataformas

- **Implementado en:** GameMaker Studio 2 (GML), proyecto `Five Nights at ESCOM.yyp`.
- **Probado en:** la IDE de GameMaker corriendo en macOS (ejecución de prueba/debug, no un build de Android exportado).
- Ambas mecánicas usan la misma convención de visibilidad del proyecto: solo se muestran si `global.CameraUp == 1` (panel de cámaras abierto) y `global.CamaraActiva` coincide con la cámara correspondiente.

### Cómo compilar y ejecutar

1. Clonar [gabrielhuav/Five-Nights-at-ESCOM](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) y abrir `Five Nights at ESCOM.yyp` en GameMaker Studio 2.
2. Darle **Run** para compilar y ejecutar.
3. **Intruso (Noche 2):** entrar a la Noche 2, abrir el panel de cámaras y localizar al intruso; vigilarlo lo hace retroceder, perderlo de vista lo hace avanzar.
4. **Pila de batería:** entrar a cualquier noche con sistema de cámaras, esperar a que aparezca el ícono de batería verde en alguna cámara y tocarlo para recargar batería.

### Pruebas y límites

- Ambos cambios se validaron con `python tools/validate_project.py` (integridad de recursos del proyecto GameMaker, sin errores).
- El jumpscare de `obj_Intruso` se probó de punta a punta (vigilancia, retroceso, avance y Game Over).
- La pila de batería se probó manualmente dentro de la IDE (ver evidencia abajo), incluyendo un registro de depuración que confirmó la recarga exacta de batería.
- Limitación conocida: ambos objetos pueden usar íconos que ocupan la misma posición visual en el feed de cámara; si el intruso y la pila coinciden en la misma cámara al mismo tiempo, visualmente se superponen (riesgo aceptado, no se consideró un bug).
- La corrección real de un bug (la pila no expiraba) fue encontrada en revisión de código por mi compañera, no por mí — lo dejo documentado como parte honesta del proceso de QA en equipo.

### Créditos

- Proyecto original y dirección: [@gabrielhuav](https://github.com/gabrielhuav) (profesor).
- Trabajo en equipo (PR #4): Ximena Moreno Noguerón ([@xime-ngrn](https://github.com/xime-ngrn)), Jonathan Chávez Romero ([@jony-cr26](https://github.com/jony-cr26)).
- Revisión y correcciones (PR #13): [@xime-ngrn](https://github.com/xime-ngrn).

### Uso de IA

Usé Claude (Anthropic) como asistente durante la implementación de ambas mecánicas: me ayudó a investigar la arquitectura del proyecto (cómo funciona el sistema de cámaras), a escribir y depurar el código GML, a crear el objeto y sprite nuevos de la pila, y a redactar la documentación. Yo tomé las decisiones de diseño (dificultad, cantidad de batería, qué salas incluir), ejecuté y revisé todas las pruebas en el juego, y realicé yo mismo todos los `commit`/`push` y la apertura de los Pull Requests.

## English

**Purpose.** I added two separate mechanics to the game, in two different submissions this semester: `obj_Intruso`, a Night 2 enemy with a camera-watch mechanic (watching it makes it retreat, losing sight of it makes it advance toward a jumpscare); and a collectible battery pickup that periodically appears on a random camera and recharges the player's battery when tapped.

**My contribution.** `obj_Intruso` and the `case 2` jumpscare wiring in `obj_GOManager` (PR [#4](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/4), team project, merged); the full `obj_PilaCamara`/`spr_PilaCamara` battery pickup feature (PR [#13](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/13), merged), reviewed and improved by teammate @xime-ngrn.

**Tested platforms.** GameMaker Studio 2 IDE on macOS (debug run, not an exported Android build).

**Build and run.** Open `Five Nights at ESCOM.yyp` in GameMaker Studio 2 and press Run. For the battery pickup: open the camera panel in any night and tap the green battery icon when it appears.

**Limitations.** Both feed objects can occupy the same on-screen position when visible on the same camera at the same time (accepted visual overlap). A real bug (the pickup never truly expiring) was caught during my teammate's code review, not by me — documented here for an honest account of the QA process.

**AI use.** I used Claude (Anthropic) to help research the existing camera-system architecture, write and debug the GML code, generate the new battery object/sprite, and draft documentation. I made all design decisions myself (difficulty, battery amount, room scope), ran and verified all in-game tests, and personally made every commit/push and opened both pull requests.

## Evidencias / Evidence

| | |
|:---:|:---:|
| <img src="docs/img/01_intruso_camara.png" width="400"><br>**Noche 2:** `obj_Intruso` visible dentro del panel de cámaras real (Cámara 02), confirmando que la mecánica de vigilancia funciona con el sistema de cámaras completo. | <img src="docs/img/02_pila_bateria_camara.png" width="400"><br>**Pila de batería:** ícono visible en la Cámara 01, dentro del panel de cámaras funcionando. |

