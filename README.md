<!-- Latest release: Release 4.1.0 (Ver. 4.1.0) -->
# NOVA Launcher

A Windows launcher for [DCS World](https://www.digitalcombatsimulator.com/). One window starts your companion apps
(SRS, VoiceAttack, SimHaptic, ...), DCS itself, and sets the CPU affinity and priority of each one. It also looks after DCS:
updates, repair, cleaning and backups. It keeps your game controllers' bindings safe when Windows changes their IDs, and
it can measure your flights to find the CPU settings that suit your PC best. A red button closes everything it opened.

![The main window](images/main.png)

## Download and install
Click **Releases** on the right, or get the files in this repository:
- **`NOVA_Launcher_Setup_4.1.0.exe`**: the installer (recommended). It installs for your user, with no administrator
  rights, and asks if you want a desktop shortcut. The uninstaller asks before deleting your settings.
- **`NOVA_Launcher.exe`**: the same program without installing (portable). Put it wherever you like.

Windows may show a SmartScreen warning the first time, because the program is not code-signed: choose
"More info" > "Run anyway". On the first start the launcher looks for DCS and your Saved Games folder and asks you to
confirm them; nothing is launched until you do.

## The main window
- **Profile bar**: a button for each launch profile, used with one click (which apps are on, Launch DCS Client, Tacview, affinity and priority, Normal / VR, DCS Control, VectorXR...). A profile without
  DCS launches only your apps (another sim, for example). **Save** lights up and the name gets a `*` while
  there are unsaved changes; **Profiles...** opens the list: New, Edit (its name and what it keeps), Duplicate, Delete and Use.
- **DCS block**: *Launch DCS Client*, the mode (Normal / VR), how it starts (directly, with the DCS launcher or through DCS Control)
  and VectorXR with the functions that will be on.
- **PERFORMANCE AND RECORDING**: *Affinity and Priority*, *CPU Tuner*, *Free Memory* and *Tacview Recording*.
  The **▶** next to an option runs only that part.
- **COMPANION APPS**: your apps, each with a switch and a **▶** to start only that one. The versions of one program share a row:
  a button each, one on at a time, or *None*.
- **NEXT LAUNCH**: what LAUNCH is going to start, and what stays out and why (*By type*), or who does each job (*By function*): the game,
  foveated and whether it follows the eyes, Frame Generation, DLSS 5 and the rest.
- **Another simulator** (Falcon BMS, IL-2...): the best known ones are recognised when you add them in Companion Apps; any other one, with *+ Add game*. It and DCS are never on together.
- **LAUNCH** (`Enter`) starts everything that is on, **EXIT** (`Esc`). Between them only what makes sense at each moment:
  **No Tacview** (`Space`), **DCS Only** (`Num 0`, only DCS with its affinity) and the red **CLOSE APPS** (`Del`) while
  there is something to close.
- **Last flight**: an optional summary of your last flight (average FPS, worst frames, stutters, what held it back);
  a click opens the history of your last flights.
- **Header**: *Control Center* (the settings), *Update*, and the *DCS Update* / *Repair DCS* buttons when they apply.
  In the Cockpit themes the header shows the menu pictures of your own DCS.

**What LAUNCH does**: switches Tacview on or off in your DCS options, checks for a DCS update and checks your
controllers' IDs (if you turned those on), starts the companion apps (each with its own delay), starts DCS with your
Saved Games folder (or the VR one), and gives every program its CPU threads and priority. Everything goes to the log
(newest line on top).

## Control Center
The settings. The side bar has nine entries; those with several pages show them as tabs on top, and a tab with an arrow (↗) opens its own
window. What you change **is saved by itself**. The **search box** finds any option by a word (*tray*, *threads*, *log*...) and takes you to it;
**More** unfolds a long explanation.

![Control Center, Companion Apps](images/settings_apps.png)

**FLY**
- **Apps and groups**
  - *Companion Apps*: your apps in a list (drag them into order, switch them on or off) and, beside it, everything of the chosen one:
    program, start delay, priority, CPU threads, how its window opens (normal, minimized, maximized or hidden in the tray) and its group. An app can also be
    a **Steam game**: paste its address (`steam://rungameid/<number>`, or pick the shortcut Steam leaves on the desktop) and the launcher finds the game by
    itself, to open it, close it and give it threads and priority. Any other address (a web page) is only opened.
  - *Groups* (optional): of several versions of one program, or of things that do the same job (functions of VectorXR and options of the launcher too), only
    one can be on.
- **DCS**
  - *Paths*: DCS.exe, your Saved Games folder and the VR instance's folder.
  - *Start and updates*: what the launcher writes into DCS's options (DCS launcher on or off, Normal or VR mode, a VR instance with its own folder) and the
    DCS update checks (at start, every hour and before each launch).
  - *Maintenance*: **Repair DCS** and **Clean DCS**.
- **VR**
  - *DCS Control*: if you use DCS Control (by NIGos), a switch in the main window chooses how DCS starts: through it, without the apps you mark here (an OFXR
    Bridge is marked by itself), or the traditional way. The triangle beside its name opens and closes the window of DCS Control.
  - *VectorXR*: if you use VectorXR, the main window can choose which of its functions are on in DCS (and which are off with DCS Control), and each launch
    profile keeps its own. Your settings of VectorXR are never changed.
- **Performance**
  - *Affinity*: the CPU threads and priority of DCS and the retries; *Affinity Profiles* are named thread masks that appear as one-click buttons. The thread
    grid knows the CCDs and core types of many Intel and AMD CPUs (X3D too).
  - *Free Memory* and *CPU Tuner*: see below.
  - *Other Processes*: the same affinity and priority for any other program by name (OBS, browsers...). They are put back as they were when the session ends;
    a process marked *Close with session* is closed with the apps.

**PROTECT**: **Devices** and **Backups**, see below.

**LAUNCHER**
- **Behaviour**: *Start*, *After launch* (see below) and *General* (last flight summary, muted warnings, *Run the launcher as administrator*: one Windows
  question, then no more; the log file and the settings folder).
- **Appearance**: language (English / Spanish), theme (Cockpit Orange, Cockpit Blue, Orange, Blue, Light or Automatic), header pictures and tooltips (off,
  fast, normal or slow).
- **NOVA Launcher**
  - *Updates*: automatic checks of the launcher, stable releases or betas.
  - *License*: the NOVA license code (NOVA-XXXX-XXXX-XXXX), bound to one computer (Release frees it for another one). When a license is required, without one
    NOVA Launcher gives a number of full launches set on the license server (3 every 7 days by default); then only DCS starts and the tools are locked.
  - *Credits*.

![Control Center, DCS](images/settings_dcs.png)

## Looking after DCS
- **DCS updates**: the launcher compares your DCS with the latest version from Eagle Dynamics and offers to update
  before you launch. Your mods are reminded first. Not for Steam installs: Steam updates them.
- **Repair DCS**: runs the repair of the DCS updater (not for Steam installs).
- **Clean DCS**: empties the shader cache, logs, screenshots, videos and replays of your Saved Games folders, showing the
  size of each. Your own material can go to the Recycle Bin. A window shows the progress and then what was cleaned.
  After a DCS update it can clean by itself. A folder in use by a running DCS is never touched (a dedicated server with
  its own folder does not count).
- **Backups**: one zip with the launcher's settings and what you tick of your Saved Games folders (options, controls,
  views, scripts; optionally kneeboard, DTC and Mission Editor). Restore puts it back with DCS closed and keeps an undo
  copy. Automatic backups at start, and an optional history plan (weekly up to two-yearly copies).

