---
title: "Device approval"
linkTitle: "Device approval"
weight: 45
description: "Administrator guide to device approval: only machines an administrator approved, in a list signed offline, may enroll. The three modes, the claimward-devices workflow, rotation, revocation, the version floor, roll-out and troubleshooting by error code."
tags: [security, server, administration, device-approval]
---

By default a user who signs in with the identity provider can enroll any
machine. With **device approval** the server also asks which *machine* it is,
and enrolls only the machines an administrator approved, for the identities the
administrator named.

The machine proves itself with a key that never leaves it (the **machine key**,
ES256). The administrator approves that key by its **fingerprint**, in a list
that is **signed offline** with a key the servers never hold. Each server only
verifies the list: a compromised server cannot approve a machine, for itself or
for the other server.

{{< callout type="warning" >}}
The administrator pages for pending requests (`/admin/api/devices`,
`/admin/api/devices/pending` and the WebUI page) are **not implemented yet**.
Today a pending request is read from the server log, or from the request file
the client exports, and approved with `claimward-devices`. There is
deliberately no "approve" endpoint on the server.
{{< /callout >}}

## The three modes

`DEVICE_APPROVAL` sets the mode. Anything other than the three values below
stops the server at start.

| Mode | What the server does |
|---|---|
| `off` (default) | Nothing. No other `DEVICE_*` setting is read |
| `report` | Records pending requests and logs `device approval (report): would refuse` with `code`, `email` and `machine`, but **refuses nobody**. A missing nonce is not an error |
| `required` | Enroll and heartbeat need an approved machine. A peer enrolled before approval was switched on has no machine key and gets `404 not_enrolled` at its next heartbeat |

With `report` or `required` four settings are mandatory:

| Setting | Meaning |
|---|---|
| `DEVICE_APPROVAL_ORIGIN` | `https://host[:port]` the clients use: https only, no path, query, fragment or user. The proof is bound to this origin plus `/api/v1/enroll` |
| `DEVICE_LIST_FILE` | the signed list, a file |
| `DEVICE_LIST_KEYS_FILE` | the public keys allowed to sign it |
| `DEVICE_LIST_AUDIENCE` | the audience the list is signed for |

Optional:

| Setting | Meaning | Default |
|---|---|---|
| `DEVICE_LIST_MIN_VERSION` | the **version floor**, 0 to 2^53-1 | `0` |
| `DEVICE_LIST_REFRESH` | how often the list and the keys file are re-read, `1s` to `60s` | `60s` |
| `DEVICE_PENDING_MAX` | pending requests kept in memory, 1 to 100000 | `256` |
| `MAX_PEERS_PER_MACHINE` | peers one machine may hold, 1 to 1000 | `5` |
| `MAX_DEVICES_PER_SUBJECT` | machines one identity may hold | `5` |

The discovery document carries `device_approval` with the mode and
`alg: ["ES256"]` whenever the mode is not `off`, so a client knows what to
send. A client older than the one that implements the proof gets
`device_proof_required` in `required` mode.

{{< callout type="warning" >}}
The proof is bound to `DEVICE_APPROVAL_ORIGIN`. A reverse proxy that rewrites
the host or the path is **not supported**.
{{< /callout >}}

## The signing key and the keys file

Create the signing key **once, offline**, on a machine that is not a server:

```sh
go build ./cmd/claimward-devices
claimward-devices keygen --out signing.key
```

The key file has mode `0600` and `keygen` never overwrites one. It prints the
`ed25519:<base64url>` line for the **keys file**, which is the same file on
both servers (`DEVICE_LIST_KEYS_FILE`): one key per line, `#` comments and
blank lines allowed, at most 64 keys and 64 KiB, no duplicates. The file must
be owned by root or by the server's user, with no group or other write
permission, and it is opened without following symlinks.

The keys file is re-read at every refresh. When the set of keys changes the
held list is verified again, and a list that is no longer verified is dropped.

