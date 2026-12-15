---
title: "Gerätegenehmigung"
linkTitle: "Gerätegenehmigung"
weight: 45
description: "Administratorhandbuch zur Gerätegenehmigung: Nur Rechner, die ein Administrator genehmigt hat, in einer offline signierten Liste, dürfen sich registrieren. Die drei Modi, der Ablauf mit claimward-devices, Schlüsselrotation, Widerruf, die Mindestversion, die Einführung und die Fehlersuche nach Fehlercode."
tags: [sicherheit, server, administration, device-approval]
---

Standardmäßig kann ein Benutzer, der sich beim Identitätsanbieter anmeldet,
jeden beliebigen Rechner registrieren. Mit der **Gerätegenehmigung** (*device
approval*) fragt der Server zusätzlich, um welchen *Rechner* es sich handelt,
und registriert nur die Rechner, die ein Administrator genehmigt hat, für die
Identitäten, die der Administrator benannt hat.

Der Rechner weist sich mit einem Schlüssel aus, der ihn nie verlässt (dem
**Rechnerschlüssel**, ES256). Der Administrator genehmigt diesen Schlüssel über
seinen **Fingerabdruck**, in einer **offline signierten** Liste, deren
Signaturschlüssel die Server nie besitzen. Jeder Server prüft die Liste nur: Ein
kompromittierter Server kann keinen Rechner genehmigen, weder für sich selbst
noch für den anderen Server.

{{< callout type="warning" >}}
**Noch nicht durchgängig nutzbar.** Die Durchsetzung braucht einen Client, der
den Nachweis (`Claimward-Device-Proof`) sendet und eine Genehmigungsanfrage
exportiert. Kein veröffentlichter claimward-vpn-client tut das bisher (v0.13.0
enthält nur die Nachweisbibliothek und die Schlüsselschnittstelle). Solange
keiner erscheint, lassen Sie `DEVICE_APPROVAL=off`: Im Modus `required` bekäme
jeder Benutzer `403 device_proof_required`, und im Modus `report` wird kein
Fingerabdruck zum Genehmigen aufgezeichnet.
{{< /callout >}}

{{< callout type="warning" >}}
Die Administratorseiten für ausstehende Anfragen (`/admin/api/devices`,
`/admin/api/devices/pending` und die Seite der Web-Oberfläche) sind **noch nicht
implementiert**. Heute liest man eine ausstehende Anfrage im Serverprotokoll
oder in der Anfragedatei, die der Client exportiert, und genehmigt sie mit
`claimward-devices`. Der Server hat absichtlich keinen Endpunkt zum
„Genehmigen“.
{{< /callout >}}

## Die drei Modi

`DEVICE_APPROVAL` legt den Modus fest. Jeder andere Wert als die drei folgenden
stoppt den Server beim Start.

| Modus | Was der Server tut |
|---|---|
| `off` (Standard) | Nichts. Keine andere `DEVICE_*`-Einstellung wird gelesen |
| `report` | Protokolliert `device approval (report): would refuse` mit `code`, `email` und `machine`, **verweigert aber niemanden**. Nur unbekannte Rechner, solche mit abgelaufenem Eintrag oder ohne Liste werden zusätzlich als ausstehend aufgezeichnet; die übrigen Ablehnungen (widerrufen, falsche Identität, abweichender Schutz, kein Nachweis, keine Nonce) werden nur protokolliert |
| `required` | Registrierung und Heartbeat verlangen einen genehmigten Rechner. Ein Peer, der vor dem Einschalten der Genehmigung registriert wurde, hat keinen Rechnerschlüssel und erhält bei seinem nächsten Heartbeat `404 not_enrolled` |

Im Modus `report` ist eine Anfrage ohne Nonce kein Fehler: Sie wird als `would
refuse use_device_nonce` protokolliert und zugelassen, aber **kein Rechner wird
aufgezeichnet**. Ein Rechner erscheint daher erst bei seiner nächsten
Registrierung, die eine Nonce trägt, als ausstehend. Schließen Sie aus einer
leeren Liste nicht, dass nichts zu genehmigen ist.

Mit `report` oder `required` sind vier Einstellungen Pflicht:

| Einstellung | Bedeutung |
|---|---|
| `DEVICE_APPROVAL_ORIGIN` | `https://host[:port]`, den die Clients verwenden: nur https, kein Pfad, keine Query, kein Fragment, kein Benutzer. Der Nachweis ist an diese Origin plus `/api/v1/enroll` gebunden |
| `DEVICE_LIST_FILE` | die signierte Liste, eine Datei |
| `DEVICE_LIST_KEYS_FILE` | die öffentlichen Schlüssel, die sie signieren dürfen |
| `DEVICE_LIST_AUDIENCE` | die Audience, für die die Liste signiert ist |

