# Fee Model — Pricing the PQ Byte Axis

**Status:** design (Workstream 2 capstone)
**Scope:** how transaction fees must increase so that the fee market, not
congestion, absorbs the validator-node load added by ML-DSA-65 signature
sizes. This prices the byte axis that WS1 deferred
([`size-impact-analysis.md`](size-impact-analysis.md) §4) and that the
simulation identified as the binding economic gap
([`../sim/findings.md`](../sim/findings.md) finding 4: a PQ transaction
consumes ~21× the wire bytes of a classical one while paying only for the
extra verification). Rollout sequencing stays out of scope, with one
exception inherited from the simulation: this pricing must land **before**
PQ adoption is meaningful.

All parameter values are read from the companion implementation
(`gabehamilton/nearcore`, branch `pq-libcrux-variation`, current as of this
commit) and are quoted with their source names so the model can be
re-derived when they move.

---

## 1. What a PQ transaction costs a validator, and what it pays today

A transaction consumes four resources on validator nodes. Only the first is
priced for PQ today:

| resource | driver | current pricing | PQ delta vs classical |
|---|---|---|---|
| CPU (verify) | 1 ML-DSA verify ≈ 80 µs vs 32 µs ed25519 | `ml_dsa_65_verification_cost` = 100 Ggas at conversion, per signature incl. delegate inner signers | priced ✓ |
| chunk/wire bytes | sig 3310 B vs 65 B; carried pubkey 1953 B vs 33 B | **accounted, not priced**: `wire_size()` feeds `max_transaction_size` (1.5 MiB) and `combined_transactions_size_limit` (4 MiB/chunk) | **+5,165 B per tx, unpriced** |
| propagation egress | same bytes, gossip fan-out | unpriced (congestion control delays, doesn't charge) | 2.4× node egress at full user PQ (sim §1) |
| archival bytes | same bytes, forever | unpriced externality | 17× archival growth (sim §1) |

Classical big-byte payloads are already partially priced per byte
(`action_deploy_contract_per_byte`, function-call args,
`data_receipt_creation_per_byte` ≈ 17–48 Mgas/B). The unpriced bytes are
specifically the **authentication envelope** — signature plus carried
public key — which PQ inflates by a *fixed, scheme-determined* amount:

```
Δ_envelope(ML-DSA-65) = (3310 − 65) + (1953 − 33) = 5,165 B per transaction
```

Fixed-per-scheme is the load-bearing observation: the overhead does not
depend on transaction content, so it can be priced as a constant at the
same hook where the 100 Ggas verify charge already lands — no per-byte loop
on the critical path, no change to classical transactions.

## 2. The capacity-parity byte price

A chunk offers two exhaustible budgets: gas `G` = 1,000 Tgas
(`INITIAL_GAS_LIMIT`) and transaction bytes `B` = 4,194,304 B
(`combined_transactions_size_limit`). A chunk is "full" when either binds.
The fee market, however, only sees gas: the gas-price controller adjusts on
*gas* fullness, so a byte-bound chunk looks half-empty to it and the price
never rises. That is exactly the failure mode in sim finding 3 — payments
capacity drops 77% with no price signal.

The shadow price that makes one byte of chunk space cost the same as its
gas-equivalent share:

```
g_B* = G / B = 1,000 Tgas / 4,194,304 B ≈ 238.4 Mgas per byte
```

Charging envelope bytes at `g_B*` makes a byte-bound chunk burn
approximately a gas-bound chunk's worth of gas, which (a) prices scarce
chunk space correctly and (b) makes byte congestion *visible to the
existing dynamic gas-price mechanism* — no new controller needed.

Two anchors bracket the choice of value:

- **Upper (capacity parity):** 238.4 Mgas/B as derived. Slightly
  conservative, since transactions also pay their ordinary gas costs on top
  (sum-of-resources rather than max-of-resources charging).
- **Lower (existing precedent):** `data_receipt_creation_per_byte`
  send_not_sir = 47.7 Mgas/B — the price NEAR already puts on a byte
  transiting receipts. Pricing envelope bytes 5× cheaper than data-receipt
  bytes would re-open the subsidy, so this is a floor, not a candidate.

**Recommendation: price at capacity parity, g_B = 238 Mgas/B,** because the
envelope bytes compete for precisely the budget `g_B*` is derived from.
Re-derive whenever `G` or `B` changes (e.g. raising
`combined_transactions_size_limit` for PQ throughput lowers the price
proportionally).

## 3. Proposed parameters

Three new runtime parameters, all constants, all charged at transaction →
receipt conversion through the hooks `ml_dsa_65_verification_cost` already
uses, behind the same `PostQuantumSignatures` gating:

| parameter | value | derivation | charged when |
|---|---|---|---|
| `ml_dsa_65_transaction_byte_cost` | **1,230 Ggas** | 5,165 B × 238.4 Mgas/B | per ML-DSA-signed transaction, and per ML-DSA inner signer of a `SignedDelegateAction` (inner envelope is the same sig+pk pair) |
| `ml_dsa_65_add_key_byte_cost` | **460 Ggas** | (1953 − 33) B × 238.4 Mgas/B | per `AddKey` action registering an ML-DSA key (the action carries the full 1953 B pubkey through the wire and receipts) |
| `transaction_bytes_compute_cost` | 238 Mgas/B **compute weight** (all schemes) | §5 | chunk space accounting only; charges nothing |

Worked totals at `MIN_GAS_PRICE` = 10⁸ yocto/gas (0.0001 NEAR/Tgas; dollar
figures at the simulation's $2.50/NEAR assumption):

| transaction | burnt gas | fee | vs classical |
|---|---|---|---|
| transfer, ed25519 (today & unchanged) | ≈ 446 Ggas | 0.0000446 NEAR (~$0.0001) | 1× |
| transfer, ML-DSA today (verify charge only) | ≈ 546 Ggas | 0.0000546 NEAR | 1.2× — the ~21× byte subsidy |
| transfer, ML-DSA under this model | ≈ **1,776 Ggas** | **0.00018 NEAR (~$0.0004)** | **~4.0×** |
| `AddKey` full-access, ML-DSA under this model | ≈ 880 Ggas | 0.000088 NEAR | ~2.1× |

The ~4.0× fee ratio sits deliberately next to the simulation's measured
capacity ratio for byte-bound traffic (22,274 → 5,132 tps = **4.34×**, sim
finding 3). The residual ~9% gap is non-envelope overhead (base transaction
fields, receipt transit) left unpriced for simplicity; it is within the
noise of the estimator and errs cheap, not expensive.

Absolute fees remain negligible — a PQ transfer at ~$0.0004 is not a user
deterrent. That is the intended shape: **the model's purpose is
capacity-correct relative pricing and congestion signaling, not revenue.**
Burn from the byte surcharge at full adoption is on the order of
2,000 NEAR/day on top of the ~1,727 NEAR/day verify-charge burn (sim
finding 4) — a deflationary rounding error.

## 4. Why constants at conversion, not a general per-wire-byte fee

Design options considered:

- **(A) General `transaction_wire_byte_cost` on every transaction's full
  `wire_size()`.** Economically purest; prices classical envelopes too.
  Rejected as the first step: it raises every existing transaction ~8–10%
  (185 B × 238 Mgas ≈ 44 Ggas on a 446 Ggas transfer), requires
  re-estimation of every action fee against double-charging (args and
  deploy bytes are already per-byte priced), and couples a PQ prerequisite
  to a chain-wide fee change. It remains the right *end state* if byte
  pressure generalizes beyond PQ.
- **(B) Fixed per-scheme envelope constants (chosen).** Zero effect on
  classical traffic, deterministic (no content inspection beyond the
  key/signature types the conversion path already matches on), reuses the
  exact charging sites, gating, and per-inner-signer semantics WS1 built
  for the verify cost, and is derivable from first principles (§2) when
  budgets move. Adding a future scheme (e.g. ML-DSA-87) means adding one
  constant from the same formula.
- **(C) Compute-weight only.** Protects block time but charges nothing —
  keeps the subsidy. Used as a complement, not a substitute (§5).

## 5. The compute-weight complement

Charging gas fixes *economics*; it does not by itself fix *chunk
production*, because the byte budget can still bind while the gas meter
reads under-full. NEAR already decouples "what a transaction pays" from
"how much chunk capacity it occupies" via compute costs (introduced for
undercharged storage ops). The symmetric move here: assign transaction wire
bytes a compute weight of `g_B*` per byte, so a byte-saturated chunk
reports as compute-full and chunk production closes cleanly instead of
overrunning witness and propagation budgets. This applies to all schemes
(it is weight, not fee) and makes the latency protection independent of the
pricing decision — if governance later discounts the fee constants, the
consensus path stays protected.

## 6. What fees must *not* try to cover

Two PQ cost surfaces are outside the gas market and should stay there:

- **Validator approval bandwidth** (validator-key PQ, sim finding 2:
  ~13× egress, ~$320–345/mo per node at full migration). This is a fixed
  infrastructure cost of holding a seat, paid regardless of transaction
  volume; the correct instrument is validator economics (seat requirements
  and staking rewards), not per-transaction fees. It is ~0.7% of per-node
  rewards — absorbable without parameter changes today.
- **Archival storage** (17×, the largest unfunded cost, sim finding 5).
  Archival operators earn no protocol rewards, so no fee routing reaches
  them. The remedies are the approval-pruning / header-commitment options
  of [`size-impact-analysis.md`](size-impact-analysis.md) §1.2 — which
  shrink the externality instead of funding it — and are the
  highest-leverage follow-up this model does not subsume.

## 7. Model summary

```
fee(tx) = gas_fees(tx)                                   # unchanged
        + n_mldsa_sigs(tx)  × ml_dsa_65_verification_cost     # existing, 100 Ggas
        + n_mldsa_sigs(tx)  × ml_dsa_65_transaction_byte_cost # new, Δ_envelope × g_B*
        + n_mldsa_addkeys(tx) × ml_dsa_65_add_key_byte_cost   # new, Δ_pubkey × g_B*

g_B* = chunk_gas_limit / combined_transactions_size_limit     # 238.4 Mgas/B today
Δ_envelope = (sig_len − 65) + (pk_len − 33)                   # 5,165 B for ML-DSA-65
```

Properties: classical transactions unchanged; PQ transactions pay ≈ their
measured share of chunk capacity (4.0× vs 4.34× measured); byte congestion
becomes visible to the existing gas-price controller; every constant is
re-derivable from two protocol limits and two FIPS 204 sizes; and the two
cost surfaces fees cannot reach are explicitly routed to validator
economics and to pruning design instead of being silently left on
operators.
