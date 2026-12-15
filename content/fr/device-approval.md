---
title: "Approbation des appareils"
linkTitle: "Approbation des appareils"
weight: 45
description: "Guide de l'administrateur pour l'approbation des appareils : seules les machines qu'un administrateur a approuvées, dans une liste signée hors ligne, peuvent s'enrôler. Les trois modes, le flux de travail claimward-devices, la rotation, la révocation, le plancher de version, le déploiement et le dépannage par code d'erreur."
tags: [sécurité, serveur, administration, device-approval]
---

Par défaut, un utilisateur qui s'authentifie auprès du fournisseur d'identité
peut enrôler n'importe quelle machine. Avec l'**approbation des appareils**
(*device approval*), le serveur demande en plus de quelle *machine* il s'agit,
et n'enrôle que les machines qu'un administrateur a approuvées, pour les
identités que l'administrateur a nommées.

La machine se prouve avec une clé qui ne la quitte jamais (la **clé de
machine**, ES256). L'administrateur approuve cette clé par son
**empreinte**, dans une liste **signée hors ligne** avec une clé que les
serveurs ne détiennent jamais. Chaque serveur ne fait que vérifier la liste :
un serveur compromis ne peut approuver aucune machine, ni pour lui-même ni pour
l'autre serveur.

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
| `report` | Enregistre les demandes en attente et journalise `device approval (report): would refuse` avec `code`, `email` et `machine`, mais **ne refuse personne**. Un nonce absent n'est pas une erreur |
| `required` | L'enrôlement et le heartbeat exigent une machine approuvée. Un pair enrôlé avant l'activation de l'approbation n'a pas de clé de machine et reçoit `404 not_enrolled` à son prochain heartbeat |

Avec `report` ou `required`, quatre réglages sont obligatoires :

| Réglage | Signification |
|---|---|
| `DEVICE_APPROVAL_ORIGIN` | `https://hôte[:port]` utilisé par les clients : https uniquement, sans chemin, requête, fragment ni utilisateur. La preuve est liée à cette origine plus `/api/v1/enroll` |
| `DEVICE_LIST_FILE` | la liste signée, un fichier |
| `DEVICE_LIST_KEYS_FILE` | les clés publiques autorisées à la signer |
| `DEVICE_LIST_AUDIENCE` | l'audience pour laquelle la liste est signée |

Facultatifs :

| Réglage | Signification | Défaut |
|---|---|---|
| `DEVICE_LIST_MIN_VERSION` | le **plancher de version**, de 0 à 2^53-1 | `0` |
| `DEVICE_LIST_REFRESH` | fréquence de relecture de la liste et du fichier de clés, de `1s` à `60s` | `60s` |
| `DEVICE_PENDING_MAX` | demandes en attente gardées en mémoire, de 1 à 100000 | `256` |
| `MAX_PEERS_PER_MACHINE` | pairs qu'une machine peut détenir, de 1 à 1000 | `5` |
| `MAX_DEVICES_PER_SUBJECT` | machines qu'une identité peut détenir | `5` |

Le document de découverte porte `device_approval` avec le mode et
`alg: ["ES256"]` dès que le mode n'est pas `off` : un client sait ainsi quoi
envoyer. Un client plus ancien que celui qui implémente la preuve reçoit
`device_proof_required` en mode `required`.

{{< callout type="warning" >}}
La preuve est liée à `DEVICE_APPROVAL_ORIGIN`. Un reverse proxy qui réécrit
l'hôte ou le chemin **n'est pas pris en charge**.
{{< /callout >}}

## La clé de signature et le fichier de clés

Créez la clé de signature **une seule fois, hors ligne**, sur une machine qui
n'est pas un serveur :

```sh
go build ./cmd/claimward-devices
claimward-devices keygen --out signing.key
```

Le fichier de clé a le mode `0600` et `keygen` n'en écrase jamais un. La
commande affiche la ligne `ed25519:<base64url>` du **fichier de clés**, le même
sur les deux serveurs (`DEVICE_LIST_KEYS_FILE`) : une clé par ligne,
commentaires `#` et lignes vides permis, 64 clés et 64 Kio au plus, sans
doublon. Le fichier doit appartenir à root ou à l'utilisateur du serveur, sans
droit d'écriture pour le groupe ni pour les autres, et il est ouvert sans
suivre les liens symboliques.

Le fichier de clés est relu à chaque rafraîchissement. Quand l'ensemble des
clés change, la liste détenue est vérifiée de nouveau, et une liste qui n'est
plus vérifiée est abandonnée.

`claimward-devices` n'est pas dans l'image de conteneur ni dans les fichiers de
déploiement.

## Approuver une machine

