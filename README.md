<p align="center">
  <img src="docs/logo.png" alt="Logo de Vidas MTG" width="128">
</p>

<h1 align="center">Vidas MTG</h1>

<p align="center">
  Contador de vidas para <b>Magic: The Gathering</b> con estética de fantasía.<br>
  Dejas el móvil en la mesa y cada mitad de la pantalla mira hacia un jugador.
</p>

<p align="center">
  <a href="https://miguelhtvg.github.io/vidas-mtg/"><b>Abrir la app web</b></a> ·
  <a href="https://github.com/miguelhtvg/vidas-mtg/releases/latest"><b>Descargar APK para Android</b></a>
</p>

<p align="center">
  <img src="docs/partida.png" alt="Partida en curso a 20 vidas" width="240">
  <img src="docs/commander.png" alt="Partida de Commander con veneno y daño de comandante" width="240">
  <img src="docs/ajustes.png" alt="Pantalla de ajustes" width="240">
</p>

## Funciones

- **Pantalla partida cara a cara.** La mitad de arriba está girada 180° para que el rival la lea desde su lado de la mesa.
- **Sumar y restar vidas de un toque.** Toca a la izquierda del número para restar y a la derecha para sumar. Si mantienes pulsado, cambia de 10 en 10. Durante un momento se ve el cambio acumulado (por ejemplo, −7).
- **Quién empieza.** El jugador que empieza lleva un sello en su esquina con el recordatorio de que no roba en su primer turno. En la siguiente partida empieza el otro. También puedes elegir que empiece el que ha perdido, como en los torneos. La primera partida se sortea con una moneda.
- **Formatos.** Puedes empezar con 20 vidas (Estándar, Modern y otros 1 contra 1), 25 o 30 (Brawl) o 40 (Commander).
- **Veneno y daño de comandante.** Se pierde con 10 contadores de veneno o con 21 de daño de comandante. El daño de comandante también resta vidas.
- **Derrota y marcador.** Cuando un jugador cae, su mitad lo muestra. Las victorias se cuentan para jugar al mejor de 3.
- **Deshacer** cualquier toque hecho por error.
- **Colores de maná** (blanco, azul, negro, rojo y verde) y nombres personalizables para cada jugador.
- **Pantalla siempre encendida** mientras la app está abierta.
- **Funciona sin conexión** y guarda la partida aunque cierres la app.

## Instalación

### Android: APK (recomendado)

1. Desde el móvil, descarga `vidas-mtg.apk` de la [última versión](https://github.com/miguelhtvg/vidas-mtg/releases/latest).
2. Abre el archivo. Si Android lo pide, permite instalar apps de esa fuente.
3. Listo. En el APK la pantalla no se apaga aunque el teléfono esté en ahorro de batería.

### Android: app web

1. Abre <https://miguelhtvg.github.io/vidas-mtg/> en **Chrome**.
2. Pulsa **Instalar ahora**. Si no aparece, ve al menú **⋮** y elige **Instalar aplicación**.

### iPhone y iPad

1. Abre <https://miguelhtvg.github.io/vidas-mtg/> en **Safari**.
2. Toca **Compartir** y elige **Añadir a pantalla de inicio**.
3. Toca **Añadir** y ábrela desde el icono nuevo.

<p align="center"><img src="docs/instalar.png" alt="Pantalla de instalación en iPhone" width="240"></p>

> En iPhone, con el modo de bajo consumo activado, el sistema puede apagar la pantalla aunque la app intente evitarlo.

## Cómo está hecho

- **Web:** un solo `index.html` con HTML, CSS y JavaScript, sin dependencias. Además lleva `manifest.webmanifest` y un service worker (`sw.js`) para instalarla y usarla sin conexión. Se publica con GitHub Pages.
- **Pantalla encendida en la web:** usa la API Screen Wake Lock, que se vuelve a pedir tras cada toque y al volver a la app. Como respaldo reproduce un vídeo negro mudo en bucle (`nosleep.mp4`).
- **Android:** en `android/` hay una app nativa mínima. Muestra la misma web dentro de un WebView y mantiene la pantalla encendida con `FLAG_KEEP_SCREEN_ON`.
- **Compilación automática:** cada cambio en `main` ejecuta [`.github/workflows/apk.yml`](.github/workflows/apk.yml). Este flujo compila y firma el APK y lo publica en [Releases](https://github.com/miguelhtvg/vidas-mtg/releases).

El almacén de claves `android/vidas-mtg.keystore` está en el repositorio para que todas las versiones se firmen igual y se puedan actualizar sin desinstalar. Solo sirve para esta app de uso personal.

### Probar en local

```bash
python3 -m http.server 8000
# y abre http://localhost:8000
```

---

<sub>Proyecto de aficionado sin relación con Wizards of the Coast. Magic: The Gathering es una marca de Wizards of the Coast LLC.</sub>
