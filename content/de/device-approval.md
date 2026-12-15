---
title: "Gerätefreigabe"
linkTitle: "Gerätefreigabe"
weight: 45
description: "Administratorhandbuch zur Gerätefreigabe: Nur Rechner, die ein Administrator freigegeben hat, in einer offline signierten Liste, dürfen sich anmelden. Die drei Modi, der Ablauf mit claimward-devices, Schlüsselrotation, Sperrung, die Versionsuntergrenze, die Einführung und die Fehlersuche nach Fehlercode."
tags: [sicherheit, server, administration, device-approval]
---

Standardmäßig kann ein Benutzer, der sich beim Identitätsanbieter anmeldet,
jeden beliebigen Rechner registrieren. Mit der **Gerätefreigabe** (*device
approval*) fragt der Server zusätzlich, um welchen *Rechner* es sich handelt,
und registriert nur die Rechner, die ein Administrator freigegeben hat, für die
Identitäten, die der Administrator benannt hat.

Der Rechner weist sich mit einem Schlüssel aus, der ihn nie verlässt (der
**Maschinenschlüssel**, ES256). Der Administrator gibt diesen Schlüssel anhand
seines **Fingerabdrucks** frei, in einer Liste, die **offline signiert** wird,
mit einem Schlüssel, den die Server nie besitzen. Jeder Server prüft die Liste
nur: Ein kompromittierter Server kann keinen Rechner freigeben, weder für sich
noch für den anderen Server.

{{< callout type="warning" >}}
Die Administrationsseiten für ausstehende Anfragen (`/admin/api/devices`,
`/admin/api/devices/pending` und die Seite der Weboberfläche) sind **noch nicht
implementiert**. Heute liest man eine ausstehende Anfrage im Serverprotokoll
oder in der Anfragedatei, die der Client exportiert, und gibt sie mit
`claimward-devices` frei. Der Server hat absichtlich keinen Endpunkt zum
„Freigeben“.
{{< /callout >}}

## Die drei Modi

`DEVICE_APPROVAL` legt den Modus fest. Jeder andere Wert als die drei
folgenden stoppt den Server beim Start.

| Modus | Was der Server tut |
|---|---|
| `off` (Standard) | Nichts. Keine andere `DEVICE_*`-Einstellung wird gelesen |
| `report` | Erfasst ausstehende Anfragen und protokolliert `device approval (report): would refuse` mit `code`, `email` und `machine`, **weist aber niemanden ab**. Ein fehlender Nonce ist kein Fehler |
| `required` | Anmeldung und Heartbeat setzen einen freigegebenen Rechner voraus. Ein Peer, der vor dem Einschalten der Freigabe registriert wurde, hat keinen Maschinenschlüssel und erhält beim nächsten Heartbeat `404 not_enrolled` |

Mit `report` oder `required` sind vier Einstellungen Pflicht:

| Einstellung | Bedeutung |
|---|---|
| `DEVICE_APPROVAL_ORIGIN` | `https://Host[:Port]`, den die Clients benutzen: nur https, ohne Pfad, Query, Fragment oder Benutzer. Der Nachweis ist an diesen Origin plus `/api/v1/enroll` gebunden |
| `DEVICE_LIST_FILE` | die signierte Liste, eine Datei |
| `DEVICE_LIST_KEYS_FILE` | die öffentlichen Schlüssel, die sie signieren dürfen |
| `DEVICE_LIST_AUDIENCE` | die Audience, für die die Liste signiert ist |

Optional:

| Einstellung | Bedeutung | Standard |
|---|---|---|
| `DEVICE_LIST_MIN_VERSION` | die **Versionsuntergrenze**, 0 bis 2^53-1 | `0` |
| `DEVICE_LIST_REFRESH` | wie oft die Liste und die Schlüsseldatei neu gelesen werden, `1s` bis `60s` | `60s` |
| `DEVICE_PENDING_MAX` | im Speicher gehaltene ausstehende Anfragen, 1 bis 100000 | `256` |
| `MAX_PEERS_PER_MACHINE` | Peers, die ein Rechner halten darf, 1 bis 1000 | `5` |
| `MAX_DEVICES_PER_SUBJECT` | Rechner, die eine Identität halten darf | `5` |

Das Discovery-Dokument enthält `device_approval` mit dem Modus und
`alg: ["ES256"]`, sobald der Modus nicht `off` ist; so weiß ein Client, was er
senden muss. Ein Client, der älter ist als der, der den Nachweis implementiert,
erhält im Modus `required` `device_proof_required`.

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

