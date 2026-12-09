# Torre Pixel

**Autor:** Gerardo Rendón Bibiano ([@Gera120312](https://github.com/Gera120312)) · proyecto individual
**Tecnología:** Flutter 3.47.2 (Dart 3.13.2) + Flame
**Video narrado de evidencia:** [Juego de Torre Pixel](https://youtu.be/3xWv-lUZhpg)
**Origen:** [Gera120312/AplicacionesMoviles_ESCOM/TorrePixel](https://github.com/Gera120312/AplicacionesMoviles_ESCOM/tree/main/TorrePixel), commit [`c255568`](https://github.com/Gera120312/AplicacionesMoviles_ESCOM/commit/c255568)

## Español

### Propósito

Torre Pixel es un juego móvil de plataformas en estilo pixel art. El personaje salta solo y el jugador lo mueve **inclinando el celular** (acelerómetro). El objetivo es subir lo más alto posible por una torre que llega hasta el espacio.

### Mecánicas

- **Acelerómetro:** el eje X mueve al personaje. Un filtro paso bajo suaviza la señal y una zona muerta evita que se deslice solo.
- **Salto automático** al caer sobre una plataforma. Si sales por un lado de la pantalla, apareces por el otro.
- **Plataformas:** pasto (normal), metal (se mueve de lado a lado), madera (se rompe tras un salto) y resorte (súper salto).
- **Monedas y tienda:** las monedas se guardan y sirven para comprar 7 aspectos del personaje, de Clásico (gratis) a Dorado (300).
- **Murciélagos** a partir de 150 m: si les caes encima ganas +25 puntos; si te tocan de otra forma, pierdes.
- La dificultad aumenta con la altura.
- El cielo pasa de día a atardecer y luego al espacio, con fondo en paralaje.
- Vibración háptica.
- Pausa automática cuando la app pasa a segundo plano.
- Todo el arte se dibuja en código a partir de matrices de píxeles (`lib/game/sprites.dart`); no usa imágenes externas.

### Tecnología y plataformas

| Paquete | Uso |
|---|---|
| Flutter | Interfaz: menú, HUD, pausa, fin de juego y tienda |
| [Flame](https://pub.dev/packages/flame) ^1.38.2 | Motor 2D: ciclo de juego, cámara y componentes |
| [sensors_plus](https://pub.dev/packages/sensors_plus) ^7.1.1 | Lectura del acelerómetro |
| [shared_preferences](https://pub.dev/packages/shared_preferences) ^2.5.6 | Récord, monedas y aspectos comprados |

- **Probado en:** celular Android físico OPPO CPH2791 (Android 16) con el APK release.
- **Implementado pero sin verificar:** el proyecto incluye la plataforma web y controles alternativos con teclado o tocando las mitades de la pantalla, pensados para equipos sin acelerómetro. No se probó en iOS.

### Cómo compilar y ejecutar

Requisitos: Flutter 3.47 o superior y Android SDK.

```bash
cd proyectos/Gera120312/torre-pixel
flutter pub get
flutter run                  # con un celular Android conectado
flutter build apk --release  # APK en build/app/outputs/flutter-apk/
```

No se necesita ninguna clave ni configuración secreta.

### Estructura

```text
lib/
├── main.dart               # App Flutter, overlays y control táctil
├── game/
│   ├── torre_game.dart     # Física, colisiones, generación, cámara y puntaje
│   ├── components.dart     # Jugador, plataformas, monedas, murciélagos y fondo
│   ├── skins.dart          # Aspectos del personaje (paletas y precios)
│   └── sprites.dart        # Sprites pixel art definidos como matrices
├── services/save_data.dart # Récord, monedero y aspectos comprados
└── ui/overlays.dart        # Menú, HUD, pausa, fin de juego y tienda
```

### Pruebas y límites

- **Verificado en el celular:** menú, tienda y compra de aspectos, partida completa con los 4 tipos de plataforma, cambio de cielo con la altura, murciélagos, fin de juego y nuevo récord. Las capturas de abajo lo muestran.
- `test/widget_test.dart` es la prueba base de la plantilla de Flutter; no hay pruebas automatizadas de la lógica del juego.
- El proyecto no tiene CI configurado.

### Aportación y créditos

Proyecto individual: el diseño, el código, el arte pixel y las pruebas son míos. Las bibliotecas usadas (Flutter, Flame, sensors_plus y shared_preferences) se distribuyen con sus propias licencias de código abierto.

### Uso de IA

Usé asistentes de IA para apoyar la escritura del código y la documentación. Yo definí las mecánicas, probé el juego en mi celular y revisé el resultado.

## English

**Purpose.** Torre Pixel is a pixel-art mobile platformer. The character jumps automatically and the player steers by **tilting the phone** (accelerometer) to climb a tower that reaches space.

**Stack.** Flutter 3.47.2 with Flame, sensors_plus and shared_preferences. All art is drawn in code from pixel matrices.

**Tested platforms.** Release APK on a physical Android phone (OPPO CPH2791, Android 16). Web and the keyboard/touch fallback controls are implemented but not verified. Not tested on iOS.

**Build and run.** `flutter pub get`, then `flutter run` with an Android device connected, or `flutter build apk --release`.

**Testing and limitations.** All gameplay features were verified manually on the phone (see the screenshots). There are no automated gameplay tests and no CI.

**Contribution.** Individual project: design, code, pixel art and testing by me.

**AI use.** AI assistants helped with code and documentation. I defined the mechanics, tested on my phone and reviewed the result.

## Evidencias / Evidence

### Video narrado

[Juego de Torre Pixel](https://youtu.be/3xWv-lUZhpg) (2:34), grabado en el celular Android con la versión release.

| Momento | Qué se puede comprobar |
|---|---|
| [0:25](https://youtu.be/3xWv-lUZhpg?t=25) | Menú con récord y monedas, y tienda de aspectos |
| [0:48](https://youtu.be/3xWv-lUZhpg?t=48) | Inicio de partida y control con el acelerómetro |
| [1:12](https://youtu.be/3xWv-lUZhpg?t=72) | Tipos de plataforma |
| [1:27](https://youtu.be/3xWv-lUZhpg?t=87) | Dificultad creciente, cambio de cielo y murciélagos |
| [2:12](https://youtu.be/3xWv-lUZhpg?t=132) | Fin de juego y nuevo récord |

### Capturas

Capturas tomadas en el celular Android real con la versión release.

| | | |
|:---:|:---:|:---:|
| <img src="docs/img/01_menu.jpg" width="220"><br>**Menú principal:** récord, monedas acumuladas e instrucciones | <img src="docs/img/02_tienda.jpg" width="220"><br>**Tienda:** el aspecto en uso aparece en verde y los que no alcanzan, oscurecidos | <img src="docs/img/03_tienda_dorado.jpg" width="220"><br>**Tienda (resto):** Rana, Rey y Dorado |
| <img src="docs/img/04_inicio_partida.jpg" width="220"><br>**Inicio de partida:** HUD con puntos, altura y monedas | <img src="docs/img/05_plataforma_madera.jpg" width="220"><br>**Plataforma de madera** a 115 m | <img src="docs/img/06_atardecer.jpg" width="220"><br>**Atardecer:** a 166 m el cielo se oscurece |
| <img src="docs/img/07_murcielago_resorte.jpg" width="220"><br>**Murciélago y resorte** a partir de 150 m | <img src="docs/img/08_fin_de_juego.jpg" width="220"><br>**Fin de juego:** puntos, altura y monedas | <img src="docs/img/09_aspecto_explorador.jpg" width="220"><br>**Aspecto Explorador** en partida |
| <img src="docs/img/10_nuevo_record.jpg" width="220"><br>**Nuevo récord:** 385 puntos a 344 m | | |
