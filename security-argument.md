# Separating Challenge Windows from Dispute Resolution: What ZK Proofs Actually Fix

> Core argument for ethresear.ch post: The 7-day window was never about dispute resolution time — ZK proofs remove the bottleneck that inflated it.

---

## The Question

The Optimistic Rollup 7-day challenge window exists for a reason. Reducing it to 2 hours sounds like cutting corners. The natural counterargument is:

> "The 7-day window is not a technical limitation but a design decision that includes security margins. Does 2 hours provide sufficient security guarantees?"

This document answers that question directly.

---

## 1. What the 7-Day Window Actually Protects Against

The 7-day window is **not** the time needed to verify a computation. It protects against three specific risks:

### Risk A: Censorship Resistance
An attacker controlling L1 block production could censor challenge transactions. 7 days provides enough time for an honest challenger to get at least one transaction included.

### Risk B: Liveness Failure
A challenger might be offline, encounter bugs, or face infrastructure issues. 7 days provides a generous window for recovery.

### Risk C: Complex Dispute Resolution
In Cannon/BoLD, the interactive bisection game itself takes time. Each round requires an L1 transaction with confirmation time. 73 rounds of back-and-forth bisection, with L1 block times and potential congestion, can realistically take days.

---

## 2. How ZK Eliminates Risk C Entirely

**The dispute resolution time and the challenge window are two different things.**

In traditional Optimistic Rollups:
```
Challenge Window = Time to detect fraud + Time to resolve dispute
                 = Detection time + Bisection time + Verification time
                 = Monitoring + (73 rounds × L1 tx time) + On-chain execution
```

In Zodiac:
```
Challenge Window = Time to detect fraud + Time to resolve dispute
                 = Detection time + Off-chain bisection + ZK proof generation + On-chain verification
                 = Monitoring + ~30 min + ~880ms + ~1 L1 tx
```

The critical difference: **off-chain bisection does not compete for L1 blockspace.** The 73 rounds happen over P2P WebSocket in seconds, not over L1 transactions over days.

### What actually takes time in each system:

| Component | Cannon (On-chain) | Zodiac (Off-chain + ZK) |
|-----------|:------------------:|:-----------------------:|
| Detect invalid state | Minutes | Minutes |
| Bisection round (×73) | Minutes each (L1 tx)* | ~0.5s each (P2P) |
| Total bisection | Hours to days* | ~30 minutes |
| Final verification | ~50K gas (MIPS.sol) | ~233K gas (Groth16 verify) |
| **Total dispute resolution** | **Hours to days** | **~47 minutes** |

> \* Cannon's FaultDisputeGame uses a chess clock: each party has MAX_CLOCK_DURATION (~3.5 days). Each L1 transaction confirms in ~12 seconds, so a motivated party responds in minutes per round. However, the clock allows strategic delays. **Best case** (cooperative): hours. **Worst case** (adversarial clock use): days. See [FaultDisputeGame.sol](https://github.com/ethereum-optimism/optimism/blob/develop/packages/contracts-bedrock/src/dispute/FaultDisputeGame.sol).

---

## 3. Smaller Verification Attack Surface: ZK Circuit vs. On-Chain MIPS

This is the key security argument.

### Cannon's approach (re-execution):
1. Narrow to disputed instruction via bisection
2. Execute the instruction **on-chain** in MIPS64.sol
3. Compare the result with the claimed state

**Vulnerability**: MIPS64.sol itself might have bugs. It did — August 2024, two high-severity bugs forced Optimism to disable permissionless fault proofs.

### Zodiac's approach (ZK proof):
1. Narrow to disputed instruction via off-chain bisection
2. Generate Groth16 proof of correct execution **off-chain**
3. Verify the proof on-chain via pairing check

**Security guarantee**: The Groth16 proof mathematically demonstrates state transition correctness via the on-chain pairing check (~233K gas). The attack surface shifts from a complex instruction interpreter to a fixed cryptographic primitive.

