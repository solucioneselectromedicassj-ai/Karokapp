# Resumen técnico (para pasar a Claude Code)

**Objetivo:** karaoke casero para el cumpleaños de Lissa. Una PC prepara canciones; una app instalada en los teléfonos de la casa las reproduce desde una carpeta de Google Drive y las transmite a la TV.

## Arquitectura
- `pc/` — Node (sin dependencias npm) + Python. `server.js` (HTTP + SSE), `process.py` (Demucs → faster-whisper → ASS karaoke → `karaoke.mp4` con ffmpeg), UI en `pc/public` (`/` fila local, `/preparar` agregar/gestionar, `/tv` reproductor).
  - Trabajo interno en `pc/songs/<id>/` (original, stems, lyrics.json, karaoke.mp4, meta.json).
  - **Publicación:** al quedar lista, `publish()` copia `karaoke.mp4` a `LIBRARY_DIR/<carpeta>/<título>.mp4` (LIBRARY_DIR = carpeta sincronizada con Drive). Mover/borrar en la UI mueve/borra el archivo publicado.
- `player/` — PWA estática (un `index.html`, `sw.js`, manifest, iconos). Sin backend. Lee la carpeta de Drive con **Drive API v3 + clave de API** (carpeta compartida "cualquiera con el enlace"): `files.list` (raíz → subcarpetas = "carpetas", `.mp4` = canciones) y `files/{id}?alt=media&key=` como `src` del `<video>`. Fila en `localStorage`. Transmitir con Remote Playback API (Cast) / AirPlay. Config (`key`, `folder`) en `localStorage`, importable por `/#k=…&f=…`.
- `vercel.json` (raíz) — publica solo `player/` como sitio estático (framework null, outputDirectory `player`). Antes el repo tenía Python en la raíz y Vercel fallaba con PYTHON_ENTRYPOINT_NOT_FOUND.
- `tools/mock-drive.js` — simula Drive (`node tools/mock-drive.js <biblioteca> 3201`, clave `TESTKEY`; id raíz `ROOTFOLDER_ID_0001`). Config de prueba: `/#k=TESTKEY&f=ROOTFOLDER_ID_0001&api=<url-api-codificada>`.

## Decisiones
- El teléfono NO procesa (Demucs/Whisper no son prácticos allí): solo reproduce. Bluetooth no lleva video; video por Cast/AirPlay/HDMI.
- Clave de API restringida solo a "Drive API" (sin restricción por referrer, porque Chromecast no envía Referer).
- `FAKE_PROCESS=1` en la PC: sin IA ni descargas (tono + letra falsa; video en VP9 para el Chromium de pruebas; en real es H.264/AAC).

## Probado vs. no probado
- Probado (con simulaciones): cola, publicación/mover/borrar en la biblioteca, app contra Drive simulado (config por enlace, carpetas, aleatorio, auto-avance, persistencia), render del video con letra, instalación del service worker.
- **No probado** (bloqueado en el entorno de desarrollo): descarga real de YouTube (`yt-dlp`), Demucs/Whisper reales, Drive API real con clave real, deploy en Vercel, Chromecast/AirPlay reales, instalación en un teléfono real.

## Pendiente / ideas
- Probar el flujo real extremo a extremo con una canción y ajustar tiempos de la letra si Whisper se desfasa.
- Modo sin internet: guardar los videos de una carpeta en el teléfono (Cache Storage/IndexedDB) — ojo: Cast necesita la URL de Drive, no un blob.
- Alternativa más privada que la carpeta pública: OAuth de Drive limitado a los correos de la familia.
- Opción de pegar la letra correcta y alinearla en vez de transcribir.