L'administrateur compare l'**empreinte** lue sur la machine elle-même à celle
de la demande, puis signe. La forme courte est `CW-XXXXX-XXXXX-XXXXX-XXXXX`
(les 100 premiers bits de l'empreinte de la clé, en base32) ; la forme
complète est le SHA-256 du point non compressé de 65 octets, en 64 caractères
hexadécimaux. Les deux sont acceptées.

```sh
claimward-devices --list devices.jwt --signing-key signing.key \
  --audience claimward.example.org \
  approve --request laptop.request \
  --subject "https://idp.example.org#4f2a" \
  --fingerprint CW-K7QF2-9XM4T-B3HLA-ZP6RD \
  --label "Portable d'Alice"
```

| Commande | Effet |
|---|---|
| `keygen --out <fichier>` | une nouvelle clé de signature et sa ligne pour le fichier de clés |
| `approve` | ajoute une machine. Exactement une option parmi `--request <fichier>` (la demande exportée par le client) ou `--key <fichier jwk>` ; exactement une parmi `--subject issuer#sub` (répétable) ou `--any-user`. Aussi `--fingerprint` (une vérification, pas une source), `--label`, `--protection`, `--exp` (RFC 3339), `--approved-by`, `--validity`, `--replace`, `--reinstate`, `--new` |
| `revoke <empreinte> --reason <texte>` | révoque une machine |
| `sign` | renouvelle la liste : même version et mêmes entrées, `iat` et `exp` plus tardifs |
| `show` | vérifie la liste et affiche son état (`--keys` la contrôle avec un fichier de clés) |

Les options persistantes sont `--list`, `--signing-key`, `--audience` et, pour
`show`, `--keys`. Le fichier de liste est remplacé de façon atomique, sous
verrou. Un fichier de demande fait 8 Kio au plus.

Chaque modification **signe une nouvelle version** de la liste. Une liste est
un JWS compact ([RFC 7515](https://www.rfc-editor.org/rfc/rfc7515)), de `typ`
`claimward-devices+jwt` et d'`alg` `EdDSA`.

### Copier la liste sur les deux serveurs

La signature se fait hors ligne : **copiez le fichier de liste sur chacun des
deux serveurs** (`DEVICE_LIST_FILE`). Chaque serveur le prend en compte à son
prochain rafraîchissement : un changement agit donc partout après le temps de
signer et de copier, plus **60 secondes** au plus (`DEVICE_LIST_REFRESH`,
à réduire pour raccourcir ce délai).

Un serveur n'accepte une liste que si son couple `(version, iat)` est supérieur
ou égal à celui qu'il détient.

### Validité

Une liste est valide 30 jours par défaut (`--validity`), 31 jours au plus. Le
serveur journalise un avertissement **7 jours avant l'expiration**. Lancez
`claimward-devices sign` et copiez le fichier bien avant : une liste au-delà de
son `exp` fait répondre `503 device_list_unavailable` à tous les serveurs. Un
rechargement qui échoue conserve la dernière bonne liste jusqu'à son propre
`exp`.

Une entrée peut porter son propre `--exp`. Une fois passée, la machine reçoit
`device_not_approved` et est de nouveau enregistrée comme en attente.

## Révocation et plancher de version

`revoke` signe une nouvelle liste où la machine est marquée révoquée, et les
serveurs balaient : sur une liste acceptée, ils retirent les pairs dont la
machine n'est plus approuvée, et un `Watch` gRPC se termine par
`PermissionDenied`. **La latence est le temps de signer et de copier, plus 60
secondes au plus.**

Une machine révoquée est conservée comme pierre tombale. Pour la rétablir,
`approve` exige `--reinstate`.

Une liste plus ancienne déjà signée serait encore vérifiée : un changement qui
**retire ou restreint un accès** exige donc aussi le **plancher de version**.
L'outil affiche la valeur et l'ordre à suivre :

```text
DEVICE_LIST_MIN_VERSION=<n>
```

1. copiez la nouvelle liste sur **tous** les serveurs ;
2. puis réglez `DEVICE_LIST_MIN_VERSION=<n>` sur chacun et redémarrez-le.

Un plancher supérieur à la version du fichier sur disque donne
`503 device_list_unavailable` (le serveur démarre quand même) : l'ordre compte.
Un plancher exige un redémarrage, et sous OpenBSD le processus parent retire
les pairs qu'il avait ajoutés lors du redémarrage du serveur : **déployez un
serveur à la fois**.

## Faire tourner la clé de signature

1. ajoutez la nouvelle clé publique au fichier de clés des **deux** serveurs
   (l'ancienne y reste) ;
2. signez la liste avec la nouvelle clé et copiez-la ;
3. retirez l'ancienne clé des fichiers de clés.

Si la clé de signature est **compromise**, inversez l'ordre : retirez-la
d'abord des deux fichiers de clés (les serveurs abandonnent la liste et
échouent en mode fermé), puis signez avec une autre clé.

La **clé de machine ne tourne jamais**. Une nouvelle clé est une nouvelle
empreinte et exige une nouvelle approbation ; une machine réinstallée est une
nouvelle machine.

## Le déploiement

1. **`off`** (le défaut) : déployez la version qui porte l'approbation des
   appareils. Rien ne change.
2. **`report`** : fixez les quatre réglages obligatoires. Les utilisateurs
   s'enrôlent comme avant, le serveur journalise `would refuse` et enregistre les
   machines en attente. Approuvez-les avec `claimward-devices` et copiez la
   liste. Surveillez le journal jusqu'à ce qu'il ne reste plus de `would refuse`
   pour une machine qui devrait fonctionner.
3. **`required`** : changez de mode, un serveur à la fois. Les pairs enrôlés
   plus tôt sans clé de machine reçoivent `404 not_enrolled` et s'enrôlent de
   nouveau.

Les entrées en attente expirent après 7 jours et sont perdues au redémarrage. Le
magasin contient `DEVICE_PENDING_MAX` entrées : quand il est plein, les entrées
de plus d'une heure sont évincées en premier, et une demande qui ne trouve pas
de place reçoit `429 too_many_pending`.

## Échouer en mode fermé

En mode `required`, une liste **absente, expirée, invalide ou sous le plancher**
donne `503 device_list_unavailable` : personne de nouveau ne s'enrôle et
personne n'envoie de heartbeat, mais le serveur **démarre** quand même, de sorte
que la liste puisse être réparée. Une liste qu'on ne peut pas recharger est
conservée jusqu'à son propre `exp`. Une signature manquée met donc **les deux**
serveurs en mode fermé pour les nouveaux enrôlements, une fois la liste expirée.

## Dépannage par code d'erreur

| Statut | Code | Signification et remède |
|---|---|---|
| 401 | `use_device_nonce` | Le client n'a pas de nonce. Il réessaie une fois avec l'en-tête `Claimward-Device-Nonce` (valide 120 s). Ne concerne que les clients ; une boucle indique un problème d'horloge ou de proxy |
| 403 | `device_proof_required` | Un ancien client n'a envoyé aucun `Claimward-Device-Proof`. Mettez le client à jour |
| 403 | `invalid_device_proof` | La preuve ne se vérifie pas : mauvaise origine (contrôlez `DEVICE_APPROVAL_ORIGIN` et tout proxy), nonce périmé, requête endommagée |
| 403 | `device_not_approved` | La machine n'est pas dans la liste, ou son entrée a expiré. Elle est enregistrée comme en attente : approuvez-la |
| 403 | `device_revoked` | La machine a été révoquée. `approve --reinstate` après avoir vérifié pourquoi |
| 403 | `device_not_for_identity` | La machine est approuvée, mais pas pour cet utilisateur. Ajoutez le `--subject` ou utilisez `--any-user` |
| 403 | `device_protection_mismatch` | La protection de clé déclarée par la machine n'est pas celle qui a été approuvée (`--protection`) |
| 429 | `too_many_pending` | Le magasin des demandes en attente est plein. Approuvez ou attendez, ou augmentez `DEVICE_PENDING_MAX` |
| 429 | `too_many_devices` | Un plafond est atteint : `MAX_DEVICES_PER_SUBJECT` pour l'identité ou `MAX_PEERS_PER_MACHINE` pour la machine. Un seul code pour les deux |
| 503 | `device_list_unavailable` | La liste est absente, expirée, invalide ou sous `DEVICE_LIST_MIN_VERSION`. Lancez `claimward-devices show --keys <fichier de clés>`, puis signez de nouveau et copiez |

En mode `report`, aucun de ces cas ne refuse personne : ils apparaissent dans le
journal sous la forme `would refuse`.

## Notes de sécurité

- **L'approbation certifie une machine, pas son logiciel.** Il n'y a pas
  d'attestation. L'ancre de confiance est l'administrateur qui compare
  l'empreinte **lue sur la machine elle-même**, par un canal que le demandeur ne
  contrôle pas. N'approuvez jamais une empreinte envoyée par l'utilisateur dans
  un message.
- Une **clé logicielle** (`protection: software`) peut être copiée par root sur
  cette machine. La valeur `protection` est **déclarée par le client** : c'est
  un contrôle de cohérence, pas une frontière de sécurité.
- La clé WireGuard d'une machine reste copiable jusqu'à la modification prévue du
  client qui la lie à la clé de machine.
- Un serveur ne détient **aucune clé de signature**. Mais une clé de signature
  compromise peut déposer une liste pour 31 jours au plus : protégez-la comme la
  racine du système, hors ligne, et faites-la tourner comme ci-dessus.
- Une **machine perdue** : révoquez-la **et** mettez fin aux sessions de
  l'utilisateur auprès du fournisseur d'identité.
- Les empreintes et les sujets sont les seuls identifiants de la liste ; elle ne
  contient aucun secret, mais elle nomme qui peut se connecter.

La conception et son modèle de menace se trouvent dans
[`docs/design/device-approval.md`](https://github.com/claimward/claimward-vpn-server/blob/main/docs/design/device-approval.md)
du dépôt du serveur, et les réglages dans son README. Pour l'autre moitié de la
confiance, voir [Approbation des serveurs]({{< relref "/server-approval.md" >}}),
qui est la décision du client à l'égard d'un serveur. Voir aussi
[Exploitation]({{< relref "/operations.md" >}}).
