---
title: "Approbation des appareils"
linkTitle: "Approbation des appareils"
weight: 45
description: "Guide de l'administrateur pour l'approbation des appareils : seules les machines qu'un administrateur a approuvées, dans une liste signée hors ligne, peuvent s'enrôler. Les trois modes, le flux de travail claimward-devices, la rotation, la révocation, la version minimale, le déploiement et le dépannage par code d'erreur."
tags: [sécurité, serveur, administration, device-approval]
---

Par défaut, un utilisateur qui s'authentifie auprès du fournisseur d'identité
peut enrôler n'importe quelle machine. Avec l'**approbation des appareils**
(*device approval*), le serveur demande en plus de quelle *machine* il s'agit,
et n'enrôle que les machines qu'un administrateur a approuvées, pour les
identités que l'administrateur a nommées.

La machine prouve son identité avec une clé qui ne la quitte jamais (la **clé de
machine**, ES256). L'administrateur approuve cette clé par son
**empreinte**, dans une liste **signée hors ligne** avec une clé que les
serveurs ne détiennent jamais. Chaque serveur ne fait que vérifier la liste :
un serveur compromis ne peut approuver aucune machine, ni pour lui-même ni pour
l'autre serveur.

{{< callout type="warning" >}}
**Pas encore utilisable de bout en bout.** L'application de la règle exige un
client qui envoie la preuve (`Claimward-Device-Proof`) et exporte une demande
d'approbation. Aucun claimward-vpn-client publié ne le fait encore (la v0.13.0
ne contient que la bibliothèque de preuve et l'interface de clé). Tant qu'un tel
client n'est pas publié, gardez `DEVICE_APPROVAL=off` : en mode `required`,
chaque utilisateur recevrait `403 device_proof_required`, et en mode `report`
aucune empreinte n'est enregistrée pour être approuvée.
{{< /callout >}}

{{< callout type="warning" >}}
Les pages d'administration des demandes en attente (`/admin/api/devices`,
`/admin/api/devices/pending` et la page de l'interface web) **ne sont pas
encore implémentées**. Aujourd'hui, une demande en attente se lit dans le
journal du serveur, ou dans le fichier de demande que le client exporte, et
s'approuve avec `claimward-devices`. Le serveur n'a volontairement aucun point
d'accès « approuver ».
{{< /callout >}}

## Les trois modes

`DEVICE_APPROVAL` fixe le mode. Toute valeur autre que les trois ci-dessous
arrête le serveur au démarrage.

| Mode | Ce que fait le serveur |
|---|---|
| `off` (par défaut) | Rien. Aucun autre réglage `DEVICE_*` n'est lu |
| `report` | Journalise `device approval (report): would refuse` avec `code`, `email` et `machine`, mais **ne refuse personne**. Seules les machines inconnues, dont l'entrée a expiré ou qui ne rencontrent aucune liste sont en plus enregistrées comme en attente ; les autres refus (révoquée, mauvaise identité, protection différente, pas de preuve, pas de nonce) sont seulement journalisés |
| `required` | L'enrôlement et le heartbeat exigent une machine approuvée. Un pair enrôlé avant l'activation de l'approbation n'a pas de clé de machine et reçoit `404 not_enrolled` à son prochain heartbeat |

En mode `report`, une requête sans nonce n'est pas une erreur : elle est
journalisée comme `would refuse use_device_nonce` et admise, mais **aucune
machine n'est enregistrée**. Une machine n'apparaît donc comme en attente qu'à
son prochain enrôlement qui porte un nonce. Ne concluez pas d'une liste vide
qu'il n'y a rien à approuver.

Avec `report` ou `required`, quatre réglages sont obligatoires :