Optional:

| Einstellung | Bedeutung | Standard |
|---|---|---|
| `DEVICE_LIST_MIN_VERSION` | die **Mindestversion**, 0 bis 2^53-1 | `0` |
| `DEVICE_LIST_REFRESH` | wie oft Liste und Schlüsseldatei neu gelesen werden, `1s` bis `60s` | `60s` |
| `DEVICE_PENDING_MAX` | im Speicher gehaltene ausstehende Anfragen, 1 bis 100000 | `256` |
| `MAX_PEERS_PER_MACHINE` | Peers, die ein Rechner halten darf, 1 bis 1000 | `5` |
| `MAX_DEVICES_PER_SUBJECT` | registrierte Peers (WireGuard-Schlüssel), die eine Identität halten darf; derselbe Wert begrenzt auch die ausstehenden Einträge einer Identität. Gilt in jedem Modus | `5` |

Das Discovery-Dokument enthält `device_approval` mit dem Modus und
`alg: ["ES256"]`, sobald der Modus nicht `off` ist, damit ein Client weiß, was
er senden muss. Ein Client, der älter ist als der, der den Nachweis
implementiert, erhält im Modus `required` `device_proof_required`.

{{< callout type="warning" >}}
Der Nachweis ist an `DEVICE_APPROVAL_ORIGIN` gebunden. Ein Reverse-Proxy, der
Host oder Pfad umschreibt, wird **nicht unterstützt**.
{{< /callout >}}

## Der Signaturschlüssel und die Schlüsseldatei

Erzeugen Sie den Signaturschlüssel **einmal, offline**, auf einem Rechner, der
kein Server ist:

```sh
go build ./cmd/claimward-devices
claimward-devices keygen --out signing.key
```

Die Schlüsseldatei hat den Modus `0600`, und `keygen` überschreibt nie eine.
Es gibt die Zeile `ed25519:<base64url>` für die **Schlüsseldatei** aus, die auf
beiden Servern dieselbe ist (`DEVICE_LIST_KEYS_FILE`): ein Schlüssel pro Zeile,
`#`-Kommentare und Leerzeilen erlaubt, höchstens 64 Schlüssel und 64 KiB, keine
Duplikate. Die Datei muss **root gehören** und darf für Gruppe und andere nicht
beschreibbar sein, damit der Benutzer des Servers keinen eigenen Schlüssel
hinzufügen kann; jeder andere Eigentümer wird abgelehnt, und die Liste wird nie
aktuell. Sie wird geöffnet, ohne symbolischen Links zu folgen.

Die Schlüsseldatei wird bei jeder Aktualisierung neu gelesen. Ändert sich die
Schlüsselmenge, wird die gehaltene Liste erneut geprüft, und eine Liste, die
nicht mehr verifiziert, wird verworfen. Eine Schlüsseldatei **ohne Schlüssel**
ist ein Fehler: Die Server protokollieren ihn und behalten die bisherigen
Schlüssel.

`claimward-devices` ist weder im Container-Image noch in den Deploy-Dateien
enthalten.

## Einen Rechner genehmigen

Der Administrator vergleicht den **Fingerabdruck**, der am Rechner selbst
abgelesen wird, mit dem der Anfrage und signiert dann. Die Kurzform ist
`CW-XXXXX-XXXXX-XXXXX-XXXXX` (die ersten 100 Bit des SHA-256-Hashs des
Schlüssels, in Base32: Buchstaben A-Z und Ziffern 2-7); die Langform ist der
SHA-256-Hash des unkomprimierten 65-Byte-Punkts als 64 Hexzeichen. Beide werden
akzeptiert; die Kurzform darf ihre Bindestriche verlieren, behält aber das
Präfix `CW`.

Die **erste** Genehmigung legt die Liste an und braucht daher `--new` (die Datei
darf nicht existieren); jede weitere lässt es weg:

```sh
claimward-devices --list devices.jwt --signing-key signing.key \
  --audience claimward.example.org \
  approve --new --request laptop.request \
  --subject "https://idp.example.org#4f2a" \
  --fingerprint CW-K7QF2-5XM4T-B3HLA-ZP6RD \
  --label "Alices Laptop"
```

Ein Subject ist das `issuer#sub` der Identität. Die Protokollzeile enthält es
nicht: Fragen Sie den Benutzer oder lesen Sie es beim Identitätsanbieter ab.

