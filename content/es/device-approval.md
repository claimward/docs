---
title: "Aprobación de dispositivos"
linkTitle: "Aprobación de dispositivos"
weight: 45
description: "Guía del administrador para la aprobación de dispositivos: solo las máquinas que un administrador aprobó, en una lista firmada sin conexión, pueden inscribirse. Los tres modos, el flujo de trabajo con claimward-devices, la rotación, la revocación, el piso de versión, el despliegue y la resolución de problemas por código de error."
tags: [seguridad, servidor, administración, device-approval]
---

De forma predeterminada, un usuario que inicia sesión en el proveedor de
identidad puede inscribir cualquier máquina. Con la **aprobación de
dispositivos** (*device approval*), el servidor pregunta además de qué *máquina*
se trata, y solo inscribe las máquinas que un administrador aprobó, para las
identidades que el administrador nombró.

La máquina se acredita con una clave que nunca sale de ella (la **clave de
máquina**, ES256). El administrador aprueba esa clave por su **huella**, en una
lista **firmada sin conexión** con una clave que los servidores nunca poseen.
Cada servidor solo verifica la lista: un servidor comprometido no puede aprobar
ninguna máquina, ni para sí mismo ni para el otro servidor.

{{< callout type="warning" >}}
Las páginas de administración de las solicitudes pendientes
(`/admin/api/devices`, `/admin/api/devices/pending` y la página de la interfaz
web) **todavía no están implementadas**. Hoy una solicitud pendiente se lee en
el registro del servidor, o en el archivo de solicitud que exporta el cliente,
y se aprueba con `claimward-devices`. El servidor deliberadamente no tiene
ningún punto de acceso «aprobar».
{{< /callout >}}

## Los tres modos

`DEVICE_APPROVAL` fija el modo. Cualquier valor distinto de los tres siguientes
detiene el servidor al arrancar.

| Modo | Qué hace el servidor |
|---|---|
| `off` (predeterminado) | Nada. No se lee ningún otro ajuste `DEVICE_*` |
| `report` | Registra las solicitudes pendientes y escribe en el registro `device approval (report): would refuse` con `code`, `email` y `machine`, pero **no rechaza a nadie**. La falta de nonce no es un error |
| `required` | La inscripción y el heartbeat exigen una máquina aprobada. Un par inscrito antes de activar la aprobación no tiene clave de máquina y recibe `404 not_enrolled` en su próximo heartbeat |

Con `report` o `required`, cuatro ajustes son obligatorios:

| Ajuste | Significado |
|---|---|
| `DEVICE_APPROVAL_ORIGIN` | `https://host[:puerto]` que usan los clientes: solo https, sin ruta, consulta, fragmento ni usuario. La prueba está vinculada a este origen más `/api/v1/enroll` |
| `DEVICE_LIST_FILE` | la lista firmada, un archivo |
| `DEVICE_LIST_KEYS_FILE` | las claves públicas autorizadas a firmarla |
| `DEVICE_LIST_AUDIENCE` | la audiencia para la que se firma la lista |

Opcionales:

| Ajuste | Significado | Valor predeterminado |
|---|---|---|
| `DEVICE_LIST_MIN_VERSION` | el **piso de versión**, de 0 a 2^53-1 | `0` |
| `DEVICE_LIST_REFRESH` | cada cuánto se vuelven a leer la lista y el archivo de claves, de `1s` a `60s` | `60s` |
| `DEVICE_PENDING_MAX` | solicitudes pendientes guardadas en memoria, de 1 a 100000 | `256` |
| `MAX_PEERS_PER_MACHINE` | pares que puede tener una máquina, de 1 a 1000 | `5` |
| `MAX_DEVICES_PER_SUBJECT` | máquinas que puede tener una identidad | `5` |

El documento de descubrimiento incluye `device_approval` con el modo y
`alg: ["ES256"]` siempre que el modo no sea `off`, de modo que el cliente sabe
qué enviar. Un cliente anterior al que implementa la prueba recibe
`device_proof_required` en modo `required`.

{{< callout type="warning" >}}
La prueba está vinculada a `DEVICE_APPROVAL_ORIGIN`. Un proxy inverso que
reescriba el host o la ruta **no es compatible**.
{{< /callout >}}

## La clave de firma y el archivo de claves

Cree la clave de firma **una sola vez, sin conexión**, en una máquina que no sea
un servidor:

```sh
go build ./cmd/claimward-devices
claimward-devices keygen --out signing.key
```

El archivo de clave tiene el modo `0600` y `keygen` nunca sobrescribe uno. El
comando muestra la línea `ed25519:<base64url>` del **archivo de claves**, el
mismo en los dos servidores (`DEVICE_LIST_KEYS_FILE`): una clave por línea, se
permiten comentarios `#` y líneas en blanco, como máximo 64 claves y 64 KiB, sin
duplicados. El archivo debe pertenecer a root o al usuario del servidor, sin
permiso de escritura para el grupo ni para otros, y se abre sin seguir enlaces
simbólicos.

