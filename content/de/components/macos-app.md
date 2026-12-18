---
title: "macOS-App"
linkTitle: "macOS-App"
weight: 4
description: "claimward-vpn-app-osx: eine native Go-App (ein Fenster und ein Menüleisten-Symbol, mit go-widgets gezeichnet, mit den Textfeldern und Popup-Menüs des Systems), mit einem Helper als root-LaunchDaemon."
tags: [macos, app, helper, go-widgets]
---

[`claimward-vpn-app-osx`](https://github.com/claimward/claimward-vpn-app-osx)
**v0.13.3** ist eine native, in Go geschriebene App: ein Fenster und ein Menüleisten-Symbol,
mit [go-widgets](https://github.com/go-widgets) gezeichnet, mit den `NSTextField` und
`NSPopUpButton` des Systems für die Eingaben. Es gibt keine Webview, keinen lokalen
Webserver und kein JavaScript (vor v0.7.0 war das Fenster eine Svelte-Seite in einer
Webview). Ihre Logik (Anmeldung, Wahl des Mandanten, Verbinden) und ihr Helper sind die
gemeinsamen [`pkg/appcore` und `pkg/helper`]({{< relref "/components/client.md" >}}); das
View-Modell ist `pkg/appvm`, dasselbe wie in der Linux- und der Windows-App.

## Aufbau {#design}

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

Die App ist ein einziger, nicht privilegierter Prozess, der den gesamten Zustand besitzt.
Die Eingabe (die Server-URL) ist das Textfeld des Systems, mit seiner
Eingabemethode und Rechtschreibprüfung; die Wahl von Anbieter und Mandant sind
Popup-Menüs. Der [Helper]({{< relref "/components/helper.md" >}}) registriert sich beim
Server und besitzt den Tunnel. Das Schließen des Fensters blendet es aus: Die App läuft
im Statussymbol weiter und wird über dessen Eintrag **Quit** beendet. Ein Klick auf das Dock-Symbol der App
zeigt das ausgeblendete Fenster wieder an.

Das Fenster öffnet sich mit 800 x 480 Punkten (der Größe des macOS-Managers von WireGuard).
Die Seitenleiste **Servers** links listet die Server, jeweils mit Logo (einem neutralen
Zeichen, wenn es keines hat), Name und Zustand; **+**, **−** und ein Zahnrad
stehen unter der Liste. Mehrere Server können gleichzeitig verbunden sein, und jede Zeile
zeigt ihren eigenen Zustand.

Der Detailbereich rechts ist eine Schlüssel/Wert-Tabelle mit Abschnittstiteln, nach Art
des Tunnel-Bereichs von WireGuard. Er blendet jedes leere Feld außer **Status** aus
und aktualisiert sich jede Sekunde. **Server** enthält Name und Logo, die URL, den
Identitätsanbieter und die angemeldete Identität, den Mandanten, ob der Server
*exklusiv* ist, und ob der Helper ihn genehmigt hat. **Status** hat ein Symbol und die
Schaltflächen **Connect** / **Disconnect**. **Interface** enthält den Status, die Adresse, die DNS-Server, die MTU und
den Ablauf der Lease in relativer Zeit. **Peer** enthält den Endpoint, die erlaubten IPs,
den letzten Handshake als „12 s ago“ und die Übertragung als
„3.50 MiB received, 900 B sent“ (erfordert Client v0.12.0); jeder Abschnitt wird
ausgeblendet, solange er leer ist. **Edit** steht unten rechts. Listet der
Server mehrere Identitätsanbieter, zeigt die Anmeldung eine Schaltfläche je Anbieter.

Jede Schaltfläche trägt ein Tabler-Symbol
([go-widgets/tabler-icons](https://github.com/go-widgets), MIT), und die Logos der
Server zeichnet das SVG-Logo-Widget des Toolkits. Anders als die Zeilen von WireGuard,
die abschneiden, **umbricht** jeder Text, der breiter als sein Feld ist: URLs,
Identitäten, Routen, Ablehnungsgründe und das Verbindungsprotokoll. Die Zeilen wachsen
mit ihrem Text, und der Detailbereich scrollt, wenn er höher als das Fenster mit
800 x 480 Punkten ist, sodass nichts abgeschnitten wird.

**+** öffnet ein eigenes Fenster mit nur einem URL-Feld. **Next** fragt beim Server
sein öffentliches Discovery-Dokument ab und zeigt eine Vorschau auf Name, Logo, Anbieter
und darauf, ob er exklusiv ist; die Person bestätigt, bevor der Server hinzugefügt wird,
und einem Server, der nicht als Claimward-Server antwortet, wird das in einfachen Worten
mitgeteilt. Das Zahnrad (oder **Edit**) öffnet dasselbe Fenster für den gewählten Server,
vorausgefüllt, und kann dessen Identitätsanbieter ändern; ist kein Server gewählt, ist es
deaktiviert, und der Grund steht in seiner Bedienungshilfe-Beschriftung. Dieses
**Server**-Fenster öffnet sich so hoch wie die Karte, die es zeigt, und folgt der
Karte, sodass unter den Schaltflächen kein leerer Streifen bleibt; ein Banner mit
dem Claimward-Zeichen betitelt es mit „Add a server“ oder, beim Bearbeiten, mit
„Edit server“.

**Connect** auf einem Server, den der Helper nicht genehmigt hat, fragt macOS nach der
Autorisierung eines Administrators und nennt dabei den Host des Servers; danach genehmigt
es den Server und verbindet (siehe [Genehmigung des Servers]({{< relref "/components/helper.md" >}})).
Eine Ablehnung wird als solche angezeigt. **−** bietet an, die Genehmigung mit dem
Entfernen zu widerrufen. Ein *exklusiver* Server oder eine Verbindung, die die anderen
blockiert, deaktiviert **Connect** und nennt den Grund, etwa „Alpha is connected and exclusive“.

## Build {#build}

Mit [go-task](https://taskfile.dev):

```sh
task config:init                                   # a starter config.json (local Dex)
task install-helper SERVER=https://vpn.example.org # build and install the helper (sudo)
task start:bundle                                  # build Claimward.app and open it
```

Starten Sie das Bundle und nicht das bloße Binary: Benachrichtigungen werden einem
Prozess verweigert, der nicht in einem App-Bundle läuft; mit einem bloßen Binary landet
ein abgerissener Tunnel nur im Log. Von Hand (keine Node-Toolchain mehr):

```sh
CGO_ENABLED=1 go build -o bin/claimward-app    ./cmd/claimward-app
CGO_ENABLED=0 go build -o bin/claimward-helper ./cmd/claimward-helper
```

## Konfiguration {#configure}

Von Hand ist nichts zu schreiben: **+** fügt einen Server über seine URL hinzu. Die App führt
die Liste in `~/Library/Application Support/Claimward/config.json` (App ab v0.10.0,
Client v0.11.0; das Format steht auf der Seite des Clients):

```json
{
  "version": 2,
  "servers": [
    {"url": "https://vpn.example.com"}
  ]
}
```

Konfiguriert wird nur die URL des Servers; die Anbieter kommen vom Server. Bei GitHub
und go-authn zeigt ein Klick auf **Connect** einen Code an, der auf der angezeigten Seite
einzugeben ist; bei OIDC öffnet der Browser die Anmeldeseite des Anbieters. Ältere
Builds (Client v0.9.0 und früher) lasen stattdessen `server_url`, `provider`,
`github_client_id`, `oidc_issuer` und `oidc_client_id`; eine Datei in diesem Format wird
beim ersten Start einmalig migriert, und ihre Sitzung wird vom passenden Server übernommen.

## Mit dem grafischen Installationsprogramm installieren {#installer}

`Claimward-Installer.dmg` hängt am Release v0.13.3
([v0.13.3 herunterladen](https://github.com/claimward/claimward-vpn-app-osx/releases/download/v0.13.3/Claimward-Installer.dmg)).
Seit v0.13.2 baut CI es bei jedem Release, versieht es mit einem Stempel
(Commit, sauberer Arbeitsbaum, SHA-256 des DMG) und prüft den Stempel, bevor es
angehängt wird; v0.13.0 und v0.13.1 bekamen es von Hand. v0.13.3 härtet die
Prüfung, ob der Arbeitsbaum beim Bauen sauber ist: Sie entscheidet jetzt
anhand des Dateiinhalts, nicht anhand zwischengespeicherter Stat-Daten, und
führt keinen in der Repository-Konfiguration definierten Filter, Hook oder
fsmonitor aus. Das DMG enthält `Claimward.app` und `Claimward Installer.app`, das wie das
Installationsprogramm des Systems die Schritte Einführung, Zielvolume,
Installation und Zusammenfassung durchläuft.

1. **Prüfen Sie den Download.** Das DMG ist **weder mit einer Developer ID
   signiert noch notarisiert** (interner Gebrauch); nur Sie selbst
   authentifizieren es. Führen Sie
   `shasum -a 256 ~/Downloads/Claimward-Installer.dmg` aus: Das Ergebnis muss
   dem Hash entsprechen, den GitHub für die Datei auf der Release-Seite anzeigt,
   für v0.13.3 also
   `7cd9b17d74ed11a75aa5c59193dfeb95f15913067bc3f2c14c18d3551ae260ca`.
2. **Öffnen Sie das DMG und dann `Claimward Installer`.** macOS blockiert den
   ersten Start. Versuchen Sie einmal, es zu öffnen, gehen Sie dann zu System
   Settings > Privacy & Security > Security und klicken Sie auf **Open Anyway**
   (Bezeichnungen auf Englisch zitiert, wie in Apples Anleitung; laut Apple
   bleibt die Schaltfläche etwa eine Stunde nach dem Versuch verfügbar; macOS
   fragt danach nach Ihrem Anmeldepasswort). Tun Sie das nur für eine Datei,
   deren Hash übereinstimmte. Deaktivieren Sie Gatekeeper nicht. Apples eigene
   Schritte stehen in
   [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac) (englisch).
3. **Ziel:** `/Applications` (Standard, für alle Benutzer), `~/Applications`
   (nur angeboten, wenn es schon existiert) oder ein beliebiger anderer Ordner,
   dessen vollständigen Pfad Sie eingeben (er muss schon existieren, und kein
   Teil des Pfads darf ein symbolischer Link sein).
4. **Install** verlangt die Genehmigung eines Administrators (der Systemdialog,
   mit Touch ID oder Passwort). Für `/Applications` kopiert der privilegierte
   Schritt `Claimward.app` und installiert den Helper. Bei jedem anderen Ordner
   wird die App zuerst ohne Privilegien kopiert, und erst danach installiert die
   Genehmigung den Helper: Brechen Sie den Dialog ab oder wird der Helper
   abgelehnt, bleibt die App in diesem Ordner, und der Helper ist nicht
   installiert. Erfolg wird erst gemeldet, wenn der Helper auf seinem Socket
   antwortet. Unabhängig vom Ziel liegt der Helper selbst immer in
   `/Library/PrivilegedHelperTools/claimward-helper` (`root:wheel`), nie in
   einem Ordner, in den ein Benutzer schreiben kann. Ein erneuter Start des
   Installationsprogramms aktualisiert an Ort und Stelle.

**Worauf das Installationsprogramm vertraut.** Ein SHA-256 des Helpers wird beim
Bauen in das Installationsprogramm eingebaut; der von `helper.json` nur, wenn
der Build `SERVERS=` setzt. Als root kopiert das Installationsprogramm die
festgelegten Dateien in einen Ordner, den nur root betreten kann, berechnet den
Hash dieser Kopie und installiert nur von ihr. Ein Helper, der nicht zu seinem
Hash passt, wird **mit einer Fehlermeldung abgelehnt, und der Helper wird nicht
installiert**; dasselbe gilt für eine fehlende `helper.json`, wenn ihr Hash
festgelegt ist. Die App selbst ist nicht festgelegt, und eine vorhandene
`helper.json` bleibt bei einem Update erhalten. Diese Festlegung schützt den
Helper vor einer im Bundle ausgetauschten Datei; sie authentifiziert den
Download **nicht**. Ein vor dem Start ausgetauschtes Installationsprogramm
trägt seinen eigenen Hash und ist nicht erkennbar, daher die Prüfung oben.

**Deinstallation.** Öffnen Sie das Installationsprogramm erneut und wählen Sie
**Uninstall from this destination**: Es entfernt den Helper, den LaunchDaemon,
den Socket und die App dieses Ziels (bei einem eigenen Ordner nur das
`Claimward.app` dieses Ordners; `/Applications` wird nie angefasst). Um nur den
Helper von Hand zu entfernen, führen Sie `sudo ./scripts/uninstall-helper.sh`
aus dem Repository aus: Es entlädt den Daemon und löscht das Plist, das
Helper-Binary und das Socket-Verzeichnis. In beiden Fällen bleiben zwei Dateien
zurück: die genehmigten Server in
`/Library/Application Support/Claimward/helper.json` und das Protokoll
`/var/log/claimward-helper.log`. Löschen Sie sie bei Bedarf mit `sudo rm`.

## Den Helper installieren und starten {#install-the-helper-and-run}

```sh
sudo ./scripts/install-helper.sh https://vpn.example.org   # more servers may follow
open dist/Claimward.app                                    # then click Connect
```

Das Installationsprogramm kopiert den Helper nach `/Library/PrivilegedHelperTools/`, schreibt
`/Library/Application Support/Claimward/helper.json` (gehört root, Modus `0644`)
mit den angegebenen Servern und lädt den LaunchDaemon `com.claimward.helper`.
Der Socket des Helpers ist `/var/db/claimward-helper/helper.sock`, `0660`,
`root:admin`; er protokolliert nach `/var/log/claimward-helper.log`.
`sudo ./scripts/uninstall-helper.sh` entfernt ihn.

## Mandanten {#tenants}

Eine Person in mehreren Mandanten wählt einen im Popup-Menü **Tenant** des Detailbereichs aus,
das sie auflistet, sobald der Server sie angeboten hat; **Refresh** fragt erneut. Die
Wahl gilt für die Sitzung; eine neue Anmeldung vergisst sie. Ein **Connect** aus der
Menüleiste, das der Server mangels Auswahl ablehnt, öffnet das Fenster.

## Release {#release}

`.github/workflows/release.yml` baut `Claimward.dmg` bei `v*`-Tags und
hängt es an das Release an. Wenn die Signatur-Secrets gesetzt sind, signiert es die App
mit einer Developer ID und lässt das DMG notarisieren und versieht es mit dem Ticket (Stapling); ohne sie weicht es
auf eine Ad-hoc-Signatur aus, die Gatekeeper bei einem heruntergeladenen DMG blockiert. Das
Repository enthält keine Signatur-Secrets, daher sind die veröffentlichten DMGs
**weder mit einer Developer ID signiert noch notarisiert**. Das DMG enthält die
App (mit dem Helper-Binary darin); der Helper wird wie oben beschrieben
installiert. Das grafische Installationsprogramm ist ein zweites DMG,
`Claimward-Installer.dmg`, ebenfalls nicht signiert. CI baut und hängt es
seit v0.13.2 an (es wurde von Hand an v0.13.0 und v0.13.1 gehängt). Siehe
[das Installationsprogramm](#installer).

{{< callout type="info" >}}
**Noch ausstehend:** der mit SMJobBless installierte Helper, ein mit einer
Developer ID signiertes Release und unter macOS angewendetes DNS.
{{< /callout >}}

## Sitzung und Server

Die Sitzung (Tokens und der WireGuard-Schlüssel des Geräts) liegt in `session.enc`,
versiegelt mit AES-GCM; der Schlüssel liegt in der Login-**Keychain**. Sie wird nie im
Klartext auf die Platte geschrieben, und es gibt keinen Klartext-Fallback: Ist die Keychain
gesperrt oder nicht verfügbar (Client v0.5.0 und neuer), schlägt die Anmeldung mit einem
entsprechenden Fehler fehl. Eine `session.json` mit `0600` aus einer älteren Version wird
beim ersten Start in den Speicher verschoben oder gelöscht, wenn das fehlschlägt.

Die MTU des Tunnels ist die `mtu` des Servers, so weit gesenkt, dass sie in den
Pfad zum Server passt (die Schnittstellen-MTU zum Endpunkt, minus 60 bei IPv4
oder 80 bei IPv6), und nie kleiner als 1280 (Client v0.6.0, `pkg/pathmtu`).

Der Server muss eine **https**-URL sein. Seit v0.7.0 gibt es keine Loopback-UI-API und
kein Start-Token mehr: Fenster und Logik teilen sich einen einzigen Prozess.
