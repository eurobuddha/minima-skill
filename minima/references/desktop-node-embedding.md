# Embedding a Minima node in a desktop app (Electron or similar)

Hard lessons from desktop wallet hosts that bundle `minima.jar` plus a jlinked JRE, spawn the
node as a child process, and drive it over loopback RPC. Most also apply to any supervisor
(systemd wrappers, launchers, test harnesses) that starts and stops a node. ★ = wallet data or
funds at stake.

## Stopping the node: never cut a save

- ★ **`quit` runs the whole shutdown (network down, then "Saving all db") BEFORE it replies, and
  the save rewrites `megammr.mmr` in place (delete, then write).** A supervisor that armed
  SIGTERM at 12 s and SIGKILL at 25 s cut a 1.5 GB MegaMMR save. The next boot silently loaded
  a 49 MB MegaMMR (from ~660k coins down to a fraction) with no error. Send `quit` and wait for
  the process to exit by itself. Treat any output line or any write under `<data>/*/databases`
  (including the H2 stores) as a sign of life. Escalate only after a long silence, e.g.
  SIGTERM after 10 min with no activity and SIGKILL 2 min after that.
- **Watch the shutdown, don't time it.** The node logs "Shut down started.." within ~0.5 s of
  `quit` and "Shut down completed OK.." at the end; use these for liveness (a truncated 1.5 GB
  MegaMMR went from 663,414 coins to 61 and was then re-saved as if healthy) — but see below:
  a log line alone is never proof of a completed save.
- **`quit`'s reply may never arrive:** shutdown can close the RPC socket first. A dropped
  connection after `quit` is normal, not a failure, and it does not show the node is still
  running. Wait for the process exit.
- **Never trust a log line alone as "saved".** After `quit` the node stays on the network for a
  few seconds while it shuts down, and a peer can make it print text that contains a whole
  "Main Instance Cleared.." line. Treat a stop as complete only when the process has exited (and,
  if a reply arrived, it was `status:true`).
- ★ **On Windows, sending no signal is the safe choice.** Node's `kill("SIGTERM")` there is
  TerminateProcess: the process ends at once, the JVM shutdown hook does not run, and nothing is
  saved. If the app is exiting, leave a node that has been told to `quit` running, and let the
  next launch stop it with `quit` and wait. On POSIX, SIGTERM does run the node's shutdown hook.
  Never pass `-noshutdownhook` on desktop.
- **Wait for in-flight signing before `quit`**, with a bound (e.g. 2 min): a wallet send, a
  channel or pool post, a queued `txnsign`. Have one main-process stop guard that every path
  goes through (tray, restart, settings change, restore, Terminal `quit`). Make it decide one
  stop at a time, and release its hold if the stop fails while the node keeps running.
- **`megammrsync`, `restore`, `archive` resync/import, `reset` and `megammr action:import` all
  end with the node shutting down.** Expect that exit and start the node again through the
  normal guarded start. Give `megammrsync action:resync` its own long RPC bound (~60 min); a
  generic 180 s write timeout reports a healthy resync as failed.
- Record clean and cut stops in a small file in the data folder. At the next start, if the
  MegaMMR coin count is under half of what the last clean stop recorded, tell the user to
  re-import.

## Process and folder hygiene

- **Redact logs before asking users for them:** the node's `-showparams` line prints the
  `rpcpassword`.

- **A pidfile pid is "our node" only while that process still runs our jar.** PIDs get reused.
  Check the command line before reclaiming or killing anything.
- **Electron's `app.quit()` is asynchronous.** Take the single-instance lock first thing in main
  and `process.exit(0)` on losing it. Otherwise the second instance kept starting up, launched
  its own node, and on exit killed java and unlinked the SHARED pidfile.
- **Stamp the data folder with the writer's app version** before every spawn, and refuse to
  start an OLDER app copy on it. An old build run by accident against a folder a newer build had
  written is how wallet-mode markers and stores get misread. Show the full path the copy runs
  from.
- **Mark a block-as-keyuses wallet's folder before java starts.** Refuse a start whose argv,
  folder marker and recorded mode disagree. Never guess the mode from an unmarked folder that
  holds data.
- **Pin the JVM locale:** `java -Duser.language=en -Duser.country=US -jar minima.jar …`. The
  node lower-cases verbs with the default locale. On a Turkish system, `sİgnfrom`,
  `multİsig action:spend` and `archİve action:import` ran as the plain commands while every
  host-side check that read the verb saw something else. Fold `İ`→`i` in any host-side parser
  too.

## Crypto and runtime packaging

- ★ **Electron's `crypto` is BoringSSL, which has no SHA-3.** `createHash("sha3-256")` works
  under plain Node, where the tests run, and throws in the packaged app. One shipped
  address-checksum check therefore accepted every address. Browser WebCrypto has no SHA-3
  either (and Electron 33 / Node 20 has no global `WebSocket`). Vendor a small Keccak-f[1600] SHA3-256, test it against the standard vectors, and test
  each caller with a crypto whose SHA-3 throws.
