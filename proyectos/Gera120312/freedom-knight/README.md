# Freedom Knight — Modo Historia, Guardián de las Sombras e inventario

**Proyecto de equipo:** [gabrielhuav/Freedom-Knight](https://github.com/gabrielhuav/Freedom-Knight) · Godot 4.6.3 (GDScript)
**Mi fork:** [Gera120312/Freedom-Knight](https://github.com/Gera120312/Freedom-Knight)
**Aportación:** individual (Gerardo Rendón Bibiano, [@Gera120312](https://github.com/Gera120312))

**Video narrado de evidencia:** [Aportaciones al juego de Freedom Knight](https://youtu.be/pWk3d_x1iHk), versión descargada de Google Play. Ver los capítulos del video en la sección [Evidencias](#evidencias--evidence).

## Español

### Propósito

Freedom Knight es un juego de acción 2D del curso en el que un caballero enfrenta hordas de enemigos. El código del juego vive en su propio repositorio; esta carpeta solo documenta mis aportaciones y enlaza los PR y commits correspondientes.

### Mis aportaciones

| PR | Qué agregué | Cómo llegó a `main` |
|---|---|---|
| [#6](https://github.com/gabrielhuav/Freedom-Knight/pull/6) | **Guardián de las Sombras** (jefe con dos fases, ataque de onda telegrafiado, integrado en Arcade y Boss Rush) y **sistema de inventario y equipamiento** (mochila de 12 espacios, botín de enemigos, 4 objetos equipables con bonos de ataque y defensa, guardado y carga) | Integrado completo en [PR #2](https://github.com/gabrielhuav/Freedom-Knight/pull/2) de @DiegxMG, fusionado el 15/11/2026. El PR #2 contiene mis 25 commits |
| [#10](https://github.com/gabrielhuav/Freedom-Knight/pull/10) | **Modo Historia**: 3 capítulos con diálogos, aliado Aldric, duendes, tienda con oro y pociones, jefes (Grukk, Guardián, dragón Ascuarión), mapa de fuego con lava animada por shader y arreglo del botón *Saltar* de la cinemática | Integrado en [PR #12](https://github.com/gabrielhuav/Freedom-Knight/pull/12) por @gabrielhuav, fusionado el 07/12/2026, con mis 4 commits sin cambios |

Mis commits del Modo Historia en `main`:

- [`20ae5dd`](https://github.com/gabrielhuav/Freedom-Knight/commit/20ae5dd) — Modo Historia con dos capítulos, aliado Aldric y duendes
- [`d42b779`](https://github.com/gabrielhuav/Freedom-Knight/commit/d42b779) — tienda, oro y bolsa de pociones
- [`8af0448`](https://github.com/gabrielhuav/Freedom-Knight/commit/8af0448) — Capítulo 3, *Las Tierras de Fuego*, con el dragón
- [`6d6f168`](https://github.com/gabrielhuav/Freedom-Knight/commit/6d6f168) — arreglo del botón *Saltar* en la cinemática inicial

Los commits del PR #6 se pueden consultar en la [pestaña de commits del PR #2](https://github.com/gabrielhuav/Freedom-Knight/pull/2/commits).

### Tecnología y plataformas

- **Implementado en:** Godot 4.6.3, GDScript y un shader `canvas_item` para la lava.
- **Probado en:** Godot en escritorio con Windows 11, APK debug en un celular Android físico (OPPO CPH2791, Android 16) y la versión publicada en Google Play, que es la que aparece en el video narrado.
- No se probó en iOS.

### Cómo compilar y ejecutar

1. Clonar [gabrielhuav/Freedom-Knight](https://github.com/gabrielhuav/Freedom-Knight) y abrir `freedom-knight/project.godot` con Godot 4.6.3.
2. Ejecutar el proyecto (F5).
   - **Modo Historia:** menú principal → *Modo Historia* → *Nueva historia*.
   - **Guardián e inventario:** modo Arcade o Boss Rush. La mochila se abre con **I** o con el botón de la pantalla.
3. Para Android: *Proyecto → Exportar → Android* con las plantillas de exportación de Godot 4.6.3 instaladas. No se versionan keystores ni APKs.

### Pruebas y límites

- El Modo Historia se jugó completo, de la cinemática al final del Capítulo 3, en Android; el video lo muestra de principio a fin.
- Antes de abrir el PR #10 se emuló localmente el workflow de CI del repositorio: importación limpia y carga de todos los scripts y escenas sin errores.
- En el PR #2 el resultado combinado pasó las comprobaciones automáticas de Godot 4.6.3.
- **Límite:** el inventario y el botín están desactivados en multijugador hasta que exista sincronización autoritativa.
- **Límite:** en la revisión del PR #12, @gabrielhuav corrigió detalles del Modo Historia: el flujo al salir de un capítulo, partidas guardadas antiguas, la pausa detrás de los diálogos, la reaparición en el último objetivo y la tecla de poción, que pasó de Q a R.

### Créditos

- Proyecto original y revisión: [@gabrielhuav](https://github.com/gabrielhuav) y el equipo de Freedom Knight.
- Integración del PR #6 en el PR #2: [@DiegxMG](https://github.com/DiegxMG).

### Uso de IA

Usé asistentes de IA para generar y revisar código, preparar la documentación de los PR y apoyar la edición de las evidencias. Yo definí las funciones, probé el juego en el celular, revisé cada cambio antes de subirlo y puedo explicar el código entregado.

## English

**Purpose.** Freedom Knight is the course's 2D action game built with Godot 4.6.3. This folder documents my individual contributions only; the source code lives in the team repository.

**My contributions.**

- **[PR #6](https://github.com/gabrielhuav/Freedom-Knight/pull/6):** Shadow Guardian boss (two phases, telegraphed shadow wave, Arcade and Boss Rush) and an inventory/equipment system (12-slot backpack, enemy loot, four equippable items with attack/defense bonuses, save/load). Merged into `main` through [PR #2](https://github.com/gabrielhuav/Freedom-Knight/pull/2), which contains my 25 commits.
- **[PR #10](https://github.com/gabrielhuav/Freedom-Knight/pull/10):** Story Mode with three chapters, an ally, goblin enemies, a gold/potion shop, three bosses, a lava map with a custom shader, and a fix for the intro *Skip* button. Merged into `main` through [PR #12](https://github.com/gabrielhuav/Freedom-Knight/pull/12) with my four commits unchanged.

**Tested platforms.** Godot desktop on Windows 11 and a debug APK on a physical Android phone (OPPO CPH2791, Android 16). Not tested on iOS.

**Build and run.** Open `freedom-knight/project.godot` from the team repository with Godot 4.6.3 and press F5. Story Mode is in the main menu; the Shadow Guardian and the backpack (**I** key) appear in Arcade and Boss Rush.

**Limitations.** Inventory and loot are disabled in multiplayer. Some Story Mode details were fixed by the maintainer during the PR #12 review.

**AI use.** AI assistants helped generate and review code and documentation. I defined the features, tested on a physical device, and reviewed every change before submitting it.

## Evidencias / Evidence

### Video narrado

[Aportaciones al juego de Freedom Knight](https://youtu.be/pWk3d_x1iHk) (12:13). Muestra la versión de Google Play y explica cada aportación con mi voz.

| Momento | Qué se puede comprobar |
|---|---|
| [0:41](https://youtu.be/pWk3d_x1iHk?t=41) | Menú del Modo Historia y cinemática con el botón *Saltar* |
| [1:05](https://youtu.be/pWk3d_x1iHk?t=65) | Capítulo 1: aliado Aldric y hordas de duendes |
| [2:10](https://youtu.be/pWk3d_x1iHk?t=130) | Tienda de Tomás: oro y pociones |
| [4:20](https://youtu.be/pWk3d_x1iHk?t=260) | Capítulo 2: Las Tierras Oscuras |
| [7:30](https://youtu.be/pWk3d_x1iHk?t=450) | Guardián de las Sombras e inventario (PR #6) |
| [8:10](https://youtu.be/pWk3d_x1iHk?t=490) | Capítulo 3: mapa de fuego con lava por shader |
| [11:29](https://youtu.be/pWk3d_x1iHk?t=689) | Jefe final: dragón Ascuarión y refuerzos |
| [12:07](https://youtu.be/pWk3d_x1iHk?t=727) | Capítulo completado |

### Modo Historia (PR #10)

| | |
|:---:|:---:|
| <img src="docs/img/historia_01_menu_modo_historia.jpg" width="400"><br>Menú del Modo Historia con progreso guardado | <img src="docs/img/historia_02_capitulo1_titulo.jpg" width="400"><br>Título del Capítulo 1 |
| <img src="docs/img/historia_03_duendes_combate.jpg" width="400"><br>Combate contra la horda de duendes | <img src="docs/img/historia_04_dialogo_aldric.jpg" width="400"><br>Diálogo con el aliado Aldric |
| <img src="docs/img/historia_05_tienda_tomas.jpg" width="400"><br>Tienda de Tomás: compra de pociones con oro | <img src="docs/img/historia_06_jefe_grukk.jpg" width="400"><br>Jefe Grukk con su barra de vida |
| <img src="docs/img/historia_07_tienda_grukk.jpg" width="400"><br>Tienda de Grukk en el Capítulo 3 | <img src="docs/img/historia_08_guardian_sombras.jpg" width="400"><br>Guardián de las Sombras en el Modo Historia |
| <img src="docs/img/historia_09_mapa_fuego_lava.jpg" width="400"><br>Capítulo 3: mapa de fuego con lava animada | <img src="docs/img/historia_10_lava_pozas.jpg" width="400"><br>Pozas de lava con bordes suaves (shader) |
| <img src="docs/img/historia_11_dragon_ascuarion.jpg" width="400"><br>Jefe final: el dragón Ascuarión | <img src="docs/img/historia_12_capitulo_completado.jpg" width="400"><br>Capítulo completado |

### Guardián de las Sombras e inventario (PR #6)

| | |
|:---:|:---:|
| <img src="docs/img/inventario_01.jpg" width="400"><br>Guardián de las Sombras a la izquierda, con barra de vida y botón de mochila | <img src="docs/img/inventario_02.jpg" width="400"><br>Guardián de las Sombras a la derecha en Arcade |
| <img src="docs/img/inventario_03.jpg" width="400"><br>Equipo tirado por los enemigos, listo para recoger | <img src="docs/img/inventario_04.jpg" width="400"><br>Inventario 7/12 con Espada de las Sombras (+4 ataque) y Armadura de Acero (+3 defensa) equipadas |
| <img src="docs/img/inventario_05.jpg" width="400"><br>Vista cercana del Guardián y su escala frente al jugador | |
