# What's new in LGA Shot Player

## v1.04 (2026-12-22)

- **Fixed:** Al cambiar de versión mientras se reproduce, el clip del timeline muestra enseguida el nombre de la versión nueva.

## v1.03 (2026-12-17)

- **New:** Nuevo modo selector de cuadro (`--pick-frame`) para elegir y exportar un cuadro completo con el color OCIO aplicado desde otra aplicación, en una ventana independiente que no interrumpe tu sesión ni guarda rastros en recientes.
- **New:** Podés pasar un clip a otro track arrastrándolo hacia arriba o abajo con `Ctrl` (`Cmd` en Mac) —más allá del primer o del último track crea uno nuevo—, y juntar varios clips seleccionados en un solo track con `Merge into Track` del menú del clip.
- **New:** Cuando un clip tiene varias versiones disponibles, la barra superior del visor muestra un selector para cambiar de versión con el mouse además de `Alt+Up` y `Alt+Down`.
- **New:** El Shot Player ahora reproduce videos por streaming `http://` y `https://` con búsqueda instantánea en la línea de tiempo y permite abrir pilas de versiones desde otras aplicaciones (`--open-versions`), reutilizando la ventana abierta en Mac y Windows.
- **Improved:** `Delete` borra todos los clips seleccionados de una vez, y el track se va solo si queda sin clips.
- **Improved:** Import Clip ofrece Replace Timeline, que cambia todo lo que hay en la ventana por el clip nuevo (se deshace con Ctrl+Z), y suma un track arriba o abajo con las flechas.
- **Improved:** Con `,` podés seguir moviendo a la izquierda un clip que ya está al principio del timeline: los demás clips se corren a la derecha para hacerle lugar.
- **Improved:** La regla del timeline queda más limpia al acercar la vista.
- **Improved:** Exposure, Gamma y Saturation muestran una marca donde vuelve cada ajuste al hacer clic en su nombre.
- **Improved:** Los EXR abren en ACEScg o en ACES2065-1 según lo que dice su cabecera, aunque la bandera ACES del archivo esté mal puesta.
- **Improved:** Cuando un archivo no dice en qué espacio de color está, el Input arranca en el último que elegiste para ese tipo de archivo: si siempre ponés los EXR en ACES2065-1, los próximos EXR ya abren así. Sigue marcado como `assumed`.
- **Improved:** El botón de captura guarda la imagen a la resolución del plano, no a la del visor: un 4K que ves achicado en la ventana se captura en 4K y sin el gris de alrededor. Con zoom, se captura lo que estás viendo.
- **Fixed:** Al arrastrar un clip pegado a otro, el snap lo deja justo a continuación en vez de pisarle un cuadro.
- **Fixed:** Abrir un archivo desde el Explorer con el Player abierto lo trae a esa ventana y pregunta cómo sumarlo, en vez de abrir siempre una ventana nueva. (Windows only)
- **Fixed:** Al prender o apagar un track con las teclas `1`-`9` o con el ojo, el clip seleccionado sigue seleccionado.
- **Fixed:** Al mover un clip con `,` y `.` el visor muestra enseguida el cuadro que quedó bajo el playhead.
- **Fixed:** Al abrir un clip con Open in New Window, la imagen ya no parpadea ni queda en negro al pasar de una ventana a otra. (macOS only)
- **Fixed:** Al prender o apagar un track, el visor conserva la imagen hasta mostrar el cuadro exacto. (macOS only)

## v1.02

- **New:** Máscara de aspecto en el visor: el botón nuevo de la barra la pone al 50 %, al 100 % o la apaga; con `M` pasás por tus aspectos favoritos y con `Shift+M` abrís el menú, donde marcás favoritos con la estrella, los ordenás arrastrándolos y agregás aspectos propios como `2.2:1` o `4096x1716`.
- **Improved:** En el timeline, cada cuadro ocupa su lugar: un clip de un cuadro o una imagen fija se ve como un bloque con su nombre, y dos clips pegados ya no dejan un hueco entre ellos.
- **Improved:** En Windows, al reproducir video comprimido, el visor reutiliza los cuadros recientes cuando dos pedidos llegan fuera de orden.
- **Improved:** Los sliders de `Exposure`, `Gamma` y `Sat` son mucho más finos cerca del centro: un movimiento chico ajusta un poco, y el recorrido largo hacia los extremos sigue llegando a los mismos valores de antes.
- **Improved:** Los avisos que aparecen sobre la imagen (al cargar un archivo, al guardar, al cambiar la velocidad o el canal) salen en el medio del visor, donde estás mirando, en vez de abajo.
- **Fixed:** Podés llegar hasta el último cuadro de los videos de cadencia variable aunque haya saltos en los tiempos de captura.
- **Fixed:** Al volver a mostrar el mismo cuadro de un video, el visor conserva la imagen correcta incluso al final del clip.

