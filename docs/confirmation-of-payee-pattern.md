# The Confirmation of Payee Pattern for Agent Payments

A reusable pattern for letting an autonomous agent pay invoices on an EVM chain
**without giving it unlimited, unaccountable spending power**. This is the design
behind [PaySure Agent](https://github.com/Ajengayukusu/paysure-agent) on the
Aevum testnet (chain 44005), written up so other builders can adopt the same
structure in their own projects.

## The problem

An agent that holds a key (or a token allowance) can usually pay **any address,
any amount, at any time**. Two failure modes follow:

1. **Wrong payee.** The agent is told to pay "Sari Bakery" but only holds a raw
   address. A typo, a hallucinated address, or a swapped address book entry sends
   funds to the wrong place — irreversibly.
2. **Unbounded spend.** A bug or a prompt injection turns into a drained wallet,
   because nothing on-chain limits how much the agent may move per payment or
   per day.

UI-level warnings do not fix either problem. Both have to be enforced by the
contract that moves the money.

## The pattern — three components

### 1. A Confirmation of Payee registry (`PayeeRegistry`)

A name → address directory that the payment contract consults on every payment:

- A payee **self-registers** its own name → address binding.
- Names are **case-insensitive** (normalized before storage and lookup), so
  "Sari Bakery", "sari bakery" and "SARI BAKERY" are the same payee.
- Registration is **globally unique**: the first registration of a normalized
  name wins, so nobody can squat or shadow an existing payee's name.
- The payment contract checks the binding **twice**: when an invoice is created
  (the named payee must exist and match) and again when it is paid.

### 2. Session budgets (`AgentInvoicePay.grantSession`)

The owner does not give the agent an open allowance. The owner grants a
**session** with hard caps, enforced on-chain on every payment:

- per-transaction cap,
- daily cap (UTC calendar-day window),
- per-payee daily cap (max total to one payee per day),
- an expiry timestamp,
- a per-agent payee **allowlist**,
- instant **revocation** (kill switch) by the owner.

Payments revert when any rule is violated — the agent cannot exceed its budget
even if its off-chain logic is compromised.

### 3. Exact-amount invoices with provable receipts

- An invoice names a registered payee and an **exact amount**; underpayment and
  overpayment both revert (`AmountMismatch`).
- Every payment stores an on-chain **receipt** (payer, agent, payee, amount,
  timestamp), and a watcher tracks each payment from `Seen` to `Finalized`
  against the chain's finalized block, so "paid" is a provable state, not a
  log line.

### Optional: gasless payment via EIP-3009

The funds owner never has to send a transaction. The owner signs an
EIP-3009 `ReceiveWithAuthorization` off-chain — with the authorization **nonce
bound to the invoice** (`keccak256(abi.encode(contract, orderId))`, so a
signature is valid for exactly one invoice) — and the session agent relays it:

```solidity
payInvoiceWithAuthorization(orderId, amount, validAfter, validBefore, v, r, s)
```

The session rules apply to the relayer, and the token contract verifies the
owner's signature. The live demo implements this as a two-wallet flow:
*Sign gasless (owner)* → *Relay gasless (agent)*.

## Integration guide

1. Deploy `PayeeRegistry`.
2. Deploy `AgentInvoicePay(token, registry)` with your ERC-20 (an EIP-3009 token
   is required only for the gasless path; the approve path works with any
   ERC-20).
3. Payees register their names in the registry.
4. The owner approves the payment contract for the token, then calls
   `grantSession(agent, perTxCap, dailyCap, perPayeeCap, expiresAt)` and
   `setPayeeAllowed(agent, payee, true)` for each allowed payee.
5. A merchant creates invoices with `createInvoice(orderId, payeeName, payee,
   amount, expiry)`; the agent pays with `payInvoice(orderId, amount)` or the
   gasless path above.
6. Read `receiptOf(orderId)` / the `Paid` events for provable payment state.

## Security considerations

- **Name normalization is the security boundary.** If names were case-sensitive,
  look-alike registrations ("Sari Bakery" vs "sari bakery") would defeat the
  registry. Normalize before hashing, everywhere.
- **Anti-squatting is a trade-off.** First-registration-wins prevents shadowing
  but lets an unrelated party register a famous name first. For a production
  system, pair the registry with an off-chain identity check or a challenge
  period; for a hackathon/testnet scope, self-registration keeps the flow open
  and auditable.
- **Caps use UTC calendar days**, not rolling 24-hour windows. This is simple
  and predictable, but an agent can spend the full daily cap at 23:59 and again
  at 00:01. Choose the window semantics deliberately.
- **The gasless relayer must be the session agent.** The owner's signature
  authorizes the funds, but the session caps are checked against the relayer —
  so a leaked signature cannot be replayed by an arbitrary third party to move
  money outside the session rules (and its nonce ties it to one invoice).

## Known limitations of the reference implementation

- Refunds are **bookkeeping only** (`recordRefund` stores a reference; the
  refund itself is a normal token transfer by the merchant).
- Sessions belong to a **single contract owner** (the funds holder). Multi-owner
  or DAO treasuries would need the session model extended per-owner.
- The registry is intentionally minimal: no name expiry, no transfer of names.

## Reference

- Contracts: `src/PayeeRegistry.sol`, `src/AgentInvoicePay.sol` in this repo
  (MIT-licensed base: the QDay Aevum starter kit by PQA Labs).
- Live on Aevum testnet: registry `0x4A31fD9169E2DFaBB0763c1E8B38B24eC516780A`,
  `AgentInvoicePay` v2 `0xeEBa81989B929F21354851a0F00F92239f5faCC8`.
- Interactive demo: https://ajengayukusu.github.io/paysure-agent/ — the
  "Try it live" panel performs every step of this pattern from a visitor's own
  wallet, including the gasless sign-and-relay flow.