`claimward-devices` is not part of the container image or the deploy files.

## Approving a machine

The administrator compares the **fingerprint** read on the machine itself with
the one in the request, then signs. The short form is `CW-XXXXX-XXXXX-XXXXX-XXXXX`
(the first 100 bits of the key's hash, in base32); the full form is the SHA-256
of the 65-byte uncompressed point, as 64 hex characters. Both are accepted.

```sh
claimward-devices --list devices.jwt --signing-key signing.key \
  --audience claimward.example.org \
  approve --request laptop.request \
  --subject "https://idp.example.org#4f2a" \
  --fingerprint CW-K7QF2-9XM4T-B3HLA-ZP6RD \
  --label "Alice's laptop"
```

| Command | Effect |
|---|---|
| `keygen --out <file>` | a new signing key and its keys-file line |
| `approve` | adds a machine. Exactly one of `--request <file>` (the request exported by the client) or `--key <jwk file>`; exactly one of `--subject issuer#sub` (repeatable) or `--any-user`. Also `--fingerprint` (a check, not a source), `--label`, `--protection`, `--exp` (RFC 3339), `--approved-by`, `--validity`, `--replace`, `--reinstate`, `--new` |
| `revoke <fingerprint> --reason <text>` | revokes a machine |
| `sign` | renews the list: same version and entries, later `iat` and `exp` |
| `show` | verifies the list and prints its status (`--keys` checks it against a keys file) |

The persistent flags are `--list`, `--signing-key`, `--audience` and, for
`show`, `--keys`. The list file is replaced atomically, under a lock. A request
file is at most 8 KiB.

Every change **signs a new version** of the list. A list is a compact JWS
([RFC 7515](https://www.rfc-editor.org/rfc/rfc7515)), `typ` `claimward-devices+jwt`,
`alg` `EdDSA`.

### Copy the list to both servers

Signing happens offline: **copy the list file to each of the two servers**
(`DEVICE_LIST_FILE`). Each server picks it up at its next refresh, so a change
takes effect everywhere within the time to sign and copy, plus at most
**60 seconds** (`DEVICE_LIST_REFRESH`, set lower to shorten it).

A server accepts a list only if its `(version, iat)` pair is greater than or
equal to the one it holds.

### Validity

A list is valid 30 days by default (`--validity`), 31 days at most. The server
logs a warning **7 days before expiry**. Run `claimward-devices sign` and copy
the file well before: a list past its `exp` makes every server answer
`503 device_list_unavailable`. A failed reload keeps the last good list until
its own `exp`.

An entry may carry its own `--exp`. When it passes, the machine gets
`device_not_approved` and is recorded as pending again.

## Revocation and the version floor

`revoke` signs a new list with the machine marked revoked, and the servers
sweep: on an accepted list they remove the peers whose machine is no longer
approved, and a gRPC `Watch` ends with `PermissionDenied`. **The latency is the
time to sign and copy, plus at most 60 seconds.**

A revoked machine is kept as a tombstone. To bring it back, `approve` needs
`--reinstate`.

An older list that was already signed would still verify, so a change that
**removes or narrows access** also needs the **version floor**. The tool prints
the value and the order to follow:

```text
DEVICE_LIST_MIN_VERSION=<n>
```

1. copy the new list to **every** server;
2. then set `DEVICE_LIST_MIN_VERSION=<n>` on each and restart.

A floor above the version of the file on disk gives `503 device_list_unavailable`
(the server still starts), so the order matters. A floor needs a restart, and
on OpenBSD the parent process removes the peers it added when the server
restarts: **deploy one server at a time**.

## Rotating the signing key

1. add the new public key to the keys file of **both** servers (the old one
   stays);
2. sign the list with the new key and copy it;
3. remove the old key from the keys files.

If the signing key is **compromised**, reverse the order: remove it from both
keys files first (the servers drop the list and fail closed), then sign with
another key.

The **machine key never rotates**. A new key is a new fingerprint and needs a
new approval, and a reinstalled machine is a new machine.

## Rolling it out

1. **`off`** (the default): deploy the version that has device approval. Nothing
   changes.
2. **`report`**: set the four mandatory settings. Users enroll as before and the
   server logs `would refuse` and records the pending machines. Approve them with
   `claimward-devices` and copy the list. Watch the log until no `would refuse`
   is left for a machine that should work.
3. **`required`**: switch the mode, one server at a time. Peers enrolled earlier
   without a machine key get `404 not_enrolled` and enroll again.

Pending entries expire after 7 days and are lost at a restart. The store holds
`DEVICE_PENDING_MAX` entries: when full, entries older than one hour are evicted
first, and a request that finds no room gets `429 too_many_pending`.

## Failing closed

In `required` mode a list that is **missing, expired, invalid or below the
floor** gives `503 device_list_unavailable`: nobody new enrolls and nobody
heartbeats, but the server **starts** anyway, so the list can be repaired. A
list that cannot be reloaded is kept until its own `exp`. One missed signature
therefore fails **both** servers closed for new enrollments, once the list
expires.

## Troubleshooting by error code

| Status | Code | Meaning and remedy |
|---|---|---|
| 401 | `use_device_nonce` | The client has no nonce. It retries once with the `Claimward-Device-Nonce` header (valid 120 s). Seen only by clients; a loop means a clock or proxy problem |
| 403 | `device_proof_required` | An old client sent no `Claimward-Device-Proof`. Update the client |
| 403 | `invalid_device_proof` | The proof does not verify: wrong origin (check `DEVICE_APPROVAL_ORIGIN` and any proxy), stale nonce, damaged request |
| 403 | `device_not_approved` | The machine is not on the list, or its entry has expired. It is recorded as pending: approve it |
| 403 | `device_revoked` | The machine was revoked. `approve --reinstate` after checking why |
| 403 | `device_not_for_identity` | The machine is approved, but not for this user. Add the `--subject` or use `--any-user` |
| 403 | `device_protection_mismatch` | The key protection the machine declares is not the one approved (`--protection`) |
| 429 | `too_many_pending` | The pending store is full. Approve or wait, or raise `DEVICE_PENDING_MAX` |
| 429 | `too_many_devices` | A cap was reached: `MAX_DEVICES_PER_SUBJECT` for the identity or `MAX_PEERS_PER_MACHINE` for the machine. One code for both |
| 503 | `device_list_unavailable` | The list is missing, expired, invalid or below `DEVICE_LIST_MIN_VERSION`. Run `claimward-devices show --keys <keys file>`, then re-sign and copy |

In `report` mode none of these refuses anyone: they appear in the log as
`would refuse`.

## Security notes

- **Approval certifies a machine, not its software.** There is no attestation.
  The trust anchor is the administrator comparing the fingerprint **read on the
  machine itself**, through a channel the requester does not control. Never
  approve a fingerprint sent by the user in a message.
- A **software key** (`protection: software`) can be copied by root on that
  machine. The `protection` value is **declared by the client**: it is a
  consistency check, not a security boundary.
- The WireGuard key of a machine remains copyable until the planned client
  change that binds it to the machine key.
- A server holds **no signing key**. A compromised signing key, though, can plant
  a list for at most 31 days: protect it as the root of the system, offline, and
  rotate it as above.
- A **lost machine**: revoke it **and** end the user's sessions at the identity
  provider.
- Fingerprints and subjects are the only identifiers in the list; it holds no
  secret, but it names who may connect.

The design and its threat model are in
[`docs/design/device-approval.md`](https://github.com/claimward/claimward-vpn-server/blob/main/docs/design/device-approval.md)
of the server repository, and the settings in its README. For the other half
of trust, see [Server approval]({{< relref "/server-approval.md" >}}), which is
the client's decision about a server. See also [Operations]({{< relref "/operations.md" >}}).