El archivo de claves se vuelve a leer en cada actualización. Cuando cambia el
conjunto de claves, la lista que se tiene se verifica de nuevo, y una lista que
ya no se verifica se descarta.

`claimward-devices` no forma parte de la imagen del contenedor ni de los
archivos de despliegue.

## Aprobar una máquina

El administrador compara la **huella** leída en la propia máquina con la de la
solicitud y después firma. La forma corta es `CW-XXXXX-XXXXX-XXXXX-XXXXX` (los
primeros 100 bits del hash de la clave, en base32); la forma completa es el
SHA-256 del punto sin comprimir de 65 bytes, en 64 caracteres hexadecimales. Se
aceptan ambas.

```sh
claimward-devices --list devices.jwt --signing-key signing.key \
  --audience claimward.example.org \
  approve --request laptop.request \
  --subject "https://idp.example.org#4f2a" \
  --fingerprint CW-K7QF2-9XM4T-B3HLA-ZP6RD \
  --label "Portátil de Alicia"
```

| Comando | Efecto |
|---|---|
| `keygen --out <archivo>` | una nueva clave de firma y su línea para el archivo de claves |
| `approve` | añade una máquina. Exactamente una de `--request <archivo>` (la solicitud exportada por el cliente) o `--key <archivo jwk>`; exactamente una de `--subject issuer#sub` (repetible) o `--any-user`. También `--fingerprint` (una comprobación, no una fuente), `--label`, `--protection`, `--exp` (RFC 3339), `--approved-by`, `--validity`, `--replace`, `--reinstate`, `--new` |
| `revoke <huella> --reason <texto>` | revoca una máquina |
| `sign` | renueva la lista: misma versión y mismas entradas, `iat` y `exp` posteriores |
| `show` | verifica la lista y muestra su estado (`--keys` la comprueba con un archivo de claves) |

Las opciones persistentes son `--list`, `--signing-key`, `--audience` y, para
`show`, `--keys`. El archivo de lista se reemplaza de forma atómica, bajo un
bloqueo. Un archivo de solicitud ocupa 8 KiB como máximo.

