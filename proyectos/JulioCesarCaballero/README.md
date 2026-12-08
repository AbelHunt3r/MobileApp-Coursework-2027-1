# Julio César Caballero Pérez · Mobile Engineering Highlights

**Native Mobile Application Development (DAMN) 2027-1 · IPN ESCOM · Group 7CV4** · [@JulioCesarCaballero](https://github.com/JulioCesarCaballero)

**EduTycoon (IPN Tycoon)** is an isometric tycoon game built with Kotlin and libGDX for Android. It is published on the Google Play closed-testing track. I designed and shipped core gameplay systems, set up the team's continuous integration, and acted as the team's integrator. I reviewed and merged my teammates' work and delivered the combined release to the course repository.

| Impact | |
|---|---|
| 🚀 Shipped to production | My systems ship in the Google Play build (**release 1.4**) |
| 🧪 Test coverage | **37 unit tests** I wrote for my merged systems |
| 📦 Largest delivery | Integrated release PR to the course repo: **39 files, +4,194 lines** |
| 🤝 Team role | Integrator for a 4-person team: reviewed and merged teammates' PRs |

---

## Highlights

### 1. Day/night cycle: a real-time simulation that drives the game economy · [PR #31](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/31)

I made time a core game mechanic. Each game day runs from 06:00 to 06:00 on an in-game clock.

- **Sky rendering.** The sky blends through 8 color stops (day, sunset, night, dawn) with drifting clouds, fading stars and up to 60 % map darkness.
- **Night economy.** At night buildings produce at half speed. The player can pay to turn on the campus lights, and the cost scales with the size of the campus.
- **Dawn report.** At dawn the player sees money earned, money spent, net balance and reputation change for the day.
- **Engineering.** The clock is derived from persisted state, so it survives save and load. The engine has no framework dependency and is covered by **14 unit tests**.

### 2. Decision-event engine: player choices with economic trade-offs · [PR #15](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/15)

A rules engine fires up to 3 dilemmas per game day and plugs into the game loop through an observer interface.

- **Dilemmas.** Examples include a bribe offered by an inspector, a corporate sponsorship, hosting a national hackathon and a budget cut. Each one trades money against reputation.
- **Progression.** Events unlock as the campus grows.
- **Game flow.** The game pauses until the player chooses, and options the player cannot afford are disabled.
- **Testability.** The engine takes an injected random source, so its **8 unit tests** are deterministic.

### 3. Purchase rule: domain rules enforced in one place · [PR #7](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/7)

I modeled every purchase as a typed result (`Permitida`, `SaldoInsuficiente`, `NivelMaximo`), so the player can never spend more than they have.

- The UI shows the exact missing amount and disables the buy button.
- It is covered by **10 acceptance tests**.
- The team later extended the same model with rival and knowledge checks.

### 4. Reliable autosave · [PR #18](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/18)

The game saves to the player's slot at the end of every cycle, when the app goes to background, and when the player exits a match. A guard prevents two saves from running at once. It is tested against a fake persistence layer (**5 tests**).

### 5. Continuous integration for the team · [PR #9](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/9)

I set up a GitHub Actions pipeline that runs the unit tests and builds the debug APK on every pull request, and uploads the test report as an artifact. This way, every pull request is checked automatically before it is merged.

### 6. Release integration and code review · [Delivery 3 PR to the course repo](https://github.com/gabrielhuav/EDU_Tycoon/pull/13)

- **Integration.** I merged a teammate's construction-crew system with my day/night cycle into one release PR (39 files, +4,194 lines). It now ships in the course's 1.4 release.
- **Code review.** I reviewed and merged teammates' PRs into the team fork:
  - [#19 Interactive income bubbles](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/19), the Delivery 2 headline feature
  - [#21 Cycle speed control](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/21)
  - [#12 Audio toggle](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/12)
  - [#8 Code walkthrough](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/8)
- **Documentation.** I drew the [project architecture diagrams](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/4) for the team.

## How my systems fit in the game loop

```mermaid
flowchart LR
    C(("Game cycle<br/>every 30 s")) --> DN["Day/night cycle"]
    C --> DE["Decision events"]
    C --> AS["Autosave"]
    DN -->|"night: x0.5 production"| ECO[("Economy<br/>money · reputation")]
    DE -->|"money vs. reputation"| ECO
    PR["Purchase rule"] --> ECO
    AS --> DB[("Room / SQLite")]
    CI["CI: tests + APK on every PR"] -.-> C
```

**Stack:** Kotlin · libGDX · Android · Room/SQLite · JUnit · GitHub Actions · Google Play Console

## Resumen en español

En **EduTycoon**, un juego tycoon para Android publicado en prueba cerrada de Google Play, diseñé y entregué el **ciclo día/noche** con economía nocturna y resumen diario, el **motor de eventos de decisión**, la **regla de compra**, el **autoguardado** y el **pipeline de CI**. Escribí **37 pruebas unitarias** para estos sistemas. También fui el **integrador del equipo**: revisé y fusioné los PR de mis compañeros y entregué el PR integrado de la Entrega 3 al repositorio del curso.

## Credits

Team: Manuel Aragón Martínez ([@ManuelAAM](https://github.com/ManuelAAM)), Brandon Velázquez Beltrán ([@BrandonVel47](https://github.com/BrandonVel47)) and María Guadalupe Hernández Alvirde. The original game is by Emmanuel Juárez Palma ([MIT](https://github.com/EmmanuelJuarez14/EDU_Tycoon)). Course integration and releases by M. en C. Gabriel Hurtado Avilés. Source: [gabrielhuav/EDU_Tycoon@a7a0a52](https://github.com/gabrielhuav/EDU_Tycoon/tree/a7a0a52e7223430bf05384aa848ce15720ce9a2a).