## Game controllers (Devices page)
DCS keeps the bindings of each joystick, throttle, pedals or panel under the ID Windows gives it. After reinstalling
Windows, a firmware update or a USB change, that ID can change and the bindings seem lost.

![Control Center, Devices](images/settings_devices.png)

- The page lists every controller with its ID, its bindings and whether it is in the backups.
- **Before DCS starts**, the launcher checks each controller against the ID its bindings are under and warns when one
  changed or is gone. **After each flight** it reads DCS's log for controllers DCS could not match.
- **Read DirectInput** asks Windows which controllers are plugged in and which ID each one has right now.
- **Putting an ID back** is guided: unplug, the launcher writes the old ID, plug in again, and it checks with DirectInput
  that Windows took it; if not, it undoes the change by itself.
- **Restore device IDs** brings the IDs of a backup back, or copies the bindings to the new IDs.
- **Orphans**: binding files whose controller no longer exists can be given to a controller or removed.
- **Undo** takes back any of the last actions of the page.

## CPU Tuner
![CPU Tuner](images/cpu_tuner.png)

- **Check my PC for DCS**: a read-only look at what decides how well DCS runs (power plan, Game Mode, memory and XMP / EXPO,
  graphics card, Resizable BAR, disk, VR software) and what could be better. It changes nothing.
