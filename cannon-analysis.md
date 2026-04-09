# Cannon FPVM Analysis and POC Integration Guide

[Korean Version](cannon-analysis-kr.md)

## 1. Cannon FPVM Architecture Overview

Cannon is Optimism's Fault Proof Virtual Machine, providing a deterministic execution environment based on MIPS architecture.

### 1.1 Core Components

```
┌─────────────────────────────────────────────────────────────────┐
│                     Cannon FPVM Architecture                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────┐    ┌─────────────────┐                    │
│  │  Off-chain      │    │   On-chain      │                    │
│  │  (Go)           │    │   (Solidity)    │                    │
│  ├─────────────────┤    ├─────────────────┤                    │
│  │ mips_           │    │ MIPS64.sol      │                    │
│  │ instructions.go │◄──►│ (step function) │                    │
│  │                 │    │                 │                    │
│  │ state.go        │    │ MIPS64Memory    │                    │
│  │ (CpuScalars)    │    │ MIPS64State     │                    │
│  │                 │    │ MIPS64Syscalls  │                    │
│  └────────┬────────┘    └────────┬────────┘                    │
│           │                      │                              │
│           ▼                      ▼                              │
│  ┌─────────────────────────────────────────┐                   │
│  │        FaultDisputeGame.sol             │                   │
│  │  - Bisection Protocol (on-chain)        │                   │
│  │  - MAX_GAME_DEPTH, SPLIT_DEPTH          │                   │
│  │  - Bond Management                      │                   │
│  └─────────────────────────────────────────┘                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 MIPS CPU State Structure

**Go (Off-chain) - `state.go:5-10`:**
```go
type CpuScalars struct {
    PC     arch.Word `json:"pc"`      // Program Counter
    NextPC arch.Word `json:"nextPC"`  // Next PC (for branch delay)
    LO     arch.Word `json:"lo"`      // Multiplication/Division LO
    HI     arch.Word `json:"hi"`      // Multiplication/Division HI
}
```

**Solidity (On-chain) - `MIPS64.sol:28-39`:**
```solidity
struct ThreadState {
    uint64 threadID;
    uint8 exitCode;
    bool exited;
    uint64 pc;
    uint64 nextPC;
    uint64 lo;
    uint64 hi;
    uint64[32] registers;  // 32 general purpose registers
}
```

**Full VM State - `MIPS64.sol:50-66`:**
```solidity
struct State {
    bytes32 memRoot;           // Memory Merkle Root
    bytes32 preimageKey;       // Preimage oracle key
    uint64 preimageOffset;
    uint64 heap;
    uint8 llReservationStatus; // Load-Linked status
    uint64 llAddress;
    uint64 llOwnerThread;
    uint8 exitCode;
    bool exited;
    uint64 step;               // Current step number
    uint64 stepsSinceLastContextSwitch;
    bool traverseRight;
    bytes32 leftThreadStack;   // Thread stack (left)
    bytes32 rightThreadStack;  // Thread stack (right)
    uint64 nextThreadID;
}
```

## 2. MIPS Instruction Set Analysis

### 2.1 ALU Operations (`mips_instructions.go:185-336`)

| Category | Instruction | Function Code | Operation |
|----------|-------------|---------------|-----------|
| Shift | SLL | 0x00 | `rt << shamt` |
| Shift | SRL | 0x02 | `rt >> shamt` |
| Shift | SRA | 0x03 | `rt >> shamt` (signed) |
| Arithmetic | ADD | 0x20 | `rs + rt` |
| Arithmetic | ADDU | 0x21 | `rs + rt` (unsigned) |
| Arithmetic | SUB | 0x22 | `rs - rt` |
| Arithmetic | SUBU | 0x23 | `rs - rt` (unsigned) |
| Logic | AND | 0x24 | `rs & rt` |
| Logic | OR | 0x25 | `rs \| rt` |
| Logic | XOR | 0x26 | `rs ^ rt` |
| Logic | NOR | 0x27 | `~(rs \| rt)` |
| Compare | SLT | 0x2a | `rs < rt ? 1 : 0` |
| Compare | SLTU | 0x2b | `rs < rt ? 1 : 0` (unsigned) |

### 2.2 Branch Instructions (`mips_instructions.go:490-536`)

```go
func HandleBranch(cpu *CpuScalars, registers *[32]Word, opcode uint32, insn uint32, rtReg Word, rs Word) {
    shouldBranch := false

    switch opcode {
    case 4:  // BEQ - rs == rt
    case 5:  // BNE - rs != rt
    case 6:  // BLEZ - rs <= 0
    case 7:  // BGTZ - rs > 0
    case 1:  // REGIMM (BLTZ, BGEZ, etc.)
    }

    if shouldBranch {
        cpu.NextPC = prevPC + 4 + (SignExtend(imm, 16) << 2)
    }
}
```

### 2.3 Memory Operations

| Opcode | Instruction | Description |
|--------|-------------|-------------|
| 0x20 | LB | Load Byte (signed) |
| 0x21 | LH | Load Halfword |
| 0x23 | LW | Load Word |
| 0x24 | LBU | Load Byte (unsigned) |
| 0x25 | LHU | Load Halfword (unsigned) |
| 0x28 | SB | Store Byte |
| 0x29 | SH | Store Halfword |
| 0x2B | SW | Store Word |

## 3. Dispute Game Analysis

### 3.1 FaultDisputeGame Structure (`FaultDisputeGame.sol:79-87`)

```solidity
struct ClaimData {
    uint32 parentIndex;    // Parent claim index
    address counteredBy;   // Address of counter-claimant
    address claimant;      // Claim submitter address
    uint128 bond;          // Staked bond amount
    Claim claim;           // Claim value (state root)
    Position position;     // Binary tree position
    Clock clock;           // Chess clock (remaining time)
}
```

### 3.2 Key Parameters

```solidity
uint256 internal immutable MAX_GAME_DEPTH;    // Total game depth (~73)
uint256 internal immutable SPLIT_DEPTH;        // Output/Execution split depth
Duration internal immutable MAX_CLOCK_DURATION; // Maximum clock duration
Duration internal immutable CLOCK_EXTENSION;   // Clock extension time
```

### 3.3 Bisection Logic

```
                    Root Claim (depth 0)
                         │
              ┌──────────┴──────────┐
              │                     │
         Attack (L)            Defend (R)
              │                     │
       ┌──────┴──────┐       ┌──────┴──────┐
       │             │       │             │
     ...           ...     ...           ...
       │
   SPLIT_DEPTH (Output Bisection ends)
       │
   Execution Trace Bisection starts
       │
     ...
       │
   MAX_GAME_DEPTH (Single instruction execution)
