# Vidas MTG

Contador de vidas para Magic: The Gathering a dos jugadores. Es una web instalable (PWA): dejas el móvil en la mesa y cada mitad de la pantalla mira hacia un jugador.

- Toca a la izquierda del número para restar y a la derecha para sumar; mantén pulsado para ±10.
- Veneno (10) y daño de comandante (21), marcador de victorias, deshacer.
- Marca del jugador que empieza; en la siguiente partida empieza el otro.
- Funciona sin conexión una vez instalada.

**Instalar:** en Android, Chrome → menú ⋮ → *Instalar aplicación*. En iPhone, Safari → Compartir → *Añadir a pantalla de inicio*.

## APK para Android

Cada cambio en `main` compila un APK con GitHub Actions y lo deja en [Releases](../../releases/latest) como `vidas-mtg.apk`. La app nativa (carpeta `android/`) muestra la misma web sin conexión y mantiene la pantalla encendida con `FLAG_KEEP_SCREEN_ON`.

El almacén de claves `android/vidas-mtg.keystore` está en el repositorio para que todas las versiones se firmen igual y se puedan actualizar sin desinstalar. Solo sirve para esta app de uso personal.
