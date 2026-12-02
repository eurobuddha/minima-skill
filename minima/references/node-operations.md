# Node Operations — install, run, restore, recover

How to install, run, back up, restore, and troubleshoot a Minima node. Commands shown are typed
into the Minima terminal (CLI stdin, Terminal MiniDapp, RPC client, or `curl` to the RPC port)
unless prefixed with `java -jar` / `docker` / `sudo` (shell commands).

## Node-ops gotchas

Read these before touching a node that holds funds:

1. **`keyuses` on a seed restore is FUND-CRITICAL.** Minima signatures are stateful one-time
   WOTS leaves. When restoring from a seed phrase you MUST set `keyuses:` HIGHER than the true
   number of signatures you have ever made with those keys. Too low = the node re-issues
   already-spent leaves = self-inflicted key reuse = the exposure that loses funds.
   `keyuses:0` is only for a brand-new wallet that has never signed anything.
   (See `references/key-security-wots.md`.)
2. **Restore/resync with `megammrsync`, never `archive action:resync`.** `megammrsync` against a
   `-megammr` host lands you on the chain tip in seconds. `archive action:resync` replays the
   whole archive and takes hours. Same end state, 1000x the time.
3. **On a megammr/fresh node you cannot spend a coin at an untracked address**, even though
   `coins` shows it. You must `newscript trackall:true` + `coinexport` + `coinimport track:true`
   first. Symptom in the logs: `Script Missing from TxPoW for address 0x... TxPoW FAILS Basic
   checks`. The coin is never lost — just unspendable until tracked.
4. **The archive cannot recover deep-history spend destinations.** Archive data keeps coins
   (MMR), not witnesses: inputs, outputs, and signatures of transactions older than the
   unpruned window (~last 13k blocks) are gone from the archive format itself. No archive node,
   hosted or local, can tell you where an old spend went.
5. **Never poll long-running archive commands.** `archive action:integrity` takes minutes —
   issue it once and wait. Concurrent heavy archive queries can OOM a JVM with a bounded heap.
6. **Never ship a default backup password.** A backup of an unlocked node contains the
   unencrypted seed. A weak or hardcoded default password (in a script, an app, a doc example)
   means every backup is effectively plaintext. Always require a strong, user-chosen password.
7. **`-clean` deletes everything.** It wipes the node's data including keys. Only use it when
   you have the seed phrase written down or genuinely want a fresh node.

---

## Install and run

Minima is a single Java jar. Any platform with Java (11+) runs it:

```bash
java -jar minima.jar
```

With no parameters it connects to the main Minima network and works out of the box.
Full parameter list:

```bash
java -jar minima.jar -help
```

### Ports

A node uses a range of 5 ports starting at the base port (default **9001**, so 9001–9005):

| Port | Use |
|------|-----|
| 9001 | Main Minima P2P port. Open this externally on a server so your node acts as a relay. |
| 9002 | Not in use. |
| 9003 | MDS (MiniDapp System), **base port + 2**, served over **https** with a self-signed cert: `https://127.0.0.1:9003/` |
| 9004 | Not in use. |
| 9005 | RPC port (when `-rpcenable` is set). |

`-port [port]` moves the whole range (e.g. `-port 9010` → 9010–9014, MDS on 9012).

### MDS (MiniDapp System)

```bash
java -jar minima.jar -mdsenable -mdspassword YOUR_STRONG_PASSWORD
```

- MDS runs over SSL on base+2 (default `https://127.0.0.1:9003/`). Your browser will warn
  about the self-signed certificate — proceed past the warning.
- If you don't specify `-mdspassword`, a good one is generated for you; see it by running
  `mds` in the CLI.
- If the MDS login page is reachable from the internet, the password must be long and strong.
  Prefer firewalling 9003 to your own IP.

### RPC

RPC is off by default. Enable it at startup:

```bash
java -jar minima.jar -rpcenable -rpcpassword YOUR_RPC_PASSWORD -rpcssl
```

Then call commands over HTTP (URL-encode spaces as `%20`):

```bash
curl -k -u minima:YOUR_RPC_PASSWORD https://127.0.0.1:9005/status
curl -k -u minima:YOUR_RPC_PASSWORD "https://127.0.0.1:9005/balance"
```

Or use the bundled RPC client for an interactive terminal:

```bash
java -cp minima.jar org.minima.utils.MinimaRPCClient -password YOUR_RPC_PASSWORD -host https://127.0.0.1:9005
```

**Never expose port 9005 to the internet.** An open RPC port exposes your node and seed phrase.
If you must reach it remotely, firewall it to your own IP and always use `-rpcpassword` with
`-rpcssl` (Basic Auth without SSL is not secure).

In the interactive terminal: `exit` leaves the terminal, **`quit` shuts down the node** — don't
confuse them.

### Linux VPS as a systemd service

Install Java, create a `minima` user, download the jar:

```bash
sudo apt update -y && sudo apt install default-jdk wget jq -y
sudo adduser minima
sudo su minima && cd /home/minima
wget https://github.com/minima-global/Minima/raw/master/jar/minima.jar
exit
```

Create `/etc/systemd/system/minima.service`:

```ini
[Unit]
Description=minima
[Service]
User=minima
Type=simple
ExecStart=/usr/bin/java -jar /home/minima/minima.jar -rpcenable -rpcpassword YOUR_RPC_PASSWORD -rpcssl -mdsenable -mdspassword YOUR_MDS_PASSWORD -daemon -basefolder /home/minima -data /home/minima/.minima
Restart=always
RestartSec=100
[Install]
WantedBy=multi-user.target
```

Note `-daemon` — required for background/service mode (no stdin).

```bash
sudo systemctl daemon-reload
sudo systemctl enable minima
sudo systemctl start minima
sudo journalctl -u minima -f        # watch the logs (Ctrl+C to exit; node keeps running)
```

Firewall rules for a server node:

- **Allow 9001 in from anywhere** — makes your node a relay (backbone of the P2P network).
- **Deny 9002, 9004** (unused), **deny 9005** (RPC) from everywhere; RPC stays localhost-only.
- **9003 (MDS)**: allow only from your home IP, or keep closed for CLI-only nodes.
- If you run Docker on a VPS, do NOT rely on UFW — Docker bypasses UFW rules. Use the VPS
  provider's firewall.

The node does not auto-update. To update: stop the service, replace `minima.jar` with the
latest release, restart the service.

### Docker

```bash
docker pull minimaglobal/minima:latest
docker run -d \
  -e minima_mdspassword=YOUR_STRONG_PASSWORD \
  -e minima_desktop=true \
  -v ~/minimadocker:/home/minima/data \
  -p 9001-9003:9001-9003 \
  --restart unless-stopped --name minima minimaglobal/minima:latest
```