Cada cambio **firma una nueva versión** de la lista. Una lista es un JWS
compacto ([RFC 7515](https://www.rfc-editor.org/rfc/rfc7515)), con `typ`
`claimward-devices+jwt` y `alg` `EdDSA`.

### Copiar la lista a los dos servidores

La firma se hace sin conexión: **copie el archivo de lista a cada uno de los dos
servidores** (`DEVICE_LIST_FILE`). Cada servidor lo recoge en su próxima
actualización, así que un cambio surte efecto en todas partes tras el tiempo de
firmar y copiar, más **60 segundos** como máximo (`DEVICE_LIST_REFRESH`, se
puede reducir para acortarlo).

Un servidor solo acepta una lista si su par `(version, iat)` es mayor o igual
que el que tiene.

### Validez

Una lista es válida 30 días de forma predeterminada (`--validity`), 31 días como
máximo. El servidor registra una advertencia **7 días antes de que caduque**.
Ejecute `claimward-devices sign` y copie el archivo con mucha antelación: una
lista pasada su `exp` hace que todos los servidores respondan
`503 device_list_unavailable`. Una recarga fallida conserva la última lista
buena hasta su propio `exp`.

Una entrada puede llevar su propio `--exp`. Cuando pasa, la máquina recibe
`device_not_approved` y se registra de nuevo como pendiente.

## Revocación y piso de versión

`revoke` firma una nueva lista con la máquina marcada como revocada, y los
servidores barren: con una lista aceptada, eliminan los pares cuya máquina ya no
está aprobada, y un `Watch` gRPC termina con `PermissionDenied`. **La latencia
es el tiempo de firmar y copiar, más 60 segundos como máximo.**

Una máquina revocada se conserva como lápida. Para recuperarla, `approve` exige
`--reinstate`.

Una lista anterior ya firmada se seguiría verificando, así que un cambio que
**retira o restringe un acceso** necesita además el **piso de versión**. La
herramienta muestra el valor y el orden a seguir:

```text
DEVICE_LIST_MIN_VERSION=<n>
```

1. copie la nueva lista a **todos** los servidores;
2. después fije `DEVICE_LIST_MIN_VERSION=<n>` en cada uno y reinícielo.

Un piso superior a la versión del archivo en disco da
`503 device_list_unavailable` (el servidor arranca igualmente): el orden
importa. Un piso exige reiniciar, y en OpenBSD el proceso padre elimina los
pares que había añadido cuando el servidor se reinicia: **despliegue un
servidor a la vez**.

## Rotar la clave de firma

1. añada la nueva clave pública al archivo de claves de **los dos** servidores
   (la antigua se queda);
2. firme la lista con la nueva clave y cópiela;
3. elimine la clave antigua de los archivos de claves.

Si la clave de firma está **comprometida**, invierta el orden: elimínela primero
de los dos archivos de claves (los servidores descartan la lista y fallan en
modo cerrado), y después firme con otra clave.

La **clave de máquina nunca rota**. Una clave nueva es una huella nueva y exige
una nueva aprobación; una máquina reinstalada es una máquina nueva.

## El despliegue

1. **`off`** (el valor predeterminado): despliegue la versión que incluye la
   aprobación de dispositivos. Nada cambia.
2. **`report`**: fije los cuatro ajustes obligatorios. Los usuarios se inscriben
   como antes, el servidor registra `would refuse` y anota las máquinas
   pendientes. Apruébelas con `claimward-devices` y copie la lista. Vigile el
   registro hasta que no quede ningún `would refuse` para una máquina que
   debería funcionar.
3. **`required`**: cambie el modo, un servidor a la vez. Los pares inscritos
   antes sin clave de máquina reciben `404 not_enrolled` y se inscriben de nuevo.

Las entradas pendientes caducan a los 7 días y se pierden al reiniciar. El
almacén guarda `DEVICE_PENDING_MAX` entradas: cuando está lleno, se desalojan
primero las de más de una hora, y una solicitud que no encuentra sitio recibe
`429 too_many_pending`.

## Fallar en modo cerrado

En modo `required`, una lista **ausente, caducada, no válida o por debajo del
piso** da `503 device_list_unavailable`: nadie nuevo se inscribe y nadie envía
heartbeat, pero el servidor **arranca** igualmente, para que se pueda reparar la
lista. Una lista que no se puede recargar se conserva hasta su propio `exp`.
Una firma que falte pone por tanto **a los dos** servidores en modo cerrado para
las nuevas inscripciones, una vez caducada la lista.

## Resolución de problemas por código de error

| Estado | Código | Significado y remedio |
|---|---|---|
| 401 | `use_device_nonce` | El cliente no tiene nonce. Reintenta una vez con la cabecera `Claimward-Device-Nonce` (válida 120 s). Solo lo ven los clientes; un bucle indica un problema de reloj o de proxy |
| 403 | `device_proof_required` | Un cliente antiguo no envió `Claimward-Device-Proof`. Actualice el cliente |
| 403 | `invalid_device_proof` | La prueba no se verifica: origen incorrecto (compruebe `DEVICE_APPROVAL_ORIGIN` y cualquier proxy), nonce caducado, solicitud dañada |
| 403 | `device_not_approved` | La máquina no está en la lista, o su entrada ha caducado. Se registra como pendiente: apruébela |
| 403 | `device_revoked` | La máquina fue revocada. `approve --reinstate` tras comprobar el motivo |
| 403 | `device_not_for_identity` | La máquina está aprobada, pero no para este usuario. Añada el `--subject` o use `--any-user` |
| 403 | `device_protection_mismatch` | La protección de clave que declara la máquina no es la aprobada (`--protection`) |
| 429 | `too_many_pending` | El almacén de solicitudes pendientes está lleno. Apruebe o espere, o aumente `DEVICE_PENDING_MAX` |
| 429 | `too_many_devices` | Se alcanzó un tope: `MAX_DEVICES_PER_SUBJECT` para la identidad o `MAX_PEERS_PER_MACHINE` para la máquina. Un solo código para ambos |
| 503 | `device_list_unavailable` | La lista falta, está caducada, no es válida o está por debajo de `DEVICE_LIST_MIN_VERSION`. Ejecute `claimward-devices show --keys <archivo de claves>`, firme de nuevo y copie |

En modo `report`, ninguno de estos casos rechaza a nadie: aparecen en el
registro como `would refuse`.

## Notas de seguridad

- **La aprobación certifica una máquina, no su software.** No hay atestación. El
  ancla de confianza es el administrador que compara la huella **leída en la
  propia máquina**, por un canal que el solicitante no controla. No apruebe
  nunca una huella que el usuario haya enviado en un mensaje.
- Una **clave de software** (`protection: software`) puede ser copiada por root
  en esa máquina. El valor `protection` lo **declara el cliente**: es una
  comprobación de coherencia, no una frontera de seguridad.
- La clave WireGuard de una máquina sigue siendo copiable hasta el cambio
  previsto del cliente que la vincula a la clave de máquina.
- Un servidor **no tiene clave de firma**. Pero una clave de firma comprometida
  puede colocar una lista durante 31 días como máximo: protéjala como la raíz
  del sistema, sin conexión, y rótela como se indica arriba.
- Una **máquina perdida**: revóquela **y** ponga fin a las sesiones del usuario
  en el proveedor de identidad.
- Las huellas y los sujetos son los únicos identificadores de la lista; no
  contiene ningún secreto, pero nombra quién puede conectarse.

El diseño y su modelo de amenazas están en
[`docs/design/device-approval.md`](https://github.com/claimward/claimward-vpn-server/blob/main/docs/design/device-approval.md)
del repositorio del servidor, y los ajustes en su README. Para la otra mitad de
la confianza, véase [Aprobación de servidores]({{< relref "/server-approval.md" >}}),
que es la decisión del cliente sobre un servidor. Véase también
[Operación]({{< relref "/operations.md" >}}).