**Important caveat**: The ZK circuit itself could have bugs — a bug in the circom circuit would cause the proof to validate an incorrect state transition. This is analogous to Cannon's MIPS.sol bugs, not categorically different. The advantage is a **smaller attack surface** (27 opcodes in a constrained arithmetic circuit vs. 50+ opcodes in unconstrained Solidity), not bug immunity.

### Formal comparison:

| Property | Cannon | Zodiac |
|----------|--------|--------|
| Soundness basis | Correctness of MIPS64.sol | Groth16 soundness + circuit correctness |
| Attack surface | MIPS interpreter + all opcodes (50+) | Arithmetic circuit (27 opcodes) + pairing check |
| Bug risk | Higher (complex Solidity, unconstrained) | Lower (simpler circuit, constrained), but nonzero |
| Upgrade risk | Each opcode change needs audit | Circuit changes need audit + trusted setup update |
| Historical incidents | Aug 2024: 2 high-severity bugs in MIPS.sol | None (POC stage) |

---

## 4. Addressing the Censorship Argument

**Counter**: "Even with fast dispute resolution, a 2-hour window doesn't protect against L1 censorship."

**Response**: This is a valid concern, and Zodiac does NOT claim to solve L1 censorship resistance. The challenge window duration (how long a batch can be challenged) is a separate parameter from the dispute resolution time (how long it takes to resolve a challenge once initiated).

```
Challenge Window ≠ Dispute Resolution Time
```

Zodiac's contribution is reducing the **dispute resolution time** from days to minutes. The **challenge window** can still be set to any duration the protocol requires for censorship resistance:

| Configuration | Challenge Window | Dispute Resolution |
|--------------|:----------------:|:------------------:|
| Conservative | 7 days | ~47 minutes |
| Moderate | 3 days | ~47 minutes |
| Aggressive | 12 hours | ~47 minutes |

The point is: once a dispute is initiated within the challenge window, resolution is fast. This means the challenge window can be shorter because the dispute itself doesn't consume window time.

### Capital efficiency implication:

In Cannon: If a dispute starts on day 1, it might not resolve until day 5+, consuming the entire window.

In Zodiac: If a dispute starts on day 1, it resolves within the hour. The remaining window is "free" — no ongoing dispute consuming resources. This allows the protocol to safely reduce the window without reducing security, because the window only needs to account for:
- Challenger detection time (monitoring, usually minutes)
- Censorship resistance margin (L1 inclusion guarantees)
- NOT dispute resolution time (already sub-hour)

---

## 5. Trust Assumptions Comparison

| Assumption | Cannon | BoLD | Kailua | Zodiac |
|------------|:------:|:----:|:------:|:------:|
| 1-of-N honest challenger | Yes | Yes | No (ZK proves everything) | Yes |
| L1 liveness | Yes | Yes | Yes | Yes (for final verification) |
| Cryptographic soundness | Hash collision | Hash collision | ZK soundness | ZK soundness |
| Trusted setup | No | No | Yes (RISC Zero ceremony) | Yes (Groth16 ceremony) |
| On-chain MIPS correctness | **Yes** | **Yes** | No | **No** |

Zodiac adds a trusted setup assumption (shared with Kailua) but **removes** the on-chain MIPS correctness assumption — which is the one that actually broke in production.

---

## 6. The One-Line Argument

> Zodiac doesn't make 7 days unnecessary. It makes the dispute resolution portion of those 7 days unnecessary. The remaining time budget can be allocated purely to censorship resistance, which is what it was always meant for.

---

## 7. Prepared Counterarguments

### "Groth16 trusted setup is a risk"
Yes, but it's a well-understood, one-time ceremony. Powers of Tau ceremonies with hundreds of participants have been conducted for Zcash, Tornado Cash, and others. The risk is theoretical (all participants must collude) vs. the on-chain MIPS correctness risk which has materialized in practice (see Section 3 above).

### "27 opcodes out of 47 is insufficient"
Correct for production. This is a POC demonstrating the architecture. The 880ms proving time for supported opcodes shows the approach is viable. Memory operations (LW/SW, the most complex) are already supported.