Startup parameters become environment variables in Docker: `-clean` → `-e minima_clean=true`,
`-megammr` → `-e minima_megammr=true`, `-archive` → `-e minima_archive=true`, and so on.
Run additional containers on shifted host ports, e.g. `-p 7001-7003:9001-9003`.

### Desktop

Windows/Mac users can use the Minima launcher (JNLP); custom startup parameters go in
Settings → "Use custom startup params". Or just run the jar from a terminal as above.
Android runs a full node via the official app.

---

## Key startup parameters

From `java -jar minima.jar -help` (Docker: convert to `-e minima_<name>=<value>`):

### General

| Parameter | Description |
|-----------|-------------|
| `-data [path]` | Config/data folder. Default: hidden `.minima` in the home directory. Always reuse the same folder when restarting an existing node. |
| `-basefolder [path]` | Default folder for file creation, backup, restore. Default: home directory. |
| `-conf [path]` | Configuration file (same keys as parameters: `-port 9008` → `port=9008`). CLI args take precedence. |
| `-port [port]` | Base port; range used is base to base+4. Default 9001–9005. |
| `-host [ip]` | Specify the host IP. |
| `-clean` | CAREFUL: wipes existing data, starts fresh. All coins (keys) on the node are lost. |
| `-daemon` | Run with no stdin (background services). |
| `-server` / `-desktop` / `-isclient` | Connection profile: accepts incoming connections / doesn't / tells P2P it can't. |
| `-allowallip` | Allow all IPs for Maxima/networking. |
| `-dbpassword [pw]` | AES password for the wallet/SQL DBs. Must be set on FIRST launch; cannot be changed later. |
| `-seed "[24 words]"` | Use this seed phrase when starting a new node. |
| `-archive` | Run as an archive node (store all sync blocks from now on). |
| `-megammr` | Run as a Mega MMR node (store all unspent coins + proofs for the whole chain). |
| `-rescuenode [host]` | MegaMMR node to resync from if you land on a heavier chain. |

### MDS

| Parameter | Description |
|-----------|-------------|
| `-mdsenable` | Enable the MiniDapp System (default port 9003). |
| `-mdspassword [pw]` | MDS login password. |
| `-mdsinit [folder]` | Install a folder of MiniDapps at startup. |
| `-mdswrite [minidapp]` | Give an initial MiniDapp WRITE access. |
| `-nodefaultminidapps` | Skip installing the default MiniDapps. |
| `-nosslmds` | Disable the self-signed MDS cert (put your own SSL proxy/stunnel in front). |
| `-publicmdsuid [uid]` | Session ID for the public MiniDapp system (Mega MMR nodes only). |

### RPC

| Parameter | Description |
|-----------|-------------|
| `-rpcenable` | Enable RPC (port base+4, default 9005). |
| `-rpcpassword [pw]` | Basic Auth password. Only secure combined with SSL. |
| `-rpcssl` | Self-signed SSL for RPC. |
| `-rpcclrf` | CRLF line endings in RPC headers (NodeJS clients). |

### Test / private networks

| Parameter | Description |
|-----------|-------------|
| `-test` | Test parameters (faster block times). |
| `-genesis` | Start from the genesis block (implies `-clean`). |
| `-nop2p` | Disable the automatic P2P system. |
| `-connect [ip:port,...]` | Disable auto-P2P and connect manually to these hosts. |
| `-noconnect` | Don't dial out until connected to. |
| `-solo` | Solo/private network: `-test -nop2p`, and runs `-genesis` only the FIRST time. |
| `-nosyncibd` | Don't sync the initial blockchain download (testing). |
| `-testchainlength [n]` | Tree length kept in `-test` mode (default 32). |

### Other useful

| Parameter | Description |
|-----------|-------------|
| `-txpowdbstore [days]` | Days of TxPoW kept in the internal H2 DB (default 3). |
| `-notifyalltxpow` | Fire a NEWTXPOW notification for every transaction/block (needed by MEG). |
| `-mysqlalltxpow` | Store all TxPoW to MySQL when MySQL autobackup is on. |
| `-limitbandwidth` | Limit archive-sync bandwidth. |
| `-showparams` | Print effective startup params at launch. |

---

## Private dev/test network

For an isolated chain for development and contract testing:

```bash
java -jar minima.jar -nop2p -test -genesis
```

- `-genesis` mines the genesis block and credits the node with **1 billion Minima** — your
  faucet. It implies `-clean`, so only use it the first time.
- Restart later WITHOUT `-genesis` to keep the chain: `java -jar minima.jar -nop2p -test`
- `-solo` is the convenient shorthand: `-test -nop2p` plus automatic `-genesis` on first run
  only. A solo node auto-mines roughly **one block every ~15 seconds** — the chain advances by
  itself. Do NOT send yourself transactions to "advance the chain"; just poll `balance` (or
  `block`) and wait for confirmations to mature.

Fund a test address from the genesis node:

```
getaddress
send amount:1000 address:MxG08...
balance
```

Connect a second local node to your private chain (different base port, own data folder):

```bash
java -jar minima.jar -connect 127.0.0.1 9001 -port 9010 -clean -data minimadata2
```

---

## Backup and restore

### Take a backup

```
backup password:YOUR_BACKUP_PASSWORD file:mybackup.bak
```

- `auto:true` enables automatic backups every 24 hours (latest 14 kept on the node) — but
  CLI auto-backups **cannot be password protected**; lock your node first, or set a
  password-protected auto-backup via the Security MiniDapp.
- **If your node is not locked, backups contain your unencrypted seed phrase.** Treat an
  unlocked-node backup exactly as you would the seed itself.
- The backup password cannot be changed or recovered. Choose a strong one and record it.
- Never bake a default password into scripts or apps that create backups — a known default
  makes every backup effectively unencrypted.
- Periodically download backups off the node and store them on a different device.

### Restore a backup

```
restore file:mybackup.bak password:YOUR_BACKUP_PASSWORD
```

The node shuts down when done; restart it to complete the restore. Variants:

- Backup < ~1 month old: `restore` alone, the network catches you up.
- Older backup: `restoresync file:... password:... host:<archive-node-ip:9001>` (archive host
  syncs the missing blocks), or the fast path below with `megammrsync ... file:yourbackup.bak`.
- `reset archivefile:archiveexport.gzip action:restore file:backup.bak password:...` replays
  from an archive file (slow legacy path).

Check restore progress programmatically (useful for tooling around a restoring node):

```
checkrestore
```

Returns `restoring`, `shuttingdown`, and `complete` flags.

If the node was locked when backed up, keys are still encrypted after the restore.

---

## MegaMMR seed resync runbook (fund-critical)

**To restore a wallet from a seed phrase, restore a backup to the tip, or fast-sync any node
onto the correct chain — use `megammrsync`. It completes in seconds. Do NOT use
`archive action:resync`, which replays the entire archive and takes hours.**

