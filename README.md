# 🎤 Karaoke Party

Karaoke casero. Las canciones se **preparan en una PC** (descarga de YouTube o archivos propios → se quita la voz → se escribe la letra → video karaoke) y quedan en una **carpeta de Google Drive**. La **app del teléfono** (instalable) lee esa carpeta y reproduce, y puede transmitir a la TV.

```
 PC (pc/)  ──guarda──▶  Carpeta de Google Drive  ◀──lee──  App del teléfono (player/, en Vercel)
 procesa canciones        Cumple de Lissa/…mp4                 elige carpeta · reproduce · 📡 a la TV
```

| Carpeta | Qué es |
|---|---|
| `pc/` | Estación de la PC: descarga, quita voz, transcribe, genera el video y lo copia a la carpeta de Drive. Ver `pc/README.md`. |
| `player/` | App instalable (página estática) que lee la carpeta de Drive y reproduce. Es lo que publica Vercel (`vercel.json`). |
| `tools/mock-drive.js` | Simula la API de Drive para probar la app sin Google. |

## Atajo para Windows (la PC que prepara las canciones)
1. Descarga el proyecto (GitHub → Code → Download ZIP) y descomprímelo.
2. Doble clic en **`instalar.bat`**: instala Node.js, Python y ffmpeg con winget. Instala también **Google Drive para escritorio** (https://www.google.com/drive/download/) e inicia sesión.
3. Cierra la ventana y doble clic en **`iniciar.bat`**: la primera vez instala los componentes de IA (tarda y descarga varios GB), después detecta tu Drive, usa `Mi unidad\Karaoke\canciones` como biblioteca y abre `http://localhost:3000/preparar`.
4. En esa página: escribe la **carpeta** (ej. "Cumple de Lissa"), pega los enlaces de YouTube (uno por línea) y toca **Descargar y convertir en karaoke**.
   Cuando diga "Lista para la fiesta", el video aparece en Drive; en la app del teléfono toca ⟳.

## Puesta en marcha (una vez)

### 1. PC: preparar canciones y llenar la carpeta de Drive
1. Instala **Google Drive para escritorio** y crea una carpeta, por ejemplo `Mi unidad/Karaoke`.
2. Sigue `pc/README.md` (Node, Python, ffmpeg) y arranca apuntando a esa carpeta:
   - Windows: `set LIBRARY_DIR=G:\Mi unidad\Karaoke` y luego `node server.js`
   - Mac/Linux: `LIBRARY_DIR="$HOME/Google Drive/Karaoke" node server.js`
3. En `http://localhost:3000/preparar` pega enlaces de YouTube o sube archivos, eligiendo la **carpeta** (ej. "Cumple de Lissa").
   Cada canción lista aparece sola como `Karaoke/Cumple de Lissa/<canción>.mp4`, y Drive la sube.

### 2. Compartir la carpeta y crear la clave
1. En Drive: carpeta `canciones` → Compartir → **Acceso general → “Cualquier persona con el enlace” → Lector**. Copia el enlace. **Sin este paso la app ve la carpeta vacía** (Drive no da error, devuelve una lista vacía).
2. En [console.cloud.google.com](https://console.cloud.google.com/): crea un proyecto → *APIs y servicios* → **habilita “Google Drive API”**.
3. *Credenciales* → Crear credenciales → **Clave de API**. En “Restricciones de API” elige solo **Google Drive API**.
   (No pongas restricción por sitio web: Chromecast no envía esa cabecera y la transmisión fallaría.)

### 3. App del teléfono (Vercel + instalar)
- Vercel publica `player/` automáticamente con cada push a `main` (por `vercel.json`; no hace falta configurar nada).
  Abre la dirección de tu proyecto en Vercel (`https://….vercel.app`) en el teléfono.
- Primera vez: pega el enlace de la carpeta y la clave de API. Luego ⚙️ → **Copiar enlace de configuración** y mándalo por WhatsApp:
  quien lo abra queda configurado con un toque.
- **Instalar:** Android/Chrome → botón 📲 o menú ⋮ → *Instalar app*. iPhone/Safari → Compartir → *Añadir a pantalla de inicio*.

## Uso diario en la PC (sin escribir comandos)
La instalación se hace **una sola vez**. Para el día a día, crea un ícono de doble clic (una sola vez, pegando esto en PowerShell; ajusta la ruta si pusiste el proyecto en otro lado):
```
$node = (Get-Command node).Source
$ws = New-Object -ComObject WScript.Shell
$l = $ws.CreateShortcut([Environment]::GetFolderPath('Desktop') + '\Karaoke.lnk')
$l.TargetPath = $node
$l.Arguments = 'server.js --abrir'
$l.WorkingDirectory = 'C:\karaoke\Karokapp-main\pc'
$l.Save()
```
Doble clic en **Karaoke** del escritorio: arranca el servidor, encuentra solo tu Google Drive y abre la página de agregar canciones. Deja esa ventana abierta mientras se procesan canciones.

**Que arranque solo al encender la PC:** crea otro acceso igual pero con `$l.Arguments = 'server.js'` (sin `--abrir`) y guárdalo en la carpeta de inicio (`shell:startup`).

**Que otra persona cargue canciones sin tocar la PC:** con el servidor encendido, cualquiera de la casa, **desde su teléfono o su computadora en el mismo Wi-Fi**, abre `http://IP-DE-LA-PC:3000/preparar` (la IP aparece en la ventana negra al arrancar), pega enlaces o sube archivos y listo. Las canciones se procesan en la PC, una a la vez, y aparecen en la app de todos al terminar (⟳).

**Velocidad.** Sin placa de video NVIDIA, cada canción tarda unos 25 minutos (la mayor parte es quitar la voz). Si la letra viene de internet o la pegas tú, Whisper solo aporta los tiempos y alcanza con el modelo liviano: ejecuta una vez `setx WHISPER_MODEL base` en la terminal y reinicia el programa para acortar la parte de la letra. Lo más práctico: dejar varias canciones en cola y que trabaje mientras no se usa la PC.

## Voz guía (sin voz / con voz)
Cada canción se guarda en **dos versiones**: `Título.mp4` (sin voz) y `Título (con voz guia).mp4` (la voz original a bajo volumen, para que las niñas sigan la melodía). En la app del teléfono aparecen como **una sola canción** y los botones **🎙️ Sin voz / 🎤 Con voz guía**, bajo el video, cambian de versión en cualquier momento, sin perder el segundo en que va (la elección se recuerda).
- **Volumen de la voz guía:** en `http://localhost:3000/preparar`, sección **Voz guía** (15 % a 70 %, recomendado 30 %). Se aplica a las canciones nuevas.
- **Canciones que ya estaban listas:** en esa misma sección, **"Aplicar este volumen a todas las canciones ya listas"**. Tarda segundos por canción (no vuelve a quitar la voz ni a dibujar el video) y la app del teléfono las recibe con ⟳.
- Cuesta espacio: cada versión pesa unos 5-8 MB.
- **Cómo saber cuáles tienen voz guía:** en la lista de la app, cada canción lleva una etiqueta (**🎤 con voz guía** o **🎙️ solo sin voz**), debajo de los botones hay un resumen ("voz guía en X de Y canciones") y el botón **🎤 Solo con voz guía** muestra únicamente las que la tienen. Las canciones preparadas antes de esta función no la tienen hasta que, en la PC, uses **Voz guía → Aplicar … a todas las canciones ya listas**.

## Letras correctas
La letra que escribe Whisper "al oído" puede tener errores. Hay tres formas de mejorarla (en `http://localhost:3000/preparar`, botón **Letra** de cada canción):
1. **Automática:** al preparar cada canción, la app busca la letra en LRCLIB (gratis, sin clave). Solo la usa si coincide con el audio; si no, queda la de Whisper.
2. **Pegar la letra** correcta, o subir un archivo **.txt, .lrc o .srt**. La app toma el texto del archivo (los tiempos los calcula con el audio, así no importa si tu archivo es de otra versión).
3. **Dejar la ventana vacía** y aplicar: vuelve a buscarla en internet.
Cambiar la letra tarda menos de un minuto (no vuelve a separar la voz) y reemplaza el video en Drive. Un video con subtítulos *grabados en la imagen* no sirve.

## Uso diario
Abrir la app y elegir:
- **▶ Ya** en una canción: **suena al instante** (reemplaza la que sonaba; el resto de la fila sigue después).
- **＋** en una canción: la añade al final de la fila (no se repite si ya estaba).
- **▶ Reproducir carpeta** / **🔀 Aleatorio**: **reemplazan la fila y empiezan ya**, así que tocarlos varias veces no acumula canciones.
- En la fila: **▶ Ya** salta a esa canción, **✕** la quita, **🗑 Vaciar fila** borra todo lo que espera (la que suena sigue) y **⏹ Parar** detiene la música y vacía todo.
- Una fila de hace más de 3 horas se descarta sola al abrir la app.
**Para ver en la TV (Chromecast / Smart TV con Google Cast):** teléfono y TV en el mismo Wi-Fi.
1. Toca **📡 Conectar a la TV** y elige tu TV (no hace falta tener una canción sonando).
2. Elige canciones con **▶ Ya** o **＋**: la app le manda cada canción a la TV, que muestra **solo el video** con la letra. Al cambiar de canción, la TV cambia; al terminar una, pasa sola a la siguiente de la fila.
3. En el teléfono: **⏯** pausa/sigue en la TV; **Sin voz / Con voz guía** recarga la otra versión desde el mismo segundo; **📺 En la TV · Desconectar** vuelve a sonar en el teléfono desde donde iba.
Deja la app abierta en primer plano con la pantalla encendida (la app la mantiene despierta): ella es la que envía la siguiente canción.
Si el navegador no tiene Google Cast, la app usa la reproducción remota de Chrome (el botón dice **📡 Solo el video en la TV**), que puede fallar al cambiar de canción; en ese caso toca 📡 otra vez. **No uses** el menú ⋮ de Chrome → Transmitir…: manda toda la pantalla. En iPhone: AirPlay.
Si agregaste canciones nuevas desde la PC, toca ⟳ para actualizar la lista.

## Notas
- **Derechos de autor / privacidad:** la carpeta compartida contiene música; úsala solo en casa y no difundas el enlace ni la clave. Cualquiera que tenga el enlace de la carpeta y la clave puede escuchar.
- Bluetooth solo manda audio, no video: el video va por Chromecast/AirPlay/HDMI y el sonido sale por la TV o el parlante.
- Pasar contexto a otra sesión de Claude Code: `ARQUITECTURA.md`.