- **Diagnostic mode**: measures your next flights with PresentMon (Intel), never changing anything while you fly:
  the first ones with your settings, then with CPU affinity and priority tries it chooses. After at least 5 valid flights
  a report (with a chart) gives its advice and how sure it is. Only if you accept it does it become a **recipe**, one
  for Normal and one for VR, applied at every launch.

## Free Memory
A page of its own: it closes the programs of your list (overlays, browsers, wallpaper engines...) when DCS starts, so
their video memory and RAM go to DCS, and opens again afterwards the ones you mark. It shows how much video memory each
program holds, and you can simulate it before flying.

## After launching and closing
- **After launch**: leave the window, close the launcher, keep it in the taskbar or send it to the tray. When DCS closes
  it can close the apps or come to the front; when every app is closed it can close itself.
- **Start**: start with Windows, in the tray, remember the window position, launch automatically (hold Shift to skip it once).
- **CLOSE APPS** closes only what the launcher started (a polite close first, then a kill), children included, and puts
  Other Processes back. A DCS server is never touched. Programs that were already open are only closed if you agree.
- Warnings you do not want to see again have a **Don't ask again** box; *Behaviour > General > Muted warnings* brings them back.

## Updates
The launcher updates itself: **Update** in the header checks now, and it also checks quietly in the background. It
asks first, checks the SHA-256 of the download, tests the new program, replaces itself and restarts, keeping your
settings.
- **Stable** (default): only releases, published on this branch (`main`).
- **Betas** (switch "Receive beta versions"): also the beta versions the author publishes for testing, from the
  `builds` branch. The highest version is offered; automatic updates install only releases.

## Current release
- **Release 4.1.0** (Ver. 4.1.0), published on 2027-01-02
- SHA-256 of NOVA_Launcher.exe: `2dc72a3235b3ba05c13adb46e48f7d13cf0d6327e402c54a6758ed27437a179b`

What changed: [CHANGES.md](CHANGES.md). All releases: [RELEASES.md](RELEASES.md).

This repository only holds the compiled files; the source code is private. The **Nova314 shield** (top left of the
launcher) opens https://www.nova314.com/.

NOVA Launcher is free and I make it in my spare time. If you find it useful and fancy buying me a coffee, it helps me keep improving it:
https://ko-fi.com/pierpaolobirdi

---

# NOVA Launcher (Español)

