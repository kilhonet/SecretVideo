# SecretVideo

**Un reproductor dedicado para ver vídeos de muchos sitios — y guardarlos cuando lo necesites.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · Español · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md)

> Este documento es una traducción. En caso de discrepancia, prevalece la [versión en coreano](README.ko.md).

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/secretvideo?lang=es)

![Captura de SecretVideo](images/secretvideo-en.webp)

## Descripción

SecretVideo es un reproductor tipo navegador creado para sitios de vídeo. Elige un sitio en la pantalla de inicio y se abre al instante; cuando pones un vídeo a pantalla completa, se convierte en una pequeña **ventana PIP** para que sigas viéndolo mientras haces otra cosa.

Cuando el vídeo que estás viendo se puede guardar, aparece un **botón de descarga** junto a la barra de direcciones. Con un clic se guarda en el formato y la calidad que hayas elegido: original, MP4 o MP3; también puedes guardar solo los subtítulos en SRT. Los sitios que requieren inicio de sesión también funcionan: inicia sesión una vez dentro de SecretVideo y la sesión se mantiene.

El bloqueo de anuncios viene activado, `Ctrl+P` guarda la página completa que estás viendo como imagen y `Ctrl+R` graba lo que estás viendo, con sonido, como vídeo.

## Características

- **Pantalla de inicio con sitios** — YouTube, Netflix, TVING, Wavve, Coupang Play, Disney+, Watcha, Laftel, Prime Video, Apple TV+, CHZZK, TikTok y más en un solo lugar. Añade o edita la lista como quieras.
- **Pantalla completa → PIP automático** — al poner un vídeo a pantalla completa se convierte en una pequeña ventana siempre visible. Arrástrala donde quieras y cambia su tamaño desde los bordes.
- **Botón de descarga que solo aparece cuando puede funcionar** — se desliza cuando hay un vídeo listo para guardar.
- **Formato y calidad a tu elección** — Original / MP4 / MP3 / SRT (solo subtítulos), 720p / 1080p / Mejor calidad. Los MP3 llevan la miniatura del vídeo como carátula.
- **Subtítulos incluidos** — cuando la página carga un archivo de subtítulos, se guarda con el mismo nombre que el vídeo.
- **Ventana de lista de descargas** — miniaturas y progreso de un vistazo. Se descargan hasta 3 a la vez, con una notificación de Windows al terminar cada una.
- **Amplia compatibilidad de sitios** — incorpora un motor de descarga muy extendido (yt-dlp), así que puedes guardar vídeos de muchísimos sitios de vídeo, y en otros sitios también puedes guardar el vídeo que se está reproduciendo.
- **Sesión iniciada** — inicia sesión en un sitio dentro de SecretVideo y podrás ver y guardar también los vídeos solo para miembros.
- **Bloqueo de anuncios** — uBlock Origin Lite está integrado y se activa o desactiva desde el menú. Se actualiza solo a la última versión.
- **Captura de página completa** — `Ctrl+P` guarda toda la página, incluido lo que queda por debajo, como PNG.
- **Grabación de pantalla** — el botón Grabar o `Ctrl+R` graba lo que estás viendo como MP4. Solo se graba el sonido del propio SecretVideo.
- **Ventana de configuración** — opciones de guardado, calidad, PIP, aceleración por hardware, extensiones y atajos en una sola ventana. Los atajos se pueden cambiar por la tecla que quieras.
- **Aspecto oscuro** — el propio programa usa un tema oscuro, y los sitios web que admiten tema oscuro también se muestran oscuros.
- **Recuerda tus ventanas** — posición/tamaño/estado maximizado de la ventana principal, posición y tamaño de la ventana PIP, posición de la lista de descargas.

## Descarga / Instalación