Die Schlüsseldatei hat den Modus `0600`, und `keygen` überschreibt nie eine
vorhandene. Der Befehl gibt die Zeile `ed25519:<base64url>` für die
**Schlüsseldatei** aus, die auf beiden Servern dieselbe ist
(`DEVICE_LIST_KEYS_FILE`): ein Schlüssel pro Zeile, `#`-Kommentare und Leerzeilen
sind erlaubt, höchstens 64 Schlüssel und 64 KiB, keine Duplikate. Die Datei muss
root oder dem Benutzer des Servers gehören, ohne Schreibrecht für Gruppe oder
andere, und sie wird geöffnet, ohne symbolischen Links zu folgen.

Die Schlüsseldatei wird bei jeder Aktualisierung neu gelesen. Ändert sich die
Schlüsselmenge, wird die gehaltene Liste erneut geprüft, und eine Liste, die
nicht mehr verifiziert wird, wird verworfen.

`claimward-devices` ist weder im Container-Image noch in den Deploy-Dateien
enthalten.

## Einen Rechner freigeben

Der Administrator vergleicht den **Fingerabdruck**, der auf dem Rechner selbst
abgelesen wurde, mit dem in der Anfrage und signiert dann. Die Kurzform ist
`CW-XXXXX-XXXXX-XXXXX-XXXXX` (die ersten 100 Bit des Schlüssel-Hashs, in
base32); die Langform ist das SHA-256 des unkomprimierten 65-Byte-Punkts, als
64 Hexadezimalzeichen. Beide werden akzeptiert.

```sh
claimward-devices --list devices.jwt --signing-key signing.key \
  --audience claimward.example.org \
  approve --request laptop.request \
  --subject "https://idp.example.org#4f2a" \
  --fingerprint CW-K7QF2-9XM4T-B3HLA-ZP6RD \
  --label "Alices Laptop"
```

| Befehl | Wirkung |
|---|---|
| `keygen --out <Datei>` | ein neuer Signaturschlüssel und seine Zeile für die Schlüsseldatei |
| `approve` | fügt einen Rechner hinzu. Genau eines von `--request <Datei>` (die vom Client exportierte Anfrage) oder `--key <JWK-Datei>`; genau eines von `--subject issuer#sub` (wiederholbar) oder `--any-user`. Außerdem `--fingerprint` (eine Prüfung, keine Quelle), `--label`, `--protection`, `--exp` (RFC 3339), `--approved-by`, `--validity`, `--replace`, `--reinstate`, `--new` |
| `revoke <Fingerabdruck> --reason <Text>` | sperrt einen Rechner |
| `sign` | erneuert die Liste: gleiche Version und Einträge, späteres `iat` und `exp` |
| `show` | prüft die Liste und gibt ihren Zustand aus (`--keys` prüft sie gegen eine Schlüsseldatei) |

Die persistenten Optionen sind `--list`, `--signing-key`, `--audience` und, für
`show`, `--keys`. Die Listendatei wird atomar ersetzt, unter einer Sperre. Eine
Anfragedatei ist höchstens 8 KiB groß.