The `host:` must be a node running with `-megammr`. The public example host is
`megammr.minima.global:9001`; substitute your own mega node as `<your-megammr-host:9001>`.

### Case 1 — wrong chain / behind on sync, seed is fine

Host only. Keeps your current wallet, lands you on the correct tip — **provided the host is itself on
the correct chain** (check a checkpoint hash on it first, see "Chain splits" below) and runs normal P2P
(not `-connect`). If the wallet tracks a large shared contract the request can exceed the client's fixed
180 s read timeout and leave the node blockless until restart (see "MegaMMR, archive, sync").

```
megammrsync action:resync host:<your-megammr-host:9001>
```

### Case 2 — restore a backup and sync to tip

```
megammrsync action:resync host:<your-megammr-host:9001> file:yourbackup.bak
```

★ `keyuses:` is **silently ignored** on this path (it runs a plain `restore`, which adds only +256 uses
per key). For any backup that is not brand-new, follow with a Case 3 phrase resync at a safe `keyuses:`
or sweep to a fresh wallet.

### Case 3 — restore from 24-word seed phrase (last resort, no backup)

```
megammrsync action:resync host:<your-megammr-host:9001> phrase:"YOUR 24 WORD SEED PHRASE" keyuses:2000
```

- This **WIPES the node** and rebuilds the wallet from the phrase.
- **`keyuses` is THE fund-critical parameter.** WOTS keys are stateful — every signature
  consumes a one-time leaf. `keyuses` tells the node how many leaves to skip as already used.
  - Brand-NEW wallet that has never signed: `keyuses:0`.
  - RESTORE of a wallet that has transacted: set it **higher than the maximum number of times
    you could possibly have signed** (docs default guidance: 1000 first restore, 2000 next,
    always increasing on every resync).
  - ★★ **There is a ceiling, and past it the key WRAPS to leaf 0.** A classic key has 262144 leaves
    (0–262143); a value ≥262144 makes it sign at leaf 0 again (the node also keeps only the low 32
    bits). A resync SETS this figure on every key and each key must still be able to sign afterwards,
    so keep it well under the ceiling (≤ ~250,000). On block-as-keyuses wallets use a value at or
    above the current block height instead (block mode signs leaf `max(tip, last+1, uses+1)`), but not
    far above the tip. Digits only — refuse `1e6`, `0x10`, padded values.
  - Setting it too low re-issues already-spent leaves → key reuse → attackers can forge
    signatures over your funds. Higher is free only WITHIN the headroom above — never at or past
    the ceiling.