## Letras (añadido)
- `pc/process.py`: `choose_lyrics` elige la letra: pegada por el usuario (`lyrics.txt`) > LRCLIB (solo si coincide >= 35 % con el audio) > Whisper. `align_lyrics` sincroniza el texto correcto con las palabras que Whisper sí reconoció (difflib) e interpola el resto. Guarda `asr.json` (lo que oyó Whisper) para rehacer solo la letra y el video (`modo lyrics`, sin Demucs ni Whisper).
- `pc/server.js`: `POST /api/library/lyrics {lid, text}` (texto vacío = buscar en LRCLIB). UI: botón **Letra** en `/preparar`.
- Windows: Smart App Control bloquea `.bat` y `.exe` sin firma; `yt-dlp` se llama como `python -m yt_dlp --js-runtimes node:...`. `faster-whisper` recibe el audio ya decodificado por ffmpeg (evita el error `av.open(metadata_errors)` con PyAV 19).
- Drive: `files.list` de una carpeta NO pública responde 200 con lista vacía (no 404); el reproductor lo detecta con `files/{id}?fields=id`.
- Pendiente: transmitir con la cola de Google Cast (Default Media Receiver) para conectar una vez y encolar canciones; hoy se usa "Transmitir pestaña" de Chrome.

## Voz guía (añadido)
- `pc/process.py`: `make_guide` mezcla `karaoke.mp4` (instrumental) con `vocals.mp3` * nivel (`amix weights`, `normalize=0`) copiando el video (`-c:v copy`) -> `karaoke_guia.mp4`. Nivel por `GUIDE_LEVEL` (0.05-1.0). Modo `guide` = rehacer solo esa versión.
- `pc/server.js`: ajustes en `pc/settings.json` (`GET/POST /api/settings`, `guideLevel` en %), `POST /api/library/guide-all`. `publish` copia ambas versiones: `Carpeta/Título.mp4` y `Carpeta/Título (con voz guia).mp4`; `unpublish` borra ambas.
- `player/index.html`: `buildSongs` agrupa por nombre (sufijo `(con voz guia)`); botones Sin voz / Con voz guía (`kp.voice`), el cambio recarga el otro archivo en el mismo `currentTime`. Sin mezcla en vivo a propósito: dos elementos de audio se desfasan y Cast solo transmite el elemento de video.

## Fila del reproductor (cambio)
- `player/index.html`: `playNow` (al frente y suena ya), `enqueue` (sin repetidos), `playList` (carpeta/aleatorio reemplazan la fila), `clearQueue`, `stopAll`. La fila (`kp.queue`) se descarta si tiene más de 3 h (`kp.queueAt`) y si queda una vieja sin sonar se muestra "Seguir". Se dibujan como máximo 25 elementos.
- Causa del problema original: tocar "Reproducir carpeta" o "Cantar" siempre agregaba al final (se acumulaban cientos de repetidas) y la fila persistía entre sesiones, así que lo viejo quedaba delante de lo nuevo.

## Transmisión a la TV (cambio)
- Problema observado en la práctica: con la Remote Playback API de Chrome (`video.remote.prompt()`), al cambiar `src` la TV se quedaba con la canción anterior.
- Ahora `player/index.html` usa el Google Cast Web Sender (`cast_sender.js?loadCastFramework=1`, receptor por defecto `CC1AD845`): `requestSession()`, y por cada canción `session.loadMedia(LoadRequest)` con la URL de Drive (`video/mp4`). Fin de canción = `media.playerState IDLE` + `idleReason FINISHED` -> `advance()`. Cambio de voz = `loadMedia` con `currentTime = castPosition()`. Pausa = `media.pause/play`. Desconectar = la canción sigue en el teléfono en esa posición.
- Respaldo: Remote Playback (si `__onGCastApiAvailable(false)` o sin SDK). Diagnóstico en Ajustes muestra el modo.
- No probado con una TV real: la lógica se probó con un Cast simulado (`cast_stub`). Limitación: si el teléfono bloquea la pantalla, la app puede no mandar la siguiente canción (una cola de Cast con `QueueLoadRequest` lo resolvería).
