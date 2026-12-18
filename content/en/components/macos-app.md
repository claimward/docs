---
title: "macOS app"
linkTitle: "macOS app"
weight: 4
description: "claimward-vpn-app-osx: a native Go app (one window and a menu-bar status item, drawn by go-widgets with the system's own text fields and pop-up buttons), with a root LaunchDaemon helper."
tags: [macos, app, helper, go-widgets]
---

[`claimward-vpn-app-osx`](https://github.com/claimward/claimward-vpn-app-osx)
**v0.13.3** is a native app written in Go: one window and a menu-bar status
item, drawn by [go-widgets](https://github.com/go-widgets), with the system's
own `NSTextField` and `NSPopUpButton` for the inputs. There is no webview, no
local web server and no JavaScript (before v0.7.0 the window was a Svelte page
in a webview). Its logic (sign-in, tenant choice, connect) and its helper are
the shared [`pkg/appcore` and `pkg/helper`]({{< relref "/components/client.md" >}});
the view model is `pkg/appvm`, the same one the Linux and Windows apps use.

## Design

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

The app is one unprivileged process that owns all state. The text input (the
server URL) is the system's text field, with its input method and spell
checking; the provider and tenant choices are pop-up buttons. The
[helper]({{< relref "/components/helper.md" >}}) enrolls with the server and
owns the tunnel. Closing the window hides it: the app keeps running in the
status item and quits through its **Quit** item. Clicking the app's Dock icon
shows the hidden window again.

The window opens at 800 x 480 points (the size of WireGuard's macOS manager).
The **Servers** sidebar on the left lists the servers, each with its logo (a
neutral mark when it has none), its name and its state; **+**, **−** and a gear
are under the list. Several servers may be connected at once, and each row shows
its own state.

The detail panel on the right is a key/value table with section titles, in the
manner of WireGuard's tunnel panel. It hides every empty field except **Status**
and refreshes every second. **Server** holds the name and logo, the URL, the
identity provider and the signed-in identity, the tenant, whether the server is
*exclusive*, and whether the helper has approved it. **Status** has an icon and
the **Connect** / **Disconnect** buttons. **Interface** holds the status, the address, the DNS servers, the MTU and the lease
expiry in relative time. **Peer** holds the endpoint, the allowed IPs, the latest
handshake as "12 s ago" and the transfer as "3.50 MiB received, 900 B sent"
(needs client v0.12.0); each section is hidden while it is empty. **Edit** is at
the bottom right. When the server lists several identity providers, sign-in
shows one button per provider.

Every button carries a Tabler icon
([go-widgets/tabler-icons](https://github.com/go-widgets), MIT), and the
servers' logos are drawn by the toolkit's SVG logo widget. Unlike WireGuard's
rows, which truncate, any text wider than its box **wraps**: URLs, identities,
routes, refusal reasons and the connection log. Rows grow to hold their lines,
and the detail panel scrolls when it is taller than the 800 x 480 window, so
nothing is clipped.

**+** opens a window of its own with only a URL field. **Next** asks the server
for its public discovery document and previews its name, logo, providers and
whether it is exclusive; the person confirms before the server is added, and a
server that does not answer as a Claimward server is told in plain words. The
gear (or **Edit**) opens the same window on the selected server, prefilled, and
can change its identity provider; it is disabled, with the reason in its
accessible label, while no server is selected. This **Server** window opens as
tall as the card it shows and follows the card, so there is no empty band under
the buttons; a banner with the Claimward mark titles it "Add a server", or
"Edit server" when editing.

**Connect** on a server the helper has not approved asks macOS for an
administrator's authorization, naming the server's host, then approves the
server and connects (see [server approval]({{< relref "/components/helper.md" >}})).
A refusal is shown as such. **−** offers to revoke the approval with the
removal. An *exclusive* server, or a connection that blocks the others, disables
**Connect** and says why, for instance "Alpha is connected and exclusive".

## Build

With [go-task](https://taskfile.dev):

```sh
task config:init                                   # a starter config.json (local Dex)
task install-helper SERVER=https://vpn.example.org # build and install the helper (sudo)
task start:bundle                                  # build Claimward.app and open it
```

Run the bundle rather than the bare binary: notifications are refused to a
process that is not in an app bundle, so from a bare binary a dropped tunnel
only reaches the log. By hand (no Node toolchain any more):

```sh
CGO_ENABLED=1 go build -o bin/claimward-app    ./cmd/claimward-app
CGO_ENABLED=0 go build -o bin/claimward-helper ./cmd/claimward-helper
```

## Configure

Nothing has to be written by hand: **+** adds a server by its URL. The app keeps
the list in `~/Library/Application Support/Claimward/config.json` (app v0.10.0
and later, client v0.11.0; the format is described on the client page):

```json
{
  "version": 2,
  "servers": [
    {"url": "https://vpn.example.com"}
  ]
}
```

Only the server URL is configured; the providers come from the server. With
GitHub and go-authn, clicking **Connect** shows a code to enter at the displayed
page; with OIDC the browser opens the provider's sign-in page. Older builds
(client v0.9.0 and earlier) read `server_url`, `provider`, `github_client_id`,
`oidc_issuer` and `oidc_client_id` instead; a file in that format is migrated
once, on first start, and its session is adopted by the matching server.

## Install with the graphical installer {#installer}

`Claimward-Installer.dmg` is attached to the v0.13.3 release
([download v0.13.3](https://github.com/claimward/claimward-vpn-app-osx/releases/download/v0.13.3/Claimward-Installer.dmg)).
Since v0.13.2, CI builds it on release, stamps it (commit, clean worktree, DMG
SHA-256) and verifies the stamp before attaching it; v0.13.0 and v0.13.1
had it attached by hand. v0.13.3 hardens the build-time worktree cleanliness check: it
now decides "clean" from file content, not from cached stat data, and runs no
filter, hook or fsmonitor defined in the repository configuration. The
DMG holds `Claimward.app` and `Claimward Installer.app`, which walks through
Introduction, Destination, Install and Summary, like the system Installer.

1. **Verify the download.** The DMG is **not signed with a Developer ID and not
   notarized** (internal use), so nothing but you authenticates it. Run
   `shasum -a 256 ~/Downloads/Claimward-Installer.dmg`: the result must equal
   the digest GitHub shows for the file on the release page, which for v0.13.3
   is `7cd9b17d74ed11a75aa5c59193dfeb95f15913067bc3f2c14c18d3551ae260ca`.
2. **Open the DMG, then open `Claimward Installer`.** macOS blocks the first
   launch. Try to open it once, then go to System Settings > Privacy &
   Security > Security and click **Open Anyway** (Apple says the button stays
   available for about an hour after the attempt; macOS then asks for your
   login password). Do this only for a file whose digest matched. Do not
   disable Gatekeeper. Apple's own steps are in
   [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac).
3. **Destination:** `/Applications` (the default, for all users),
   `~/Applications` (offered only if it already exists), or any other folder
   whose full path you type (it must already exist, and no part of its path may
   be a symbolic link).
4. **Install** asks for administrator approval (the system dialog, with Touch ID
   or your password). For `/Applications` the privileged step copies
   `Claimward.app` and installs the helper. For any other folder the app is
   copied first, without privileges, and only then does the approval install
   the helper: if you cancel the dialog, or the helper is refused, the app
   stays in that folder and the helper is not installed. Success is reported
   only once the helper answers on its socket. Whatever the destination, the
   helper itself always goes to `/Library/PrivilegedHelperTools/claimward-helper`
   (`root:wheel`), never to a folder a user can write. Running the installer
   again upgrades in place.

**What the installer trusts.** A SHA-256 of the helper is baked into the
installer when it is built; the one of `helper.json` is baked in only when the
build sets `SERVERS=`. As root, the installer copies the pinned files into a
folder only root can enter, hashes that copy and installs from that copy only.
A helper that does not match its digest is **refused with an error and the
helper is not installed**; so is a missing `helper.json` when its digest is
pinned. The app bundle itself is not pinned, and an existing `helper.json` is
kept on upgrade. This pin protects the helper against a swapped file inside the
bundle; it does **not** authenticate the download. An installer swapped before
you launch it carries its own digest and cannot be detected, which is why the
digest check above matters.

**Uninstall.** Reopen the installer and choose **Uninstall from this
destination**: it removes the helper, the LaunchDaemon, the socket and the
app of that destination (for a folder of your own, only that folder's
`Claimward.app`; `/Applications` is never touched). To remove the helper alone
by hand, run `sudo ./scripts/uninstall-helper.sh` from the repository: it
unloads the daemon and deletes the plist, the helper binary and the socket
directory. Both ways leave two files behind: the approved servers in
`/Library/Application Support/Claimward/helper.json` and the log
`/var/log/claimward-helper.log`. Delete them with `sudo rm` if you want them
gone.

## Install the helper and run

```sh
sudo ./scripts/install-helper.sh https://vpn.example.org   # more servers may follow
open dist/Claimward.app                                    # then click Connect
```

The installer copies the helper to `/Library/PrivilegedHelperTools/`, writes
`/Library/Application Support/Claimward/helper.json` (root's, mode `0644`)
with the servers given, and loads the LaunchDaemon `com.claimward.helper`.
The helper's socket is `/var/db/claimward-helper/helper.sock`, `0660`,
`root:admin`; it logs to `/var/log/claimward-helper.log`.
`sudo ./scripts/uninstall-helper.sh` removes it.

## Tenants

A person in several tenants chooses one in the detail panel's **Tenant** pop-up,
which lists them once the server has offered them; **Refresh** asks again. The
choice holds for the session; a new sign-in forgets it. A **Connect** from the
menu bar that the server refuses for want of a choice opens the window.

## Release

`.github/workflows/release.yml` builds `Claimward.dmg` on `v*` tags and
attaches it to the release. When the signing secrets are set it signs the app
with a Developer ID and notarizes and staples the DMG; without them it falls
back to an ad-hoc signature, which Gatekeeper blocks on a downloaded DMG. The
repository holds no signing secrets, so the published DMGs are **not signed
with a Developer ID and not notarized**. The DMG holds the app (with the helper
binary inside it); the helper is installed as above. The graphical installer is
a second DMG, `Claimward-Installer.dmg`, also unsigned. CI builds and
attaches it since v0.13.2 (it was attached by hand to v0.13.0 and v0.13.1). See
[the installer](#installer).

{{< callout type="info" >}}
**Still to come:** the helper installed with SMJobBless, a release signed with a
Developer ID, and DNS applied on macOS.
{{< /callout >}}

## Session and servers

The session (tokens and the device's WireGuard key) lives in `session.enc`,
sealed with AES-GCM; the key is held in the login **Keychain**. It is never
written to disk in clear and there is no plaintext fallback: if the Keychain is
locked or unavailable (client v0.5.0 and later), sign-in fails with an error
saying so. A `0600` `session.json` from an older version is moved into the
store on first start, or deleted if that fails.

The tunnel MTU is the server's `mtu`, lowered to fit the path to the server
(the interface MTU towards its endpoint, minus 60 for IPv4 or 80 for IPv6) and
never below 1280 (client v0.6.0, `pkg/pathmtu`).

The server must be an **https** URL. Since v0.7.0 there is no loopback UI API
and no launch token: the window and the logic share one process.