## v1.01

- **New:** La regla del timeline muestra el número de cuadro de las marcas In y Out, y en la esquina la duración: en amarillo la del tramo entre las marcas, y en gris la del clip entero cuando no hay marcas. Con doble clic sobre el número de una marca escribís el cuadro exacto, y con un clic en la duración la pasás de cuadros a tiempo (`1:23:15`); el player recuerda tu elección.
- **New:** En pantalla completa, la barra de avance muestra en ámbar el tramo entre las marcas In y Out.
- **New:** Podés arrastrar al Shot Player un PNG, JPG, EXR, TIFF o DPX suelto aunque no sea parte de una secuencia: entra en su propio track y, si ya hay un video, dura todo el timeline. Así podés poner varias imágenes una arriba de la otra o encima de un video. El doble clic desde el Explorer sigue abriendo el PNG suelto con la app que elegiste.
- **New:** Arrastrando el borde izquierdo o derecho de un clip lo recortás; una imagen fija se estira o se acorta al largo que quieras.
- **New:** Si soltás un plate desde la carpeta `_input` de un shot, también te ofrece `Import Shot Review` para sumar los demás plates y el EditRef.
- **Improved:** El timecode y los números de cuadro de los burn-ins ya no bailan al reproducir: cada número ocupa siempre el mismo ancho.
- **Improved:** Con el cabezal parado sobre la marca In, la `I` la borra; sobre la Out, la `O`. Lo mismo al hacer clic en su bandera.
- **Improved:** Las secuencias TIFF de 16 bits se reproducen en tiempo real, también hacia atrás y al cambiar de dirección: antes iban a la mitad de velocidad. (Windows only)
- **Improved:** `Exposure` y `Gamma` también funcionan cuando mirás solo el canal alfa, igual que en los canales R, G y B.
- **Improved:** Los archivos asociados al Shot Player muestran siempre los iconos de documento de fábrica, y `Document icons` ya no aparece en `Preferences > File Association`: elegir otro estilo modificaba la app y rompía su firma. (macOS only)
- **Improved:** El DMG viene firmado y verificado por Apple: la app se abre sin pasar por la Terminal. La primera vez que abras esta versión, macOS puede volver a pedirte los permisos que ya le habías dado (por ejemplo, acceso a carpetas o discos). (macOS only)
- **Fixed:** El desplegable de espacio de color del clip vuelve a mostrar el nombre del espacio. Cuando el archivo no lo dice y el player lo supone, al lado aparece una marca `assumed` en ámbar, y si elegís otro espacio, la lista sigue marcando el que había supuesto.
- **Fixed:** Abrir un resultado desde NFX Ai junto con lo que se le envió ya no cierra el Shot Player sin abrirlo: carga los dos en tracks, comparados con la cortina.
- **Fixed:** El Shot Player ya no termina con un error al cerrarlo.
- **Fixed:** Al abrir un archivo con doble clic, el visor queda ajustado a la ventana como con la `F`: si después la agrandás o la achicás, la imagen se sigue ajustando en vez de quedar clavada al 100 %.
- **Fixed:** El look del botón `AMF` (`Shift+L`) se aplica aunque importes solo un plate o solo un comp de un shot, y también en plates cuyo nombre no dice «Plate».
- **Fixed:** Los snapshots de la galería ya no se guardan dentro de la app, donde una actualización podía borrarlos: ahora van a tu carpeta de datos de usuario y los que ya tenías se mueven ahí solos la primera vez que abrís esta versión. (macOS only)

## v1.004

