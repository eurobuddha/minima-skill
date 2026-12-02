# Cross-chain swaps & DEX trading engines — production lessons

Lessons from running a Minima ↔ Ethereum HTLC swap app (Android, MiniDapp and desktop builds sharing one
engine), an off-chain signed-order DEX whose fills settle as one co-signed Minima transaction, and an automated
market-making desk on top of both — with real money, on mainnet. ★ = funds lost or locked; ★★ = permanent loss.
Covenant basics are in `contracts-covenants.md` §9; this file is what breaks once real users trade.

The Minima-side dollar token is **MxUSD** (tokenid
`0x7D39745FBD29049BE29850B55A18BF550E4D442F930F86266E34193D89042A90`); "USDT" names only the Ethereum ERC-20 leg.

---

## 1. A hardened Minima HTLC leg (mainnet-proven)

```
LET version=1.3 LET owner=PREVSTATE(0) LET requestamount=PREVSTATE(1) LET requesttoken=PREVSTATE(2)
LET timelock=PREVSTATE(3) LET counterparty=PREVSTATE(4) LET hash=PREVSTATE(5) LET ownerethkey=PREVSTATE(6)
IF SIGNEDBY(owner) AND (@BLOCK GT timelock) THEN RETURN TRUE ENDIF LET secret=STATE(100)
ASSERT HEX(secret) EQ secret ASSERT LEN(secret) EQ 32
ASSERT SIGNEDBY(counterparty) AND (SHA2(secret) EQ hash) ASSERT STATE(101) EQ hash
ASSERT STATE(102) EQ STRING(owner) ASSERT STATE(103) EQ STRING(counterparty)
RETURN VERIFYOUT(@INPUT 0xFFEEDD9999 0.0001 @TOKENID TRUE)
```

(Shown wrapped; the deployed script is one line. One changed byte changes the address — keep every client's
copy byte-identical and gate it with a test.)

- **Party keys, amounts, timelock and hashlock live in the lock coin's state (ports 0–6), not in the script**, so
  every swap shares ONE script address. Scanners watch that one address; the claim transaction echoes the
  secret, hash and both parties in transaction state 100–103.
- ★ **Type-check before you length-check.** `LEN` of a STRING counts characters while `SHA2` hashes its UTF-8
  bytes, so a 32-character, 48-byte string passed `LEN(secret) EQ 32` alone (v1.2 had no length check at all;
  the first v1.3 had LEN only). The Ethereum vault requires a 32-byte preimage, so a non-32-byte secret can unlock
  one leg and never the other. `ASSERT HEX(secret) EQ secret` must come first (`EQ` across types throws).
- ★ **Enforce the 32-byte hashlock on BOTH sides in app code too:** a non-32-byte hashlock was silently truncated
  to bytes32 for the Ethereum call, letting a taker withdraw the maker's USDT against a different preimage.
- ★ **The claim branch has no deadline — and neither does the common Ethereum `HTLC.sol` `withdraw`** (its
  timelock check is commented out; only `refunded == false` is required). After a timelock, claim and refund
  race; "refund opens at T" never means "claim closes at T". All safety comes from timelock ordering (§2).
- **Claiming costs the notify output.** Output 0 must pay 0.0001 of the locked token to the fixed notify address
  with keepstate TRUE; a reconciler that books the full locked amount as received drifts by 0.0001 per claim.
- **Pay claim/refund proceeds to a plain coin: `txnoutput … storestate:false` on every output except the pinned
  notify output.** `txnoutput` defaults to `storestate:true`, and stateful payout coins were refused by a
  stateless-only AMM covenant, so swap proceeds could not fund a pool.
- **Before answering or claiming any lock, check its state TYPES** (owner/counterparty/hash are HEX, timelock is a
  NUMBER). KISS aborts on a missing port or a type mismatch, so a lock written with a wrong-typed port is
  unclaimable AND unrefundable — never lock your counter-leg against one.
- **Name the receiver's tracked address in the lock state** (one spare port, e.g. 253). A node keeps a coin only if
  its address is tracked or a state value equals a tracked address or one of its own keys; a receiver who appears
  only as a public key is never matched → the claim is never seen → phantom balance. Derive the address with the
  read-only `runscript script:"RETURN SIGNEDBY(<key>)"` and use `response.clean.address`: a key that arrived
  lowercase (e.g. off Ethereum) gives a raw `script.address` nobody tracks.
