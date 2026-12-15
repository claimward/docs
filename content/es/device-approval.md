---
title: "Aprobación de dispositivos"
linkTitle: "Aprobación de dispositivos"
weight: 45
description: "Guía del administrador para la aprobación de dispositivos: solo las máquinas que un administrador aprobó, en una lista firmada sin conexión, pueden registrarse. Los tres modos, el flujo de trabajo con claimward-devices, la rotación, la revocación, la versión mínima, el despliegue y la resolución de problemas por código de error."
tags: [seguridad, servidor, administración, device-approval]
---

De forma predeterminada, un usuario que se autentica con el proveedor de
identidad puede registrar cualquier máquina. Con la **aprobación de
dispositivos** (*device approval*), el servidor pregunta además de qué *máquina*
se trata, y solo registra las máquinas que un administrador aprobó, para las
identidades que el administrador nombró.

La máquina se acredita con una clave que nunca sale de ella (la **clave de
máquina**, ES256). El administrador aprueba esa clave por su **huella**, en una
lista **firmada sin conexión** con una clave que los servidores nunca poseen.
Cada servidor solo verifica la lista: un servidor comprometido no puede aprobar
ninguna máquina, ni para sí mismo ni para el otro servidor.

{{< callout type="warning" >}}
**Aún no se puede usar de extremo a extremo.** Aplicar la política exige un
cliente que envíe la prueba (`Claimward-Device-Proof`) y exporte una solicitud
de aprobación. Ningún claimward-vpn-client publicado lo hace todavía (la v0.13.0
solo incluye la biblioteca de la prueba y la interfaz de claves). Mientras no
haya uno, mantenga `DEVICE_APPROVAL=off`: en modo `required` todos los usuarios
recibirían `403 device_proof_required`, y en modo `report` no se registra
ninguna huella que aprobar.
{{< /callout >}}

{{< callout type="warning" >}}
Las páginas de administración de las solicitudes pendientes
(`/admin/api/devices`, `/admin/api/devices/pending` y la página de la interfaz
web) **aún no están implementadas**. Hoy una solicitud pendiente se lee en el
log del servidor, o en el archivo de solicitud que exporta el cliente, y se
aprueba con `claimward-devices`. El servidor no tiene, a propósito, ningún
endpoint para «aprobar».
{{< /callout >}}

## Los tres modos

`DEVICE_APPROVAL` fija el modo. Cualquier valor distinto de los tres siguientes
detiene el servidor al arrancar.

| Modo | Qué hace el servidor |
|---|---|
| `off` (predeterminado) | Nada. No se lee ningún otro ajuste `DEVICE_*` |
| `report` | Escribe en el log `device approval (report): would refuse` con `code`, `email` y `machine`, pero **no rechaza a nadie**. Solo las máquinas desconocidas, con la entrada caducada o sin lista se anotan además como pendientes; los demás rechazos (revocada, identidad distinta, protección distinta, sin prueba, sin nonce) solo se escriben en el log |
| `required` | El registro y el heartbeat exigen una máquina aprobada. Un par registrado antes de activar la aprobación no tiene clave de máquina y recibe `404 not_enrolled` en su siguiente heartbeat |

En modo `report`, una solicitud sin nonce no es un error: se escribe en el log
como `would refuse use_device_nonce` y se admite, pero **no se anota ninguna
máquina**. Una máquina solo aparece como pendiente en su siguiente registro que
lleve un nonce. No concluya de una lista vacía que no hay nada que aprobar.

Con `report` o `required`, cuatro ajustes son obligatorios:

| Ajuste | Significado |
|---|---|
| `DEVICE_APPROVAL_ORIGIN` | `https://host[:puerto]` que usan los clientes: solo https, sin ruta, consulta, fragmento ni usuario. La prueba está ligada a este origen más `/api/v1/enroll` |
| `DEVICE_LIST_FILE` | la lista firmada, un archivo |
| `DEVICE_LIST_KEYS_FILE` | las claves públicas autorizadas a firmarla |
| `DEVICE_LIST_AUDIENCE` | la audiencia para la que se firma la lista |

Opcionales:

| Ajuste | Significado | Valor predeterminado |
|---|---|---|
| `DEVICE_LIST_MIN_VERSION` | la **versión mínima**, de 0 a 2^53-1 | `0` |
| `DEVICE_LIST_REFRESH` | cada cuánto se vuelven a leer la lista y el archivo de claves, de `1s` a `60s` | `60s` |
| `DEVICE_PENDING_MAX` | solicitudes pendientes guardadas en memoria, de 1 a 100000 | `256` |
| `MAX_PEERS_PER_MACHINE` | pares que puede tener una máquina, de 1 a 1000 | `5` |
| `MAX_DEVICES_PER_SUBJECT` | pares registrados (claves WireGuard) que puede tener una identidad; el mismo valor limita también las entradas pendientes de una identidad. Se aplica en todos los modos | `5` |