| Befehl | Wirkung |
|---|---|
| `keygen --out <Datei>` | ein neuer Signaturschlüssel und seine Zeile für die Schlüsseldatei |
| `approve` | fügt einen Rechner hinzu. Genau eines von `--request <Datei>` (die vom Client exportierte Anfrage) oder `--key <jwk-Datei>`; genau eines von `--subject issuer#sub` (wiederholbar) oder `--any-user`. Außerdem `--fingerprint` (eine Prüfung, keine Quelle), `--label`, `--protection` (Pflicht mit `--key`), `--exp` (RFC 3339), `--approved-by`, `--validity`, `--replace`, `--reinstate`, `--new` |
| `revoke <Fingerabdruck> --reason <Text>` | widerruft einen Rechner |
| `sign` | erneuert die Liste: gleiche Version und Einträge, späteres `iat` und `exp` |
| `show` | prüft die Liste und gibt ihren Zustand aus. Braucht `--list` und `--audience`; `--keys` prüft sie gegen eine Schlüsseldatei |

Die dauerhaften Optionen sind `--list`, `--signing-key`, `--audience` und
`--keys`. Nach einem Wechsel des Signaturschlüssels brauchen `approve`, `revoke`
und `sign` ebenfalls `--keys` (eine Datei im Besitz von root mit altem und neuem
Schlüssel), sonst verifiziert die gehaltene Liste nicht. Die Listendatei wird
atomar ersetzt, unter einer Sperre. Eine Anfragedatei ist höchstens 8 KiB groß.