- **New:** Clic derecho sobre un clip > `Relink…` para volver a buscar su archivo o apuntarlo a otro; si el clip está offline, dice `Relink Missing Media…`.
- **New:** `Ctrl+N` abre otra ventana con la pantalla de inicio, `Ctrl+W` cierra el proyecto y deja la ventana en el inicio, y `Ctrl+Shift+W` cierra la ventana.
- **New:** El menú de burn-ins (`Shift+Q`) suma `Margin`, para alejar los burn-ins de los bordes cuando el video ya trae los suyos.
- **New:** Podés girar o espejar clips solo para verlos: clic derecho sobre un clip > `Rotate & Flip`, con 90°, 180°, 270°, `Flip Horizontal` y `Flip Vertical`; si tenés varios clips seleccionados, cambian todos juntos. Queda guardado en el proyecto y cada clip lo marca en el timeline.
- **New:** La barra del visor suma tres iconos para girar la imagen 90° a la derecha con cada clic (`Alt`+clic vuelve a 0°) y espejarla de izquierda a derecha o de arriba a abajo, para todo lo que estás viendo.
- **New:** Los botones Corners, Bottom line y demás del menú de burn-ins son presets: cada uno recuerda qué datos muestra y dónde van, y con `Reset` el que estás usando vuelve a como venía, sin tocar los otros.
- **New:** El Shot Player se cierra apretando `Esc` dos veces: con el primero aparece un aviso, y si no apretás el segundo enseguida, no pasa nada. Si tenés abierto el menú de burn-ins, `Esc` cierra primero ese menú.
- **Improved:** Cuando un proyecto no encuentra algún video, el aviso ahora es claro: muestra cada archivo con su estado, dónde estaba y dónde se encontró, y lo busca solo en la carpeta donde estaba. Podés buscar en otra carpeta o en una unidad entera, elegir cada archivo a mano con `Pick File…`, o abrir el proyecto sin relinkear: lo que falta queda offline.
- **Improved:** La pantalla de inicio recuerda hasta cuatro proyectos sin guardar, no solo el último: si tenías varias ventanas abiertas, se guarda el de cada una, y cada tarjeta dice a qué hora se guardó. Si dos tienen los mismos videos, aunque estén en otro orden, queda uno solo, el más reciente. Para abrir uno, hacé clic en su tarjeta.
- **Improved:** El menú de burn-ins (`Shift+Q`) se ve más ordenado: secciones más claras, opciones alineadas y botones que se iluminan al pasar el mouse; y si nunca los configuraste, arrancan chicos con el clip arriba y el timecode, fps, resolución y codec abajo.
- **Improved:** `Home` durante la reproducción vuelve al comienzo y sigue reproduciendo, en vez de frenar.
- **Fixed:** Deshacer o rehacer (`Ctrl+Z` / `Ctrl+Shift+Z`) ya no te lleva al principio del timeline: te quedás en el cuadro donde estabas.
- **Fixed:** Con los burn-ins fijos en pantalla (Zoom: Keep), el texto ya no se agranda cuando hacés zoom sobre la imagen.
- **Fixed:** Shot Player reproduce los X-OCN de la Sony VENICE 2, que antes no se veían, con el mismo encuadre, exposición y color que DaVinci Resolve.

## v1.003

- **New:** Al abrir el Shot Player sin un video ves tus proyectos y videos recientes con miniatura, y lo último que tenías abierto sin guardar: con Restore lo recuperás tal cual, aunque hayas cerrado la app.
- **New:** Con `Q` o el ícono nuevo junto a Channels ves burn-ins sobre la imagen (clip, codec, timecode, fps, resolución, colorspace y más); vienen prendidos desde el primer uso, y con `Shift+Q` o la flechita elegís qué datos se muestran, cómo se reparten (Corners, Bottom line...) y dónde va cada uno, al lado o arriba de otro, y cada distribución recuerda lo que elegiste.
- **Improved:** Los sliders de Exposure, Gamma y Sat van de un clic al lugar donde cliqueás y, si mantenés apretado, seguís arrastrando desde ahí, sin tener que cliquear varias veces.
- **Improved:** Los burn-ins muestran el espacio de color solo cuando se sabe (lo trae el archivo o lo elegiste vos); si es un supuesto por el tipo de archivo, el combo de Input lo marca `(assumed)` y elegir uno cambia solo ese clip.
- **Improved:** Si la conexión falla al buscar o bajar una actualización, el Shot Player espera y vuelve a probar solo hasta tres veces.
- **Improved:** Los clips Sony X-OCN gastan menos CPU al reproducirse.
- **Improved:** Los clips Sony X-OCN se decodifican en parte con la GPU: gastan cuatro veces menos CPU. (macOS only)
- **Fixed:** Al subir la velocidad con L en un video con loop, la imagen ya no se clava en cada vuelta. (Windows only)
- **Fixed:** El primer tooltip después de abrir el Shot Player ya no aparece encima del puntero tapando el botón: sale debajo, igual que los siguientes. (macOS only)

