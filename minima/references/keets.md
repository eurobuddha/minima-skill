# keets — Minima over Hyperswarm/HyperDHT (the Keet/Holepunch transport)

**keets** makes Minima dual-transport: alongside classic TCP, nodes connect over
**Hyperswarm + HyperDHT** (the stack Keet is built on). Any node — a phone behind CGNAT
included — is dialable by its **Noise public key** via DHT hole punching, with relay
fallback where punching fails. Phone nodes become first-class peers on the existing
mainnet; classic TCP nodes are unaffected and need no upgrade. Verified live on the
mainnet DHT (October 2026).

On top of the same transport the sidecar provides two app-facing **services** — P2P media
hosting (`keets://` URLs) and E2E-encrypted pubkey messaging with store-and-forward
mailboxes — with **no Java, protocol or consensus changes**. Built for apps where users
should never have to configure (or understand) a server: the phone IS the host.

---

## Architecture: the sidecar bridge

The Java node can't speak Noise, so a **sidecar process** (Node.js on desktop, a bare-kit
worklet hosted by the app on Android) terminates the DHT streams and bridges each one to
the node's own Minima port over loopback:

1. The node starts with `-keets`; once its NIO server listens, it spawns the sidecar with
   `--port --datadir --topic --maxconns [--bootstrap] [--connect]` and env `KEETS_TOKEN`
   (32-byte hex, random per boot — never crosses the DHT, never on argv). On Android the
   app hosts the sidecar as a worklet and passes `--token` (worklet args live in process
   memory, not /proc cmdline, so argv privacy still holds).
2. The sidecar joins the Hyperswarm topic `sha256(topicString)` as both server and client
   (mainnet topic: `minima-mainnet-keets-v1`; testnet: `minima-testnet-keets-v1`), and
   optionally dials each `--connect` pubkey.
3. For EVERY established hyperswarm connection — dialed or accepted — the sidecar opens a
   plain TCP connection to `127.0.0.1:<minima port>`, writes exactly one **MSG_KEETS**
   preamble frame, then pipes bytes both ways. It never parses Minima frames.
4. The node, on receiving MSG_KEETS as a client's first message from 127.0.0.1 with the
   correct token, flags the connection as keets and assigns a synthetic identity
   `127.113.<pk[1]>.<pk[2]>:<9001+pk[3]>` derived from the peer's public key. After that
   it is the untouched Minima protocol: greeting, IBD, txpow gossip. Keets peers are
   **invisible to the classic P2P walk** — hyperswarm does its own discovery,
   reconnection and hole punching.
5. The sidecar exits when its stdin closes (parent died); the node respawns it with
   backoff.

### MSG_KEETS frame (74 bytes, type 24, big-endian, standard 4-byte length prefix)

| bytes | content |
|---|---|
| 4 | frame length = 74 |
| 1 | message type = `24` (MSG_KEETS) |
| 4 + 32 | MiniData: auth token (hex-decoded `KEETS_TOKEN`) |
| 4 + 32 | MiniData: remote peer's Noise public key |
| 1 | initiator flag (`1` if this side dialed) |

Acceptance (all must hold, else disconnect): socket host exactly `127.0.0.1`; token equals
this boot's token; not already flagged keets; no Greeting yet on the connection; pubkey
exactly 32 bytes.

### Identity files (under `<datadir>/keets/`)

- `keypair` — 32-byte seed, mode 0600. **This seed IS the node's network identity — back
  it up like a key.** (It is random and not in the node backup — see below.)
- `pubkey` — the derived public key as `0x`-prefixed hex. Give this string to another
  node's `-keetsconnect` to be dialed by key.
- `apitoken` — the per-boot loopback API token (0600).