```

## 4. POC Integration Design

### 4.1 Architecture Mapping

| Cannon (Current) | POC (Target) | Changes |
|------------------|--------------|---------|
| On-chain Bisection | Off-chain Bisection | Moved to State Channel |
| MIPS64.step() | ZK Circuit | Reimplemented in circom |
| Merkle Proof | ZK State Proof | Groth16 proof |
| 7-day Challenge Period | 1-2 hours | Shortened via ZK proof |

### 4.2 State Hash Structure

**Cannon (Current):**
```solidity
// Memory root + Thread state combination
bytes32 stateHash = keccak256(abi.encodePacked(
    state.memRoot,
    state.preimageKey,
    state.preimageOffset,
    ...
));
```

**POC (Poseidon Hash):**
```circom
// Poseidon hash for ZK-friendliness
template MipsStateHash() {
    signal input pc;
    signal input nextPC;
    signal input hi;
    signal input lo;
    signal input registers[32];
    signal input memRoot;
    signal output hash;

    component poseidon = Poseidon(36);
    // ... assign inputs
    hash <== poseidon.out;
}
```

### 4.3 Off-chain Bisection Protocol

```typescript
// FaultDisputeGame's move() logic moved off-chain
interface BisectionMessage {
    round: number;           // 0-72
    position: bigint;        // Binary tree position
    claim: string;           // State root hash
    signature: string;       // ECDSA signature
}

class OffchainBisection {
    // Corresponds to Cannon's MAX_GAME_DEPTH
    static readonly MAX_ROUNDS = 73;