El documento de descubrimiento incluye `device_approval` con el modo y
`alg: ["ES256"]` siempre que el modo no sea `off`, de modo que el cliente sabe
qué enviar. Un cliente anterior al que implementa la prueba recibe
`device_proof_required` en modo `required`.

{{< callout type="warning" >}}
La prueba está ligada a `DEVICE_APPROVAL_ORIGIN`. Un proxy inverso que reescriba
el host o la ruta **no es compatible**.
{{< /callout >}}

## La clave de firma y el archivo de claves

Cree la clave de firma **una sola vez, sin conexión**, en una máquina que no sea
un servidor:

```sh
go build ./cmd/claimward-devices
claimward-devices keygen --out signing.key
```

El archivo de la clave tiene modo `0600` y `keygen` nunca sobrescribe uno.
Imprime la línea `ed25519:<base64url>` del **archivo de claves**, que es el
mismo en los dos servidores (`DEVICE_LIST_KEYS_FILE`): una clave por línea,
comentarios `#` y líneas en blanco permitidos, como máximo 64 claves y 64 KiB,
sin duplicados. El archivo debe **pertenecer a root** y no ser escribible por el
grupo ni por otros, para que el usuario del servidor no pueda añadir una clave
propia; cualquier otro propietario se rechaza y la lista nunca llega a estar
vigente. Se abre sin seguir enlaces simbólicos.

El archivo de claves se vuelve a leer en cada actualización. Cuando cambia el
conjunto de claves, la lista que se tiene se verifica de nuevo, y una lista que
ya no verifica se descarta. Un archivo de claves **sin ninguna clave** es un
error: los servidores lo escriben en el log y conservan las claves anteriores.

`claimward-devices` no forma parte de la imagen de contenedor ni de los archivos
de despliegue.

## Aprobar una máquina

El administrador compara la **huella** leída en la propia máquina con la de la
solicitud y después firma. La forma corta es `CW-XXXXX-XXXXX-XXXXX-XXXXX` (los
primeros 100 bits del hash SHA-256 de la clave, en base32: letras A-Z y dígitos
2-7); la forma completa es el SHA-256 del punto sin comprimir de 65 bytes, en 64
caracteres hexadecimales. Se aceptan ambas; la forma corta puede perder los
guiones pero conserva el prefijo `CW`.

La **primera** aprobación crea la lista, así que lleva `--new` (el archivo no
debe existir); las siguientes lo omiten:

```sh
claimward-devices --list devices.jwt --signing-key signing.key \
  --audience claimward.example.org \
  approve --new --request laptop.request \
  --subject "https://idp.example.org#4f2a" \
  --fingerprint CW-K7QF2-5XM4T-B3HLA-ZP6RD \
  --label "Portátil de Alicia"
```

Un sujeto es el `issuer#sub` de la identidad. La línea del log no lo contiene:
pregúntelo al usuario o léalo en el proveedor de identidad.

| Comando | Efecto |
|---|---|
| `keygen --out <archivo>` | una clave de firma nueva y su línea para el archivo de claves |
| `approve` | añade una máquina. Exactamente uno de `--request <archivo>` (la solicitud exportada por el cliente) o `--key <archivo jwk>`; exactamente uno de `--subject issuer#sub` (repetible) o `--any-user`. También `--fingerprint` (una comprobación, no una fuente), `--label`, `--protection` (obligatorio con `--key`), `--exp` (RFC 3339), `--approved-by`, `--validity`, `--replace`, `--reinstate`, `--new` |
| `revoke <huella> --reason <texto>` | revoca una máquina |
| `sign` | renueva la lista: misma versión y entradas, `iat` y `exp` posteriores |
| `show` | verifica la lista e imprime su estado. Exige `--list` y `--audience`; `--keys` la comprueba con un archivo de claves |

Las opciones persistentes son `--list`, `--signing-key`, `--audience` y
`--keys`. Tras un cambio de clave de firma, `approve`, `revoke` y `sign`
necesitan también `--keys` (un archivo propiedad de root con la clave antigua y
la nueva); si no, la lista que se tiene no verifica. El archivo de la lista se
reemplaza de forma atómica, bajo un bloqueo. Un archivo de solicitud ocupa como
máximo 8 KiB.