- `keys:` (optional) — number of key pairs to recreate; default 64 (classic mainnet nodes create
  64; block-as-keyuses builds 32, `-test` nodes 8; specify more if you used `newaddress` — a
  restored block-mode wallet's funds sit at block-mode addresses, so never scan classic keys for it).
- `anyphrase:true` — required if the phrase is not a standard BIP39 24-word phrase.
- The node shuts down when the sync completes; restart it, give it a few minutes to connect.
- Do not use MiniDapps while a resync is in progress. Transaction history is deleted by a
  resync — export it from the Wallet MiniDapp first if you care.
- MiniSwap users: after a seed restore you must open MiniSwap (WRITE mode, set API keys) to
  re-register its script, then run a second chain resync to recover MiniSwap coins.

`help command:megammrsync` shows all options. The GUI equivalent is the **Security MiniDapp**
(Restore node → QuickSync / Import a Backup / Import Seed Phrase).

The slow legacy alternatives (`archive action:resync host:...`,
`reset archivefile:... action:seedsync phrase:"..." keyuses:...`) exist and work, but take
from many minutes to hours. Only reach for them when no `-megammr` host is available.

---

- **Minima phrases have no BIP39 checksum** (24 independent words), but the word list IS the standard English 2048,
  same order. `cleanSeedPhrase` splits on SPACES ONLY — a newline or a pasted number glues words into
  "Unknown BIP39 word found!" — normalise whitespace before submitting.
- **`-anyseed -seed <s>` hashes the string exactly as given**, so pass the cleaned UPPERCASE form for a word phrase. The
  `anyphrase:true` parser drops `" ; : [ ] { }` and control characters and trims; a leading `-` in `-seed` crash-loops
  the node. Refuse such phrases up front.
- **A restored block-as-keyuses key reports `uses 0`, and its funds sit at block-mode addresses** — scanning the
  classic key list finds nothing. Block mode signs leaf `max(block, counter+1)`, so raising `keyuses` on
  `megammrsync action:resync host:<host:port> phrase:"<24 words>" keys:<n> keyuses:<≥ current block>` is safe and clears app-side "signing paused" floors.

## Untracked-coin spend runbook

A `-megammr` (or freshly restored) node **cannot spend a coin at an address it does not
track**, even though `coins megammr:true address:0x...` displays the coin. `coins` returns
coin DATA for display; a spend needs the input's **script** and **MMR proof** attached at the
`txnbasics` step, and those come only from the node's tracked script/MMR DBs.

**Symptom** (node logs): `Script Missing from TxPoW for address 0x... → TxPoW FAILS Basic
checks`. The coin is safe on-chain the whole time — unspendable from this node, not lost.

**Fix, in order:**

```
# 1. Register the address script and track everything sent to it
newscript trackall:true script:"RETURN SIGNEDBY(0xYOUR_PUBLIC_KEY)"

# 2. Export the coin's proof out of the mega MMR
#    MUST be the FULL 66-char coinid — a truncated coinid returns a FALSE "Coin not found"
coinexport coinid:0x<FULL_66_CHAR_COINID>

# 3. (optional but recommended) validate the exported proof
coincheck data:0x<EXPORT_BLOB>

# 4. Import it into the tracked set
coinimport data:0x<EXPORT_BLOB> track:true

# 5. Verify, then spend normally
coins relevant:true
```

Notes:

- Coins that arrive AFTER the address is tracked are spendable normally — only coins created
  before tracking need the `coinexport`/`coinimport` backfill.
- **Token spends:** if the input is a custom token, rebuild the `Token` object from the
  byte-exact binary `coinexport` CoinProof — never by re-serializing the token-name JSON.
  JSON key reordering changes the bytes, the recomputed tokenid no longer matches, and the
  chain rejects the spend (`TokenID in Coin input 0 doesn't match token → TxPoW FAILS Basic
  checks`). Native MINIMA has no token descriptor and is unaffected.
- **Balance display:** for an untracked address, `balance megammr:true address:0x...` returns
  `sendable: 0` (the node can't compute "spendable by me" without tracking) and `total` is the
  token's total SUPPLY — not your balance. The real amount is in **`confirmed`**. Wallet UIs
  must display `confirmed`.

---

## Node types: full, mega, archive

All Minima nodes are full nodes — they validate everything and contribute PoW.

| | Full node (default) | Mega (MMR) node | Archive node |
|---|---|---|---|
| Startup flag | (none) | `-megammr` | `-archive` |
| Stores | Own coins + cascade; prunes blocks after ~24h | **All unspent coins + proofs** for the whole chain | **All sync blocks** since the node started (tx details still pruned after ~2 months) |
| Specs | 2 CPU / 2 GB RAM | 4 CPU / 8–16 GB RAM, 50 GB | 2 CPU / 4 GB RAM, 50 GB (grows) |
| Recovers other users | No | Yes (`megammrsync` host) | Yes (archive resync/export) |
| Export | MySQL | `.mmr` coin-history file | `.raw.dat` block-history file, MySQL |
| Uptime | Any | Must stay online (< 24h downtime) | Should stay online |

### Mega node

```bash
java -jar minima.jar -megammr -mdsenable -mdspassword YOUR_STRONG_PASSWORD
# Docker: add -e minima_megammr=true
```

Join the P2P network (default public peers list):

```
peers action:addpeers peerslist:https://spartacusrex.com/minimapeers.txt
```

Backfill the complete coin history by importing a recent `.mmr` export (< 1 week old) from
another mega node — ★ **only when a catch-up peer whose ARCHIVE covers the file's tip can serve full
blocks from there**, otherwise the node gaps and cannot restart (see "Chain splits" → import gap trap);
restart-test after every import, and allow ~6 GB heap for an unpruned mainnet file:

```
megammr action:import file:/path/to/megammr.mmr
```

A mega node is what `megammrsync` clients point at; it can also host public-facing MiniDapps
and create/post transactions on behalf of external users (see MEG below).

### Archive node

```bash
java -jar minima.jar -archive -data .minima -mdsenable -mdspassword YOUR_STRONG_PASSWORD
# Docker: add -e minima_archive=true
```

An archive node stores blocks **from the moment it starts**. To serve resyncs for any user,
first resync it from an archive node that has the chain back to genesis. Export for sharing:

```
archive action:exportraw file:archiveexport-ddmmyy.raw.dat
```

Verify archive integrity:

```
archive action:integrity
```

### Archive hard limits (what an archive CANNOT do)

- **Archive keeps COINS, not WITNESSES.** For blocks older than the unpruned window (~last
  13k blocks from tip), `txpow txpowid:0x...` returns `body.txn.inputs = []` and
  `body.txn.outputs = []`. Only block-level txpow (with `txnlist`) survives.
- Preserved: coin creation via the MMR (`archive action:addresscheck address:0x...` works back
  to archive genesis), coin state and value at creation, the spent block/timestamp of each
  coin, and the txpowid of the block containing the spend.
- NOT preserved: which coinids a deep-history transaction consumed, its output addresses and
  amounts, signatures, witnesses, proofs. **You cannot determine an old spend's destination
  from the archive alone** — the data is absent from the archive format itself, on every
  archive node. The only partial workaround is cross-referencing: for an outgoing spend at
  block N of amount A, look for coins CREATED at block N with amount A at addresses you can
  enumerate.
- **Commands that hang or hurt:**
  - `archive action:integrity` can run 3+ minutes on a large archive. Issue once, wait for the
    reply. Never poll it, and never fire it from a UI on a timer.
  - Concurrent heavy archive queries will OOM a JVM running with a bounded heap. Serialize
    them.
  - `txpow address:0x...` only searches roughly the last 13k blocks — it is NOT a full-history
    address index. For full history you need the MySQL export.

---

## MySQL export

Any node can export chain data to an external MySQL database for storage and querying beyond
the node's own pruning limits. Tables: `cascadedata`, `syncblocks`, `coins`, `txpow` (full
transaction detail, v1.0.41+).

```
# check connectivity
mysql action:info host:127.0.0.1:3306 database:archivedb user:archiveuser password:...

# store login so you can omit credentials afterwards
mysql action:setlogin host:127.0.0.1:3306 database:archivedb user:archiveuser password:...

# push new blocks/coins to MySQL
mysql action:update
```

`mysqlcoins` provides coin-specific export/queries against the same database. Start the node
with `-mysqlalltxpow` to include every TxPoW when MySQL autobackup runs. Check the node is on
the correct tip (`status`) before running an update. See `help command:mysql` for the full
action list (update, info, integrity, resync, wipe, ...).

---

## Cold storage (offline vault)

For large holdings: private keys live on a permanently-offline device; an online watch node
receives funds and builds transactions; the offline device signs.

Setup sketch (full flow in the official cold-storage guide):

```
# on the OFFLINE device (never connects to the internet again)
vault                                  # view 24-word phrase + 0x seed — write the words down
vault action:wipekeys seed:0x...       # wipe private keys from the node
backup file:nokeysbackup.bak password:...   # keyless backup for the online device
vault action:restorekeys phrase:"YOUR 24 WORDS"   # put keys back on the offline node
vault action:passwordlock password:... confirm:...  # encrypt keys with a password

# on the ONLINE device
restore file:nokeysbackup.bak password:...   # same wallet, watch-only (no keys)
```

Transacting: `sendnosign` (online, creates unsigned `.txn`) → USB → `sendsign file:...
password:...` (offline) → USB → `sendpost file:...` (online). `sendview file:...` inspects a
`.txn` at any time.

---

## MEG (Minima Enterprise Gateway) — pointer

MEG is a separate Java middleware service that exposes a Minima node over an HTTP/S API with
webhooks — triggers on on-chain events, custom endpoints, and a custodial Wallet API — aimed
at exchanges and enterprise integrations. It connects to the node via the RPC port and
requires the node to run with `-rpcenable -megammr -notifyalltxpow` (optionally
`-mysqlalltxpow`). MEG has a `-minkeyuses` startup parameter for the same WOTS-statefulness
reason described above. See the official "MEG" docs under Run a Node for setup.

---

- ★ **A MEG payout's "success" is not delivery.** `/api/pay_queue_tokenid` runs `send mine:true` and
  returns a txpowid plus `header.block`. That is the block the TxPoW was **built on**, not an inclusion
  height. The node log line `SYNC Transaction Mined` means local PoW finished. Inclusion shows later as
  `NEW Spent Coin` / `NEW Unspent Coin`. In production a payout was marked completed, and two days later
  another payout spent the **same input coin**, so the first never landed. Poll for on-chain inclusion
  (for example up to 5 minutes) before marking a payout complete, and mark it FAILED (retryable) if it
  never lands.
- **Prove an old payout after `txpow onchain:` stops working (about the cascade window, ~2000 blocks).**
  Use the coinid rule: coinid = hash(first input coinid, output index). Compute the payout's change-output
  coinid and run `coins coinid:<id>`. The **same amount** means the transaction was included. The **same
  coinid with a different amount** means a later transaction reused that first input and this one was
  dropped. A linear chain of change coins from one payout to the next proves each was included.

## Node-recovery decision tree

```
Is the node running and the wallet correct, but behind / on the wrong chain?
├── YES → chain resync, keep the seed:
│         megammrsync action:resync host:<your-megammr-host:9001>
└── NO ↓

Do you have a backup file?
├── YES → restore file:backup.bak password:...
│         (older than ~1 week? use megammrsync ... file:backup.bak to land on the tip)
└── NO ↓

Do you have the 24-word seed phrase?
├── YES → megammrsync action:resync host:<your-megammr-host:9001>
│                    phrase:"..." keyuses:<HIGHER than your true signature count>
│         ── keyuses too low loses funds; go generously high. anyphrase:true if non-BIP39.
└── NO  → the wallet is unrecoverable. Nothing on-chain or in any archive can restore keys.

After any restore: node shuts down → restart it → wait a few minutes to connect →
verify with:  status   and   balance

Coin visible but spend fails ("Script Missing from TxPoW")?
└── Untracked address on a megammr/fresh node:
    newscript trackall:true → coinexport (FULL coinid) → coincheck → coinimport track:true → spend

Corrupt/broken local DBs, chain state unrecoverable, seed is safe?
└── Stop node → move the -data folder aside → start clean → megammrsync with phrase+keyuses
    (same fund-critical keyuses rule applies).

Need history older than the node keeps?
└── Archive node (blocks/coins) or MySQL export (full txpow) — but remember: deep-history
    spend destinations are not recoverable from the archive (witnesses are pruned).
```

---

## Hard lessons from running nodes in production

Field-proven operational facts, each from a real incident or a security audit of the node. ★ =
funds or whole-node at stake.

### RPC and exposure

- ★ **Minima RPC is unauthenticated admin command execution unless you set a password, `rpc
  ssl:true` is a silent no-op (RPC is always plaintext HTTP), and the handler has historically
  run every authenticated request as ADMIN regardless of read/write mode.** Bind RPC to
  loopback, terminate TLS externally, and never run the MDS web UI with a default password on a
  public IP. Stock RPC binds **all interfaces** with no bind option — on a cloud box with no
  provider firewall it is internet-reachable full admin.
- ★ **The node executes EVERY `;`-separated segment of a command string and returns only the
  first result.** An RPC gateway/allow-list that validates only the first verb is a fund drain
  (`status ; send …` passes the check and the send executes — proven live). Validate every
  segment; a public gateway is an ALLOW-list (reads, track-only, relay of pre-signed txns) with
  wallet-send and seed operations deliberately absent, rate-limited per-IP and globally.
- **Treat inbound P2P as hostile input.** Audited failure modes include attacker-sized
  allocations from length prefixes, unbounded list loops in IBD/Greeting parsing, blocking DNS
  on attacker-supplied hostnames, peer-table poisoning via unbounded greeting peer lists, and an
  OOM path that halts the JVM. Keep nodes patched; expect that one malicious peer can stall an
  old node.

- ★ **A password-less RPC on 127.0.0.1 is reachable from any web page.** Stock RPC answers
  `Access-Control-Allow-Origin: *`, so a page can also READ the replies, and DNS rebinding (a name
  resolving to 127.0.0.1) drives it under its own origin. Always set an RPC password, even on loopback. Browsers send "simple"
  requests (a GET, an `<img>`, a form or `text/plain` POST) without a CORS preflight, and
  Host/Origin/Sec-Fetch-Site checks miss requests that carry neither header. Run such requests as a
  non-admin caller; require a custom header or `Authorization` (which forces a preflight — answer
  `OPTIONS` with 405) before a WRITE command or `quit` runs. Your own curl/ops one-liners then need
  the header too.
- ★ **Shared gateways in front of a node:** `txnpost burn:X` makes the NODE build and sign a second
  transaction paying X from its OWN coins; `txnimport file:<path>` reads any file on the box into the
  shared txn table; the txn table is shared, so a caller who knows another client's draft id can post
  or alter it between that client's import and sign. A gateway must refuse `burn:` and `file:`, allow
  `txnpost`/`txnbasics`/`txncheck`/`txndelete` only for ids imported through it (persist that set and
  delete evicted rows from the node), and refuse ANY `;` outright — some node builds keep a `;` inside
  a quoted value as one command (`txnimport id:a data:"0x00;txncheck "x file:secret.txn`), so the
  gateway must read names/params with the node's own command parser, never substring checks.
  See also `native-android-ipc.md` → command injection.

- ★ **Second-order injection: some commands paste parameter values UNQUOTED into a second command
  they run themselves**, so whitespace, `:`, quotes or `;` in a value become extra parameters of
  that inner command (a seed `phrase:` among them). Known builders:
  - `reset` (chainsync/seedsync/restore → `archive action:import file:…`);
  - `archive` import/importold/importraw (→ `archive action:resync … keys: keyuses: anyphrase:`);
  - `mysql` reset (→ `mysql action:rawimport file:…`);
  - `txpow` (→ `mysql action:findtxpow txpowid:…`);
  - the `-rescuenode` startup value (→ `megammrsync action:resync host:…`);
  - `signfrom`/`postfrom`, which take the transaction id out of the `data:` blob and paste it into
    `txnsign id:`/`txnpost id:`/`txndelete id:`. `txndelete` succeeds for an unknown id, so an
    id of `x;send …` ran a send with full rights.
  Restrict every such value to a strict charset (host:port; `[A-Za-z0-9._-]` ids).
- ★ **The node's JSON parser decodes `\u` escapes, and the `*from` builders and stored-command
  features re-run the decoded text.** `;` turns into `;` after any literal-`;` filter has
  already passed (affected: `sendfrom`/`rawfrom`/`rawtxnfrom`, `multisig` create,
  `createtokenfrom`, `sendpoll` stored commands, `mysql` setlogin). Reject any `\u` escape that
  decodes to `;` or a control character. A JSON array or object given as a state value
  serialises with its own quotes and can inject `port:`/`value:` pairs. Accept only strings,
  numbers and booleans as state values.
- **Commands a gateway or embedded terminal must never pass through:**
  - `rpc enable:` without a password, which turns RPC authentication off on every interface;
  - `rpc password:`;
  - `rpc action:adduser`, which adds a full-rights login;
  - `slavenode enable:`;
  - `webhooks action:add`, which sends node events to a URL;
  - `decryptbackup output:`, which writes the wallet DECRYPTED;
  - any file parameter (`file:`, `archivefile:`, `folder:`, `output:`) holding a UNC path
    (`\\host\share`, `//host/share`), because a Windows node will connect to that share.

### MegaMMR, archive, sync

- **MegaMMR needs ≥3 GB heap to run; loading an unpruned mainnet `mega.mmr` (~1.6 GB) needs ~6 GB,
  and building one from a full archive took 12 GB.** A fresh `-megammr` node is NOT seeded by IBD — it boots with an
  empty MegaMMR and answers EMPTY for every pre-existing address, silently defeating a
  gateway/read role. Seed it explicitly (`megammr action:export` on a donor → import), and make
  any read service refuse `megammr:true` queries on a node without one.
- **`megammrsync` auto-shuts the node down on completion — that is success, not a crash.** A
  resync wipes the MegaMMR (re-import after). Restoring from a backup file is plain
  `restore file:.. password:..`, never `megammrsync`. Completing IBD is not the same as having a
  MegaMMR.
- **Initial sync is weak-subjectivity:** IBD sync blocks are accepted on block-number/parent-hash
  linkage only — no MMR re-derivation, no PoW check (audit finding). Sync fresh or restoring
  nodes from hosts you trust and cross-check balances against a second source.

- ★ **A MegaMMR that falls out of step wedges a node onto its own branch — and it keeps mining.**
  See "Chain splits: detect, recover, clean up" below for the mechanism and the recovery.
- **Published seed-peer lists are untrusted input.** A node that fetches `host:port` lists at start
  must accept only exact `host:port` with port 1–65535, skip loopback/private hosts, bound the entries
  (e.g. 50, drawn afresh each time) and the bytes (e.g. 64 KB, dropping a cut-off last line), use
  connect/read timeouts (~10 s, ~30 s total), and let nothing escape the seeding thread — one bad port
  threw an uncaught exception that killed the embedding phone app at EVERY start. Don't gate seeding
  on a peer-check queue the node has just filled with its own dead saved peers (a node with ~55+ dead
  saved peers was never seeded), and retry within minutes when a fetch returned nothing.

- ★ **`megammrsync` times out on a wallet that tracks a large shared contract.** The server runs
  `coinexport` for every coin at every address you track. If the wallet tracks a shared time-lock
  contract (the Future Cash MiniDapp's
  `0xEA8823992AB3CEBBA855D68006F0D05B0C4838FE55885375837D90F98954FA13`, which every user's stakes sit
  at), the export takes more than 400 s, and the client's read timeout is hard-coded at **180 s**
  (`setSoTimeout(180000)`, verified in source). It fails with `Read timed out` against **every** host,
  which looks like a network fault but is not. Also, the resync resets chain state **before** it sends
  the request, so a failed attempt leaves the node with no blocks, no peers and no RPC until restart.
  Measured: 66 pubkeys took 1.6 s, 67 addresses without the shared contract took 10.7 s, and with it the
  request timed out.
- **Owned coins at a shared contract:** ownership is whatever the contract's state names. For Future
  Cash, the payout address is in **state port 2**. Untrack strangers' coins node-locally and reversibly
  with `cointrack enable:false coinid:<id>`. A resync or restore re-adds them, so re-run the check.
- **Pruned MegaMMR modes drop data silently (verified in source).** `-megaprune` discards every coin at
  a **non-32-byte** address (short sentinel or registry addresses), `-megaprunestate` discards every coin
  with state, and `-megaprunetokens` discards every non-MINIMA coin (such a node can serve the MINIMA leg
  of a pool and never the token leg). `status` reports `megammr` but **not** the prune flags. Before
  trusting a "not found", probe a MegaMMR source with a record you know exists. No coin-based registry
  survives all three modes, because only a stateless coin at a 32-byte address does, and a stateless coin
  carries no data.

- **A MegaMMR is filled only by running from genesis or by `megammr action:import file:<snapshot>` + restart.** A normal
  sync does not fill it, and `megammrsync action:resync` imports only the wallet's own coins. The snapshot loads
  whole into RAM and is rewritten every ~30 min; import refuses a file larger than free heap.
- ★ **One start WITHOUT `-megammr` deletes `megammr.mmr`.** Also: `-megaprunetokens` drops token coins (e.g. MxUSD);
  on a MegaMMR node plain `coins coinid:` returns `[]` — use `coins megammr:true coinid:`; allow long timeouts
  (150 s) for `megammr:true` reads.
- **Cost on desktop (measured):** a light node ~450 MB RAM / ~68 MB disk vs a running MegaMMR node ~2.6 GB RAM / ~1.1 GB
  disk (steady state; loading or importing an unpruned mainnet file peaks far higher — ~5–6 GB heap). `-megammr` runs alongside `-isclient -mobile -nosyncibd -limitbandwidth -blockaskeyuses`.
- **Only an UNPRUNED MegaMMR host can recover old non-wallet coins** (e.g. a dark pool's reserves); pruned public
  MegaMMR hosts cannot. Archive proofs come back pinned ~256 blocks behind tip, so never gate on proof age — let
  the node's `coincheck` decide; a lookup also returns coins that merely NAME the address in state (HTLC locks):
  skip those, don't reject the batch.
- **"No tip found" in a fresh node's log = it never found a peer** (firewall, unreachable peer list) — check
  connectivity, not the chain.

- ★ **Never signal a node that is saving.** `quit` does the whole save before it replies, and a
  MegaMMR save rewrites `megammr.mmr` in place. Cutting it leaves a truncated MegaMMR that loads
  without any error. Send `quit` and wait for the process to exit. For the supervisor pattern,
  see `references/desktop-node-embedding.md`.
- **`megammr action:integrity file:<f>` checks that a MegaMMR file is complete, not that it is
  authentic.** Import only from a trusted source, and confirm afterwards that the tip is on your
  chain.
- **"Your MEGAMMR is BROKEN" / "Your Cascade is BROKEN" at boot halt the node with exit code 0 on
  every start**, for example after importing a MegaMMR file newer than the node's blocks. A
  supervisor sees only "exited (0)". Started with `-mobile` (whose help text says "metrics
  only"), the node keeps running instead. The recovery is to turn MegaMMR off (this deletes
  `megammr.mmr`), start light, then re-import.
- **A node with hundreds of dead saved peers can take tens of minutes to try its seed peers**
  (~40 min was measured with ~250 dead entries). If a long-offline node sits at 0 peers, add
  known-good peers explicitly (`peers action:addpeers peerslist:host:port,…`) instead of waiting.
- **`-test` nodes create only 8 default keys** (not 64). Block-as-keyuses builds create **32**
  (each about 268M uses). Do not hard-code 64 in tests or key audits. Read `keys`. (Checked
  against node source.)

### Corruption and recovery

- **Cascade-corruption crash loop** (signature: `EOFException` reading Cascade → "Your Cascade is
  BROKEN"): moving only `databases/cascade.db` + `chaintree.db` aside is usually enough (keeps the
  wallet and MiniDapp data; the node rebuilds both by IBD) — otherwise move the data dir aside (reversible), boot fresh, re-seed peers (peer lists reset on
  container recreate), resync from a nearby archive node, re-import/rebuild the MegaMMR. Healthy
  disk/RAM does not rule out cascade corruption.
- **Diagnose a container crash-loop's duration by restart count × backoff, not the first error in
  the retained log** — Docker keeps old recovered incidents in the same log and a stale entry can
  misdate an outage by weeks.
- **Verify backups by their artifacts, not their schedule.** A backup cron ran "successfully" for
  months producing nothing (missing target dirs + missing container mount). Check the output
  directory the day after any backup change; never delete a large export mid-write (the writer
  keeps writing to the unlinked inode).

- **"Your Cascade is BROKEN.. please 'reset' your node" right after an archive import:** the node halts
  before RPC starts, so no command can run. Stop it, move **only** `databases/cascade.db` and
  `chaintree.db` aside (this keeps the wallet), and start it. It rebuilds cascade and tree by IBD.
  Verified afterwards with `archive action:integrity` (valid, 0 errors). Give that command's client about
  500 s.
- **Exit code 137 = OOM kill, not a Minima crash.** In the official image there is no `-Xmx`, so the JVM
  takes ¼ of the container/VM memory. An archive import needs more: recreate with an explicit
  `-Xmx8G` (state is on the bind mount, so recreating loses nothing) and give the Docker VM headroom.
  `-Xmx` is a ceiling, not a reservation.

### Docker specifics

- **Dockerised nodes advertise their internal bridge IP by default → peers can't dial back →
  stuck at a handful of outbound-only peers.** Fix: `minima_host:<public ip>` plus
  `minima_server:true` env (the official image reads `minima_*` env natively). It is not a
  firewall problem — but beware port-remapped siblings: advertising a public host on a container
  whose public port maps to a *different* container is actively harmful.
- **docker-compose v1 after an image pull: `stop` + `rm -f` + `up -d`, never bare `up -d`** (the
  ContainerConfig bug). And a whole-stack `up -d` resurrects a deliberately stopped service under
  `restart: unless-stopped` — bring services up individually.

- ★ **Cap container logs.** The default `json-file` driver has no `max-size`, and a fleet of chatty
  nodes filled the Docker VM disk in about 6 days. Log space does not show as reclaimable in
  `docker system df`. Use `--log-opt max-size=20m --log-opt max-file=5` per container (or a daemon-wide
  `log-opts`, which affects only newly created containers). Check a live container with
  `docker inspect -f '{{json .HostConfig.LogConfig.Config}}' <name>`: one node recreated by hand had
  `{}` and no caps.
- **"no space left on device": check the HOST disk first** (including an external drive holding the
  Docker VM image), and only then the VM image. A host disk that hits 100% can leave I/O errors in the
  VM's ext4. A clean Docker quit and relaunch runs `e2fsck -y` at boot and repaired it. Data on host bind
  mounts was never at risk.
- **Backups that quietly never ran:** a backup sidecar on a different Docker network than the node
  failed every night with `Could not resolve host`, ignored curl's exit code, and "succeeded" for
  45 days. Harden backup scripts: check curl's exit code, the node's own `"status":true` and a non-empty
  file. Write to a dot-prefixed `.wip_` name and rename only on success, so monitors never count a
  half-written export. Bound retention by count as well as age. Keep a free-space floor that skips
  rather than fills the disk. Use a `mkdir` lock so a slow export is never joined by the next run.
- **Disk co-tenants kill nodes.** A node box with a small disk died at 100% because a co-hosted IPFS
  mirror only garbage-collects unpinned blocks after a *successful* pin, and its snapshot had grown past
  the disk. Alert at 85% and 95%. Automated cleanup may touch only journals, package caches, old logs,
  dangling images and stale temp files, never node data folders or pinned stores. Keep growing
  sidecars off small node boxes.

### MySQL coins/txpow export (mysqlcoins / mysqlalltxpow)

- ★ **The coins table deliberately has no UNIQUE constraint on coinid** (one row per
  created/spent state). On any node rebuild or migration, **truncate the coins table before the
  node comes back up** or every coin double-inserts; then re-run `mysqlcoins action:update` and
  only then restart any downstream (explorer) syncer.
- **Long-running SELECTs hold metadata locks that block TRUNCATE** — check the process list and
  kill blockers first.
- **The MySQL export updates from the cascade, so it always trails the tip by ~2000 blocks BY
  DESIGN** — do not "fix" the lag.

### Public/router fleet defaults

- `-server` mode with inbound P2P (9001) open; MDS and RPC OFF; each node generates its own seed
  on first boot — **never share one seed across nodes** (a copied identity is a second live
  account: split messages, hijacked sessions). Routers stay light (no `-archive`/`-megammr`)
  unless deliberate. Open ports in the *provider's* firewall as well as the host. For network
  strength, ASN/geographic diversity beats node count behind one provider.
- **A redeploy must reproduce per-box config exactly** — deploy-script defaults rarely match any
  live box (heap, peer lists, MegaMMR flags). Read the live unit's ExecStart and pass every flag
  back, or the box silently drops out of its mesh.
- **A cold node's first RPC request after idle can time out; a warm retry answers in
  milliseconds** — never conclude a node is down from one short-timeout probe.

- **Verify an embedded node jar contains the subsystems you depend on before bundling.** A jar
  rebuilt from a fork branch without MDS shipped for 18 releases — no `mds` command, so the host app
  showed no MiniDapps (data was intact on disk). Check
  `unzip -l minima.jar | grep -E 'org/minima/system/mds/|network/keets/'` and run
  `mds action:list` on a throwaway `-nop2p` data dir.
- **Make the build refuse a version-constant drift.** A hand-kept `VERSION` constant reported the
  previous release for three releases; fail the build when it differs from the artifact version, and
  never derive the installed version from a jar FILENAME you didn't set.
- **Phones refuse cleartext HTTP except to loopback,** so any public endpoint a phone app calls
  (relay, DEX book, gateway) needs HTTPS. A wildcard-DNS name (`<a-b-c-d>.sslip.io`) gets a
  certificate without owning a domain, but it is not on the Public Suffix List, so Let's Encrypt rate
  limits are shared with every other user of that service.
- **Verify the box before redeploying.** A deploy script's final log-grep step can fail or hang after
  the node is already up; check service state, the jar's sha256 and a fresh heartbeat yourself, one
  box at a time, rather than re-running the deploy.

## Chain splits: detect, recover, clean up

From a November 2026 mainnet split in which one operator's own fleet built — and its repair tooling
defended — the heavier, WRONG branch for about 22 hours. Last common block **2417237**
(`0x000000A14A416372432D6FE70E5005F24A16E4211EEB20AE1E324068D93C7172`); the correct block 2417238 is
`0x00000007FCF597B44F9AED3B80DDC94A0A4C78864D07171490182B173ADFD091` (the lighter branch was correct).

- ★ **The heavier branch is not automatically the right one.** How it happened, in stages: one node's own
  MMR state went bad after a night of inconsistent cascade pushes from outside peers ("Failed block check",
  then "Invalid MMR Proof" — not a jar-version issue; the same jar elsewhere replayed those blocks clean);
  sibling nodes peered to it kept mining on it; two days later a `-megaprune` flag flip plus a MegaMMR import
  from the wrong chain wedged more nodes and fed the bad branch.
- **The wedge mechanism:** a MegaMMR out of step with the chain logs `MEGAMMR ROOT AND TXBLOCK ROOT DONT MATCH`;
  an NPE in `MMR.addEntry` / `MMRData.CreateMMRDataParentNode` (from `MegaMMR.addBlock` inside
  `TxPoWProcessor.recalculateTree`) leaves the tree half-updated; every honest block then fails "Invalid TxPoW
  Super Parents" / "Failed block check" — yet the node keeps mining its stale tip. The NPE was seen on Java 11
  and not on Java 17 with the same jar: run `-megammr` nodes on Java 17+, and grep `CreateMMRDataParentNode`
  first when a mega node stalls. A correct-looking `coins` count does NOT prove the MegaMMR is healthy.
  `-megaprune` must match the MegaMMR file's own settings.
- **Detect a split by the hash at a fixed height, never by tip lag** — during a split the correct chain looks
  "behind". Have each node publish `txpow block:<floor((tip-200)/1000)*1000>` and alert when two disagree;
  compare against checkpoints confirmed by independent operators.
  ```
  txpow block:2417238          # compare response hash across nodes and against published checkpoints
  ```
- ★ **Repair automation must never decide truth.** A watchdog whose reference was max(own tips, own explorer),
  with fallback peers = own boxes and a reconnect → restart → chainreset → reimport ladder, locked a whole
  fleet onto the wrong branch. Keep only reconnect (to EXTERNAL peers) and restart automatic; make resets,
  re-imports and re-clones manual, gated on a checkpoint-mismatch alert. One repairer per node. (systemd timer
  on a fresh box: `OnUnitInactiveSec=` alone never fires — add `OnActiveSec=`.)
- ★ **The MegaMMR import gap trap.** A node that imports a `.mmr` file (tip T) and then IBD-syncs is missing
  blocks T+1..cascade root: its cascade stops advancing (the ROOT DONT MATCH gap grows), it serves INVALID IBDs,
  and it cannot restart (`Your MEGAMMR is BROKEN (does not start T where tree ends N)`). Pruned nodes don't gap
  but still can't restart. An import is safe only with a catch-up peer whose ARCHIVE covers T; restart-test it.
  Never automate "re-import the MegaMMR" as a repair step.
- **Moving `cascade.db`/`chaintree.db`/`txpowsql` aside does not cure a poisoned MegaMMR** — it stalls again
  within minutes and fork peers re-seed the fork. What worked:
  - **Light node:** `megammrsync action:resync host:<a MegaMMR host verified on the correct chain>`, restart.
  - **MegaMMR/archive nodes:** build ONE MegaMMR node from genesis with `archive action:import file:<complete
    archive>` on a temp node with a big heap (12 GB; ~1 h 45 min for 2.42 M blocks), verify contiguity and a
    clean restart, then with each target stopped CLONE its chain files (`cascade.db chaintree.db txpowsql
    archivesql megammr.mmr`; KEEP each node's own `wallet`/`userprefs`/coin DBs), start with one catch-up
    peer whose archive holds the clone's tip, verify the fixed-height hash, restart-test. An unpruned mainnet
    MegaMMR file was ~1.6 GB (needs ≥6 GB heap to load); a `-megaprune` one ~0.28 GB. Older jars read newer
    files fine. Then re-track pre-existing coins (next section) — clones carry no "mine" marks.
- **`archive action:resync host:` always replays from the host's archive START** (no resume), and its reset
  step deletes the local archive DB first.
- ★ **A node started with `-connect` cannot SERVE `megammrsync`** (no P2P manager → ClassCastException → clients
  see only "Read timed out"); public sync hosts must run normal P2P. A `-connect` link can also drop silently —
  re-issue `connect host:<ip:port>`.
- ★ **`-nop2p` does NOT stop inbound connections** — a "hidden" archive was poisoned by inbound pushes. Hide a
  node with an unused `-port` (a firewall rule on that port also drops a container's outbound to it).
- ★ **Transactions made while on the losing branch never happened.** Their inputs are still unspent on the
  canonical chain. Re-verify every send, sweep and receipt journalled during the divergent window ON the
  canonical chain and redo the missing ones — ledgers said "sent" for payments lost this way.
- **Gate published `.mmr` / `.raw.dat` exports:** publish only when every checkpoint ≤ tip matches `txpow
  block:H` exactly (unreadable = FAIL), no block-check errors for 30 min, sibling tips within 5 blocks; reject
  an archive below 95% of the previous export; rewrite the `.sha256` on every publish. Never `chattr +i` a
  file a cron job replaces by `mv` — the `mv` fails and users synced from a stale pre-split snapshot for days.
- **Explorers keep the abandoned branch** after their backing node switches chain — see
  `ecosystem-tooling.md` → "Operating the open-source explorer stack".

## Wallets after a clone or re-import: untracked pre-existing coins

- ★ **Cloned chain files carry no "this coin is mine" marks.** They were built on a keyless node, and a
  node only scans NEW blocks for its own coins. After a clone, a MegaMMR re-import or a split repair, the
  wallet under-reports. The coins are safe on-chain but invisible, and anything that spends from the
  wallet fails ("waiting for confirmed source coin"). An empty `balance tokenid:<X>` on a service wallet
  that should hold X means **lost tracking**, not "out of tokens".
- **Rescan with `simple:true` addresses only.** Take `scripts`, keep `simple:true` rows, look each one
  up on an unpruned MegaMMR node, diff against `coins relevant:true`, then re-import. Non-simple rows are
  shared default contracts that every wallet watches (lotteries, multisig, DEX covenants). Counting them
  produced a bogus 160M MINIMA total. `megammrsync action:mydetails` missed some addresses, so use the
  `scripts` list.
  ```
  coins megammr:true address:<simple address>       # on an unpruned MegaMMR node
  coinexport coinid:<FULL 66-char coinid>          # on that MegaMMR node
  coinimport data:<response.data> track:true       # on the target node; check status:true
  ```
  A pruned node cannot `coinexport`. Export on a MegaMMR node and import on the pruned one.
- **Recovering a retired wallet's dust:** copy only its wallet DB into a fresh data folder, start a temp
  node on spare ports, `megammrsync action:resync host:<a MegaMMR node>` (no phrase), restart, connect,
  send everything to the current wallet, then stop the temp node. This is a second live copy of those
  keys, so never leave it running ("one seed, one signer").
