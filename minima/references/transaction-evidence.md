# Transaction evidence & wallet-app engineering — hard lessons

Lessons from building and reviewing many production wallet, NFT, DEX, pool and shop apps on
Minima. Everything here was learned from a real bug, a failed review finding, or verified node
bytecode. The theme: **a Minima app must treat every node reply as evidence to validate, never
as a verdict to trust** — and must persist its own intent durably before it signs anything.

---

## 1. What a post result actually is

- **`txnpost` returns `TxPoW.toJSON()`** — the top-level `txpowid` is the transaction's ID, the
  transaction state is at `body.txn.state`, output `tokenamount` is a **string**, and
  `storestate`/`spent` are **Booleans**. Output coinids are derived from the first input plus
  the output index.
- ★ **A positive reply without a transaction ID is malformed, not success.** `status:true` with
  no response body or a missing/empty TxPoW ID has been observed; a strict receipt predicate
  (typed Boolean status + 64-hex-character TxPoW ID) must gate anything that advances state.
- ★ **The mined TxPoW ID can differ from the returned one.** `sendpost`/`txnpost` return the
  TxPoW *before* asynchronous mining, and mining changes the TxPoW ID (`txnbasics` calculates
  it; `txnlist` returns the named row's transactionid). If the returned ID never gains chain
  proof, search bounded `history` pages for the **exact saved transaction** (full input/output
  match) rather than concluding failure.
- **`txncheck` on newer nodes** returns `valid.signatures` as an **array** plus
  `allsignaturesvalid` as the aggregate boolean — gate on the aggregate, not the array.

## 2. Proving a transaction actually happened (or didn't)

- ★ **Input absence is NOT confirmation.** "My input coin is gone" can mean anything. Confirm by
  polling the **exact expected output**: correct coinid, destination (match `miniaddress`
  exactly for Mx forms, then use the receipt's canonical hex address on-chain), tokenid,
  `tokenamount`, `storestate`, unspent status, and preserved state. A missing list, malformed
  row, `status:false`, or empty reply can never display success.
- ★ **`history` is not proof of chain inclusion** — it returns TxPoWs relevant to you, including
  ones that never made it. For inclusion use **`txpow onchain:<txnid>`** and require ALL of:
  Boolean `status`/`found`, a **nonzero 32-byte hex block ID**, a positive block height, and
  `tip − block == confirmations`; treat depth ≥ 3 as the usual settlement bar
  (`GlobalParams.MINIMA_CONFIRM_DEPTH`). A cached history row's block number is display data,
  not confirmation.
- ★ **Never infer failure from a timeout, elapsed time, absence from history, or a
  still-unspent input.** All four have produced false "failed" verdicts followed by double
  spends/retries. An uncertain outcome stays **UNKNOWN** — keep the reservation, surface it, and
  resolve only with receipt + inclusion evidence.
- ★ **Never schedule `txndelete` from a timeout** — signing/posting may still be executing and
  the delete races it. Delete only on a *definite* build-stage rejection.
- **Confirmed output spent onward before your first poll** cannot be proven by an unspent
  lookup; inclusion proof of the original transfer is what settles it.

- ★ **Output coin ids alone are NOT receipt proof.** Coin ids derive from the first input + output index, so two
  conflicting transactions spending the same first input produce the SAME output coin ids with different
  contents. A retained lock whose input had already been consumed by a confirmed 20-input consolidation looked
  "pending" forever. Check the canonical transaction and the output's actual address/amount/token/state.
- ★ **`coins` never returns a spent coin and answers `[]` with `status:true` while the chain tip is null**
  (during a resync/restore). An empty reply is neither "spent" nor "gone" — gate on a non-null tip first.
- **`coins coinid:` for a coin that is not yours searches only the unpruned window (~1024 blocks)** — never use it to
  judge whether a counterparty's coin exists; a valid `txncheck` `valid.mmrproofs` is the evidence. (A gate that
  required the lookup refused every honest take paid from an older coin.)
- ★ **Node commands have no timeout.** `send` takes the DB read lock for coin selection and can wait indefinitely
  behind the write lock (block processing, DB load/save); the only bounded wait is 120 s for `mine:true`. A
  double-payment path rested on a false "~180 s write timeout" assumption. Before letting a user pay again,
  prove the node is ANSWERING (a cheap read-lock probe) — never infer a dead send from elapsed time.

## 3. The durable-journal pattern (what reliable wallets converged on)

Every financial flow that survived review follows the same shape:

1. **Freeze and validate the public intent** (inputs, outputs, token, amounts, burn) from the
   values the user actually reviewed — never re-read mutable UI/selection state later.
2. **Persist the intent and reserve the exact input coinids atomically** (one SQLite
   transaction) *before* building or signing. If the write fails, the flow stops.
3. Commit a **POSTING** marker before `txnpost`/`sendpost`. After this point any ambiguous error
   keeps the reservation — it is evidence of a possible broadcast.
4. Save the **strict receipt** before reporting POSTED; commit receipt + inclusion evidence +
   visible status **in one transaction** when confirming.
5. On restart, an earlier process's PREPARED attempts become NOT_SUBMITTED explicitly; recovery
   is **read-only** (bounded history scans — e.g. 4-entry pages, 4-page batches, an
   oversized-response shrink path, capped polling such as 20 × 20 s) and never re-signs or
   replays automatically.
6. Different flows sharing coins (quick send, consolidation, custom sends) must check each
   other's reserved input IDs **in the same database transaction** so two attempts can never
   claim the same coin.

## 4. Burn traps

- ★ **Duplicate burn:** passing a burn parameter to the post step asks the node to build a
  **separate** burn transaction. If your builder already reserved the burn inside the selected
  inputs, the user is charged twice. Subtract burn in your own change OR delegate it, never
  both.
- **`sendnosign` deliberately disables burn signing** — you cannot obtain an unsigned
  token-burn plan from it (the signed `send` dryrun path may sign a separate token-burn
  transaction). Plan token burns as explicit Minima inputs in your own construction.
- **`sendnosign` divides each amount by `split` with no rounding remainder** (unlike `send`,
  which constructs a remainder output). For non-divisible amounts use `split:1` with an
  explicit `multi` list of exact outputs. Token amounts need known precision (0–44 decimals);
  if precision is unavailable, refuse rather than guess.

## 5. The unsigned-send command family

`sendnosign → sendview → sendsign → sendpost` is the node-native way to build, inspect, sign
and broadcast without hand-rolling txn construction:

- `sendnosign` writes an unsigned transaction file using **native coin selection and
  wallet-owned change** — validate the unsigned plan (recipient, exact amounts, token, change
  addresses) before signing.
- `sendsign` signs the main (and burn) transactions and writes the resulting file **without
  broadcasting**; `sendview` verifies a file's contents.
- `consolidate tokenid:0x00 ... dryrun:true` returns the node's native consolidation selection
  without signing or posting — validate a frozen copy (every output a default wallet address),
  then reserve those inputs through your own journal before executing.
- **Validating "this change address is mine":** `checkaddress relevant:true` also counts
  **watched** scripts, so it does NOT prove ownership. Query `scripts address:<addr>` and
  require `default:true`, `simple:true` and a public key. A simple wallet script is **exactly**
  `RETURN SIGNEDBY(<pubkey>)` — compare the whole script, never `contains(pubkey)` (a hostile
  script can embed your pubkey).

## 6. Async-callback hygiene (where wallet bugs actually live)

The single most repeated review finding across every app, in several disguises:

- ★ **A delayed node reply must not act on state that changed since the request.** Late
  `getaddress` responses overwriting a hand-edited change-address field; a reviewed send
  submitting a *different* token because submission re-read live selection; image/mode fields
  read only after `getaddress` returned, minting unreviewed content. The fix is always the
  same: **capture/freeze the reviewed values when the user approves, tag each request with a
  generation/owner token, and drop stale callbacks** (manual edits and newer requests
  invalidate older ones).
- Build the full command string **before** the first async hop, not after.
- **Strict reply validation before mutating anything:** reject null, missing/false/string
  `status` (require `Boolean.TRUE` — some paths return status as a string), non-array where an
  array is expected, malformed rows, duplicate IDs, and mismatched tokens. A failed or
  malformed balance/coin read must **preserve** existing state — never clear listings,
  collections or caches on a failed read, and never let an empty reply "confirm" emptiness.
- ★ **Command injection:** token IDs, addresses and amounts get concatenated into node command
  strings. Validate them first (hex grammar, no whitespace/semicolons/command syntax) — a
  "token id" of `0x00;vault` is a command. Reuse one strict gate everywhere.
- **Bound every render of node data.** Synchronously rendering unbounded persisted output
  (e.g. a logs view reading every stored event into one text widget) has crashed both app and
  embedded node. Page it.
- **History pagination:** advance with the node's own `offset + rows-returned`, never your
  accumulated *filtered/stored* row count — filtering non-transactions desynchronizes the
  offset and silently skips pages. Validate whole pages; a failed page must not be skipped as
  if empty.

- ★ **Record evidence at sight; defer only the verdict.** A payment matcher that waited (N blocks, "until orders
  are read") before recording a coin lost payments: `coins` lists only unspent coins in a bounded window, the
  recipient's own wallet may spend a coin once it is 3 blocks old, and a phone app scans only while visible.
  Store every matching coin the moment it is seen; hold the decision ("settling", hand check) instead. Accept a
  fix only if a scenario table run on the RELEASED build and the new one shows every row "same or safer AND no
  less available".

## 7. Token metadata is polymorphic

A token's `name` field may be a plain string, a JSON **string** containing serialized JSON, or
a nested/enveloped object (with `name`, `url`, icon fields, collection metadata). Apps that
treated it as a literal label lost icons and crashed on nested forms. Parse all shapes the way
the core wallet's TokenMeta does (object → fields; string → try JSON decode → fields; else
literal), keep genuinely plain names literal, and take the token's identity from the **outer**
node `tokenid`, ignoring any tokenid claimed inside metadata. Display fallback for a missing
name: the token ID itself (in full, copyable).

## 8. Protecting seeds and reports in app UIs

- Seed/passphrase dialogs need `FLAG_SECURE`, cleared text on pause, and disabled text
  selection — and a host app's global screenshot policy can silently clear `FLAG_SECURE` on
  resume, so sensitive screens must re-assert it.
- **Quote untrusted text before composing it into reports.** Node errors, backup notes and
  imported addresses can contain line breaks that masquerade as your app's own report lines
  (a classic injection). `JSONObject.quote` is reversible and sufficient; keep valid hex
  addresses literal.
- Backup containers deserve strict schema validation: duplicate field/index rejection, exact
  nonnegative integer counters, UTF-8 validation, size bounds, fixed salt/nonce/tag sizes and
  a KDF iteration cap. Distinguish "valid payload, counters temporarily unavailable" (retry)
  from "damaged backup" (refuse) — mislabeling the first as the second makes users discard
  good backups.

## 9. Reconciliation and balance attestation

Methods that tied production books (wallets, AMM pools, a DEX book, a bridge) to the chain to the last
grain.

- **The balance tie is the proof.** Rebuild every flow for the wallet's addresses, replay it, and require
  replayed balance == node balance **exactly**. For a whole wallet: list `scripts`, keep the `simple:true`
  rows (usually 64), pull each address's history from an explorer index, de-duplicate by txpowid, and
  replay the net flow. On a production custody wallet the replay matched the node to every decimal. The
  node's own `history` covers only what this node saw (after a re-clone, just a handful of rows), so it
  is not a book.
- **Explorer indexes have holes even when "up".** A whole trade was missing from an address search, so
  its receipt was never counted while the later spend of its change coin was. The balance tie computed
  from the same documents cannot see this. Cross-check every address with the archive and **abort** if
  the archive is unreachable. "Could not check" must never read as "nothing missing".
  ```
  archive action:addresscheck address:<0x address>     # authoritative created/spent coin events
  ```
- **When a TxPoW body is no longer stored, book the row from the archive's coin events.** An archive is
  complete for **coins** but does not keep every transaction body (`txpow txpowid:` → "TxPoW not
  found"). The `addresscheck` coin events are the authoritative record. The coinids stand in for the
  txid link. Date the row from the block header (`txpow block:N` → `header.date`).
- **Never date a block from an archive MySQL `timemilli`.** It is the row's **insert** time: bulk-imported
  history all shares the import date. Use the block header's date.
- **Relevant ≠ owned (verified in source).** A coin is relevant if its address is tracked **or any state
  variable holds one of your addresses or keys**, so `confirmed` can include pool reserves or strangers'
  stakes. `sendable` = confirmed AND at a simple address you hold the key for. Report `sendable` as the
  wallet balance, and report pool or contract positions separately from their own state.
- **Unspent ≠ delivered, and a ledger flag ≠ delivered.** Receipts and NFTs are spendable, so check
  per-address *history* (received, then possibly moved on), not just an unspent lookup. An automated
  pipeline's `sent` flag was wrong several times (marked sent, never on-chain): verify on-chain with
  `coins megammr:true tokenid:<id> address:<recipient>` plus history.
- **An outage must produce PENDING, not FAILED.** When the explorer or archive is down, verifiers that
  record Minima legs as pending (null) avoid "these trades never happened". The consequence is that a
  close run during an outage looks complete and proves nothing, so check the data source is answering
  before you start.
- **Don't wire management figures into a chain-tied ledger.** A "capital base" that exists only in a
  spreadsheet (the chain showed only a transient passing balance) belongs in a labelled memo beside the
  chain-verified positions, never as a tie line.
- **Reserve attestation (an MxUSD-style backed token):** circulating supply and "surplus" are
  **residuals** (fixed supply minus declared holdings), so every error in a declared bucket lands in them
  pound for pound. Read inventory buckets **live**: static declared numbers in a config went stale with
  every swap and published ratios off by ±10 points, in both directions. Two double-count traps: a
  wallet's total already includes its locked LP position (count the total **or** a pool bucket, never
  both), and a float repaid **in kind** (in the token, not in USDT) must appear once as issued and never
  as a USDT outflow. The surplus is **not** fee income: buying the token back below par retires a
  liability without cash arriving.
- **The Ethereum leg reconciles exactly and is third-party verifiable.** Scan ERC-20 `Transfer` logs for
  your wallets, drop transfers between your own wallets, subtract contract deposits, refunds and payouts,
  and require external in − out == `balanceOf` to the cent at one snapshot block. Dump `getDeposit(id)`
  for every id up to the contract's counter and diff it against your DB: deposits refunded on-chain were
  found missing from the operator DB. Use an archive-capable RPC, because some free RPCs refuse
  historical `eth_call`. Flag zero-value **address-poisoning** transfers from lookalike addresses in the
  book.
- **Spreadsheet output (openpyxl → Excel "recover this workbook"):** a string cell starting with `=`
  becomes a formula, a styled cell with value `None` or `""` serializes invalid, and load-and-resave
  round-trips are fragile. Build a fresh workbook, give blank styled cells `" "`, and before shipping,
  grep the sheet XML for `<f`, self-closed `t="n"` cells and `inlineStr` cells without `<is>`. openpyxl
  re-reads its own broken output fine, so test with the sheet XML.

## 10. Reservations, payouts and finality from a server

- **Release an input reservation by what the node said:** if `txnpost` was refused (`status:false`,
  not pending, nothing broadcast), free that transaction's claims at once. If the post was
  unanswered, pending or uncertain, keep the claim, and release it only after a wait (e.g.
  10 min) once the node shows the coin unspent AND not in its mempool. Freeing too early
  double-spends. Holding forever leaves a refused post locking pool reserves and wallet coins.
- **Payout service shape that survived several adversarial reviews:**
  - Claim each send with a random per-request token; only that request may record the result.
  - Treat a timeout as "sending" (unknown). An operator may release the payout only after a fresh
    `TxPoW not found`.
  - Keep released transaction ids and watch them (e.g. 7 days). One that lands later restores the
    item to "sent", so it is never paid twice.
  - Confirm at a fixed depth (3 blocks). Alert once if there is no confirmation after 24 h.
  - Re-read entitlement, dispute, ledger and wallet state inside the claim.
  - Pause payouts for 24 h after a payout-address change.
  - Make the ledger append-only with DB triggers that refuse UPDATE/DELETE.
  - Store the txpowid BEFORE the final state write.
- ★ **`verify` proves that a public key signed the data. It does NOT prove that an address belongs
  to that key.** Binding a payout address by "sign this with your key" lets the signer name any
  address. Derive the address from the key yourself, or require a signature from the address's
  own key. Sign and verify the hex of the UTF-8 text (`sign publickey:<k> data:0x…`).
- **Payment matching for shops:** read payment coins oldest first, judge coins of one block by coin
  id (never `Number()` of amounts), and keep a payment seen before its order (bounded) until the
  order is read. Tie each payment to its order with a per-order secret committed in a state port,
  so another buyer's coin carrying the same reference cannot pay or hold it.