- ★ **The keets keypair is a random 32-byte seed — NOT derived from the wallet seed phrase — and the
  node's `backup` file does not contain it.** Contacts and messages live in the app's own database.
  A seed-phrase restore therefore loses the chat identity and every conversation. Do not "fix" this
  by deriving the key from the phrase: two nodes restored from one phrase would fight over one DHT
  address. Export instead an encrypted bundle (keypair + contacts/messages + any Maxima/MAX# seed),
  apply it at service start BEFORE the worklet starts (keypair REPLACE, rows MERGE with
  `INSERT OR IGNORE`, failed apply kept as `.failed` rather than deleted), and show every address in
  full in the restore confirmation.

## Running a keets node

```bash
java -jar minima-keets.jar -data ~/minimadata -keets \
  -keetssidecar /path/to/keets/sidecar/index.js \
  [-keetsbootstrap host1:49737,host2:49737] \
  [-keetsconnect 0x<pubkey>,...] [-keetsmaxconns 6]
```

Needs `node` on PATH (desktop). Your dialable identity is printed at startup and written
to `<datadir>/keets/pubkey`. A default owner-run HyperDHT bootstrap fleet is baked into
`GeneralParams.KEETS_BOOTSTRAP`; `-keetsbootstrap` overrides it, and an explicit empty
value falls back to hyperswarm's default (Holepunch-run) bootstrap — fine for dev.

**v1 scope** — IN: greeting, IBD, full block/txpow gossip (a keets-only node fully syncs
and transacts). OUT (still TCP-only): archive/megammr resync, ping, keets pubkey sharing
via P2P.

---

## Services: media hosting + messages (sidecar 1.2.0)

- **Media** (`keets://` URLs): host files from the device over **Hyperdrive**; any peer
  that fetches re-seeds while running; pinning mirrors permanently. Content is
  hash-addressed — an NFT's on-chain state can store a
  `keets://<drivekey>/<path>?hash=<sha256>` URL, strictly stronger than an HTTP URL
  (every block is verified against the drive's signed merkle tree; `?hash=` pins the
  exact bytes end-to-end).
- **Messages**: one-shot, E2E-encrypted messages addressed to a node's keets pubkey —
  the Maxima alternative. Reachable peers get them directly (reachability, not online-ness: two devices behind one
  router often cannot hole-punch each other); everyone else gets them from
  **mailbox nodes** — untrusted commodity store-and-forward of *sealed* blobs
  (`crypto_box_seal` to the recipient's key, signed by the sender): a mailbox can
  neither read, alter, nor forge a message, only delay or drop it (so senders try
  several, and anyone can run one). The recipient proves ownership with a nonce
  signature. Caps: payload 256 KB (use media for big content), 30-day mailbox TTL.

### Loopback HTTP API

`127.0.0.1:<minima port + 5>` (`--apiport` overrides). Every request needs header
`x-keets-token: <token>` (from `<datadir>/keets/apitoken`). CORS is open — the token is
the gate — so a MiniDapp webview or APK can call it directly.

| endpoint | does |
|---|---|
| `GET /info` | `{pubkey, drive, apiport, version}` |
| `POST /media/<path>` (raw bytes) | host a file → `{url, drive, path, hash, size}` |
| `GET /media?url=keets://...` | fetch bytes P2P (then re-seed them) |
| `GET /files` / `DELETE /media/<path>` | list / unpublish own drive |
| `POST /pin {"url":...}` / `GET /pins` / `DELETE /pin/<drivekey>` | permanent mirrors |
| `POST /message {"to":"0x<pubkey>","payload":"..."}` | send → `{delivered:"direct"\|"mailbox"}` (names the path used — not a receipt) |
| `GET /messages` | inbox (id, from, ts, payload b64, via) |
| `DELETE /message/<id>` | ack/remove |

### Node bridge: the `keets` RPC command + `KEETS` MDS event

For apps that talk to the node rather than the sidecar (MiniDapps, web pages, APKs), the
keets-patched node exposes the whole thing as one RPC command — the node holds the API
token, apps never see it, and node RPC already sends open CORS:

```
keets action:info | send (to:, message:|datahex:) | inbox | ack (id:)
      | publish (path:, datahex:) | fetch (url:) | pin (url:) | pins | unpin (drive:)
```

Inbound consumption has two modes:

- **MDS enabled**: the node polls the sidecar inbox every 5 s and pushes each message as
  MDS event **`KEETS`** `{id, from, ts, payload b64, message utf8, via}`, acking after
  the event posts — a dapp's `service.js` should persist them.
- **No MDS**: the node does NOT auto-drain; apps poll `keets action:inbox` and
  `action:ack` what they have stored.

A reference app (**keetchat**) runs one page either as an MDS MiniDapp or as a plain RPC
page (`index.html?rpc=http://127.0.0.1:<rpcport>`).

### Wire protocol (KTS1) — services vs bridge routing

Service connections are HyperDHT Noise streams to a node's main keets pubkey: dialer
sends `'KTS1'` + 1 service byte, acceptor acks `0x4F`, then 4-byte-BE-length JSON frames
(max 1 MB). A Minima initiator's first wire byte is the high byte of a 4-byte frame
length (0x00), never `'K'`, so the acceptor peeks and routes — pre-1.2.0 peers bridge
exactly as before, and dialing a service at one fails cleanly (messaging falls back to a
mailbox). Service dials use an **ephemeral keypair**, so identity is proven in-protocol
with ed25519 signatures over the message content.

### Gotchas

- Media runs a **second Hyperswarm on its own DHT node** (derived keypair
  `sha256(seed + 'keets-media-v1')`) — sharing the main swarm's DHT node stalls
  replication handshakes under bridge churn; one swarm per DHT node is the pattern Keet
  itself ships. That media DHT node must be **client-only** (sidecar ≥1.2.9) — two adaptive
  DHT nodes on one phone doubled routing duty and radio drain.
- The sidecar token is per-boot: cache nothing across node restarts; re-read
  `<datadir>/keets/apitoken`.
- `keets://` fetchers re-seed opportunistically only while running; use pins
  (`POST /pin`) for content that must stay available.

---

- **Private files up to 100 MB over keets media:** encrypt once per file (AES-256-GCM, fresh key),
  split the ciphertext into 112 KiB blocks (each fits an Android ~240,000-char broadcast publish, so
  no whole file enters a command or the heap), and publish a hash-pinned manifest (<64 KiB at the
  maximum size). The sealed chat offer carries key, nonce, name, type, length and plaintext digest;
  the public drive only ever sees ciphertext and hashes. Hash-check every block, rename to "verified"
  only after the final SHA-256 matches, and never auto-download on display.
- **Completion receipts stop the serving.** The receiver sends a digest-only "verified" control,
  persisted and retried until acknowledged; the sender stops serving once every intended recipient
  confirmed. Back off those control re-sends (15 s doubling to a 10 min cap, reset by any valid
  control from the peer) — a flat 15 s loop sent three sealed mailbox messages every 15 s to a phone
  that was away.

## Interop & integration lessons (from shipping keets in production apps)

- **Hybrid DHT bootstrap beats an isolated fleet:** run your own bootstrap nodes but have each
  join the global public HyperDHT upstream, and ship clients a default list containing both —
  either side alone can boot the network (verified live: a globally-bootstrapped client dialed a
  fleet-only-bootstrapped phone in ~1 s). Mailbox nodes are dialed by Noise pubkey via the DHT,
  so their IPs are incidental, not identity.
- **Surface the node's keets identity everywhere an operator looks** — status/ping output and at
  bridge startup, always in full: the pubkey is the thing another user adds as a contact.
- **Refuse transportless contact adds:** a contacts command must reject a keets pubkey on a host
  without a keets transport rather than store a contact that can never deliver.
- **A keets send is already durable (direct or mailbox) and the TRANSPORT has no DELIVERED ack** —
  exclude keets peers from classic resend ladders. Apps add an app-layer typed `delivered` control
  (sent when the receiver has durably stored the message); ticks and group receipts may count that. A classic resend
  ladder applied to keets peers once republished every unread photo under a new drive path every
  60 s for a day.
- **Speak a peer app's dialect exactly and pin it with vectors captured from the live app.** The
  KeetChat decoder requires `body` present and dedups on `id` (omitting either produced raw-JSON
  bubbles on a real device); its read receipts are UP-TO — one receipt referencing the newest
  message marks everything before it. Keep the translation in one tested translator class.
- **Harden the bridge like a boundary:** cap blob fetches (e.g. 8 MB) so an attacker-published
  blob can't heap-load the node; validate a send target as a keets pubkey before any command
  interpolation; ack the inbox drainer only AFTER the consumer has durably stored the message;
  fall back to caption text when a media publish fails.
- **Transport ceilings differ per host:** over Android broadcast IPC, keets media as `datahex`
  hits a ~118 KB ceiling — hand larger content off via `content://` (Android) or a `file:` path
  (same-filesystem desktop node), and cache the pubkey from `keets action:info`.
- **Sandboxed sidecars need AF_NETLINK:** udx-native's network-interface watcher opens a netlink
  socket; a systemd `RestrictAddressFamilies` list without `AF_NETLINK` kills the sidecar at
  boot with EAFNOSUPPORT.
- **Received display names fill unnamed contacts only** — an inbound name must never overwrite a
  user's custom contact name; apply it only when the stored name is empty.

## App integration rules (learned shipping keets clients)

- ★ **Exactly ONE drainer per node inbox.** Store a message durably BEFORE `ack`; companions
  receiving a fan-out event store but never ack; control messages (read receipts, pay-address
  exchange) are forwarded but never stored, and only the NODE answers request-type controls. An
  RPC-mode page must never drain an inbox a host app already drains — they steal messages from
  each other.
- **The node must run with `-keets` or the `keets` command refuses** and a drainer starves
  silently — log inbox-unavailable errors (once per distinct error) or the failure is invisible.
  Prefer `datahex:` over `message:` for sends (avoids all quoting pitfalls).
- **Key disk caches by sha256 of the full `keets://` reference, never a 32-bit hashCode** (silent
  collisions display the wrong media); delete failed/partial fetches instead of caching them.
- **Adopt the incumbent wire schema for chat interop:** reuse the `maxima_chat_v1` field names
  (application/id/body/name/ref/ts, plus typed control fields) hex-encoded into `datahex`, so
  one payload convention parses in every client; keep accepting the previous plain format on
  receive.
- **Bare/worklet packaging on Android:** pack nested node_modules prebuilds RECURSIVELY (npm
  nests duplicate native addon versions — a top-level-only walk missed one `.so` and the runtime
  SIGABRT'd the app in a restart loop); a worklet's fd 0 is /dev/null, so stdin-EOF exit hooks
  kill it ~100 ms after start; map the `http` builtin to bare-http1 in the pack-time imports map.
  Pin the whole toolchain (source commit, archive hashes, runtime versions) in a lock file and
  verify the exact bundle + every nested addon + the runtime inside each built APK.
- **A Maxima contact address (`Mx…@host:port`) changes when a node moves relay** — pair by
  introducing the two nodes to each other; never persist the printed address as identity.

## Delivery latency and reliability (field lessons, sidecar 1.2.5–1.3.5)

- **Two devices behind the same home router usually cannot hole-punch each other.** The direct dial
  fails after 4–15 s and the message falls back to a mailbox; the same pair on different LANs (even
  sharing one public IP) connects directly in 0.4–4 s. Never judge delivery latency from two devices
  on one desk.
- **Mailbox push, not mailbox polling (sidecar ≥1.2.5).** A recipient's fetch with `sub:true` keeps
  the mailbox connection open as a live subscription and every later store is pushed down it at once
  (`via:"mailbox-push"`). Each recipient has a **primary mailbox** chosen deterministically from its
  pubkey over the sorted mailbox list, so sender and recipient meet there without talking. Old
  clients/mailboxes answer without `sub` and fall back to polling. The poll that remains is a safety
  net: every 45 s while the subscription is down, every 10 min while it is live (sidecar ≥1.2.8).
  The original 5-minute poll alone produced 1–5 minute deliveries.
- **Race the direct dial against the mailbox (sidecar ≥1.2.6).** Start the direct dial; after a
  1.5 s grace (0 if that peer's last dial failed within 10 min) also store at the primary mailbox.
  `delivered` reports whichever path finished first; receivers dedup by message id. A send must
  never wait out a 15 s dial that is going to fail.
- **Keep the inbound path free of anything that dials.** On a phone node, keets commands queued
  behind a single-thread node-command executor; one read-receipt dial (up to 35 s) held the queue
  and the drainer's notification waited behind it. Route keets commands around the serial queue,
  send receipts on their own thread, and notify as soon as the message is stored. Measured result
  after all four fixes: 1–2 s send-to-notification in both directions.
- ★ **Close every service stream with `end()` THEN `destroy()`.** `end()` alone leaves the stream and
  its UDX socket open whenever the far side never ends too — every mailbox poll leaked some. Measured:
  800+ UDP sockets on a phone after 5 h (~160/hour), ~1.16 M packets and 95 MB of Wi-Fi per
  screen-off hour of keep-alives, and the buffers fed worklet OOM crashes. Fix (sidecar ≥1.2.8):
  `end()`, `destroy()` after a 2 s grace, `destroy()` on any dial error. Count leaked sockets:

  ```bash
  adb shell 'awk "NR>1 && \$8==<uid>" /proc/net/udp /proc/net/udp6 | wc -l'   # phone, per app uid
  lsof -p <sidecar pid> | grep -c UDP                                        # desktop
  ```
- ★ **Never bridge an accepted link that already died (sidecar <1.2.15 jams).** An accepted
  connection that closed during the 15 s first-bytes peek was still bridged when the timer fired:
  `conns++` on a stream whose `close` had already fired, so it was never decremented. After
  `--maxconns` such ghosts every new keets link was refused — on every node, so nobody could link
  to anybody (~400 reconnects per 10 min, zero live Minima links). Check `destroyed` before counting
  a link. **Every sidecar host must run ≥1.2.15.**
- **Hyperswarm gives up on a peer after four failed dials** (`retry-timer`: attempts > 3 → no
  timer); only the topic's own 10-minute refresh re-queues it. Phones hole-punch badly (~40% of
  dials end `HOLEPUNCH_ABORTED`), so "given up" is the NORMAL state, and a media fetch that merely
  `swarm.flush()`-waits sat for ~25 min then finished in seconds. Fix (sidecar ≥1.3.2, on the
  DOWNLOADING side): on fetch, if `drive.core.peers.length === 0` call
  `swarm.status(drive.discoveryKey).refresh()` — fire-and-forget (≥1.3.4): a DHT lookup can take
  tens of seconds and awaiting it eats the read deadline. Test tip: `_handlePeer` resets only when
  `priority < NORMAL`; set `priority = 0` to fake exhaustion.
- **One Corestore replicates every core it holds over every connection.** To make a shared file
  stoppable, give each private transfer its OWN Corestore (bounded, e.g. 128) — closing it stops
  replication of its historical blocks without touching the photo drive. Persist the "stopped"
  intent before closing sockets. A file published into a shared drive can never be un-shared on its
  own; re-send it.
- ★ **Close every Corestore before terminating a Bare worklet.** Bare thread termination without
  closing Corestore keeps the file lock inside the host process; the replacement worklet then fails
  every upload/receive with `ELOCKED` until the whole process dies. Use a parent-only "close media"
  IPC that acks only after all stores closed and pending opens drained; the host awaits the ack OFF
  the UI thread, serializes start/stop on one lifecycle executor so a late close cannot resurrect a
  replaced worklet, and never force-starts a second storage owner on a missing ack.
- **Recover a closed/failed Corestore in place.** "The corestore is closed" (HTTP 500 on publish)
  needs one shared reopen operation that preserves the primary key, drive identities and pins,
  re-advertises discovery topics, and uses generation checks so concurrent requests never use a stale
  handle.
- **Identity must not depend on media.** `/info` must return the pubkey even when `media.start()`
  throws (a half-opened store, a null drive key); otherwise `keets action:info` fails and the app
  sticks at "node starting" with no chat identity (fixed in sidecar 1.2.2).
- **Surface the sidecar's own error text.** Map every non-200 from the loopback API to its `{error}`
  string (ELOCKED, "sharing stopped", "media unavailable") — a generic "failed" hid all three.
- **Never fetch media on redraw.** Two `keets action:fetch` calls for an offline peer's photos (30 s
  each, re-fired at every redraw) held both workers of a host app's admin RPC, so `status`,
  `balance`, sends and even `quit` timed out on a healthy node. Fetch one at a time, cache failures,
  and give any RPC that proxies keets ≥8 workers (or a thread per request).

## Running keets on phones (memory, battery, modes)

- ★ **Give the Bare worklet ≥128 MB.** A 32 MB `memoryLimit` aborted the ENTIRE app process
  (`v8::internal::V8::FatalProcessOutOfMemory`, thread `bare-worklet`) every ~90 min, restarting the
  embedded node each time. The live sidecar holds ~17 MB heap used + ~18 MB external before contacts,
  peers and media. Its console never reaches logcat, so find native crashes with:

  ```bash
  adb shell dumpsys activity exit-info <package>          # last exits with reason
  adb shell dumpsys dropbox --print data_app_native_crash # full native backtrace
  ```
  Confirm a fix by >3 h with no new exit.
- **An adaptive HyperDHT node promotes itself to a full routing node once it looks reachable** —
  often true on mobile data — and then answers ever more lookups: 375 of 522 mAh over 8.5 h was the
  mobile radio. Sidecar ≥1.2.9 has `--dht-mode routing|client` (`client` still connects, announces
  and receives, but never routes others' lookups). Offer "relay always" vs "relay only on Wi-Fi /
  when charging" rather than an off switch if the phone is meant to strengthen the network.
- **Phone tuning that held (Bare only, sidecar ≥1.2.11):** connection keep-alive 20 s instead of
  5 s (still inside mobile NAT timeouts); announcer pings its relay nodes every 6 s instead of 3 s,
  re-announcing ~every 10 min — inside the 20 min other nodes keep an announcement. Even with
  `routing=false` the main DHT's own client work was ~90% of a phone app's ~40 packets/s, so
  measure before blaming the node.
- **Attribute traffic before optimising.** Sidecar ≥1.2.10 reports cumulative UDX
  tx/rx packets and bytes per DHT node in `/info` (`dht.traffic.{main,media}`), plus diag counters
  for inbound handshakes, hole punches, aborts and who closed each bridged link (≥1.2.13/1.2.14).
  Log them on a fixed interval (e.g. every 10 min).
- **Suspend/resume (sidecar ≥1.2.7, Bare only):** `Worklet.suspend()` stops both swarms, the mailbox
  poll and the live subscription; resume reconnects and fetches mail at once; mail sent meanwhile
  waits at the mailbox. The loopback API keeps answering.
- ★ **Keets peers must not satisfy "am I connected?" for classic-peer retention.** Core dropped and
  blacklisted a classic peer after 3 failed reconnects whenever ANY other connection existed — keets
  peers included — so a keets node could shed every classic peer and end up keets-only. Count
  classic links separately (fixed builds report `classic` and `keetspeers` in `network`).
- **Chat-only mode** (sidecar ≥1.3.5 `--chat-only`, node `-keetschatonly`): no chain-topic join, no
  `--connect` dials, `swarm.listen()` so the node stays reachable by key, and every bridged link is
  destroyed — keets carries chat, media and mailbox while blocks and transactions go over classic P2P
  only. A node flag VALUE that starts with `-` is parsed as a flag, so
  `-keetssidecarargs "--chat-only"` cannot work — use the dedicated flag.
- **A keets "off" switch must strip the transport flags whole-token at boot** and also remove
  everything that depends on the transport (chat drainer, worklet, keets chat UI); a chat tab left
  visible over a node without `-keets` silently never delivers.
- **Two node apps on one device need distinct ports;** the keets API is minima port + 5, and any
  "another node is running" probe must check the EFFECTIVE `-port` (last occurrence wins), not a
  hard-coded default.

## Mailboxes and fleet endpoints

- **Signed dynamic mailbox list.** Bake a default list, then fetch an Ed25519-signed list (canonical
  payload `"1\n<ts>\n<sorted keys>"`), reject an older timestamp than the cached one, cache it, and
  pass it as `--mailboxes`. From sidecar 1.3.0 `--mailboxes` REPLACES the defaults; ≤1.2.15
  concatenated them (duplicates) — ship the node change and the sidecar ≥1.3.0 together. Keep the
  signing key offline.
- **One process per fleet box:** `--serve [--dht-port 49737] [--public-host <ip>] [--mailbox-dir d]`
  runs the main DHT the way `DHT.bootstrapper()` does (fixed port, non-ephemeral, unfirewalled from
  tick 0; `--public-host` seeds the NAT sampler) and listens a second HyperDHT server on the mailbox
  keypair on the SAME DHT — transport, bootstrap node and mailbox in one sidecar. `--bootstrap none`
  makes a private root. Mailbox seed layout `<dir>/keypair` is unchanged, so a migrated box keeps its
  published mailbox key. Open 49737/udp; give the unit `AF_NETLINK` and ~+1 GB `MemoryMax`.
- **Local-DHT test fixtures flake in known ways:** a media fetch ~30 s after start can fail for the
  whole run, a first direct dial is sometimes slower than the mailbox, a mailbox store occasionally
  times out. Prove a direct delivery by the recipient's `via:"direct"` copy and retry sends.
- ★ **Validate the mailbox sender key as a full-string pattern.** Node's `Buffer.from(s, 'hex')`
  stops silently at the first non-hex character, so a mailbox envelope whose `from` is
  `<64 hex>;<command>` verifies against the decoded prefix while the stored string still carries the
  payload — and a drainer that answers with a read receipt (`keets action:send to:<from>`, run as
  admin, split at `;`) executed it. Require `^(0x)?[0-9a-f]{64}$` at the inbox boundary AND in the
  one builder every `keets action:send` goes through (rows stored earlier or restored from a backup
  bypass inbox checks; purge such rows on open). Media refs must match
  `keets://<64 hex>/<path>?hash=<64 hex>`.