## v1.002

- **New:** Podés marcar los cortes de un EDL sobre la película con `File > Import EDL...`, soltando el `.edl` o con click derecho en el clip > `Import EDL Cuts...`: con las flechas Arriba y Abajo saltás de corte a corte, `Shift+U` loopea el plano en el que estás y arriba del visor ves qué plano es.
- **New:** Si al importar una película hay un EDL suyo en la misma carpeta, el Shot Player lo encuentra y te ofrece marcar los cortes con un click.
- **New:** La rueda del mouse acerca y aleja el timeline alrededor del cursor, `Shift` + rueda lo corre de costado y `Shift+Z` lo vuelve a mostrar entero.
- **New:** la primera vez que abrís el Shot Player te cuenta que puede abrir tus EXR, PNG, MOV, MP4, MXF y proyectos con doble clic, y un botón te lleva directo a `File Association` para elegir cuáles.

## v1.001

- **New:** el Shot Player abre y reproduce clips Sony X-OCN de la VENICE (MXF) en tiempo real, hacia adelante y en reversa.
- **New:** Podés asociar los PNG al Shot Player desde File Association: las secuencias numeradas se abren en el Player y las imágenes sueltas en la app que elijas en `Single images open in`, que arranca siendo la que ya los abría.
- **New:** Press Enter (F2 on Windows) to rename the selected clip in the timeline; the name starts selected, so you can also just copy it and press Esc to leave without changes.
- **Improved:** Cada track del timeline muestra su número, que es la tecla que lo muestra u oculta, y un nombre según lo que tiene (comp, aPlate, EditRef o Track), entre como entre el material.
- **Improved:** File Association ordena los tipos de archivo en Image sequences, Movies y Projects, con cada extensión del color de su icono, y los botones de Preferences tienen las esquinas redondeadas.
- **Improved:** The Exposure, Gamma and Saturation sliders keep their tick spacing in smaller windows, showing fewer ticks instead of crowding them together.
- **Improved:** Opening a file no longer keeps the player busy for 12 seconds in the background, so it uses less CPU. (macOS only)
- **Improved:** Playing video uses much less CPU: ProRes, H.264 and HEVC files are now decoded by the Mac's built-in video engine, including 4K ProRes 4444 with alpha and 4:2:2 or 4:4:4 camera files. (macOS only)
- **Improved:** Animation and PNG videos (QuickTime) play with less CPU and about half the memory. (macOS only)
- **Improved:** PNG image sequences, 8 and 16-bit, play with about half the CPU. (macOS only)
- **Improved:** DNxHR HQX and 10-bit DNxHD files play with about half the CPU, and 8-bit DNxHD files (36, 145, 220) and DNxHR LB/SQ/HQ with less CPU too. (macOS only)
- **Improved:** DNxHD and DNxHR files, and other videos the Mac's video engine can't decode, play with about half the CPU and less memory. (macOS only)
- **Improved:** Playback no longer stutters when the Mac is short on memory. (macOS only)
- **Improved:** Rotated or mirrored videos, such as phone footage, play with much less CPU and memory and no longer skip frames when playing backwards. (macOS only)
- **Improved:** QuickTime Animation and PNG movies with alpha play with less CPU and memory, and their colors are now exact. (macOS only)
- **Improved:** Clicking a clip in the timeline only selects it and never moves the playhead; click the ruler or an empty part of a track to move it.
- **Improved:** Selecting clips in the timeline now works like everywhere else: Shift+click selects every clip between the selected one and the one you click, Ctrl+click (Cmd+click on Mac) adds or removes one clip, and Ctrl+A (Cmd+A) selects all clips.
- **Fixed:** Associate en `File Association` vuelve a dejar al Shot Player como app predeterminada en Windows 11, sin que Windows pregunte después qué app usar: antes, en muchas PCs, el botón se desmarcaba solo y el tipo de archivo quedaba sin app para abrirlo. (Windows only)
- **Fixed:** Con varios Shot Player abiertos y poca memoria libre, ya no se cierran de golpe: se reparten la memoria y achican la cache cuando hace falta, con un aviso sobre la imagen. (Windows only)
- **Fixed:** Al abrir un comp con Import Shot Review, el plate entra completo y alineado con el comp: antes, si junto a la secuencia había un MOV del plate, a veces cargaba ese MOV con un solo cuadro.
- **Fixed:** Los videos ya no se traban un instante cada tanto al reproducir, sobre todo los DNxHR largos. (macOS only)
- **Fixed:** Large EXR sequences with alpha no longer skip a frame now and then during the first seconds of playback. (macOS only)
- **Fixed:** 4K Sony XAVC-I files (MXF) play smoothly forward and backwards instead of stuttering at a few frames per second, and XAVC Long GOP (MXF) files are decoded by the Mac's video engine too, with a quarter of the CPU and memory. (macOS only)
- **Fixed:** 4K 16-bit PNG sequences with alpha play smoothly instead of dropping frames. (macOS only)
- **Fixed:** 4K PNG videos (QuickTime), 8 and 16-bit, play smoothly forward and backwards instead of stuttering at a few frames per second, with a third to a half of the CPU and no delay when you start playing backwards. (macOS only)
- **Fixed:** 4K H.264 and HEVC videos, including those with keyframes far apart, no longer skip frames when playing forward or backwards or when you change direction during playback. (macOS only)
- **Fixed:** Stepping to some frames of an HEVC video no longer shows the next frame instead. (macOS only)
- **Fixed:** Playing a video backwards between close In and Out marks no longer drops frames each time playback loops back to the Out mark. (macOS only)
- **Fixed:** Videos with a variable frame rate, such as phone footage, show the same image at each frame whether playing forward, backwards or paused, and no longer skip frames when playing backwards. (macOS only)
- **Fixed:** The dropped frames count in the stats window now matches what you see: it no longer reports drops that never happened, also when playing faster than normal with sound, and it counts the moments the image froze. (macOS only)
- **Fixed:** Reversing the playback direction while playing no longer holds the image for a moment. (macOS only)
- **Fixed:** Changing the playback speed while the sound is playing no longer freezes the image for a moment. (macOS only)
- **Fixed:** Playback no longer stutters for a moment about five seconds after opening a file. (macOS only)
- **Fixed:** With several videos in the timeline, turning a track off or on during playback, or looping back to the start in either direction, no longer makes playback stutter while the video underneath catches up. (macOS only)
- **Fixed:** Keyboard shortcuts such as Space and the arrow keys work again when two player windows are open.

