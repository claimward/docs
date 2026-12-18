---
title: "Application macOS"
linkTitle: "Application macOS"
weight: 4
description: "claimward-vpn-app-osx : une application Go native (une fenêtre et une icône de la barre des menus, dessinées par go-widgets avec les champs de texte et menus locaux du système), avec un helper LaunchDaemon root."
tags: [macos, application, helper, go-widgets]
---

[`claimward-vpn-app-osx`](https://github.com/claimward/claimward-vpn-app-osx)
**v0.13.3** est une application native écrite en Go : une fenêtre et une icône de la
barre des menus, dessinées par [go-widgets](https://github.com/go-widgets), avec les
`NSTextField` et `NSPopUpButton` du système pour les saisies. Il n'y a ni webview, ni
serveur web local, ni JavaScript (avant v0.7.0, la fenêtre était une page Svelte dans
une webview). Sa logique (connexion, choix du locataire, connexion au VPN) et son helper
sont les composants partagés
[`pkg/appcore` et `pkg/helper`]({{< relref "/components/client.md" >}}) ; le modèle de
vue est `pkg/appvm`, le même que celui des applications Linux et Windows.

## Conception {#design}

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

L'application est un seul processus non privilégié qui détient tout l'état. La saisie
(l'URL du serveur) est le champ de texte du système, avec sa méthode
de saisie et sa correction orthographique ; les choix du fournisseur et du locataire sont
des menus locaux. Le [helper]({{< relref "/components/helper.md" >}}) s'enrôle auprès du
serveur et détient le tunnel. Fermer la fenêtre la masque : l'application continue de
tourner dans l'icône de la barre des menus et se quitte par son élément **Quit**. Cliquer sur l'icône de l'application dans le
Dock réaffiche la fenêtre masquée.

La fenêtre s'ouvre à 800 x 480 points (la taille du gestionnaire macOS de WireGuard).
La barre latérale **Servers** à gauche liste les serveurs, chacun avec son logo (une
marque neutre s'il n'en a pas), son nom et son état ; **+**, **−** et un engrenage
sont sous la liste. Plusieurs serveurs peuvent être connectés à la fois, et chaque ligne
affiche son propre état.

Le panneau de détail à droite est un tableau clé/valeur avec des titres de section, à la
manière du panneau de tunnel de WireGuard. Il masque tous les champs vides sauf **Status**
et s'actualise chaque seconde. **Server** contient le nom et le logo, l'URL, le
fournisseur d'identité et l'identité connectée, le locataire, si le serveur est
*exclusif*, et si le helper l'a approuvé. **Status** a une icône et les boutons
**Connect** / **Disconnect**. **Interface** contient l'état, l'adresse, les serveurs DNS, le MTU et
l'expiration du bail en temps relatif. **Peer** contient le point d'accès (endpoint), les IP autorisées,
le dernier échange (handshake) sous la forme « 12 s ago » et le trafic sous la forme
« 3.50 MiB received, 900 B sent » (nécessite le client v0.12.0) ; chaque section est masquée
tant qu'elle est vide. **Edit** est en bas à droite. Lorsque le
serveur liste plusieurs fournisseurs d'identité, la connexion affiche un bouton par fournisseur.

Chaque bouton porte une icône Tabler
([go-widgets/tabler-icons](https://github.com/go-widgets), MIT), et les logos des
serveurs sont dessinés par le widget de logo SVG de la boîte à outils. Contrairement aux
lignes de WireGuard, qui tronquent, tout texte plus large que sa zone **passe à la ligne** :
URL, identités, routes, motifs de refus et journal de connexion. Les lignes grandissent
pour contenir leur texte, et le panneau de détail défile lorsqu'il est plus haut que la
fenêtre de 800 x 480, de sorte que rien n'est coupé.

**+** ouvre une fenêtre à part avec seulement un champ URL. **Next** demande au serveur
son document de découverte public et affiche un aperçu de son nom, de son logo, de ses
fournisseurs et de son caractère exclusif ; la personne confirme avant l'ajout du serveur,
et un serveur qui ne répond pas comme un serveur Claimward en est informé en termes
simples. L'engrenage (ou **Edit**) ouvre la même fenêtre sur le serveur sélectionné,
préremplie, et peut changer son fournisseur d'identité ; il est désactivé, avec la raison
dans son libellé d'accessibilité, tant qu'aucun serveur n'est sélectionné. Cette
fenêtre **Server** s'ouvre aussi haute que la carte qu'elle montre et la suit, sans
bande vide sous les boutons ; un bandeau avec la marque Claimward la titre
« Add a server », ou « Edit server » en modification.

**Connect** sur un serveur que le helper n'a pas approuvé demande à macOS l'autorisation
d'un administrateur, en nommant l'hôte du serveur, puis approuve le serveur et se connecte
(voir [l'approbation du serveur]({{< relref "/components/helper.md" >}})).
Un refus est affiché comme tel. **−** propose de révoquer l'approbation avec la
suppression. Un serveur *exclusif*, ou une connexion qui bloque les autres, désactive
**Connect** et en donne la raison, par exemple « Alpha is connected and exclusive ».

## Compilation {#build}

Avec [go-task](https://taskfile.dev) :

```sh
task config:init                                   # a starter config.json (local Dex)
task install-helper SERVER=https://vpn.example.org # build and install the helper (sudo)
task start:bundle                                  # build Claimward.app and open it
```

Lancez le bundle plutôt que le binaire nu : les notifications sont refusées à un
processus qui n'est pas dans un bundle d'application, si bien qu'avec un binaire nu une
coupure du tunnel n'arrive que dans le journal. À la main (plus de chaîne Node) :

```sh
CGO_ENABLED=1 go build -o bin/claimward-app    ./cmd/claimward-app
CGO_ENABLED=0 go build -o bin/claimward-helper ./cmd/claimward-helper
```

## Configuration {#configure}

Rien n'est à écrire à la main : **+** ajoute un serveur par son URL. L'application garde
la liste dans `~/Library/Application Support/Claimward/config.json` (application v0.10.0
et ultérieure, client v0.11.0 ; le format est décrit sur la page du client) :

```json
{
  "version": 2,
  "servers": [
    {"url": "https://vpn.example.com"}
  ]
}
```

Seule l'URL du serveur est configurée ; les fournisseurs viennent du serveur. Avec
GitHub et go-authn, un clic sur **Connect** affiche un code à saisir sur la page
indiquée ; avec OIDC, le navigateur ouvre la page de connexion du fournisseur. Les
versions plus anciennes (client v0.9.0 et antérieur) lisaient `server_url`, `provider`,
`github_client_id`, `oidc_issuer` et `oidc_client_id` ; un fichier de ce format est migré
une fois, au premier démarrage, et sa session est reprise par le serveur correspondant.

## Installer avec l'installateur graphique {#installer}

`Claimward-Installer.dmg` est joint à la version v0.13.3
([télécharger la v0.13.3](https://github.com/claimward/claimward-vpn-app-osx/releases/download/v0.13.3/Claimward-Installer.dmg)).
Depuis la v0.13.2, la CI le construit à chaque version, l'estampille (commit,
arbre de travail propre, SHA-256 du DMG) et vérifie l'estampille avant de le
joindre ; les versions v0.13.0 et v0.13.1 l'avaient reçu à la main. La v0.13.3 durcit
la vérification de propreté de l'arbre de travail à la construction : elle
décide désormais « propre » d'après le contenu des fichiers, et non d'après des
données de stat en cache, et n'exécute aucun filtre, hook ou fsmonitor défini
dans la configuration du dépôt. Le DMG contient `Claimward.app` et `Claimward Installer.app`, qui déroule
les étapes Introduction, Destination, Installation et Résumé, comme l'Installateur
du système.

1. **Vérifiez le téléchargement.** Le DMG n'est **ni signé avec un Developer ID,
   ni notarisé** (usage interne) : rien d'autre que vous n'en garantit
   l'authenticité. Lancez
   `shasum -a 256 ~/Downloads/Claimward-Installer.dmg` : le résultat doit être
   égal à l'empreinte que GitHub affiche pour le fichier sur la page de la
   version, soit, pour la v0.13.3,
   `7cd9b17d74ed11a75aa5c59193dfeb95f15913067bc3f2c14c18d3551ae260ca`.
2. **Ouvrez le DMG, puis `Claimward Installer`.** macOS bloque le premier
   lancement. Essayez de l'ouvrir une fois, puis allez dans System Settings >
   Privacy & Security > Security et cliquez sur **Open Anyway** (intitulés
   cités en anglais, comme dans le guide d'Apple ; selon Apple, le bouton reste
   disponible environ une heure après la tentative ; macOS demande ensuite votre
   mot de passe de session). Ne le faites que pour un fichier dont l'empreinte
   correspondait. Ne désactivez pas Gatekeeper. Les étapes d'Apple sont dans
   [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac) (en anglais).
3. **Destination :** `/Applications` (par défaut, pour tous les utilisateurs),
   `~/Applications` (proposé seulement s'il existe déjà), ou tout autre dossier
   dont vous saisissez le chemin complet (il doit déjà exister et aucun élément
   de son chemin ne doit être un lien symbolique).
4. **Install** demande l'autorisation d'un administrateur (la fenêtre du système,
   avec Touch ID ou votre mot de passe). Pour `/Applications`, l'étape
   privilégiée copie `Claimward.app` et installe le helper. Pour tout autre
   dossier, l'application est d'abord copiée sans privilèges, puis seulement
   l'autorisation installe le helper : si vous annulez la fenêtre, ou si le
   helper est refusé, l'application reste dans ce dossier et le helper n'est
   pas installé. Le succès n'est annoncé qu'une fois que le helper répond sur
   son socket. Quelle que soit la destination, le helper lui-même va toujours
   dans `/Library/PrivilegedHelperTools/claimward-helper` (`root:wheel`), jamais
   dans un dossier où un utilisateur peut écrire. Relancer l'installateur met
   à jour sur place.

**Ce à quoi l'installateur fait confiance.** Un SHA-256 du helper est intégré à
l'installateur lors de sa construction ; celui de `helper.json` ne l'est que si
la construction définit `SERVERS=`. En tant que root, l'installateur copie les
fichiers épinglés dans un dossier que seul root peut entrer, calcule l'empreinte
de cette copie et n'installe qu'à partir d'elle. Un helper qui ne correspond pas
à son empreinte est **refusé avec une erreur et le helper n'est pas installé** ;
il en va de même d'un `helper.json` manquant quand son empreinte est épinglée.
L'application elle-même n'est pas épinglée, et un `helper.json` existant est
conservé lors d'une mise à jour. Cet épinglage protège le helper contre un
fichier remplacé dans le paquet ; il n'authentifie **pas** le téléchargement. Un
installateur remplacé avant son lancement porte sa propre empreinte et n'est pas
détectable, d'où l'importance de la vérification ci-dessus.

**Désinstallation.** Rouvrez l'installateur et choisissez **Uninstall from this
destination** : il supprime le helper, le LaunchDaemon, le socket et
l'application de cette destination (pour un dossier de votre choix, seulement le
`Claimward.app` de ce dossier ; `/Applications` n'est jamais touché). Pour
supprimer le helper seul à la main, lancez `sudo ./scripts/uninstall-helper.sh`
depuis le dépôt : il décharge le daemon et supprime le plist, le binaire du
helper et le répertoire du socket. Dans les deux cas, deux fichiers subsistent :
les serveurs approuvés dans `/Library/Application Support/Claimward/helper.json`
et le journal `/var/log/claimward-helper.log`. Supprimez-les avec `sudo rm` si
vous le souhaitez.

## Installer le helper et lancer l'application {#install-the-helper-and-run}

```sh
sudo ./scripts/install-helper.sh https://vpn.example.org   # more servers may follow
open dist/Claimward.app                                    # then click Connect
```

L'installateur copie le helper dans `/Library/PrivilegedHelperTools/`, écrit
`/Library/Application Support/Claimward/helper.json` (appartenant à root, mode `0644`)
avec les serveurs indiqués, et charge le LaunchDaemon `com.claimward.helper`.
Le socket du helper est `/var/db/claimward-helper/helper.sock`, `0660`,
`root:admin` ; il journalise dans `/var/log/claimward-helper.log`.
`sudo ./scripts/uninstall-helper.sh` le supprime.

## Locataires {#tenants}

Une personne appartenant à plusieurs locataires en choisit un dans le menu local **Tenant** du panneau de détail,
qui les liste dès que le serveur les a proposés ; **Refresh** les redemande. Le
choix vaut pour la session ; une nouvelle connexion l'oublie. Un **Connect** depuis la
barre des menus que le serveur refuse faute de choix ouvre la fenêtre.

## Publication {#release}

`.github/workflows/release.yml` construit `Claimward.dmg` sur les tags `v*` et
le joint à la version publiée. Lorsque les secrets de signature sont définis, il signe l'application
avec un Developer ID, puis notarise et agrafe le DMG ; sans eux, il se rabat
sur une signature ad hoc, que Gatekeeper bloque sur un DMG téléchargé. Le
dépôt ne contient aucun secret de signature, si bien que les DMG publiés ne sont
**ni signés avec un Developer ID, ni notarisés**. Le DMG contient l'application
(avec le binaire du helper à l'intérieur) ; le helper s'installe comme
ci-dessus. L'installateur graphique est un second DMG,
`Claimward-Installer.dmg`, lui aussi non signé. La CI le construit et le
joint depuis la v0.13.2 (il avait été joint à la main aux versions v0.13.0 et v0.13.1). Voir
[l'installateur](#installer).

{{< callout type="info" >}}
**Reste à faire :** le helper installé avec SMJobBless, une version signée avec un
Developer ID, et le DNS appliqué sur macOS.
{{< /callout >}}

## Session et serveurs

La session (jetons et clé WireGuard de l'appareil) vit dans `session.enc`, scellée
avec AES-GCM ; la clé est conservée dans le **Keychain** de connexion. Elle n'est jamais
écrite en clair sur le disque et il n'y a aucun repli en clair : si le Keychain est
verrouillé ou indisponible (client v0.5.0 et ultérieur), la connexion échoue avec une erreur
qui le dit. Un `session.json` en `0600` d'une ancienne version est déplacé dans le
magasin au premier démarrage, ou supprimé en cas d'échec.

Le MTU du tunnel est le `mtu` du serveur, abaissé pour tenir dans le chemin vers
le serveur (le MTU de l'interface vers son point d'accès, moins 60 en IPv4 ou 80
en IPv6) et jamais inférieur à 1280 (client v0.6.0, `pkg/pathmtu`).

Le serveur doit être une URL **https**. Depuis v0.7.0, il n'y a plus d'API d'interface en
bouclage ni de jeton de lancement : la fenêtre et la logique partagent un seul processus.
