---
title: "Aplicación macOS"
linkTitle: "Aplicación macOS"
weight: 4
description: "claimward-vpn-app-osx: una aplicación nativa en Go (una ventana y un icono de la barra de menús, dibujados con go-widgets y con los campos de texto y menús emergentes del sistema), con un helper LaunchDaemon de root."
tags: [macos, aplicación, helper, go-widgets]
---

[`claimward-vpn-app-osx`](https://github.com/claimward/claimward-vpn-app-osx)
**v0.13.3** es una aplicación nativa escrita en Go: una ventana y un icono de la barra
de menús, dibujados con [go-widgets](https://github.com/go-widgets), con los
`NSTextField` y `NSPopUpButton` del sistema para las entradas. No hay webview, ni
servidor web local, ni JavaScript (antes de v0.7.0 la ventana era una página Svelte en
un webview). Su lógica (inicio de sesión, elección del inquilino, conexión) y su helper
son los compartidos
[`pkg/appcore` y `pkg/helper`]({{< relref "/components/client.md" >}}); el modelo de
vista es `pkg/appvm`, el mismo que usan las aplicaciones Linux y Windows.

## Diseño {#design}

```text
 claimward-app (one process, as you)
 ├─ window         go-widgets, with NSTextField / NSPopUpButton embedded
 ├─ status item    NSStatusItem: status / Open Claimward… / Connect / Disconnect / Quit
 ├─ notifications  when the tunnel drops or the session expires (from the app bundle)
 └─ view model     pkg/appvm over appcore: sign-in, tenant choice, session
        │ Unix socket (JSON), 0660 root:admin
        ▼
   claimward-helper (root LaunchDaemon)
   enrolls with the server, wireguard-go: utunN, route pushes
```

La aplicación es un único proceso sin privilegios que posee todo el estado. La entrada
(la URL del servidor) es el campo de texto del sistema, con su
método de entrada y su corrector ortográfico; las elecciones de proveedor e inquilino son
menús emergentes. El [helper]({{< relref "/components/helper.md" >}}) se registra en el
servidor y gestiona el túnel. Cerrar la ventana la oculta: la aplicación sigue en
marcha en el icono de la barra de menús y se cierra con su elemento **Quit**. Hacer clic en el icono de la aplicación en el
Dock vuelve a mostrar la ventana oculta.

La ventana se abre a 800 x 480 puntos (el tamaño del gestor de macOS de WireGuard).
La barra lateral **Servers** a la izquierda lista los servidores, cada uno con su logo (una
marca neutra si no tiene), su nombre y su estado; **+**, **−** y un engranaje
están bajo la lista. Varios servidores pueden estar conectados a la vez, y cada fila
muestra su propio estado.

El panel de detalle a la derecha es una tabla clave/valor con títulos de sección, a la
manera del panel de túnel de WireGuard. Oculta todos los campos vacíos salvo **Status**
y se actualiza cada segundo. **Server** contiene el nombre y el logo, la URL, el
proveedor de identidad y la identidad con la sesión iniciada, el inquilino, si el servidor
es *exclusivo*, y si el helper lo ha aprobado. **Status** tiene un icono y los botones
**Connect** / **Disconnect**. **Interface** contiene el estado, la dirección, los servidores DNS, la MTU y
la caducidad de la concesión en tiempo relativo. **Peer** contiene el endpoint, las IP permitidas,
el último handshake como «12 s ago» y la transferencia como
«3.50 MiB received, 900 B sent» (requiere el cliente v0.12.0); cada sección se oculta
mientras está vacía. **Edit** está abajo a la derecha. Cuando el
servidor lista varios proveedores de identidad, el inicio de sesión muestra un botón por proveedor.

Cada botón lleva un icono Tabler
([go-widgets/tabler-icons](https://github.com/go-widgets), MIT), y los logos de los
servidores los dibuja el widget de logo SVG del toolkit. A diferencia de las filas de
WireGuard, que truncan, todo texto más ancho que su caja **se ajusta en varias líneas**:
URL, identidades, rutas, motivos de rechazo y el registro de conexión. Las filas crecen
para contener sus líneas, y el panel de detalle se desplaza cuando es más alto que la
ventana de 800 x 480, de modo que nada se corta.

**+** abre una ventana propia con solo un campo de URL. **Next** pide al servidor
su documento de descubrimiento público y muestra una vista previa de su nombre, su logo,
sus proveedores y si es exclusivo; la persona confirma antes de añadir el servidor,
y a un servidor que no responde como un servidor Claimward se le avisa en palabras
sencillas. El engranaje (o **Edit**) abre la misma ventana sobre el servidor seleccionado,
rellenada de antemano, y puede cambiar su proveedor de identidad; está desactivado, con el
motivo en su etiqueta de accesibilidad, mientras no haya ningún servidor seleccionado.
Esta ventana **Server** se abre tan alta como la tarjeta que muestra y la sigue, sin
banda vacía bajo los botones; un banner con la marca de Claimward la titula
«Add a server», o «Edit server» al editar.

**Connect** en un servidor que el helper no ha aprobado pide a macOS la autorización de
un administrador, indicando el host del servidor, y después aprueba el servidor y se conecta
(véase [aprobación del servidor]({{< relref "/components/helper.md" >}})).
Una denegación se muestra como tal. **−** ofrece revocar la aprobación junto con la
eliminación. Un servidor *exclusivo*, o una conexión que bloquea a las demás, desactiva
**Connect** e indica el motivo, por ejemplo «Alpha is connected and exclusive».

## Compilación {#build}

Con [go-task](https://taskfile.dev):

```sh
task config:init                                   # a starter config.json (local Dex)
task install-helper SERVER=https://vpn.example.org # build and install the helper (sudo)
task start:bundle                                  # build Claimward.app and open it
```

Ejecute el bundle en lugar del binario suelto: las notificaciones se rechazan a un
proceso que no está en un bundle de aplicación, así que con un binario suelto la caída
del túnel solo llega al registro. A mano (ya sin cadena Node):

```sh
CGO_ENABLED=1 go build -o bin/claimward-app    ./cmd/claimward-app
CGO_ENABLED=0 go build -o bin/claimward-helper ./cmd/claimward-helper
```

## Configuración {#configure}

No hay que escribir nada a mano: **+** añade un servidor por su URL. La aplicación guarda
la lista en `~/Library/Application Support/Claimward/config.json` (aplicación v0.10.0
y posteriores, cliente v0.11.0; el formato se describe en la página del cliente):

```json
{
  "version": 2,
  "servers": [
    {"url": "https://vpn.example.com"}
  ]
}
```

Solo se configura la URL del servidor; los proveedores vienen del servidor. Con GitHub
y go-authn, al hacer clic en **Connect** se muestra un código que se debe introducir en
la página indicada; con OIDC el navegador abre la página de inicio de sesión del
proveedor. Las compilaciones anteriores (cliente v0.9.0 y anteriores) leían
`server_url`, `provider`, `github_client_id`, `oidc_issuer` y `oidc_client_id`; un archivo
con ese formato se migra una vez, en el primer arranque, y su sesión la adopta el
servidor correspondiente.

## Instalar con el instalador gráfico {#installer}

`Claimward-Installer.dmg` está adjunto a la versión v0.13.3
([descargar la v0.13.3](https://github.com/claimward/claimward-vpn-app-osx/releases/download/v0.13.3/Claimward-Installer.dmg)).
Desde la v0.13.2, la CI lo compila en cada versión, lo sella (commit, árbol de
trabajo limpio, SHA-256 del DMG) y verifica el sello antes de adjuntarlo; las
versiones v0.13.0 y v0.13.1 lo recibieron a mano. La v0.13.3 refuerza la comprobación
de limpieza del árbol de trabajo en la compilación: ahora decide «limpio» a
partir del contenido de los archivos, no de datos de stat en caché, y no
ejecuta ningún filtro, hook ni fsmonitor definido en la configuración del
repositorio. El DMG contiene `Claimward.app` y `Claimward Installer.app`, que recorre los pasos
Introducción, Destino, Instalación y Resumen, como el Instalador del sistema.

1. **Verifique la descarga.** El DMG **no está firmado con un Developer ID ni
   notarizado** (uso interno): nada más que usted lo autentica. Ejecute
   `shasum -a 256 ~/Downloads/Claimward-Installer.dmg`: el resultado debe ser
   igual al hash que GitHub muestra para el archivo en la página de la versión,
   que para la v0.13.3 es
   `7cd9b17d74ed11a75aa5c59193dfeb95f15913067bc3f2c14c18d3551ae260ca`.
2. **Abra el DMG y luego `Claimward Installer`.** macOS bloquea el primer
   arranque. Intente abrirlo una vez, vaya a System Settings > Privacy &
   Security > Security y pulse **Open Anyway** (rótulos citados en inglés, como en
   la guía de Apple; según Apple, el botón sigue disponible alrededor de una
   hora tras el intento; macOS pide entonces su contraseña de inicio de sesión).
   Hágalo solo con un archivo cuyo hash coincidió. No desactive Gatekeeper. Los
   pasos de Apple están en
   [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac) (en inglés).
3. **Destino:** `/Applications` (por defecto, para todos los usuarios),
   `~/Applications` (solo se ofrece si ya existe), o cualquier otra carpeta cuya
   ruta completa escriba (debe existir ya, y ningún tramo de la ruta puede ser
   un enlace simbólico).
4. **Install** pide la autorización de un administrador (el cuadro de diálogo del
   sistema, con Touch ID o su contraseña). Para `/Applications`, el paso
   privilegiado copia `Claimward.app` e instala el helper. Para cualquier otra
   carpeta, la aplicación se copia primero sin privilegios y solo después la
   autorización instala el helper: si cancela el cuadro de diálogo, o el helper
   se rechaza, la aplicación queda en esa carpeta y el helper no se instala. El
   éxito solo se anuncia cuando el helper responde en su socket. Sea cual sea el
   destino, el propio helper va siempre a
   `/Library/PrivilegedHelperTools/claimward-helper` (`root:wheel`), nunca a una
   carpeta donde un usuario pueda escribir. Volver a ejecutar el instalador
   actualiza en el sitio.

**En qué confía el instalador.** Un SHA-256 del helper se integra en el
instalador al compilarlo; el de `helper.json` solo si la compilación define
`SERVERS=`. Como root, el instalador copia los archivos fijados a una carpeta en
la que solo root puede entrar, calcula el hash de esa copia e instala
únicamente a partir de ella. Un helper que no coincide con su hash se **rechaza
con un error y el helper no se instala**; lo mismo ocurre con un `helper.json`
ausente cuando su hash está fijado. La aplicación en sí no está fijada, y un
`helper.json` existente se conserva al actualizar. Esta fijación protege el
helper frente a un archivo sustituido dentro del paquete; **no** autentica la
descarga. Un instalador sustituido antes de ejecutarlo lleva su propio hash y no
es detectable, de ahí la verificación anterior.

**Desinstalación.** Vuelva a abrir el instalador y elija **Uninstall from this
destination**: elimina el helper, el LaunchDaemon, el socket y la aplicación de
ese destino (para una carpeta propia, solo el `Claimward.app` de esa carpeta;
`/Applications` nunca se toca). Para eliminar solo el helper a mano, ejecute
`sudo ./scripts/uninstall-helper.sh` desde el repositorio: descarga el daemon y
borra el plist, el binario del helper y el directorio del socket. En ambos casos
quedan dos archivos: los servidores aprobados en
`/Library/Application Support/Claimward/helper.json` y el registro
`/var/log/claimward-helper.log`. Bórrelos con `sudo rm` si lo desea.

## Instalar el helper y ejecutar {#install-the-helper-and-run}

```sh
sudo ./scripts/install-helper.sh https://vpn.example.org   # more servers may follow
open dist/Claimward.app                                    # then click Connect
```

El instalador copia el helper en `/Library/PrivilegedHelperTools/`, escribe
`/Library/Application Support/Claimward/helper.json` (propiedad de root, modo `0644`)
con los servidores indicados, y carga el LaunchDaemon `com.claimward.helper`.
El socket del helper es `/var/db/claimward-helper/helper.sock`, `0660`,
`root:admin`; registra en `/var/log/claimward-helper.log`.
`sudo ./scripts/uninstall-helper.sh` lo elimina.

## Inquilinos {#tenants}

Una persona que pertenece a varios inquilinos elige uno en el menú emergente **Tenant** del panel de detalle,
que los lista en cuanto el servidor los ha ofrecido; **Refresh** vuelve a pedirlos. La
elección se mantiene durante la sesión; un nuevo inicio de sesión la olvida. Un **Connect** desde la
barra de menús que el servidor rechaza a falta de elección abre la ventana.

## Publicación {#release}

`.github/workflows/release.yml` compila `Claimward.dmg` con las etiquetas `v*` y
lo adjunta a la versión publicada. Cuando los secretos de firma están definidos, firma la aplicación
con un Developer ID y notariza y grapa (staple) el DMG; sin ellos recurre
a una firma ad hoc, que Gatekeeper bloquea en un DMG descargado. El
repositorio no contiene secretos de firma, por lo que los DMG publicados **no
están firmados con un Developer ID ni notarizados**. El DMG contiene la
aplicación (con el binario del helper dentro); el helper se instala como se ha
descrito más arriba. El instalador gráfico es un segundo DMG,
`Claimward-Installer.dmg`, también sin firmar. La CI lo compila y lo
adjunta desde la v0.13.2 (se adjuntó a mano a las versiones v0.13.0 y v0.13.1). Véase
[el instalador](#installer).

{{< callout type="info" >}}
**Pendiente:** el helper instalado con SMJobBless, una versión firmada con un
Developer ID, y el DNS aplicado en macOS.
{{< /callout >}}

## Sesión y servidores

La sesión (tokens y la clave WireGuard del dispositivo) vive en `session.enc`, sellada
con AES-GCM; la clave se guarda en el **Keychain** de inicio de sesión. Nunca se escribe
en claro en el disco y no hay alternativa en texto claro: si el Keychain está bloqueado o
no disponible (cliente v0.5.0 y posteriores), el inicio de sesión falla con un error que
lo indica. Un `session.json` `0600` de una versión anterior se traslada al almacén en el
primer arranque, o se elimina si eso falla.

La MTU del túnel es la `mtu` del servidor, reducida para caber en la ruta hacia
el servidor (la MTU de la interfaz hacia su endpoint, menos 60 en IPv4 u 80 en
IPv6) y nunca inferior a 1280 (cliente v0.6.0, `pkg/pathmtu`).

El servidor debe ser una URL **https**. Desde v0.7.0 ya no hay API de interfaz en
loopback ni token de lanzamiento: la ventana y la lógica comparten un único proceso.