Jede Änderung **signiert eine neue Version** der Liste. Eine Liste ist ein
kompaktes JWS ([RFC 7515](https://www.rfc-editor.org/rfc/rfc7515)), `typ`
`claimward-devices+jwt`, `alg` `EdDSA`.

### Die Liste auf beide Server kopieren

Das Signieren geschieht offline: **Kopieren Sie die Listendatei auf jeden der
beiden Server** (`DEVICE_LIST_FILE`), unter einem vorläufigen Namen und dann
umbenannt. Jeder Server übernimmt sie bei seiner nächsten Aktualisierung; eine
Änderung wirkt also überall nach der Zeit zum Signieren und Kopieren, plus
höchstens **60 Sekunden** (`DEVICE_LIST_REFRESH`, niedriger setzen, um sie zu
verkürzen).

Ein Server akzeptiert eine Liste nur, wenn ihr Paar `(version, iat)` größer oder
gleich dem gehaltenen ist.

### Gültigkeit

Eine Liste ist standardmäßig 30 Tage gültig (`--validity`), höchstens 31 Tage.
Der Server protokolliert eine Warnung **7 Tage vor Ablauf**. Führen Sie
`claimward-devices sign` aus und kopieren Sie die Datei rechtzeitig: Nach ihrem
`exp` verweigert jeder Server alles (siehe unten). Ein fehlgeschlagenes
Neuladen behält die letzte gute Liste bis zu ihrem eigenen `exp`.

Ein Eintrag kann sein eigenes `--exp` tragen. Ist es überschritten, erhält der
Rechner `device_not_approved` und wird wieder als ausstehend aufgezeichnet.

## Widerruf und Mindestversion

`revoke` signiert eine neue Liste, in der der Rechner als widerrufen markiert
ist, und die Server räumen auf: Bei einer akzeptierten Liste entfernen sie die
Peers, deren Rechner nicht mehr genehmigt ist, und ein gRPC-`Watch` endet mit
`PermissionDenied`. **Die Verzögerung ist die Zeit zum Signieren und Kopieren,
plus höchstens 60 Sekunden.**

Ein widerrufener Rechner bleibt als Widerrufsmarke erhalten. Um ihn
zurückzuholen, braucht `approve` `--reinstate`.

Eine ältere, bereits signierte Liste würde weiterhin verifizieren; eine
Änderung, die **Zugriff entzieht oder einschränkt**, braucht daher auch die
**Mindestversion**. Das Werkzeug gibt den Wert und die einzuhaltende
Reihenfolge aus:

```text
DEVICE_LIST_MIN_VERSION=<n>
```

1. kopieren Sie die neue Liste auf **jeden** Server;
2. setzen Sie dann auf jedem `DEVICE_LIST_MIN_VERSION=<n>` und starten Sie neu.

Eine Mindestversion über der Version der Datei auf der Platte lässt den Server
alles verweigern (der Server startet trotzdem): Die Reihenfolge zählt. Eine
Mindestversion braucht einen Neustart, und unter OpenBSD entfernt der
Elternprozess die von ihm hinzugefügten Peers, wenn der Server neu startet:
**Stellen Sie jeweils einen Server um**.

## Den Signaturschlüssel rotieren

Routinerotation:

1. fügen Sie den neuen öffentlichen Schlüssel zur Schlüsseldatei **beider**
   Server hinzu (der alte bleibt);
2. signieren Sie die Liste mit dem neuen Schlüssel, mit `sign --signing-key
   new.key --keys <eine Datei im Besitz von root mit beiden Schlüsseln>`, und
   kopieren Sie sie;
3. entfernen Sie den alten Schlüssel aus den Schlüsseldateien.

Ist der Signaturschlüssel **kompromittiert**, löschen Sie ihn nie einfach: Eine
Schlüsseldatei ohne Schlüssel wird ignoriert, und die Server würden dem
gestohlenen Schlüssel weiter vertrauen. Stattdessen:

1. bereiten Sie eine Schlüsseldatei vor, die den neuen Schlüssel enthält und
   **nicht** den gestohlenen, sowie die vom neuen Schlüssel signierte Liste
   (signieren Sie mit `--keys` auf eine lokale Datei im Besitz von root mit
   beiden Schlüsseln, damit die gehaltene Liste noch verifiziert);
2. legen Sie Schlüsseldatei und Liste im selben Augenblick auf beide Server: Ein
   Neuladen tauscht beides.

Bis die neue Liste eintrifft, verweigern die Server alles (siehe unten), und
jeder Tunnel bricht bei seinem nächsten Heartbeat ab: Halten Sie die Dateien
bereit, bevor Sie beginnen.

Der **Rechnerschlüssel rotiert nie**. Ein neuer Schlüssel ist ein neuer
Fingerabdruck und braucht eine neue Genehmigung; ein neu installierter Rechner
ist ein neuer Rechner.

## Die Einführung

1. **`off`** (Standard): Spielen Sie die Version mit Gerätegenehmigung ein,
   erzeugen Sie den Signaturschlüssel und die erste Liste und kopieren Sie Liste
   und Schlüsseldatei auf **jeden** Server. Nichts ändert sich. Gehen Sie nicht
   weiter, bevor ein veröffentlichter Client Nachweise sendet.
2. **`report`**: Setzen Sie die vier Pflichteinstellungen. Die Benutzer
   registrieren sich wie zuvor, und der Server protokolliert `would refuse` und
   zeichnet die ausstehenden Rechner auf. Genehmigen Sie sie mit
   `claimward-devices` und kopieren Sie die Liste. Beobachten Sie das Protokoll,
   bis kein `would refuse` mehr für einen Rechner bleibt, der funktionieren
   sollte.
3. **`required`**: Wechseln Sie den Modus, einen Server nach dem anderen. Peers,
   die früher ohne Rechnerschlüssel registriert wurden, erhalten `404
   not_enrolled` und registrieren sich neu.

Ausstehende Einträge verfallen nach 7 Tagen (ab dem letzten Versuch gezählt) und
gehen bei einem Neustart verloren. Die Warteschlange fasst `DEVICE_PENDING_MAX`
Einträge: Ist sie voll, wird der eine älteste Eintrag verdrängt, der älter als
eine Stunde ist, und eine Anfrage, die keinen Platz findet, erhält `429
too_many_pending`.

## Alles verweigern bei fehlender Liste

Im Modus `required` ergibt eine **fehlende, abgelaufene, ungültige oder unter
der Mindestversion liegende** Liste `503 device_list_unavailable` für neue
Registrierungen, **und jeder bestehende Tunnel wird getrennt**: Bei seinem
nächsten Heartbeat erhält jeder Peer `404 not_enrolled` und wird entfernt, sein
Routen-Stream endet, und er kann sich erst wieder registrieren, wenn eine
aktuelle Liste eintrifft. Der Server **startet** trotzdem, damit die Liste
repariert werden kann. Eine Liste, die nicht neu geladen werden kann, wird bis
zu ihrem eigenen `exp` behalten. Eine versäumte Signatur legt daher **beide**
Server für **alle Benutzer** lahm, bestehende Tunnel eingeschlossen, sobald die
Liste abläuft.

## Fehlersuche nach Fehlercode

| Status | Code | Bedeutung und Abhilfe |
|---|---|---|
| 401 | `use_device_nonce` | Dem Nachweis fehlt die Nonce, oder sie ist veraltet oder unbekannt (120 s gültig). Der Client versucht es einmal mit dem Header `Claimward-Device-Nonce` erneut. Nur Clients sehen ihn; eine Schleife deutet auf ein Uhr- oder Proxy-Problem |
| 403 | `device_proof_required` | Ein alter Client hat kein `Claimward-Device-Proof` gesendet. Aktualisieren Sie den Client |
| 403 | `invalid_device_proof` | Der Nachweis verifiziert nicht: falsche Origin (prüfen Sie `DEVICE_APPROVAL_ORIGIN` und jeden Proxy), falsche Methode, URL, WireGuard-Schlüssel, Token oder Zeit, beschädigte Anfrage |
| 403 | `device_not_approved` | Der Rechner steht nicht in der Liste, oder sein Eintrag ist abgelaufen. Er wird als ausstehend aufgezeichnet: genehmigen Sie ihn |
| 403 | `device_revoked` | Der Rechner wurde widerrufen. `approve --reinstate`, nachdem Sie den Grund geprüft haben |
| 403 | `device_not_for_identity` | Der Rechner ist genehmigt, aber nicht für diesen Benutzer. Fügen Sie das `--subject` hinzu oder verwenden Sie `--any-user` |
| 403 | `device_protection_mismatch` | Der Schlüsselschutz, den der Rechner angibt, ist nicht der genehmigte (`--protection`) |
| 429 | `too_many_pending` | Die Warteschlange ist voll, oder eine Identität hat ihre Obergrenze für ausstehende Einträge erreicht (`MAX_DEVICES_PER_SUBJECT`). Genehmigen oder warten; `DEVICE_PENDING_MAX` zu erhöhen hilft nur im ersten Fall |
| 429 | `too_many_devices` | Eine Obergrenze ist erreicht: `MAX_DEVICES_PER_SUBJECT` für die Identität oder `MAX_PEERS_PER_MACHINE` für den Rechner. Ein Code für beide |
| 503 | `device_list_unavailable` | Die Liste fehlt, ist abgelaufen, ungültig oder liegt unter `DEVICE_LIST_MIN_VERSION`. Führen Sie `claimward-devices --list <Liste> --audience <Audience> show --keys <Schlüsseldatei>` aus, signieren Sie dann neu und kopieren Sie |

Im Modus `report` verweigert keiner dieser Fälle jemanden: Sie erscheinen im
Protokoll als `would refuse`.

## Sicherheitshinweise

- **Die Genehmigung beglaubigt einen Rechner, nicht seine Software.** Es gibt
  keine Attestierung. Der Vertrauensanker ist der Administrator, der den
  Fingerabdruck **am Rechner selbst abliest** und vergleicht, über einen Kanal,
  den der Antragsteller nicht kontrolliert. Genehmigen Sie nie einen
  Fingerabdruck, den der Benutzer in einer Nachricht schickt.
- Ein **Software-Schlüssel** (`protection: software`) kann von root auf diesem
  Rechner kopiert werden. Der Wert `protection` wird **vom Client angegeben**:
  Er ist eine Konsistenzprüfung, keine Sicherheitsgrenze.
- Der WireGuard-Schlüssel eines Rechners bleibt kopierbar, bis die geplante
  Client-Änderung ihn an den Rechnerschlüssel bindet.
- Ein Server besitzt **keinen Signaturschlüssel**, und die Schlüsseldatei gehört
  root, damit ein kompromittierter Server keinen hinzufügen kann. Ein
  kompromittierter Signaturschlüssel kann dagegen eine Liste für höchstens 31
  Tage einschleusen: Schützen Sie ihn als Wurzel des Systems, offline, und
  rotieren Sie ihn wie oben.
- Ein **verlorener Rechner**: Widerrufen Sie ihn **und** beenden Sie die
  Sitzungen des Benutzers beim Identitätsanbieter.
- Fingerabdrücke und Subjects sind die einzigen Kennungen in der Liste; sie
  enthält kein Geheimnis, benennt aber, wer sich verbinden darf.

Der Entwurf und sein Bedrohungsmodell stehen in
[`docs/design/device-approval.md`](https://github.com/claimward/claimward-vpn-server/blob/main/docs/design/device-approval.md)
im Repository des Servers, die Einstellungen in seiner README. Zur anderen Hälfte
des Vertrauens siehe [Server-Genehmigung]({{< relref "/server-approval.md" >}}),
die Entscheidung des Clients über einen Server. Siehe auch
[Betrieb]({{< relref "/operations.md" >}}).