- **One transaction cannot create several locks with different hashlocks** — state is per-transaction, shared by
  all its outputs. Parallel locks = separate transactions on disjoint, explicitly chosen input coins.
- **Migrating a live covenant (v1.2 → v1.3):** negotiate the version in the take handshake, lock the new version
  only for counterparties that ask for it, advertise its liquidity in a new field old clients ignore, and make every
  scan, claim and refund cover BOTH addresses for as long as any old lock can exist.

## 2. Timelock ordering across chains

- ★ **Minima block time varies widely — derive the seconds guard from the FAST end.** Measured on mainnet
  (≈3,400 blocks, Nov 2026): 36 blocks took 17.9 / 29.6 / 43.2 min (min / median / max); 72 blocks took
  42.8 / 60.5 / 81.9 min and exceeded 60 min in about half the windows. Ethereum timelocks are wall-clock seconds.
- ★ **Widening one leg alone can hand the taker both legs.** Raising the Minima counter-leg from 36 to 72 blocks
  while the maker still accepted a USDT lock with ≥3,600 s left made the maker's MxUSD refund open AFTER the
  taker's USDT refund about half the time: refund USDT, then claim MxUSD with the revealed secret. Never change a
  block count without re-deriving the seconds check from a pessimistic block time, in every client copy at once.
  Fix slow claimers by cutting claim latency, not by stretching timelocks.
- ★ **The initiator must refuse to reveal into a counter-leg that is about to refund** (e.g. ≥600 s / ≥12 blocks
  left) — but a responder must NEVER be blocked from claiming once the secret is public, and a retry after the
  secret went out must not be blocked by the margin either.
- **Absolute `@BLOCK GT PREVSTATE(n)` timelocks work** on mainnet (thousands of swaps); the timelock is fixed at
  quote time, unlike `@COINAGE`, which starts counting when the lock coin is created.

## 3. The Ethereum leg

- **Read HTLC state with `eth_call` `getContract(contractId)` where `contractId = sha256(hashlock)`, not
  `eth_getLogs`** — free/keyless RPCs refuse log searches, and the deterministic id finds a leg, its
  withdrawn/refunded flags and the revealed preimage without scanning. (The same refusal is why a maker cannot
  discover locks addressed to it from Ethereum alone: the taker must notify it on Minima — see §4.)
- **In the common vault, a second `newContract` with a used hashlock reverts "Contract already exists" even after
  withdrawal, and `newContract` requires a future timelock** — a duplicated counter-leg costs gas, never a double
  payment. Verify such properties by `eth_call` replay against the deployed bytecode, not by reading a repo.
- ★ **Stuck lock after a gas spike:** a lock sent at 0.6 gwei sat unmined while the base fee rose ~50×, mined after
  its own deadline and reverted. While the lock is still usable, **re-price**: re-sign the SAME nonce at ≥110% of
  the current price. Once STRICT chain time is past the lock's own timelock, **cancel**: a 0-value, no-data
  self-transfer at the lock's nonce (21,000 gas, ≥110%). Automatic only — no user-facing "cancel swap" button.
- ★ **Never "skip" a nonce after an unknown send.** Marking a nonce burnt leaves a gap that strands every later
  transaction. Keep the raw signed bytes of the uncertain attempt and re-broadcast the same bytes; a same-intent
  retry must never sign a second payment.
- ★ **Two independent RPC endpoints must agree before revealing a secret or taking on a new liability** — one stale
  or hostile RPC can otherwise decide a reveal. One stale node must not block either.
- ★ **Gas sanity:** a fixed 500k gas limit × an inflated price forced a huge pre-hold, so new users' swaps refunded
  silently. Estimate, refuse an absurd price before signing (a hostile RPC can quote one; set the ceiling above
  your own highest legitimate tier so a real spike never blocks a claim/refund), and refuse to START a swap whose
  wallet cannot pay the gas of every step.
- **Canonicalize hash keys in ONE function.** Locks journaled as `lock:0x<hash>` but looked up as `lock:<hash>`
  (lowercase, no 0x) made re-price and cancel silently skip every real lock; unit tests used a bare hash and a
  mocked vault. Test journal changes with a real 0x hashlock end to end.