### "Off-chain bisection could be gamed"
Each bisection move is ECDSA-signed and timestamped. Both parties pre-commit bonds on-chain before bisection begins. Timeout fallback exists — if either party stops responding, the other wins by timeout (same as Cannon). See Section 8 below for detailed liveness analysis.

### "Why not just use Kailua or OP Succinct Lite?"
Kailua Hybrid Mode and OP Succinct Lite are also on-demand (zero happy path cost). The difference is **proving granularity**: they prove entire blocks when challenged (~44s, R0VM 2.0), while Zodiac proves a single instruction (~880ms). Zodiac's interactive bisection trades latency (73 P2P rounds) for minimal proving scope. Additionally, the [Cartesi "Best of Both Worlds?" analysis](https://ethresear.ch/t/best-of-both-worlds-a-measured-review-of-non-interactive-zk-fraud-proofs/23132) argues that non-interactive ZK fraud proofs may combine the worst of both paradigms — retaining the withdrawal window while adding ZK proving cost. Zodiac's interactive approach minimizes proving scope to a single instruction, avoiding this critique.

### "Proving costs are dropping — won't always-on ZK become free?"
Proving costs are indeed declining rapidly (R0VM 2.0: $0.27/block, Boundless marketplace trending toward near-zero). If always-on proving becomes negligible in cost, Kailua Validity Mode may dominate on economics alone. However, Zodiac's value persists in: (1) **auditability** — a 27-opcode circuit is structurally simpler to formally verify than a full-block proving circuit, reducing circuit bug risk; (2) **accessibility** — single-instruction proving runs on consumer hardware without proof marketplace dependency; (3) **multi-proof diversity** — architecturally distinct from STARK-based systems, valuable for Stage 2 requirements.

---

## 8. Off-chain Bisection Liveness Analysis

Off-chain P2P bisection is Zodiac's key architectural choice and its primary risk surface. Unlike Cannon's on-chain bisection (which inherits Ethereum's liveness guarantees), off-chain bisection depends on P2P channel availability.

### Threat model

| Threat | Description | Mitigation |
|--------|-------------|------------|
| **Unresponsive party** | One party stops responding mid-bisection | Per-round timeout with on-chain enforcement. Non-responding party forfeits bond. |
| **Dilatory attack** | Party responds just before timeout on every round to maximize delay | Aggressive timeout (e.g., 30s per round). Total worst case: 73 × 30s = ~36 minutes. Cannon's worst case (chess clock): days. |
| **Network partition** | Honest party cannot reach the P2P channel | Grace period before timeout judgment. Party can submit "liveness proof" (signed recent state) to on-chain contract to pause the clock. |
| **Griefing** | Attacker starts bisection then abandons, wasting challenger's time | Bond forfeiture compensates the honest party's time and gas costs. |

### Timeout parameter design

The per-round timeout creates a direct trade-off:
- **Short timeout (10-30s)**: Minimizes dilatory attack impact. Risk: honest party with high latency may lose unfairly.
- **Long timeout (5-10 min)**: Tolerates network issues. Risk: 73 × 10 min = ~12 hours worst case.

**Recommended**: 30-second timeout with a 2-minute grace period for network recovery. Worst case: ~39 minutes (competitive with Zodiac's ~47-minute estimate).

### On-chain fallback

If P2P bisection fails entirely (both parties cannot establish a channel), the protocol falls back to on-chain bisection. This fallback eliminates the gas savings but preserves dispute resolution correctness. The on-chain fallback is identical to Cannon's existing mechanism and serves as a safety net, not the primary path.

### Comparison with Cannon's liveness model

| Property | Cannon (on-chain) | Zodiac (off-chain) |
|----------|:------------------:|:------------------:|
| Liveness dependency | Ethereum L1 | P2P channel + L1 (for fallback) |
| Worst-case delay | Days (chess clock) | ~39 minutes (timeout-bounded) |
| Network partition resilience | High (L1 is robust) | Medium (P2P can fail, but fallback exists) |
| Cost of adversarial delay | ~3.65M gas | ~0 gas (off-chain) + bond forfeiture |