## v1.000

- **New:** Shift+click clips in the timeline to select several, then drag them together with Ctrl+drag (Cmd+drag on Mac), or right-click to sequence them one after another or sort their tracks alphabetically.
- **New:** Shift+Left and Shift+Right jump 10 frames back or forward.
- **New:** A new button next to the snapshot icons saves what you see to the snapshot gallery and opens it in LGA FrameRev, so you can annotate it and save it back to the gallery.
- **Improved:** Help tooltips now show only while you hold Ctrl+Alt (Cmd+Option on Mac), instantly, over the button under the mouse; to see them on hover again, change Tooltip display in Preferences > General.
- **Improved:** The timeline range now always fits every clip: moving a clip past the end extends it, and moving it back shrinks it.
- **Fixed:** The table in Relink Missing Media now shows its scrollbar.

## v0.256

- **Improved:** The player now checks for updates every few hours while it stays open, not only at startup. Remind me later waits one day instead of a week, and closing the update window won't ask again until you restart the player.

## v0.255

- **New:** Drag left or right on the image with the left mouse button to scrub through the sequence, like in RV.

## v0.253

- **Improved:** Update now in the update window and OK in the What's new window are highlighted as the main action.

## v0.252

- **New:** The update window now shows what's new before you install, the app shows it once after an update you didn't see, and Help has a What's new link with the full history.
- **Improved:** In the update window, Update now moved to the right, after the other buttons.

## v0.251

- **Fixed:** Opening a video by double-click sizes the window to the video again, and a session closed maximized now reopens truly maximized. (Windows only)

## v0.250

- **Fixed:** Re-associating a file type (EXR, MOV, MP4, MXF, Shot Player projects) no longer removes other apps' associations for it, and uninstalling Shot Player cleans up the entries it leaves behind. (Windows only)