Cada cambio **firma una versión nueva** de la lista. Una lista es un JWS
compacto ([RFC 7515](https://www.rfc-editor.org/rfc/rfc7515)), `typ`
`claimward-devices+jwt`, `alg` `EdDSA`.

### Copiar la lista a los dos servidores

La firma se hace sin conexión: **copie el archivo de la lista a cada uno de los
dos servidores** (`DEVICE_LIST_FILE`), con un nombre provisional y luego
renombrado. Cada servidor la toma en su siguiente actualización; un cambio surte
efecto en todas partes tras el tiempo de firmar y copiar, más **60 segundos** a
lo sumo (`DEVICE_LIST_REFRESH`, redúzcalo para acortarlo).

Un servidor solo acepta una lista si su par `(version, iat)` es mayor o igual
que el que tiene.

### Validez

Una lista es válida 30 días de forma predeterminada (`--validity`), 31 como
máximo. El servidor escribe un aviso en el log **7 días antes de que caduque**.
Ejecute `claimward-devices sign` y copie el archivo con tiempo: pasado su `exp`,
todos los servidores rechazan todo (véase más abajo). Una recarga fallida
conserva la última lista buena hasta su propio `exp`.

Una entrada puede llevar su propio `--exp`. Cuando pasa, la máquina recibe
`device_not_approved` y se anota de nuevo como pendiente.

## Revocación y versión mínima

`revoke` firma una lista nueva con la máquina marcada como revocada, y los
servidores hacen limpieza: con una lista aceptada eliminan los pares cuya
máquina ya no está aprobada, y un `Watch` gRPC termina con `PermissionDenied`.
**La latencia es el tiempo de firmar y copiar, más 60 segundos a lo sumo.**

Una máquina revocada se conserva como marca de revocación. Para recuperarla,
`approve` exige `--reinstate`.

Una lista anterior ya firmada seguiría verificando; un cambio que **retira o
reduce un acceso** necesita por tanto también la **versión mínima**. La
herramienta imprime el valor y el orden que hay que seguir:

```text
DEVICE_LIST_MIN_VERSION=<n>
```

1. copie la lista nueva a **cada** servidor;
2. después fije `DEVICE_LIST_MIN_VERSION=<n>` en cada uno y reinicie.

Una versión mínima superior a la del archivo en disco hace que el servidor
rechace todo (el servidor arranca igualmente): el orden importa. Una versión
mínima exige reiniciar, y en OpenBSD el proceso padre elimina los pares que
añadió cuando el servidor se reinicia: **despliegue un servidor cada vez**.

## Rotar la clave de firma

Rotación de rutina:

1. añada la nueva clave pública al archivo de claves de **los dos** servidores
   (la antigua se queda);
2. firme la lista con la clave nueva, con `sign --signing-key new.key --keys
   <un archivo propiedad de root con las dos claves>`, y cópiela;
3. retire la clave antigua de los archivos de claves.

Si la clave de firma está **comprometida**, nunca se limite a borrarla: un
archivo de claves sin ninguna clave se ignora y los servidores seguirían
confiando en la clave robada. En su lugar:

1. prepare un archivo de claves que contenga la clave nueva y **no** la robada,
   y la lista firmada con la clave nueva (firme con `--keys` apuntando a un
   archivo local propiedad de root con las dos claves, para que la lista que se
   tiene siga verificando);
2. ponga el archivo de claves y la lista en los dos servidores en el mismo
   momento: una sola recarga cambia ambos.

Hasta que llegue la lista nueva, los servidores rechazan todo (véase más abajo)
y cada túnel se corta en su siguiente heartbeat: tenga los archivos listos antes
de empezar.

La **clave de máquina nunca rota**. Una clave nueva es una huella nueva y
necesita una aprobación nueva; una máquina reinstalada es una máquina nueva.

## El despliegue

1. **`off`** (predeterminado): despliegue la versión que tiene la aprobación de
   dispositivos, cree la clave de firma y la primera lista, y copie la lista y el
   archivo de claves a **cada** servidor. No cambia nada. No avance hasta que un
   cliente publicado envíe pruebas.
2. **`report`**: fije los cuatro ajustes obligatorios. Los usuarios se registran
   como antes, y el servidor escribe `would refuse` en el log y anota las
   máquinas pendientes. Apruébelas con `claimward-devices` y copie la lista.
   Vigile el log hasta que no quede ningún `would refuse` para una máquina que
   debería funcionar.
3. **`required`**: cambie el modo, un servidor cada vez. Los pares registrados
   antes sin clave de máquina reciben `404 not_enrolled` y se registran de
   nuevo.

Las entradas pendientes caducan a los 7 días (contados desde el último intento)
y se pierden al reiniciar. La cola guarda `DEVICE_PENDING_MAX` entradas: cuando
está llena, se expulsa la única entrada más antigua, de más de una hora, y una
solicitud que no encuentra sitio recibe `429 too_many_pending`.

## Rechazo total

En modo `required`, una lista **ausente, caducada, inválida o por debajo de la
versión mínima** da `503 device_list_unavailable` a los registros nuevos, **y se
corta todo túnel activo**: en su siguiente heartbeat cada par recibe `404
not_enrolled` y se elimina, su flujo de rutas termina, y no puede volver a
registrarse hasta que llegue una lista vigente. El servidor **arranca**
igualmente, para poder reparar la lista. Una lista que no se puede recargar se
conserva hasta su propio `exp`. Una firma olvidada deja por tanto fuera de
servicio a **los dos** servidores para **todos los usuarios**, túneles
existentes incluidos, en cuanto la lista caduca.

## Resolución de problemas por código de error

| Estado | Código | Significado y remedio |
|---|---|---|
| 401 | `use_device_nonce` | La prueba no lleva nonce, o lleva uno caducado o desconocido (válido 120 s). El cliente reintenta una vez con la cabecera `Claimward-Device-Nonce`. Solo lo ven los clientes; un bucle indica un problema de reloj o de proxy |
| 403 | `device_proof_required` | Un cliente antiguo no envió `Claimward-Device-Proof`. Actualice el cliente |
| 403 | `invalid_device_proof` | La prueba no verifica: origen erróneo (compruebe `DEVICE_APPROVAL_ORIGIN` y cualquier proxy), método, URL, clave WireGuard, token u hora erróneos, solicitud dañada |
| 403 | `device_not_approved` | La máquina no está en la lista, o su entrada caducó. Se anota como pendiente: apruébela |
| 403 | `device_revoked` | La máquina fue revocada. `approve --reinstate` tras comprobar por qué |
| 403 | `device_not_for_identity` | La máquina está aprobada, pero no para este usuario. Añada el `--subject` o use `--any-user` |
| 403 | `device_protection_mismatch` | La protección de clave que declara la máquina no es la aprobada (`--protection`) |
| 429 | `too_many_pending` | La cola de pendientes está llena, o una identidad alcanzó su límite de entradas pendientes (`MAX_DEVICES_PER_SUBJECT`). Apruebe o espere; subir `DEVICE_PENDING_MAX` solo ayuda en el primer caso |
| 429 | `too_many_devices` | Se alcanzó un límite: `MAX_DEVICES_PER_SUBJECT` para la identidad o `MAX_PEERS_PER_MACHINE` para la máquina. Un solo código para ambos |
| 503 | `device_list_unavailable` | La lista falta, caducó, es inválida o está por debajo de `DEVICE_LIST_MIN_VERSION`. Ejecute `claimward-devices --list <lista> --audience <audiencia> show --keys <archivo de claves>`, luego vuelva a firmar y copie |

En modo `report` ninguno de estos casos rechaza a nadie: aparecen en el log como
`would refuse`.

## Notas de seguridad

- **La aprobación certifica una máquina, no su software.** No hay atestación. El
  ancla de confianza es el administrador que compara la huella **leída en la
  propia máquina**, por un canal que el solicitante no controla. No apruebe
  nunca una huella que el usuario envíe en un mensaje.
- Una **clave de software** (`protection: software`) puede ser copiada por root
  en esa máquina. El valor de `protection` lo **declara el cliente**: es una
  comprobación de coherencia, no un límite de seguridad.
- La clave WireGuard de una máquina sigue siendo copiable hasta el cambio de
  cliente previsto que la ligue a la clave de máquina.
- Un servidor **no posee ninguna clave de firma**, y el archivo de claves
  pertenece a root para que un servidor comprometido no pueda añadir una. Una
  clave de firma comprometida, en cambio, puede colocar una lista durante 31
  días como máximo: protéjala como la raíz del sistema, sin conexión, y rótela
  como se ha descrito.
- Una **máquina perdida**: revóquela **y** cierre las sesiones del usuario en el
  proveedor de identidad.
- Las huellas y los sujetos son los únicos identificadores de la lista; no
  contiene ningún secreto, pero nombra quién puede conectarse.

El diseño y su modelo de amenazas están en
[`docs/design/device-approval.md`](https://github.com/claimward/claimward-vpn-server/blob/main/docs/design/device-approval.md)
del repositorio del servidor, y los ajustes en su README. Para la otra mitad de
la confianza, véase [Aprobación de servidores]({{< relref "/server-approval.md" >}}),
la decisión del cliente sobre un servidor. Véase también
[Operación]({{< relref "/operations.md" >}}).