    async processMove(msg: BisectionMessage): Promise<BisectionMessage> {
        // 1. Verify signature
        // 2. Verify position (attack or defend)
        // 3. Execute state and generate new claim
        // 4. Generate response
    }
}
```

### 4.4 ZK Circuit Design

**MIPS Single Step Circuit:**
```circom
template MipsSingleStep() {
    // Input: Previous state
    signal input preStateHash;
    signal input pc;
    signal input nextPC;
    signal input hi;
    signal input lo;
    signal input registers[32];
    signal input memValue;      // Value read from memory
    signal input instruction;   // Instruction to execute

    // Output: Next state
    signal output postStateHash;
    signal output newPc;
    signal output newNextPc;
    signal output newHi;
    signal output newLo;
    signal output newRegisters[32];
    signal output memWriteValue;
    signal output memWriteAddr;

    // Instruction decoding
    component decoder = MipsDecoder();
    decoder.instruction <== instruction;

    // ALU execution
    component alu = MipsAlu();
    alu.opcode <== decoder.opcode;
    alu.func <== decoder.func;
    alu.rs <== registers[decoder.rsIdx];
    alu.rt <== registers[decoder.rtIdx];
    alu.shamt <== decoder.shamt;
    alu.imm <== decoder.imm;

    // State update
    // ...
}
```

### 4.5 Integration Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                    ZK State Channel POC                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Happy Path (No dispute)                                     │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Sequencer → submitBatch() → Challenge Period → Finalize │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  2. Dispute Path (Dispute occurs)                               │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Challenger → initiateDispute()                           │   │
│  │           ↓                                              │   │
│  │ [Off-chain State Channel]                                │   │
│  │   Round 0: Sequencer claims S_0 → S_final               │   │
│  │   Round 1: Challenger attacks at midpoint               │   │
│  │   Round 2: Sequencer responds with sub-claim            │   │
│  │   ...                                                    │   │
│  │   Round 72: Single instruction identified               │   │
│  │           ↓                                              │   │
│  │ [ZK Proof Generation]                                    │   │
│  │   - Prover generates Groth16 proof for single step      │   │
│  │   - Proof proves: execute(S_i, insn) → S_{i+1}          │   │
│  │           ↓                                              │   │
│  │ [On-chain Resolution]                                    │   │
│  │   DisputeManager.resolveWithProof(proof, signals)       │   │
│  │           ↓                                              │   │
│  │ Winner takes loser's bond                                │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 5. Implementation Priorities

### Phase 1: Core Data Structures (1 week)
- [ ] Port Cannon State structures to circom/TypeScript
- [ ] Implement Poseidon-based state hash
- [ ] Unit tests

### Phase 2: ALU Circuit (2 weeks)
- [ ] Basic ALU operations (ADD, SUB, AND, OR, XOR, shifts)
- [ ] Comparison operations (SLT, SLTU)
- [ ] HI/LO register operations (MULT, DIV)

### Phase 3: Full Instruction Set (2 weeks)
- [ ] Branch instructions (BEQ, BNE, J, JAL)
- [ ] Memory operations (LW, SW, LB, SB)
- [ ] MipsSingleStep integration

### Phase 4: State Channel (2 weeks)
- [ ] Off-chain bisection protocol
- [ ] ECDSA signature verification
- [ ] Timeout handling

### Phase 5: On-chain Integration (1 week)
- [ ] DisputeManager ZK verification
- [ ] Bond distribution logic
- [ ] End-to-end testing

## 6. File References

### Cannon FPVM Sources
| File | Path | Description |
|------|------|-------------|
| mips_instructions.go | `cannon/mipsevm/exec/` | MIPS instruction execution (Go) |
| state.go | `cannon/mipsevm/` | CPU state structure |
| MIPS64.sol | `contracts-bedrock/src/cannon/` | On-chain single step |
| FaultDisputeGame.sol | `contracts-bedrock/src/dispute/` | Dispute game logic |
| Types.sol | `contracts-bedrock/src/dispute/lib/` | Type definitions |

### POC Sources
| File | Path | Description |
|------|------|-------------|
| mips_alu.circom | `circuits/src/` | ALU circom circuit |
| mips_single_step.circom | `circuits/src/` | Single step circuit |
| DisputeManager.sol | `contracts/src/` | Dispute management contract |
| bisection.ts | `node/src/common/` | Off-chain bisection |

## 7. Key Differences Summary

| Item | Cannon (Optimism) | POC (ZK State Channel) |
|------|-------------------|------------------------|
| Bisection Location | On-chain | Off-chain (State Channel) |
| Proof Method | Re-execution | ZK Proof (Groth16) |
| Hash Function | Keccak256 | Poseidon |
| Challenge Period | 7 days | 1-2 hours |
| Gas Cost | High (tx per move) | Low (final proof only) |
| Complexity | Low | High (ZK circuit) |