Un lanzador para [DCS World](https://www.digitalcombatsimulator.com/) en Windows. Una sola ventana arranca tus programas
auxiliares (SRS, VoiceAttack, SimHaptic...) y el propio DCS, y fija la afinidad de CPU y la prioridad de cada uno.
También cuida de DCS: actualizaciones, reparación, limpieza y copias de seguridad. Protege las asignaciones de tus mandos
cuando Windows les cambia el ID, y puede medir tus vuelos para encontrar los ajustes de CPU que mejor van en tu PC. Un
botón rojo cierra todo lo que abrió.

![La ventana principal](images/main.png)

## Descarga e instalación
Pulsa **Releases** a la derecha, o descarga los archivos de este repositorio:
- **`NOVA_Launcher_Setup_4.1.0.exe`**: el instalador (recomendado). Instala para tu usuario, sin permisos de
  administrador, y pregunta si quieres un acceso directo en el escritorio. El desinstalador pregunta antes de borrar tus ajustes.
- **`NOVA_Launcher.exe`**: el mismo programa sin instalar (portable). Ponlo donde quieras.

Windows puede mostrar un aviso de SmartScreen la primera vez, porque el programa no está firmado: elige
"Más información" > "Ejecutar de todas formas". En el primer arranque el lanzador busca DCS y tu carpeta de Saved Games
y te pide confirmarlos; no se lanza nada hasta que lo hagas.

## La ventana principal
- **Barra de perfiles**: un botón por cada perfil de lanzamiento, que se usa con un clic (qué apps están activas, Lanzar cliente DCS, Tacview, afinidad y
  prioridad, Normal / VR, DCS Control, VectorXR...). Un perfil sin DCS lanza solo tus apps (otro simulador, por ejemplo). **Guardar** se enciende y el nombre
  lleva un `*` mientras hay cambios sin guardar; **Perfiles...** abre la lista: Nuevo, Editar (su nombre y lo que guarda),
  Duplicar, Borrar y Usar.
- **Bloque de DCS**: *Lanzar cliente DCS*, el modo (Normal / VR), cómo arranca (directo, con el lanzador de DCS o con DCS Control)
  y VectorXR con las funciones que quedarán activas.
- **RENDIMIENTO Y GRABACIÓN**: *Afinidad y prioridad*, *CPU Tuner*, *Free Memory* y *Grabación de Tacview*.
  El **▶** junto a una opción ejecuta solo esa parte.
- **APPS AUXILIARES**: tus apps, cada una con su interruptor y un **▶** para arrancar solo esa. Las versiones de un mismo
  programa comparten fila: un botón cada una, solo una encendida, o *Ninguno*.
- **PRÓXIMO LANZAMIENTO**: lo que va a arrancar INICIAR, y lo que queda fuera y por qué (*Por tipo*), o quién hace cada cosa (*Por función*): el
  juego, el foveated y si sigue los ojos, el Frame Generation, el DLSS 5 y el resto.
- **Otro simulador** (Falcon BMS, IL-2...): los más conocidos se reconocen al añadirlos en Apps Auxiliares; cualquier otro, con *+ Añadir juego*. Él y DCS nunca están encendidos a la vez.
- **INICIAR** (`Enter`) arranca todo lo activo, **SALIR** (`Esc`). Entre ellos solo lo que tiene sentido en cada momento:
  **Sin Tacview** (`Espacio`), **Solo DCS** (`Num 0`, solo DCS con su afinidad) y el rojo **CERRAR APPS** (`Supr`)
  mientras hay algo que cerrar.
- **Último vuelo**: un resumen opcional de tu último vuelo (FPS medios, peores fotogramas, tirones, qué lo limitó);
  un clic abre el historial de tus últimos vuelos.
- **Cabecera**: *Centro de control* (los ajustes), *Actualizar* y los botones *Actualizar DCS* / *Reparar DCS* cuando
  corresponden. En los temas Cockpit la cabecera muestra las imágenes de menú de tu propio DCS.

**Qué hace INICIAR**: activa o desactiva Tacview en las opciones de DCS, comprueba si hay actualización de DCS y los IDs de
tus mandos (si lo tienes activado), arranca las apps auxiliares (cada una con su retardo), arranca DCS con tu carpeta
de Saved Games (o la de VR) y da a cada programa sus hilos de CPU y su prioridad. Todo queda en el log (la línea más
nueva arriba).

## Centro de control
Los ajustes. La barra lateral tiene nueve entradas; las que tienen varias páginas las muestran como pestañas arriba, y una pestaña con flecha (↗)
abre su propia ventana. Lo que cambias **se guarda solo**. El **buscador** encuentra cualquier opción por una palabra (*bandeja*, *hilos*, *log*...)
y te lleva a ella; **Más** despliega una explicación larga.

![Centro de control, Apps Auxiliares](images/settings_apps.png)

**VOLAR**
- **Apps y grupos**
  - *Apps Auxiliares*: tus apps en una lista (arrástralas para ordenarlas, enciéndelas o apágalas) y, al lado, todo lo de la elegida: programa, espera,
    prioridad, hilos de CPU, cómo se abre su ventana (normal, minimizada, maximizada u oculta en la bandeja) y su grupo. Una app también puede ser un
    **juego de Steam**: pega su dirección (`steam://rungameid/<número>`, o elige el acceso directo que Steam deja en el escritorio) y el lanzador encuentra
    el juego solo, para abrirlo, cerrarlo y darle hilos y prioridad. Cualquier otra dirección (una página web) solo se abre.
  - *Grupos* (opcional): de varias versiones de un programa, o de cosas que hacen el mismo trabajo (también funciones de VectorXR y opciones del lanzador),
    solo una puede estar encendida.
- **DCS**
  - *Rutas*: DCS.exe, tu carpeta de Saved Games y la de la instancia VR.
  - *Arranque y actualizaciones*: lo que el lanzador escribe en las opciones de DCS (lanzador de DCS sí o no, modo Normal o VR, una instancia VR con su propia
    carpeta) y la comprobación de actualizaciones de DCS (al arrancar, cada hora y antes de cada lanzamiento).
  - *Mantenimiento*: **Reparar DCS** y **Limpiar DCS**.
- **VR**
  - *DCS Control*: si usas DCS Control (de NIGos), un interruptor de la ventana principal elige cómo arranca DCS: a través de él, sin las apps que marques aquí
    (OFXR Bridge se marca solo), o de la forma tradicional. El triángulo junto a su nombre abre y cierra la ventana de DCS Control.
  - *VectorXR*: si usas VectorXR, la ventana principal puede elegir cuáles de sus funciones están activas en DCS (y cuáles se apagan con DCS Control), y cada
    perfil de lanzamiento guarda las suyas. Tu configuración de VectorXR no se cambia nunca.
- **Rendimiento**
  - *Afinidad*: los hilos de CPU y la prioridad de DCS y los reintentos; los *Perfiles de afinidad* son máscaras de hilos con nombre que aparecen como botones
    de un clic. La rejilla de hilos conoce los CCD y tipos de núcleo de muchas CPU Intel y AMD (también X3D).
  - *Free Memory* y *CPU Tuner*: ver más abajo.
  - *Otros Procesos*: la misma afinidad y prioridad para cualquier otro programa por su nombre (OBS, navegadores...). Se dejan como estaban al terminar la
    sesión; un proceso marcado *Cerrar con la sesión* se cierra con las apps.

**PROTEGER**: **Dispositivos** y **Backups**, ver más abajo.

**LANZADOR**
- **Comportamiento**: *Iniciar*, *Finalizar* (ver más abajo) y *General* (resumen del último vuelo, avisos silenciados, *Ejecutar el lanzador como
  administrador*: una pregunta de Windows y ya no más; el archivo de log y la carpeta de ajustes).
- **Apariencia**: idioma (inglés / español), tema (Cockpit Naranja, Cockpit Azul, Naranja, Azul, Claro o Automático), imágenes de cabecera y ayudas
  emergentes (sin ellas, rápidas, normales o lentas).
- **NOVA Launcher**
  - *Actualizar*: comprobación automática del lanzador, versiones estables o betas.
  - *Licencia*: el código de la licencia NOVA (NOVA-XXXX-XXXX-XXXX), ligado a un equipo (Liberar lo deja libre para otro). Cuando la licencia es obligatoria,
    sin ella NOVA Launcher da un número de lanzamientos completos fijado en el servidor de licencias (3 cada 7 días por defecto); después solo se inicia DCS y
    las herramientas quedan bloqueadas.
  - *Créditos*.

![Centro de control, DCS](images/settings_dcs.png)

## Cuidar de DCS
- **Actualizaciones de DCS**: el lanzador compara tu DCS con la última versión de Eagle Dynamics y te ofrece actualizar
  antes de lanzar. Antes te recuerda tus mods. No para instalaciones de Steam: las actualiza Steam.
- **Reparar DCS**: ejecuta la reparación del actualizador de DCS (no para instalaciones de Steam).
- **Limpiar DCS**: vacía la caché de shaders, los logs, capturas, vídeos y repeticiones de tus carpetas de Saved Games,
  con el tamaño de cada cosa. Tu propio material puede ir a la Papelera. Una ventana muestra el progreso y después lo que
  se limpió. Tras una actualización de DCS puede limpiar solo. Nunca toca una carpeta que use un DCS abierto (un servidor
  dedicado con su propia carpeta no cuenta).
- **Backups**: un zip con los ajustes del lanzador y lo que marques de tus carpetas de Saved Games (opciones, controles,
  vistas, scripts; opcionalmente kneeboard, DTC y Editor de misiones). Restaurar lo devuelve con DCS cerrado y guarda una
  copia para deshacer. Backups automáticos al arrancar y un plan de historial opcional (copias semanales hasta bienales).

## Mandos de juego (página Dispositivos)
DCS guarda las asignaciones de cada joystick, acelerador, pedales o panel bajo el ID que les da Windows. Tras reinstalar
Windows, actualizar un firmware o cambiar de USB, ese ID puede cambiar y parece que las asignaciones se han perdido.

![Centro de control, Dispositivos](images/settings_devices.png)

- La página lista cada mando con su ID, sus asignaciones y si está en los backups.
- **Antes de arrancar DCS**, el lanzador compara cada mando con el ID de sus asignaciones y avisa si ha cambiado o ha
  desaparecido. **Tras cada vuelo** lee el log de DCS buscando mandos que DCS no pudo reconocer.
- **Leer DirectInput** pregunta a Windows qué mandos están conectados y qué ID tiene cada uno ahora mismo.
- **Devolver un ID** es guiado: desconectas, el lanzador escribe el ID anterior, vuelves a conectar y comprueba con
  DirectInput que Windows lo ha tomado; si no, deshace el cambio él solo.
- **Restaurar IDs de dispositivos** devuelve los IDs de un backup, o copia las asignaciones a los IDs nuevos.
- **Huérfanos**: archivos de asignaciones cuyo mando ya no existe; se pueden dar a un mando o quitar.
- **Deshacer** revierte cualquiera de las últimas acciones de la página.

## CPU Tuner
![CPU Tuner](images/cpu_tuner.png)

- **Comprobar mi PC para DCS**: un repaso de solo lectura de lo que decide cómo va DCS (plan de energía, Modo juego, memoria y XMP /
  EXPO, tarjeta gráfica, Resizable BAR, disco, software de VR) y de lo que se podría mejorar. No cambia nada.
- **Modo diagnóstico**: mide tus próximos vuelos con PresentMon (Intel), sin cambiar nada mientras vuelas: los primeros
  con tus ajustes y luego con pruebas de afinidad y prioridad que elige él. Tras al menos 5 vuelos válidos, un informe
  (con gráfico) da su consejo y lo seguro que está. Solo si lo aceptas se convierte en una **receta**, una para Normal y
  otra para VR, que se aplica en cada lanzamiento.

## Free Memory
Una página propia: cierra los programas de tu lista (overlays, navegadores, fondos animados...) al arrancar DCS, para que
su memoria de vídeo y RAM pasen a DCS, y vuelve a abrir después los que marques. Muestra cuánta memoria de vídeo usa cada
programa, y puedes simularlo antes de volar.

## Después de lanzar y al cerrar
- **Finalizar**: dejar la ventana, cerrar el lanzador, dejarlo en la barra de tareas o mandarlo a la bandeja. Al cerrar
  DCS puede cerrar las apps o ponerse delante; cuando todas las apps están cerradas puede cerrarse solo.
- **Iniciar**: arrancar con Windows, en la bandeja, recordar la posición de la ventana, lanzar automáticamente (mantén
  Mayús para saltarlo una vez).
- **CERRAR APPS** cierra solo lo que arrancó el lanzador (primero con educación y luego a la fuerza), hijos incluidos, y
  deja los Otros Procesos como estaban. Nunca toca un servidor de DCS. Lo que ya estaba abierto antes solo se cierra si aceptas.
- Los avisos que no quieras volver a ver tienen una casilla **No volver a preguntar**; *Comportamiento > General > Avisos silenciados*
  los devuelve.

## Actualizaciones
El lanzador se actualiza solo: **Actualizar** en la cabecera comprueba al momento, y además comprueba en segundo plano sin
molestar. Pregunta antes, comprueba el SHA-256 de la descarga, prueba el programa nuevo, se sustituye y se reinicia,
conservando tus ajustes.
- **Estable** (por defecto): solo releases, publicadas en esta rama (`main`).
- **Betas** (interruptor "Descargar betas"): también las versiones beta que el autor publica para pruebas, desde la
  rama `builds`. Se ofrece la versión más alta; las actualizaciones automáticas solo instalan releases.

## Release actual
- **Release 4.1.0** (Ver. 4.1.0), publicada el 2027-01-02
- SHA-256 de NOVA_Launcher.exe: `2dc72a3235b3ba05c13adb46e48f7d13cf0d6327e402c54a6758ed27437a179b`

Qué ha cambiado: [CHANGES.md](CHANGES.md). Todas las releases: [RELEASES.md](RELEASES.md).

Este repositorio solo contiene los archivos compilados; el código fuente es privado. El **escudo de Nova314** (arriba a
la izquierda del lanzador) abre https://www.nova314.com/.

NOVA Launcher es gratuito y lo hago en mi tiempo libre. Si te resulta útil y te apetece invitarme a un café, me ayuda a seguir mejorándolo:
https://ko-fi.com/pierpaolobirdi
