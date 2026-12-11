# Politécnico Open World (POW) — Búsqueda de estaciones sin acentos

**Proyecto de equipo:** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) · Android / Kotlin Multiplatform
**Mi fork:** [AbelHunt3r/PolitecnicoOpenWorld](https://github.com/AbelHunt3r/PolitecnicoOpenWorld)
**Aportación:** individual (Jose Abel Reyes Castellanos, [@AbelHunt3r](https://github.com/AbelHunt3r))
**PR:** [#165 — fix: ignore accents when searching Metro/Metrobús stations](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/165) · en revisión (Draft)

## Español

### Propósito

El buscador de estaciones de Metro y Metrobús en el mapa comparaba el texto escrito por el usuario directamente contra el nombre de la estación, sin ignorar acentos. 54 de las 163 estaciones de Metro tienen acento o `ñ`, así que búsquedas comunes como "pantitlan" (sin acento) no encontraban nada. Agregué una función que normaliza el texto (quitando acentos, mantenta la `ñ` como letra propia) antes de comparar, y la apliqué a los dos filtros de búsqueda (Metro y Metrobús).

### Mi aportación

| Elemento | Enlace |
|---|---|
| Rama | `fix/station-search-accents` |
| Archivo nuevo | `StationSearch.kt` (función de normalización de texto) |
| Archivo modificado | `WorldMapScreen.kt` (los dos filtros de búsqueda, Metro y Metrobús) |
| Pull request | [gabrielhuav/PolitecnicoOpenWorld#165](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/165), en revisión (Draft) |
| Revisión QA solicitada | pedida a [@xime-ngrn](https://github.com/xime-ngrn) |

### Tecnología y plataformas

- **Implementado en:** Android, dentro del proyecto Kotlin Multiplatform (KMP).
- **Probado en:** emulador Android, dentro de Android Studio.

### Cómo compilar y ejecutar

1. Clonar [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) (o mi fork, rama `fix/station-search-accents`) y abrirlo en Android Studio.
2. Ejecutar la app en un emulador Android.
3. Abrir el mapa, buscar una estación con acento o `ñ` escribiéndola SIN acento (por ejemplo "pantitlan" o "chapultepec") y confirmar que aparece en los resultados.

### Pruebas y límites

Según la descripción del PR: 6 casos de prueba manual, todos aprobados en emulador Android, más 7 pruebas unitarias nuevas, todas aprobadas. Limitación documentada en el propio PR: no se auditaron otros filtros de texto del proyecto que pudieran tener el mismo problema (solo se corrigieron los dos de búsqueda de estaciones).

### Créditos

- Proyecto original y dirección: [@gabrielhuav](https://github.com/gabrielhuav) (profesor) y el equipo de POW.
- QA solicitada a [@xime-ngrn](https://github.com/xime-ngrn).

### Uso de IA

Usé Claude (Anthropic) para ayudarme a traer los cambios más recientes del repositorio del profesor a mi rama (resolver el flujo de `fetch`/`merge`/`push`) y para explicarme conceptos de Git que no tenía claros. La función de búsqueda, su implementación y las pruebas las hice e ideé yo; todos los `commit` y `push` los ejecuté personalmente.

## English

**Purpose.** The Metro/Metrobús station search compared the typed text directly against station names without ignoring accents. 54 of 163 Metro stations have an accent or `ñ`, so a common unaccented search like "pantitlan" found nothing. I added a text-normalization function (stripping accents, keeping `ñ` as its own letter) and applied it to both search filters.

**My contribution.** New file `StationSearch.kt` and the two updated search filters in `WorldMapScreen.kt`, tracked in [PR #165](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/165) (currently in review, Draft).

**Tested platforms.** Android emulator, inside Android Studio.

**Build and run.** Open the repository (or my fork's `fix/station-search-accents` branch) in Android Studio, run on an Android emulator, and search a station with an accent or `ñ` typed without it.

**Limitations.** Per the PR description: other text filters in the project were not audited for the same issue — only the two station-search filters were fixed.

**AI use.** I used Claude (Anthropic) to help bring the professor's latest changes into my branch (resolving the fetch/merge/push flow) and to explain Git concepts I wasn't clear on. I designed, implemented and tested the search fix myself, and personally ran every commit and push.

## Evidencias / Evidence

| | |
|:---:|:---:|
| <img src="docs/img/01_busqueda_pantitlan.png" width="300"><br>Buscando **"pantitlan"** (sin acento) el buscador ya encuentra y propone **Pantitlán**. | <img src="docs/img/02_busqueda_ninos.png" width="300"><br>Buscando **"ninos"** (sin acento ni ñ) el buscador ya encuentra **Niños Héroes - Poder Judicial CDMX**. |