| Réglage | Signification |
|---|---|
| `DEVICE_APPROVAL_ORIGIN` | `https://hôte[:port]` utilisé par les clients : https uniquement, sans chemin, requête, fragment ni utilisateur. La preuve est liée à cette origine plus `/api/v1/enroll` |
| `DEVICE_LIST_FILE` | la liste signée, un fichier |
| `DEVICE_LIST_KEYS_FILE` | les clés publiques autorisées à la signer |
| `DEVICE_LIST_AUDIENCE` | l'audience pour laquelle la liste est signée |

Facultatifs :

| Réglage | Signification | Valeur par défaut |
|---|---|---|
| `DEVICE_LIST_MIN_VERSION` | la **version minimale**, de 0 à 2^53-1 | `0` |
| `DEVICE_LIST_REFRESH` | fréquence de relecture de la liste et du fichier de clés, de `1s` à `60s` | `60s` |
| `DEVICE_PENDING_MAX` | demandes en attente gardées en mémoire, de 1 à 100000 | `256` |
| `MAX_PEERS_PER_MACHINE` | pairs qu'une machine peut détenir, de 1 à 1000 | `5` |
| `MAX_DEVICES_PER_SUBJECT` | pairs enrôlés (clés WireGuard) qu'une identité peut détenir ; la même valeur plafonne aussi les entrées en attente d'une identité. S'applique dans tous les modes | `5` |

Le document de découverte contient `device_approval` avec le mode et
`alg: ["ES256"]` dès que le mode n'est pas `off`, de sorte qu'un client sait
quoi envoyer. Un client antérieur à celui qui implémente la preuve reçoit
`device_proof_required` en mode `required`.

{{< callout type="warning" >}}
La preuve est liée à `DEVICE_APPROVAL_ORIGIN`. Un reverse proxy qui réécrit
l'hôte ou le chemin n'est **pas pris en charge**.
{{< /callout >}}

## La clé de signature et le fichier de clés

Créez la clé de signature **une seule fois, hors ligne**, sur une machine qui
n'est pas un serveur :

```sh
go build ./cmd/claimward-devices
claimward-devices keygen --out signing.key
```

Le fichier de clé a le mode `0600` et `keygen` n'en écrase jamais un. La
commande affiche la ligne `ed25519:<base64url>` du **fichier de clés**, qui est
le même fichier sur les deux serveurs (`DEVICE_LIST_KEYS_FILE`) : une clé par
ligne, commentaires `#` et lignes vides permis, 64 clés et 64 Kio au plus, pas
de doublon. Le fichier doit **appartenir à root** et ne pas être inscriptible
par le groupe ni les autres, afin que l'utilisateur du serveur ne puisse pas y
ajouter une clé à lui ; tout autre propriétaire est refusé et la liste ne
devient jamais courante. Il est ouvert sans suivre les liens symboliques.

Le fichier de clés est relu à chaque rafraîchissement. Quand l'ensemble des
clés change, la liste détenue est vérifiée de nouveau, et une liste qui n'est
plus vérifiée est abandonnée. Un fichier de clés qui ne contient **aucune clé**
est une erreur : les serveurs la journalisent et gardent les clés précédentes.

`claimward-devices` ne fait pas partie de l'image de conteneur ni des fichiers
de déploiement.

## Approuver une machine

L'administrateur compare l'**empreinte** lue sur la machine elle-même avec celle
de la demande, puis signe. La forme courte est `CW-XXXXX-XXXXX-XXXXX-XXXXX` (les
100 premiers bits du condensat SHA-256 de la clé, en base32 : lettres A-Z et
chiffres 2-7) ; la forme complète est le SHA-256 du point non compressé de 65
octets, en 64 caractères hexadécimaux. Les deux sont acceptées ; la forme
courte peut perdre ses tirets mais garde le préfixe `CW`.

La **première** approbation crée la liste, elle prend donc `--new` (le fichier
ne doit pas exister) ; les suivantes l'omettent :

```sh
claimward-devices --list devices.jwt --signing-key signing.key \
  --audience claimward.example.org \
  approve --new --request laptop.request \
  --subject "https://idp.example.org#4f2a" \
  --fingerprint CW-K7QF2-5XM4T-B3HLA-ZP6RD \
  --label "Portable d'Alice"
```