- **Free RPCs often return `null` for old receipts** — retry on the next tick; book Ethereum-side gas and transfers
  from receipts in FINALIZED blocks, never from estimates or opening balances.
- **Address poisoning is routine:** zero-value transfers from look-alike senders and fake token contracts sharing
  the real symbol. Count only the real contract address.

## 4. Maker / taker engine rules

- ★ **Honour locks priced on your own just-replaced order.** A maker that judges every incoming lock against its
  CURRENT price silently ignores any lock in flight when it re-prices; the taker's coins then sit until the ~2 h
  refund. Measured: a pegged maker re-priced 13 times in 162 blocks and stranded about 1 lock in 3. Keep a short
  history of replaced orders and accept a lock whose coin was created ≤ replaced-at-block + a grace (12 blocks
  worked); clear the history on withdraw/pause/halt/market switch; never remember an order replaced because of a
  price jump/stale feed.
- **Publish prices as exact decimals** (fixed dp, e.g. ≤10) — `0.0029105999999999997` from float math made
  "is this lock at my price" comparisons fail.
- **Decline loudly.** An ignored lock must produce a visible "declined: price moved" record on both sides; silence
  looks like a hang for two hours.
- **Stale makers:** a maker that stopped re-publishing stayed takeable for the whole 72-block scan window, so a
  taker locked into an order nobody would answer. Carry a keep-alive promise in the order (e.g. `ka` seconds),
  re-publish well inside it (600 s for a 900 s promise), and have takers ignore orders older than
  `ceil(ka/50)+6` blocks.
- ★ **A user's Withdraw must stay withdrawn.** A keep-alive loop re-published a market the user had withdrawn (in
  every build since the first). Store the user's "off" in its own key that only an explicit user Publish clears;
  automatic withdraws (pause, halt, stale feed) use a different flag.
- **Record-before-broadcast needs a definite-refusal path.** The swap row and secret are written before the lock
  is broadcast (correct — the lock may land). But when the node DEFINITELY refuses (`status:false` with an error
  such as "Insufficient funds"; not pending, not a timeout, not `istransaction:false`), close the row as
  "never locked" at once with the node's words. An unknown outcome stays open. A row recorded LOCKED whose
  broadcast failed was de-duplicated out of every retry forever.
- **Clear ghost rows only with chain evidence:** past its own timelock by a margin, no coin for its hash at ANY
  HTLC address version, no claim/refund event recorded. A read failure leaves the row alone; a spent lock coin is
  not "never locked".
- ★ **Splitting a sell into parts: the wallet only spends coins with ≥3 confirmations.** A sweep started part N+1
  once part N's lock had ONE confirmation; part N's change was not yet sendable and the node answered
  "Insufficient funds". Wait (bounded) until `balance` SENDABLE covers the next part, read through the same
  channel the lock's `send` uses. Better: lock parts in parallel from disjoint pinned coins, best price first
  (not largest first — the larger part may sit at a much worse price); a refused part never stops the others;
  report exactly which parts went out.
- **The ETH-first taker needs a little MINIMA.** After locking USDT the taker notifies the maker with a dust MINIMA
  transaction carrying the hashlock; a new user holding only USDT+ETH fails that notice silently and the swap
  stalls to refund. Check for spendable MINIMA (or fund it) BEFORE anything is locked.
- **Dust floors:** a minimum make size ($5) and take size ($1) on both sides of the book; a 0.0077-dollar bid
  derailed a multi-part sweep.
- ★ **Persisted swap identity vs the node's keys.** An app that persisted its swap address/pubkey (from a one-time
  `getaddress`) kept trading after the node was re-seeded with different words: publishing, locking and the whole
  ETH side worked, but claims TO you and refunds BY you (the money-in directions) failed; the counterparty
  claimed and then refunded. Verify ownership continuously and halt — but a key list proves "not owned" only when
  it is complete (the reply's `total` reported and met, every element a well-formed key), and a "not owned"
  verdict needs a second complete read at once. A single short read halted a healthy install.
- **Send a counter-leg's change to a fresh node address, never to the persisted swap identity**, and route a
  wallet-keeper split only to an address the node is proven to own, checked right before the send.
- **Engines shared across hosts drift.** Vendor engine files byte-identical with a `--check` drift gate; any
  hand-maintained snapshot of the engine inside another app silently misses every security fix.

## 5. Off-chain signed orders, co-signed fills

Design that worked: orders are signed envelopes (an app Ed25519 key — **never the node `sign` command, which
burns a WOTS leaf per order**) relayed over plain HTTP relays; a fill is ONE two-party Minima transaction the
taker builds and signs, then the maker's background service co-signs and posts (transaction mechanics in
`transactions-utxo.md` → "Two-party transactions"). Fills settled in 3–5 s.