- **A jlinked runtime for the node:** `--add-modules java.se,jdk.unsupported` was enough for
  stock `minima.jar`, plus `jdk.httpserver` for node variants that serve HTTP through
  `com.sun.net.httpserver`. Confirm with `jdeps --print-module-deps` on each jar you bundle.
- **Building or patching the node jar:** older Gradle wrappers need an old JDK (Gradle 6.7.x
  needs JDK ≤15; Gradle 8.11 fails on JDK 26 with "Unsupported class file major version 70";
  use JDK 21 for Android builds). When only one class changes, compile it with
  `javac --release 8 -cp minima.jar` and swap just that entry. Copy every other entry
  byte-for-byte with a zip library: `jar uf` rewrites `META-INF/versions/9/module-info.class`.
  Then diff the CRC of every entry. `javap` the old class first to show it matches the source you
  patched.

## Talking to the node's RPC from Node.js

- **Start the node with `-rpccrlf`, or use `node:http` with `insecureHTTPParser: true`.** By
  default the node ends header lines with a bare LF. `fetch`/undici refuses that reply and
  cannot be made lenient.
- **One connection per command** (`agent: false`): the node closes the socket after every reply,
  so a pooled keep-alive connection fails with "socket hang up".
- ★ **POST `Content-Length` must count UTF-16 code units, not bytes.** The node's RPC handler
  reads Content-Length *characters* from a UTF-8 reader into a `char[]`. If you send a byte count
  for a body with non-ASCII text (seen above ~6000 chars), the node waits for characters that
  never come. When the client times out and cuts the socket, the node then RUNS THE TRUNCATED
  COMMAND it has read so far. Send `body.length` (JS string length), or ASCII-escape the body.
- **Timeouts by command class:** plain reads ~30 s. Any `megammr:true` read
  (`coins`/`balance … megammr:true`) walks the whole MegaMMR table and needs ~150 s on mainnet.
  Use ~60 min for `megammrsync action:resync`. A write that times out has an UNKNOWN outcome,
  never "failed".
- **A fixed RPC worker pool can be starved by slow network commands.** A host whose admin RPC
  had two worker threads lost every command when two `keets action:fetch` calls for an offline
  sender (30 s each) were re-issued on every screen redraw. Size the pool (eight was enough),
  allow one outstanding fetch per remote peer, and back off peers that are down.

## The host is a command gate

- **Read command text the way the node does.** Port the node's own tokenizer (its quoted and
  JSON splitters, last-wins duplicate names, ":" as a token, quotes dropped) and make every gate
  decision from that parse. Regex approximations were bypassed repeatedly, for example by a
  quoted whitespace value hiding the next parameter name, or by `phrase : "…"` with spaces.
- Refuse `[;\x00-\x1f\x7f]` in every value under every caller, not only `;`.
- Never pass `mds*` startup parameters through from saved settings. Validate any parameter the
  node pastes into a command (see node-operations: second-order injection).
- **Wallet replacement** (a `megammrsync` with `phrase:`/`file:`, `restore`, `vault` restore)
  must hold every app engine that signs or keeps identity-bound state. Identify the wallet before
  and after (e.g. a digest of a public key). Move old app stores aside instead of deleting them,
  and record "move owed" on disk before the rename so it survives a crash.

## MegaMMR on a desktop

- Mainnet MegaMMR in late 2026 was ~1.5 GB on disk and ~660k coins. Hosts default a MegaMMR node
  to a ~7 GB heap (a 1.6 GB snapshot import peaked at ~5.3 GB) and check for free disk of ~4× the file before an import.
- **Import from a file:** run `megammr action:integrity file:<f>` first, then import. The check
  proves the file is complete, NOT that it is the real chain: import only from a source you trust.
  Refuse a file whose tip is on another chain. Before letting trading engines act, wait until one
  of the node's own earlier blocks is found again with the same id and the tip is fresh.
- **Turning MegaMMR off deletes `megammr.mmr`.** Warn before doing it.

## Tests that do not lie

- **A stand-in node must behave like the real one, or it pins the bug.** Each of these was
  found only after the stand-in was corrected:
  - an RPC stand-in that read the body by bytes (the real node reads characters);
  - a stand-in that saved instantly and ignored signals (the real JVM saves in pieces);
  - a stand-in that served any `depth:` (the real `coins address:` stops at its ~1024-block tree);
  - mocks that used one signature scheme for both `verify` and `maxverify`.
  Model the node's real shapes and limits, and show each new test fails on the old code.
- **Vendored MiniDapp engines drift across hosts.** When a MiniDapp's `service.js` engine is
  copied into native or desktop hosts, pin it byte-for-byte with a digest manifest checked in CI.
  Before calling the hosts "at parity", check each shipped installer's extracted files against
  the release's manifest. One audit found three hosts several engine versions behind the
  published MiniDapp.