Un sujet est le `issuer#sub` de l'identité. La ligne de journal n'en contient
pas : demandez-le à l'utilisateur, ou lisez-le chez le fournisseur d'identité.

| Commande | Effet |
|---|---|
| `keygen --out <fichier>` | une nouvelle clé de signature et sa ligne de fichier de clés |
| `approve` | ajoute une machine. Exactement l'un de `--request <fichier>` (la demande exportée par le client) ou `--key <fichier jwk>` ; exactement l'un de `--subject issuer#sub` (répétable) ou `--any-user`. Aussi `--fingerprint` (un contrôle, pas une source), `--label`, `--protection` (obligatoire avec `--key`), `--exp` (RFC 3339), `--approved-by`, `--validity`, `--replace`, `--reinstate`, `--new` |
| `revoke <empreinte> --reason <texte>` | révoque une machine |
| `sign` | renouvelle la liste : même version et mêmes entrées, `iat` et `exp` plus récents |
| `show` | vérifie la liste et affiche son état. Exige `--list` et `--audience` ; `--keys` la contrôle avec un fichier de clés |

Les options persistantes sont `--list`, `--signing-key`, `--audience` et
`--keys`. Après un changement de clé de signature, `approve`, `revoke` et `sign`
ont aussi besoin de `--keys` (un fichier appartenant à root qui contient
l'ancienne et la nouvelle clé), sinon la liste détenue n'est pas vérifiée. Le
fichier de liste est remplacé de façon atomique, sous verrou. Un fichier de
demande fait 8 Kio au plus.

Chaque modification **signe une nouvelle version** de la liste. Une liste est un
JWS compact ([RFC 7515](https://www.rfc-editor.org/rfc/rfc7515)), `typ`
`claimward-devices+jwt`, `alg` `EdDSA`.

### Copier la liste sur les deux serveurs

La signature se fait hors ligne : **copiez le fichier de liste sur chacun des
deux serveurs** (`DEVICE_LIST_FILE`), sous un nom provisoire puis renommé.
Chaque serveur le prend en compte à son prochain rafraîchissement ; un
changement prend donc effet partout en le temps de signer et de copier, plus
**60 secondes** au maximum (`DEVICE_LIST_REFRESH`, à abaisser pour raccourcir).

Un serveur n'accepte une liste que si son couple `(version, iat)` est supérieur
ou égal à celui qu'il détient.

### Validité

Une liste est valide 30 jours par défaut (`--validity`), 31 jours au plus. Le
serveur journalise un avertissement **7 jours avant l'expiration**. Lancez
`claimward-devices sign` et copiez le fichier bien avant : passé son `exp`,
chaque serveur refuse tout (voir plus bas). Un rechargement échoué garde la
dernière bonne liste jusqu'à son propre `exp`.

Une entrée peut porter son propre `--exp`. Quand il est dépassé, la machine
reçoit `device_not_approved` et est de nouveau enregistrée comme en attente.

## Révocation et version minimale

`revoke` signe une nouvelle liste où la machine est marquée révoquée, et les
serveurs font le ménage : sur une liste acceptée, ils retirent les pairs dont la
machine n'est plus approuvée, et un `Watch` gRPC se termine par
`PermissionDenied`. **Le délai est le temps de signer et de copier, plus 60
secondes au plus.**

Une machine révoquée est conservée comme marque de révocation. Pour la rétablir,
`approve` exige `--reinstate`.

Une ancienne liste déjà signée se vérifierait encore ; un changement qui
**retire ou restreint un accès** exige donc aussi la **version minimale**.
L'outil affiche la valeur et l'ordre à suivre :

```text
DEVICE_LIST_MIN_VERSION=<n>
```

1. copiez la nouvelle liste sur **chaque** serveur ;
2. puis fixez `DEVICE_LIST_MIN_VERSION=<n>` sur chacun et redémarrez.

Une version minimale supérieure à celle du fichier sur disque met le serveur en
refus général (le serveur démarre quand même) : l'ordre compte. Une version
minimale demande un redémarrage, et sous OpenBSD le processus parent retire les
pairs qu'il a ajoutés quand le serveur redémarre : **déployez un serveur à la
fois**.

## Faire tourner la clé de signature

Rotation de routine :

1. ajoutez la nouvelle clé publique au fichier de clés des **deux** serveurs
   (l'ancienne reste) ;
2. signez la liste avec la nouvelle clé, avec `sign --signing-key new.key --keys
   <un fichier appartenant à root qui contient les deux clés>`, et copiez-la ;
3. retirez l'ancienne clé des fichiers de clés.

Si la clé de signature est **compromise**, ne la supprimez jamais simplement :
un fichier de clés sans aucune clé est ignoré et les serveurs continueraient à
faire confiance à la clé volée. À la place :

1. préparez un fichier de clés qui contient la nouvelle clé et **pas** la clé
   volée, et la liste signée par la nouvelle clé (signez avec `--keys` désignant
   un fichier local appartenant à root qui contient les deux clés, pour que la
   liste détenue soit encore vérifiée) ;
2. mettez le fichier de clés et la liste sur les deux serveurs au même moment :
   un seul rechargement échange les deux.

Tant que la nouvelle liste n'est pas arrivée, les serveurs refusent tout (voir
plus bas) et chaque tunnel tombe à son prochain heartbeat : ayez les fichiers
prêts avant de commencer.

La **clé de machine ne change jamais**. Une nouvelle clé est une nouvelle
empreinte et demande une nouvelle approbation ; une machine réinstallée est une
nouvelle machine.

## Le déploiement

1. **`off`** (par défaut) : déployez la version qui a l'approbation des
   appareils, créez la clé de signature et la première liste, et copiez la liste
   et le fichier de clés sur **chaque** serveur. Rien ne change. N'allez pas plus
   loin tant qu'un client publié n'envoie pas de preuve.
2. **`report`** : fixez les quatre réglages obligatoires. Les utilisateurs
   s'enrôlent comme avant, et le serveur journalise `would refuse` et enregistre
   les machines en attente. Approuvez-les avec `claimward-devices` et copiez la
   liste. Surveillez le journal jusqu'à ce qu'il ne reste plus de `would refuse`
   pour une machine qui devrait fonctionner.
3. **`required`** : changez le mode, un serveur à la fois. Les pairs enrôlés
   plus tôt sans clé de machine reçoivent `404 not_enrolled` et s'enrôlent de
   nouveau.

Les entrées en attente expirent après 7 jours (comptés depuis la dernière
tentative) et sont perdues au redémarrage. La file contient `DEVICE_PENDING_MAX`
entrées : quand elle est pleine, l'unique entrée la plus ancienne, de plus d'une
heure, est évincée, et une demande qui ne trouve pas de place reçoit
`429 too_many_pending`.

## Refus général

En mode `required`, une liste **absente, expirée, invalide ou sous la version
minimale** donne `503 device_list_unavailable` aux nouveaux enrôlements, **et
chaque tunnel actif est coupé** : à son prochain heartbeat, chaque pair reçoit
`404 not_enrolled` et est retiré, son flux de routes se termine, et il ne peut
plus s'enrôler avant l'arrivée d'une liste courante. Le serveur **démarre**
quand même, ce qui permet de réparer la liste. Une liste qui ne peut pas être
rechargée est conservée jusqu'à son propre `exp`. Une signature manquée met donc
**les deux** serveurs hors service pour **tous les utilisateurs**, tunnels
existants compris, dès que la liste expire.

## Dépannage par code d'erreur

| Statut | Code | Signification et remède |
|---|---|---|
| 401 | `use_device_nonce` | La preuve n'a pas de nonce, ou en a un périmé ou inconnu (valide 120 s). Le client réessaie une fois avec l'en-tête `Claimward-Device-Nonce`. Vu seulement des clients ; une boucle indique un problème d'horloge ou de proxy |
| 403 | `device_proof_required` | Un ancien client n'a pas envoyé `Claimward-Device-Proof`. Mettez le client à jour |
| 403 | `invalid_device_proof` | La preuve ne se vérifie pas : mauvaise origine (vérifiez `DEVICE_APPROVAL_ORIGIN` et tout proxy), mauvaise méthode, URL, clé WireGuard, jeton ou heure, demande endommagée |
| 403 | `device_not_approved` | La machine n'est pas dans la liste, ou son entrée a expiré. Elle est enregistrée comme en attente : approuvez-la |
| 403 | `device_revoked` | La machine a été révoquée. `approve --reinstate` après avoir vérifié pourquoi |
| 403 | `device_not_for_identity` | La machine est approuvée, mais pas pour cet utilisateur. Ajoutez le `--subject` ou utilisez `--any-user` |
| 403 | `device_protection_mismatch` | La protection de clé que la machine déclare n'est pas celle qui a été approuvée (`--protection`) |
| 429 | `too_many_pending` | La file des demandes en attente est pleine, ou une identité a atteint son plafond d'entrées en attente (`MAX_DEVICES_PER_SUBJECT`). Approuvez ou attendez ; relever `DEVICE_PENDING_MAX` n'aide que dans le premier cas |
| 429 | `too_many_devices` | Un plafond est atteint : `MAX_DEVICES_PER_SUBJECT` pour l'identité ou `MAX_PEERS_PER_MACHINE` pour la machine. Un seul code pour les deux |
| 503 | `device_list_unavailable` | La liste est absente, expirée, invalide ou sous `DEVICE_LIST_MIN_VERSION`. Lancez `claimward-devices --list <liste> --audience <audience> show --keys <fichier de clés>`, puis resignez et copiez |

En mode `report`, aucun de ces cas ne refuse personne : ils apparaissent dans le
journal comme `would refuse`.

## Notes de sécurité

- **L'approbation certifie une machine, pas son logiciel.** Il n'y a aucune
  attestation. L'ancre de confiance est l'administrateur qui compare l'empreinte
  **lue sur la machine elle-même**, par un canal que le demandeur ne contrôle
  pas. N'approuvez jamais une empreinte que l'utilisateur envoie dans un message.
- Une **clé logicielle** (`protection: software`) peut être copiée par root sur
  cette machine. La valeur de `protection` est **déclarée par le client** : c'est
  un contrôle de cohérence, pas une frontière de sécurité.
- La clé WireGuard d'une machine reste copiable jusqu'au changement de client
  prévu qui la lie à la clé de machine.
- Un serveur ne détient **aucune clé de signature**, et le fichier de clés
  appartient à root pour qu'un serveur compromis ne puisse pas en ajouter. Une
  clé de signature compromise, en revanche, peut placer une liste pour 31 jours
  au plus : protégez-la comme la racine du système, hors ligne, et changez-la
  comme ci-dessus.
- Une **machine perdue** : révoquez-la **et** terminez les sessions de
  l'utilisateur chez le fournisseur d'identité.
- Les empreintes et les sujets sont les seuls identifiants de la liste ; elle ne
  contient aucun secret, mais elle nomme qui peut se connecter.

La conception et son modèle de menaces se trouvent dans
[`docs/design/device-approval.md`](https://github.com/claimward/claimward-vpn-server/blob/main/docs/design/device-approval.md)
du dépôt du serveur, et les réglages dans son README. Pour l'autre moitié de la
confiance, voir [Approbation des serveurs]({{< relref "/server-approval.md" >}}),
qui est la décision du client à propos d'un serveur. Voir aussi
[Exploitation]({{< relref "/operations.md" >}}).