- ★ **Maker change:** the maker counted as "my change" any output at an address in its `scripts` table — an HTLC
  address (= burn) or a `newscript`-ed counterparty script (= theft). Count only your own input addresses or the
  order's pay-to address.
- ★ **Taker signing:** sign only with your own named keys (never `txnsign publickey:auto` on a foreign-built
  transaction), and refuse an order whose "maker coins" are your own. `newscript` of an address your node already
  knows as a simple wallet address REPLACES the row as non-simple — refuse counterparty scripts equal to yours.
- ★ **Read input state from the witness MMR-proof coin, not `transaction.inputs`.** The VM runs on the proof coin;
  the declared input's state is not tied to it, so a taker could blank it and pass a "no stateful inputs" check.
- ★ **A take is settled only by an ON-CHAIN spend of your coin.** A "taken" reply, or a mempool-only spend, left the
  maker a free option on the taker's signed half. Spent on chain = settled; mempool only = look again; unspent
  everywhere = spend it back to yourself (void).
- **`txncheck` before co-signing** (signing a doomed transaction burns a leaf); the maker never co-signs a take the
  taker has not signed; a taker's coins inside a signed-but-unposted take are NOT in the mempool, so every further
  take must exclude them itself.
- **A sweep that takes several crossing orders must count every SENT take against the amount** (unanswered =
  possibly filled) so it can never over-buy.
- **Ownership attestation:** a maker can advertise coins it does not own (copied from the chain). Have the maker
  sign, once per backing address, a statement binding that address's key to its maker identity, and verify it on
  the taker's node.
- ★ **A cancel must reach EVERY relay.** Counting a cancel done when ANY relay accepted it left cancelled orders live
  on two of three relays (POSTs on dead keep-alive sockets silently never arrived). Fresh connection + retry for
  POSTs, and a periodic sweep that reads each relay's book and re-sends your state for anything it still shows
  live. Verify order fixes against the relays, never only the local DB.
- **Maker heartbeat:** orders carry an expiry (45 min worked), are re-signed before it, and takers hide makers silent
  past it — otherwise an offline maker's book looks live.
- **Signed envelopes must be verified over the exact received bytes.** Android `org.json` re-serializes with `/`
  escaped as `\/`, so a strict verifier refused every envelope after a parse/re-serialize round trip.
- **Old coins:** a light taker cannot spend a maker coin older than its ~1024-block window ("CoinID not found").
  Either the maker refreshes backing coins (self-send) before they age out, or the maker hands over the coin proof
  (`coinexport` → `coinimport track:false` / `txninput coindata:`), or the taker runs a filled MegaMMR — see
  `transactions-utxo.md`.

## 6. Reconciling a trading wallet to the chain

- **`history relevant:true` misses third-party trades against your own pool** that happened while your node was off
  or syncing: on start the node syncs older blocks as coin changes only, so those trades never enter history.
  Book the gap from the pool's own coin chain (reserve before vs after), and note a gap is only visible once the
  next recorded trade arrives. Two review rounds found double-count paths in the first version (a gap inside a
  history still paging, two trades in one block, an unconfirmed rival row) — review real-money accounting code
  BEFORE installing it.
- **Imported HTLC locks distort the node balance.** `coinnotify`/`newscript` on a shared lock address makes
  `balance.confirmed` exceed `sendable` by exactly the locks' sum, and a lock imported with `track:true` and then
  spent stays "unspent" in the node's balance until a resync (see `diagnostics-recovery.md` → phantom balance).
- **Tie out exactly, never "fitted".** Keep balances the desk cannot see (other venues' sub-accounts) outside the
  tie-out explicitly rather than plugging differences.
- **Never boot a trading engine's integration test against a node that holds real funds.** An engine "frozen quote"
  test auto-targeted the first local node it found and ran `vault action:seed` and `seedrandom` against a custody
  wallet 66 times before anyone noticed. Test harnesses must refuse unless an explicit test node is named.
