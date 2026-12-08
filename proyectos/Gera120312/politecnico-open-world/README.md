# Politécnico Open World (POW) — Indicación correcta del botón de ataque

**Proyecto de equipo:** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) · Android / Kotlin Multiplatform
**Mi fork:** [Gera120312/PolitecnicoOpenWorld](https://github.com/Gera120312/PolitecnicoOpenWorld)
**Aportación:** individual (Gerardo Rendón Bibiano, [@Gera120312](https://github.com/Gera120312))
**PR:** [#161 — fix: show contextual story control hints and fix release bundle heap](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/161) · fusionado el 06/11/2026

## Español

### Propósito

En el HUD del modo historia/zombies, el juego mostraba `MODO: GOLPE (mantén Y)`. Sin embargo, el botón **B** es el que ataca y **Y** abre el menú combinado. Corregí el texto para que indique el control real:

- Español: `MODO: GOLPE (pulsa B para atacar)`
- Inglés: `MODE: MELEE (press B to attack)`

El código vive en el repositorio del equipo; esta carpeta documenta mi aportación.

### Mi aportación

| Elemento | Enlace |
|---|---|
| Issue en mi fork | [#1](https://github.com/Gera120312/PolitecnicoOpenWorld/issues/1) (cerrada) |
| Rama | `fix/story-attack-button-label` |
| SHA base | `7ed325393f82872c2be94ff2ada46948efa19152` |
| SHA final | `812a945a39f0317813ae05bd15ad47447d2acd90` |
| Pull request | [gabrielhuav/PolitecnicoOpenWorld#161](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/161), fusionado |
| Revisión QA | [comentario de @EsaulTellez](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/161#issuecomment-5925105944), aprobatoria |
| Planeación, matriz QA y bitácora | [Examen1 en mi repositorio](https://github.com/Gera120312/AplicacionesMoviles_ESCOM/tree/main/Examen1) |

Archivos modificados: `app/src/main/res/values/strings.xml` y `app/src/main/res/values-en/strings.xml`.

### Tecnología y plataformas

- **Implementado en:** Android (recursos de cadenas en español e inglés) dentro del proyecto KMP.
- **Entorno de compilación:** Windows 11, Android Studio 2026.1.3, Gradle 9.5.0, AGP 9.3.0, Kotlin 2.3.21.
- **Probado en:** emulador `sdk_gphone16k_x86_64` (Android 17 / API 37) con el APK debug de la rama.
- La versión base, antes del cambio, se observó en la app de Google Play en un celular OPPO Find X9 Pro.
- El revisor probó en un Google Pixel 9 Pro XL físico.

### Cómo compilar y ejecutar

1. Clonar [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) y abrirlo en Android Studio.
2. Ejecutar la configuración `app` en un emulador o dispositivo Android.
3. Entrar al modo historia, ir a una zona de zombies y observar el HUD. Para comprobar el texto en inglés, cambiar el idioma del dispositivo.

### Pruebas y límites

Matriz completa: [`pruebas.md`](https://github.com/Gera120312/AplicacionesMoviles_ESCOM/blob/main/Examen1/docs/pruebas.md).

| Caso | Resultado |
|---|---|
| QA-01 · El HUD indica B y B ataca | Aprobado |
| QA-02 · Y sigue abriendo el menú combinado | Parcial: falta registrar el ciclo completo de mantener y soltar |
| QA-03 · Movimiento y combate sin regresiones | Aprobado |
| QA-04 · Navegación y estado al volver | Aprobado |
| QA-05 · Accesibilidad | Parcial: el texto se ve legible, pero no se probó con TalkBack |
| QA-06 · Traducción al inglés | Aprobado |

Los checks locales de build, pruebas, nombres KMP y detekt pasaron en el SHA final.

### Créditos

- Proyecto original: [@gabrielhuav](https://github.com/gabrielhuav) y el equipo de POW.
- Revisión QA: [@EsaulTellez](https://github.com/EsaulTellez).

### Uso de IA

Usé GitHub Copilot para entender las instrucciones, organizar la documentación y revisar la estructura de la entrega. La elección del cambio, la implementación y la ejecución de las pruebas las hice yo.

## English

**Purpose.** The story/zombie HUD said `MELEE (hold Y)`, but **B** attacks and **Y** opens the combined menu. I corrected the Spanish and English strings to `pulsa B para atacar` / `press B to attack`.

**My contribution.** Individual fix tracked by issue [#1](https://github.com/Gera120312/PolitecnicoOpenWorld/issues/1) in my fork, merged through [PR #161](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/161) after an approving QA review by @EsaulTellez.

**Tested platforms.** Android emulator `sdk_gphone16k_x86_64` (API 37) with the branch debug APK. The baseline was observed in the Play Store build on an OPPO Find X9 Pro. Local build, tests, KMP naming checks and detekt passed.

**Build and run.** Open the team repository in Android Studio, run the `app` configuration, enter story mode and check the HUD in a zombie area. Switch the device language to verify the English string.

**Limitations.** TalkBack and the full hold/release cycle of Y were not fully documented (QA-02 and QA-05 are partial).

**AI use.** GitHub Copilot helped me understand the instructions and organize documentation. I chose, implemented and tested the change.

## Evidencias / Evidence

Video de la ejecución: [`Screen_recording_20260930_182438.webm`](https://github.com/Gera120312/AplicacionesMoviles_ESCOM/blob/main/Examen1/docs/Screen_recording_20260930_182438.webm).

| | |
|:---:|:---:|
| <img src="docs/img/01_antes_hud.jpg" width="400"><br>**Antes:** el HUD decía "mantén Y" para atacar | <img src="docs/img/02_antes_menu_combate.jpg" width="400"><br>**Antes:** Y abre el menú *Modo de combate*, no ataca |
| <img src="docs/img/03_despues_espanol.jpg" width="400"><br>**Después, español:** "pulsa B para atacar" | <img src="docs/img/04_despues_ingles.jpg" width="400"><br>**Después, inglés:** "press B to attack" |