| Paquete | Enlace |
|---|---|
| Instalador | [Descargar](https://down.kilho.net/secretvideo?lang=es) |
| Portable (ZIP) | [Descargar](https://down.kilho.net/secretvideo?lang=es&nosetup) |

En el móvil, usa [SecretVideo para Android](https://github.com/kilhonet/SecretVideo-Mobile/blob/main/README.es.md). Añade tus propios archivos de subtítulos a los vídeos web y los reproduce en una ventana pequeña mientras usas otras aplicaciones.

SecretVideo puede usarse como aplicación portable: descomprime el ZIP donde quieras y ejecuta `SecretVideo.exe`. El instalador te deja elegir si crear un acceso directo en el escritorio.

**En el primer inicio** descarga los componentes necesarios para guardar vídeos (motor de descarga, conversor, bloqueador de anuncios). Espera a que termine la ventana de progreso. Esto ocurre una sola vez; después solo vuelve a descargar cuando un componente ha cambiado.

## Uso

### Primeros pasos

1. Inicia SecretVideo. Aparece la **pantalla de inicio con sitios**. Haz clic en el que quieras.
2. Navega por el sitio y reproduce un vídeo como en cualquier navegador.
3. Si el vídeo se puede guardar, aparece un **botón de descarga** (↓) a la derecha de la barra de direcciones. Haz clic y la descarga empieza de inmediato.
4. La ventana **Lista de descargas** se abre automáticamente y muestra el progreso. Al terminar aparece una notificación de Windows; haz clic en ella para abrir la carpeta de destino.

La carpeta de destino predeterminada es la carpeta **Descargas** de tu PC. Cámbiala en el menú (☰) → **Configuración de carpeta**, o ábrela con **Abrir carpeta**.

### La ventana

| Control | Función |
|---|---|
| ☰ | Menú |
| ◀ ▶ | Atrás / Adelante |
| Barra de direcciones | Normalmente muestra el título de la página que estás viendo. Al pasar el ratón por encima o hacer clic se ensancha para que escribas una dirección, o palabras para buscar |
| ⌂ | Volver a la pantalla de inicio con sitios (dentro de la barra de direcciones) |
| ⟳ / ✕ | Recargar (Detener mientras carga una página; dentro de la barra de direcciones) |
| ● / ■ | Grabar / Detener grabación (dentro de la barra de direcciones; siempre visible mientras se graba) |
| ↓ | Botón de descarga — solo aparece cuando hay un vídeo listo para guardar |

La barra de direcciones está dentro de la barra de título, en la parte superior, lo que deja más espacio para la página web. Arrastra un hueco libre entre los botones para mover la ventana. Cuando un sitio abre una ventana nueva, SecretVideo la abre en la ventana actual; las ventanas pequeñas, como las de inicio de sesión, se abren aparte.

### Cómo…

**Guardar un vídeo de YouTube como MP3**
Menú → **Configuración de formato → MP3** y luego pulsa el botón de descarga en la página del vídeo. Solo se descarga el audio y se convierte a MP3, con la miniatura del vídeo como carátula, para que la portada se vea en el Explorador de archivos y en las apps de música del móvil.

**Guardar también los subtítulos**
Reproduce el vídeo con los **subtítulos activados** en el reproductor y pulsa el botón de descarga. El archivo de subtítulos que cargó la página (SMI, SRT, VTT, ASS o SSA) se guarda con el mismo nombre que el vídeo, como `Título.mp4` y `Título.srt`, así que los subtítulos aparecen al abrirlo en un reproductor de vídeo.

**Guardar solo los subtítulos, sin el vídeo**
Elige Menú → **Configuración de formato → SRT** y pulsa el botón de descarga: solo se guardan los subtítulos, en un archivo SRT. Cuando hay subtítulos en varios idiomas, como en YouTube, SecretVideo elige primero el idioma de su interfaz y después el idioma original del vídeo; si no se subieron subtítulos, toma los automáticos en el idioma original. Para volver a guardar vídeos, restablece el formato anterior.

**Obtener un archivo que se reproduzca en un televisor u otros dispositivos**
Elige **Configuración de formato → MP4**. A igual resolución, SecretVideo prefiere el formato H.264, ampliamente compatible, así que es menos probable que el archivo no se abra en un reproductor básico o en un televisor. **Original** guarda lo que ofrece el sitio tal cual (unido en MP4 cuando hace falta).

**Ahorrar espacio, o conseguir la mejor calidad**
En **Calidad de descarga** elige **720p**, **1080p** (predeterminado) o **Mejor calidad**. 720p y 1080p significan «hasta esa resolución»: si no está disponible, se usa la inmediatamente inferior.

**Con Wi-Fi o fuera de casa, cuando la conexión es irregular**
Elige **Velocidad de descarga → Estable**. Descarga las partes de una en una, así que la descarga avanza con constancia aunque la conexión sea irregular. Si tu conexión es rápida, **Rápida** (varias partes a la vez) es mucho más veloz. El valor predeterminado es **Normal**.

**Vídeos solo para miembros que requieren inicio de sesión**
Inicia sesión en el sitio dentro de SecretVideo como lo harías normalmente. La sesión se conserva, así que a partir de entonces los vídeos de miembros se reproducen directamente y el botón de descarga aparece siempre que un vídeo se puede guardar.

**Descargar una lista de reproducción completa**
En una página de lista de reproducción de YouTube, pulsa el botón de descarga para descargar toda la lista una tras otra.

**Sitios donde se pasa de vídeo en vídeo desplazándose (TikTok y similares)**
SecretVideo detecta qué vídeo se está reproduciendo aunque la dirección de la página no cambie, así que desplázate hasta el que te guste y pulsa el botón de descarga.

**Sitios de streaming como CHZZK y Twitch**
Reproduce una repetición (VOD) o un clip y aparecerá el botón de descarga para guardarlo al momento.

**Enlaces antiguos de Naver TV y clips de Naver**
Los vídeos de Naver TV se han trasladado a los clips de Naver, pero si abres una dirección antigua de Naver TV o un enlace copiado de la búsqueda de Naver, puedes guardar el vídeo directamente desde el visor de clips. Al desplazarte al siguiente vídeo, se guarda el que estás viendo en ese momento.

**Seguir viendo mientras trabajas (PIP)**
Pon un vídeo a **pantalla completa** y SecretVideo se convierte automáticamente en una pequeña ventana PIP siempre visible.
- **Arrastra** la ventana para moverla.
- Agarra un **borde** para cambiar el tamaño.
- Menú del **botón derecho**: Volver a la ventana normal / Cambiar a pantalla completa / Siempre visible sí o no / Salir.
- **Cambiar a pantalla completa** ocupa todo el monitor. Pulsa `ESC` para volver a la ventana original.
- Cuando el sitio sale de pantalla completa, la ventana vuelve a su tamaño y posición anteriores.
- La posición y el tamaño de la ventana PIP se recuerdan para la próxima vez.
- Si no quieres esto, desactiva Menú → **Activar PIP al entrar en pantalla completa**. La pantalla completa usará entonces todo el monitor, como un navegador normal.

**Conservar una página entera como imagen**
Pulsa `Ctrl+P`. **La página completa** — no solo la parte visible, sino todo lo que queda por debajo — se guarda en la carpeta de destino como `SecretVideo-001.png` y aparece una notificación. Útil para conservar publicaciones, comentarios o pantallas con subtítulos.

**Conservar lo que estás viendo como vídeo**
Pasa el ratón por la barra de direcciones y pulsa el botón **Grabar** (●) que aparece en su extremo derecho, o `Ctrl+R`. La grabación empieza y el botón cambia a ■. Púlsalo de nuevo para terminar; el vídeo se guarda en la carpeta de destino con un nombre como `SecretVideo-001.mp4` y aparece una notificación.
- Solo se graba el **sonido que sale de SecretVideo**. La música de otros programas y los sonidos de notificación de Windows quedan fuera.
- Si mueves la ventana mientras grabas, la grabación la sigue. El tamaño de la grabación es el de la ventana al empezar, así que ajústalo antes.
- Si cierras el programa durante la grabación, el vídeo grabado hasta ese momento se finaliza y se guarda.

**Los anuncios molestan / un sitio falla por el bloqueo de anuncios**
El bloqueo de anuncios (uBlock Origin Lite) viene activado. Si un sitio concreto no funciona bien, desactívalo un momento en Menú → **Extensiones** (o **Configuración → Extensiones**). Cuando sale una nueva versión del bloqueador, se sustituye automáticamente la próxima vez que inicias el programa.

**Gestionar los archivos descargados (ventana Lista de descargas)**
Ábrela en cualquier momento desde Menú → **Lista de descargas**. Cada fila muestra miniatura, título, origen y estado (Inactivo → Escanear → Recepción → Conv. → Listo), y el fondo de la fila muestra el progreso.
- **Doble clic**: abrir el archivo descargado
- **Tecla Supr**: quitar de la lista
- **Botón derecho**: Ir a la fuente / Abrir carpeta / Ver Registro / Eliminar
- Si descargas varios vídeos, se descargan hasta 3 a la vez y los demás esperan su turno.
- Cerrar la ventana o pulsar `ESC` solo la oculta; las descargas continúan.
- Al pulsar el botón de descarga en un vídeo ya descargado o en descarga, se abre esta ventana y muestra su estado.
- Si cierras SecretVideo antes de que termine todo, te indica cuántas descargas quedan y pregunta si quieres salir.

**Descargar el mismo vídeo dos veces**
Si ya existe un archivo con el mismo nombre, no se sobrescribe; se añade un número como `(1)`, `(2)`.

**Editar la pantalla de inicio**
Usa **Edit** en la pantalla de inicio para añadir o quitar sitios, y **Reset** para restaurar la lista predeterminada. Dejar solo los sitios que realmente usas hace que empezar sea más rápido.

**Continuar desde la página de la última vez**
Pon Menú → **Configuración → General → Continuar en la última página al iniciar** en **Activado** y la próxima vez SecretVideo abrirá la última página que estabas viendo en lugar de la pantalla de inicio. Al volver a **Desactivado** también se borra la dirección recordada.

**Cambiar los atajos**
En Menú → **Configuración → Atajos**, cambia **Captura de pantalla** (predeterminado `Ctrl+P`) e **Iniciar/detener grabación** (predeterminado `Ctrl+R`). Haz clic en un campo y aparecerá «Pulse una tecla…»; pulsa la tecla que quieras y se asigna al momento.
- `Retroceso`: restaurar la tecla predeterminada solo de esa acción
- `Esc` o volver a hacer clic en el mismo campo: salir sin cambiar
- Una tecla que ya usa otra acción no se acepta; aparece el aviso **Ya se usa en «…».**

**Dibujar la pantalla sin la tarjeta gráfica**
Pon Menú → **Configuración → General → Aceleración por hardware** en **Desactivado**, y la pantalla se dibuja y los vídeos se reproducen con la CPU en lugar de la tarjeta gráfica. El cambio se aplicará al reiniciar el programa.

### Aviso sobre derechos de autor

SecretVideo es una herramienta para ver y conservar (guardar y grabar), con fines personales, vídeos que tienes derecho a usar. Respeta las condiciones de servicio y los derechos de autor de cada sitio.

## Configuración

Todo se cambia en una sola ventana desde Menú (☰) → **Configuración** (General, Extensiones, Atajos). En **Acerca de** se ven la versión y los avisos de código abierto. Los elementos más usados también se pueden cambiar directamente desde el menú. Los cambios se aplican al instante y se guardan automáticamente.

| Elemento | Qué ajusta | Predeterminado |
|---|---|---|
| Configuración de carpeta / Abrir carpeta | Dónde se guardan los archivos | Carpeta Descargas |
| Configuración de formato | Original / MP4 / MP3 / SRT (solo subtítulos) | Original |
| Velocidad de descarga | Estable / Normal / Rápida | Normal |
| Calidad de descarga | 720p / 1080p / Mejor calidad | 1080p |
| Lista de descargas | Mostrar u ocultar la ventana de la lista | Se abre sola al empezar una descarga |
| Continuar en la última página al iniciar | Activado / Desactivado | Desactivado |
| Activar PIP al entrar en pantalla completa | Convertir la pantalla completa en ventana PIP | Activado |
| Extensiones | Bloqueo de anuncios sí o no | Activado |
| Aceleración por hardware | Activado / Desactivado (se aplica al reiniciar) | Activado |
| Atajo — Captura de pantalla | Guardar la página completa como imagen | `Ctrl+P` |
| Atajo — Iniciar/detener grabación | Grabación de pantalla | `Ctrl+R` |

El idioma de la interfaz sigue el formato regional de Windows (coreano, inglés, japonés, chino, ruso, italiano, francés o español).

## Requisitos

- Windows 10 o Windows 11, **64 bits**
- Microsoft Edge WebView2 Runtime (ya presente en Windows 11 y en Windows 10 reciente; el instalador lo añade si falta)
- Conexión a Internet (descarga de componentes en el primer inicio, ver y guardar vídeos)
- Windows 10 versión 2004 o posterior para grabar también el sonido

## Actualizaciones

SecretVideo **no** se actualiza solo. Las nuevas versiones se publican manualmente tras una verificación interna y se anuncian en la [página de SecretVideo](https://kilho.net/secretvideo). Consulta el [aviso sobre la política de actualizaciones](https://en.kilho.net/archives/notice/2940).

La única excepción es el bloqueador de anuncios integrado (uBlock Origin Lite): cuando sale una nueva versión, se sustituye automáticamente por la última la próxima vez que inicias el programa.

## Licencia

SecretVideo es **Freeware**.

Puedes usarlo en cualquier lugar —en casa, en la oficina, en centros educativos y en organismos públicos— y redistribuirlo libremente en su forma sin modificar.

## Enlaces

- Sitio web: <https://kilho.net/secretvideo>
- SecretVideo para móvil (Android): <https://github.com/kilhonet/SecretVideo-Mobile>
- Foro: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