Jede Änderung **signiert eine neue Version** der Liste. Eine Liste ist ein
kompaktes JWS ([RFC 7515](https://www.rfc-editor.org/rfc/rfc7515)) mit `typ`
`claimward-devices+jwt` und `alg` `EdDSA`.

### Die Liste auf beide Server kopieren

Das Signieren geschieht offline: **Kopieren Sie die Listendatei auf jeden der
beiden Server** (`DEVICE_LIST_FILE`). Jeder Server übernimmt sie bei seiner
nächsten Aktualisierung; eine Änderung wirkt also überall nach der Zeit zum
Signieren und Kopieren, plus höchstens **60 Sekunden** (`DEVICE_LIST_REFRESH`,
niedriger einstellen, um sie zu verkürzen).

Ein Server akzeptiert eine Liste nur, wenn ihr Paar `(version, iat)` größer oder
gleich dem Paar ist, das er hält.

### Gültigkeit

Eine Liste ist standardmäßig 30 Tage gültig (`--validity`), höchstens 31 Tage.
Der Server protokolliert eine Warnung **7 Tage vor Ablauf**. Führen Sie
`claimward-devices sign` aus und kopieren Sie die Datei rechtzeitig: Eine Liste
nach ihrem `exp` lässt jeden Server mit `503 device_list_unavailable`
antworten. Ein fehlgeschlagenes Neuladen behält die letzte gute Liste bis zu
ihrem eigenen `exp`.

Ein Eintrag kann sein eigenes `--exp` tragen. Ist es überschritten, erhält der
Rechner `device_not_approved` und wird erneut als ausstehend erfasst.

## Sperrung und Versionsuntergrenze

`revoke` signiert eine neue Liste, in der der Rechner als gesperrt markiert ist,
und die Server räumen auf: Bei einer akzeptierten Liste entfernen sie die Peers,
deren Rechner nicht mehr freigegeben ist, und ein gRPC-`Watch` endet mit
`PermissionDenied`. **Die Latenz ist die Zeit zum Signieren und Kopieren, plus
höchstens 60 Sekunden.**

Ein gesperrter Rechner bleibt als Tombstone erhalten. Um ihn wieder
zuzulassen, verlangt `approve` `--reinstate`.

Eine ältere, bereits signierte Liste würde weiterhin verifiziert; eine Änderung,
die **Zugriff entzieht oder einschränkt**, braucht daher auch die
**Versionsuntergrenze**. Das Werkzeug gibt den Wert und die Reihenfolge aus:

```text
DEVICE_LIST_MIN_VERSION=<n>
```

1. Kopieren Sie die neue Liste auf **alle** Server;
2. setzen Sie dann auf jedem `DEVICE_LIST_MIN_VERSION=<n>` und starten Sie ihn
   neu.

Eine Untergrenze über der Version der Datei auf der Platte ergibt
`503 device_list_unavailable` (der Server startet dennoch): Die Reihenfolge
zählt. Eine Untergrenze braucht einen Neustart, und unter OpenBSD entfernt der
Elternprozess beim Neustart des Servers die Peers, die er hinzugefügt hatte:
**Rollen Sie immer nur einen Server auf einmal aus.**

## Den Signaturschlüssel rotieren

1. Fügen Sie den neuen öffentlichen Schlüssel in die Schlüsseldatei **beider**
   Server ein (der alte bleibt);
2. signieren Sie die Liste mit dem neuen Schlüssel und kopieren Sie sie;
3. entfernen Sie den alten Schlüssel aus den Schlüsseldateien.

Ist der Signaturschlüssel **kompromittiert**, kehren Sie die Reihenfolge um:
Entfernen Sie ihn zuerst aus beiden Schlüsseldateien (die Server verwerfen die
Liste und sperren sich fail-closed), und signieren Sie dann mit einem anderen
Schlüssel.

Der **Maschinenschlüssel rotiert nie**. Ein neuer Schlüssel ist ein neuer
Fingerabdruck und braucht eine neue Freigabe; ein neu installierter Rechner ist
ein neuer Rechner.

## Die Einführung

1. **`off`** (der Standard): Rollen Sie die Version mit Gerätefreigabe aus. Nichts
   ändert sich.
2. **`report`**: Setzen Sie die vier Pflichteinstellungen. Benutzer melden sich
   wie zuvor an, der Server protokolliert `would refuse` und erfasst die
   ausstehenden Rechner. Geben Sie sie mit `claimward-devices` frei und kopieren
   Sie die Liste. Beobachten Sie das Protokoll, bis kein `would refuse` mehr für
   einen Rechner übrig ist, der funktionieren soll.
3. **`required`**: Wechseln Sie den Modus, einen Server nach dem anderen. Peers,
   die früher ohne Maschinenschlüssel registriert wurden, erhalten
   `404 not_enrolled` und melden sich neu an.

Ausstehende Einträge laufen nach 7 Tagen ab und gehen bei einem Neustart
verloren. Der Speicher fasst `DEVICE_PENDING_MAX` Einträge: Ist er voll, werden
zuerst Einträge verdrängt, die älter als eine Stunde sind, und eine Anfrage, die
keinen Platz findet, erhält `429 too_many_pending`.

## Fail-closed

Im Modus `required` ergibt eine Liste, die **fehlt, abgelaufen oder ungültig
ist oder unter der Untergrenze liegt**, `503 device_list_unavailable`: Niemand
Neues meldet sich an und niemand sendet Heartbeats, aber der Server **startet**
trotzdem, damit die Liste repariert werden kann. Eine Liste, die nicht neu
geladen werden kann, bleibt bis zu ihrem eigenen `exp` erhalten. Eine verpasste
Signatur sperrt daher **beide** Server für neue Anmeldungen, sobald die Liste
abläuft.

## Fehlersuche nach Fehlercode

| Status | Code | Bedeutung und Abhilfe |
|---|---|---|
| 401 | `use_device_nonce` | Der Client hat keinen Nonce. Er versucht es einmal erneut mit dem Header `Claimward-Device-Nonce` (120 s gültig). Betrifft nur Clients; eine Schleife deutet auf ein Uhr- oder Proxy-Problem |
| 403 | `device_proof_required` | Ein alter Client hat kein `Claimward-Device-Proof` gesendet. Aktualisieren Sie den Client |
| 403 | `invalid_device_proof` | Der Nachweis lässt sich nicht verifizieren: falscher Origin (prüfen Sie `DEVICE_APPROVAL_ORIGIN` und jeden Proxy), veralteter Nonce, beschädigte Anfrage |
| 403 | `device_not_approved` | Der Rechner steht nicht in der Liste, oder sein Eintrag ist abgelaufen. Er wird als ausstehend erfasst: Geben Sie ihn frei |
| 403 | `device_revoked` | Der Rechner wurde gesperrt. `approve --reinstate`, nachdem Sie den Grund geprüft haben |
| 403 | `device_not_for_identity` | Der Rechner ist freigegeben, aber nicht für diesen Benutzer. Fügen Sie das `--subject` hinzu oder verwenden Sie `--any-user` |
| 403 | `device_protection_mismatch` | Der vom Rechner angegebene Schlüsselschutz ist nicht der freigegebene (`--protection`) |
| 429 | `too_many_pending` | Der Speicher für ausstehende Anfragen ist voll. Geben Sie frei oder warten Sie, oder erhöhen Sie `DEVICE_PENDING_MAX` |
| 429 | `too_many_devices` | Eine Obergrenze ist erreicht: `MAX_DEVICES_PER_SUBJECT` für die Identität oder `MAX_PEERS_PER_MACHINE` für den Rechner. Ein Code für beide |
| 503 | `device_list_unavailable` | Die Liste fehlt, ist abgelaufen, ungültig oder liegt unter `DEVICE_LIST_MIN_VERSION`. Führen Sie `claimward-devices show --keys <Schlüsseldatei>` aus, signieren Sie neu und kopieren Sie |

Im Modus `report` weist keiner dieser Fälle jemanden ab: Sie erscheinen im
Protokoll als `would refuse`.

## Sicherheitshinweise

- **Die Freigabe bescheinigt einen Rechner, nicht seine Software.** Es gibt
  keine Attestierung. Der Vertrauensanker ist der Administrator, der den
  Fingerabdruck vergleicht, den er **am Rechner selbst abgelesen** hat, über
  einen Kanal, den der Antragsteller nicht kontrolliert. Geben Sie nie einen
  Fingerabdruck frei, den der Benutzer in einer Nachricht geschickt hat.
- Ein **Software-Schlüssel** (`protection: software`) kann von root auf diesem
  Rechner kopiert werden. Der Wert `protection` wird **vom Client angegeben**:
  Er ist eine Konsistenzprüfung, keine Sicherheitsgrenze.
- Der WireGuard-Schlüssel eines Rechners bleibt kopierbar, bis die geplante
  Client-Änderung ihn an den Maschinenschlüssel bindet.
- Ein Server hält **keinen Signaturschlüssel**. Ein kompromittierter
  Signaturschlüssel kann jedoch eine Liste für höchstens 31 Tage einschleusen:
  Schützen Sie ihn als Wurzel des Systems, offline, und rotieren Sie ihn wie
  oben beschrieben.
- Ein **verlorener Rechner**: Sperren Sie ihn **und** beenden Sie die Sitzungen
  des Benutzers beim Identitätsanbieter.
- Fingerabdrücke und Subjects sind die einzigen Kennungen in der Liste; sie
  enthält kein Geheimnis, benennt aber, wer sich verbinden darf.

Das Design und sein Bedrohungsmodell stehen in
[`docs/design/device-approval.md`](https://github.com/claimward/claimward-vpn-server/blob/main/docs/design/device-approval.md)
im Server-Repository, die Einstellungen in dessen README. Für die andere Hälfte
des Vertrauens siehe [Server-Freigabe]({{< relref "/server-approval.md" >}}),
die Entscheidung des Clients über einen Server. Siehe auch
[Betrieb]({{< relref "/operations.md" >}}).
