# Zodiac Architecture Documentation

## System Overview

Zodiac implements a hybrid dispute resolution protocol that combines the efficiency of state channels with the security of zero-knowledge proofs. This document describes the system architecture, component interactions, and design decisions.

## Core Components

### 1. On-Chain Layer

#### RollupManager Contract
**Purpose**: Manages state root submissions and batch lifecycle.

```solidity
contract RollupManager {
    struct Batch {
        bytes32 stateRoot;
        bytes32 prevStateRoot;
        address proposer;
        uint256 timestamp;
        BatchStatus status;
    }

    function proposeStateRoot(bytes32 stateRoot, uint256 batchIndex) external;
    function finalizeBatch(uint256 batchIndex) external;
    function markDisputed(uint256 batchIndex) external;
}
```

**Key Features**:
- Sequential batch management
- State root validation
- Proposer tracking for accountability
- Integration with DisputeManager

#### DisputeManager Contract
**Purpose**: Orchestrates the entire dispute lifecycle.

```solidity
contract DisputeManager {
    struct Dispute {
        uint256 batchIndex;
        address sequencer;
        address challenger;
        bytes32 sequencerClaim;
        bytes32 challengerClaim;
        uint256 sequencerBond;
        uint256 challengerBond;
        DisputeStatus status;
        uint256 deadline;
    }

    function initiateDispute(uint256 batchIndex, bytes32 challengerClaim) external payable;
    function depositSequencerBond(uint256 disputeId) external payable;
    function submitProof(uint256 disputeId, uint256[8] proof, uint256[] publicInputs) external;
    function resolveDispute(uint256 disputeId) external;
    function triggerTimeout(uint256 disputeId) external;
}
```

**State Machine**:
```
None → Initiated → BondDeposited → ProofSubmitted → Resolved
         ↓              ↓                              ↑
      Timeout       Timeout ─────────────────────────→┘
```

#### ZKVerifier Contract
**Purpose**: Verifies Groth16 zero-knowledge proofs.

```solidity
contract ZKVerifier {
    function verifyProof(
        uint256[8] memory proof,
        uint256[] memory publicInputs
    ) external view returns (bool);
}
```

**Gas Optimization**:
- Wraps auto-generated Groth16Verifier
- Converts dynamic arrays to fixed-size for verification
- ~233K gas per verification (measured: 233,464)

### 2. Off-Chain Layer

#### Sequencer Node
**Responsibilities**:
1. Execute MIPS programs and maintain state history
2. Submit state roots to RollupManager
3. Respond to disputes with defend moves
4. Generate and submit ZK proofs

```typescript
class SequencerNode {
    // State management
    private stateHistory: Map<bigint, MipsState>;
    private instructionHistory: Map<bigint, bigint>;

    // Core functions
    async executeProgram(instructions: bigint[]): Promise<MipsState>;
    async submitStateRoot(stateRoot: string, batchIndex: bigint): Promise<void>;
    async onBisectionMove(move: BisectionMove): Promise<void>;
    async onProofRequest(request: ProofRequest): Promise<void>;
}
```

#### Challenger Node
**Responsibilities**:
1. Monitor state root submissions
2. Verify state roots against local execution
3. Initiate disputes for invalid states
4. Attack during bisection protocol

```typescript
class ChallengerNode {
    // Monitoring
    async verifyStateRoot(batchIndex: bigint, proposedRoot: string): Promise<boolean>;

    // Dispute
    async initiateDispute(batchIndex: bigint, correctRoot: string): Promise<bigint>;
    async startBisection(disputeId: bigint): Promise<void>;
    async sendAttack(depth: number, position: bigint): Promise<void>;
}
```

#### P2P Communication Layer
**Protocol**: WebSocket-based message exchange

**Message Types**:
```typescript
type MessageType =
    | 'channel_open'      // Initiate bisection channel
    | 'channel_ack'       // Acknowledge channel
    | 'bisection_move'    // Attack/Defend move
    | 'proof_request'     // Request ZK proof
    | 'proof_submit';     // Submit ZK proof

interface P2PMessage {
    type: MessageType;
    payload: unknown;
    from: string;
    to: string;
    signature: string;
    timestamp: number;
}
```

### 3. ZK Circuit Layer

#### MIPS Single Step Circuit
**Purpose**: Proves correct execution of a single MIPS instruction.

```circom
template MipsSingleStep() {
    // Public inputs
    signal input preStateHash;
    signal input postStateHash;

    // Private inputs (witness)
    signal input pc, nextPC, lo, hi;
    signal input registers[32];
    signal input instruction;
    signal input memRoot;
    signal input memProof[DEPTH];

    // Components
    component decoder = MipsDecoder();
    component alu = MipsAlu();
    component preHash = MipsStateHash();
    component postHash = MipsStateHash();
}
```

**Supported Operations**:
| Opcode | Instructions |
|--------|-------------|
| 0x00 | R-type: ADD, SUB, AND, OR, XOR, NOR, SLT, SLTU |
| 0x08 | ADDI |
| 0x0C | ANDI |
| 0x0D | ORI |
| 0x0E | XORI |
| 0x0A | SLTI |
| 0x0B | SLTIU |
| 0x0F | LUI |

## Data Flow

### Happy Path (No Dispute)

```
┌──────────────┐    ┌───────────────┐    ┌──────────────┐
│   Sequencer  │    │  RollupManager │   │  Challenger  │
└──────┬───────┘    └───────┬───────┘    └──────┬───────┘
       │                    │                    │
       │ proposeStateRoot() │                    │
       │───────────────────>│                    │
       │                    │                    │
       │                    │  StateRootProposed │
       │                    │<───────────────────│
       │                    │                    │
       │                    │    [Verify OK]     │
       │                    │<───────────────────│
       │                    │                    │
       │  [After timeout]   │                    │
       │  finalizeBatch()   │                    │
       │───────────────────>│                    │
```

### Dispute Path

```
┌──────────────┐    ┌────────────────┐    ┌──────────────┐
│   Sequencer  │    │ DisputeManager │    │  Challenger  │
└──────┬───────┘    └───────┬────────┘    └──────┬───────┘
       │                    │                     │
       │                    │  initiateDispute()  │
       │                    │<────────────────────│
       │                    │                     │
       │ depositSequencerBond()                   │
       │───────────────────>│                     │
       │                    │                     │
       │◄═══════════════════╪═════════════════════│
       │      Off-chain Bisection (P2P)           │
       │════════════════════╪════════════════════►│
       │                    │                     │
       │  submitProof()     │                     │
       │───────────────────>│                     │
       │                    │                     │
       │                    │  resolveDispute()   │
       │                    │<────────────────────│
```

### Bisection Protocol Detail

```
Round 0:  [0 ────────────────────────────────── N]
           Challenger Attack @ N/2

Round 1:  [0 ────────── N/2] or [N/2 ────────── N]
           Sequencer Defend @ midpoint

Round 2:  Continue narrowing...

Final:    [k ─ k+1]  Single disputed step identified
```

## State Management

### MIPS State Structure

```typescript
interface MipsState {
    pc: bigint;           // Program counter
    nextPC: bigint;       // Next program counter
    lo: bigint;           // LO register (mult/div)
    hi: bigint;           // HI register (mult/div)
    registers: bigint[];  // 32 general-purpose registers
    memoryRoot: string;   // Merkle root of memory
    step: bigint;         // Execution step number
    exitCode: number;     // Exit code (if exited)
    exited: boolean;      // Execution complete flag
}
```

### State Hashing

**Keccak256 (On-chain compatible)**:
```typescript
function hashMipsStateKeccak(state: MipsState): string {
    return keccak256(solidityPacked(
        ['uint64', 'uint64', 'uint64', 'uint64', 'uint64[32]', 'bytes32', 'uint64', 'uint8', 'bool'],
        [state.pc, state.nextPC, state.lo, state.hi, state.registers, state.memoryRoot, state.step, state.exitCode, state.exited]
    ));
}
```

**Poseidon (ZK-friendly)**:
```typescript
function hashMipsStatePoseidon(state: MipsState): bigint {
    return poseidon([
        state.pc, state.nextPC, state.lo, state.hi,
        ...state.registers
    ]);
}
```

## Security Model

### Trust Assumptions

1. **At least one honest party**: Either sequencer or challenger must execute correctly
2. **Liveness**: Network must deliver messages within timeout period
3. **Cryptographic assumptions**: Groth16 soundness, hash collision resistance

### Attack Vectors & Mitigations

| Attack | Mitigation |
|--------|------------|
| Invalid state root | Challenger can dispute with ZK proof |
| Bisection manipulation | Signed moves prevent tampering |
| Proof forgery | Groth16 soundness guarantees |
| Timeout exploitation | Configurable timeout periods |
| Bond griefing | Sufficient bond requirements |

## Performance Characteristics

### Gas Costs

| Operation | Gas Cost |
|-----------|----------|
| proposeStateRoot | 119,431 |
| initiateDispute | 298,872 |
| depositSequencerBond | 46,197 |
| submitProof | ~233,464 |
| resolveDispute | ~80,000 |
| triggerTimeout | 86,480 |
| **Total (timeout path)** | **431,549** |
| **Total (proof path)** | **~658,533** |

### Comparison with Traditional Approach

| Metric | Cannon (Traditional) | Zodiac |
|--------|---------------------|--------|
| On-chain rounds | 73 | 2-3 |
| Total gas | ~3.65M | ~432K–659K |
| Dispute time | 7 days | < 10 minutes |
| Data on-chain | All bisection | Only proof |

## Phase 7: DisputeGameFactory Integration

Phase 7 adds Optimism protocol compatibility by introducing two new contracts —
`DisputeGameFactory` and `ZKDisputeGameProxy` — without modifying the core dispute logic.

### New Contracts

#### DisputeGameFactory
**Purpose**: Creates dispute game instances using the EIP-1167 minimal clone pattern, matching
the Optimism `IDisputeGameFactory` interface.

```solidity
contract DisputeGameFactory is Ownable {
    // gameType => implementation address
    mapping(uint32 => address) public implementations;

    // (gameType, rootClaim, extraData) => clone address
    mapping(bytes32 => address) public games;

    // All created games in order
    address[] private _gameList;

    function setImplementation(uint32 gameType, address impl) external onlyOwner;
    function create(
        uint32 gameType,
        bytes32 rootClaim,
        uint256 l2BlockNumber,
        bytes calldata extraData
    ) external returns (address gameProxy);
    function gameAtIdx(uint256 idx) external view returns (address);
    function gameCount() external view returns (uint256);
}
```

**Key properties**:
- One factory deployment manages all game types
- Each `create()` call deploys a minimal EIP-1167 clone (~45 bytes) pointing to the
  registered implementation — gas cost is dominated by clone setup (~319,838 gas total)
  rather than bytecode deployment
- Duplicate game prevention: same `(gameType, rootClaim, extraData)` key reverts
- Emits `DisputeGameCreated(gameType, rootClaim, gameProxy)` for indexing

#### ZKDisputeGameProxy
**Purpose**: Adapter contract that implements `IDisputeGame` (Optimism interface) and forwards
dispute operations to Zodiac's `DisputeManager`.

```solidity
contract ZKDisputeGameProxy {
    // IDisputeGame state
    bytes32 public rootClaim;
    uint256 public l2BlockNumber;
    GameStatus public status;    // IN_PROGRESS | CHALLENGER_WINS | DEFENDER_WINS
    uint64 public createdAt;

    // Zodiac integration
    IDisputeManager public disputeManager;
    uint256 public disputeId;
    uint32 public constant gameType = ZK_CANNON; // 255

    function initialize() external;
    function setup(bytes32 rootClaim_, bytes calldata extraData, uint256 l2BlockNumber_) external;
    function challenge(bytes32 challengerClaim) external payable;
    function resolve() external;

    // View functions (IDisputeGame)
    function zkVerifier() external view returns (address);
    function extraData() external view returns (bytes memory);
}
```

**Key properties**:
- Each factory `create()` deploys a fresh clone of this implementation
- `initialize()` + `setup()` replaces a constructor (required for EIP-1167 clones)
- `challenge()` forwards the call to `DisputeManager.initiateDispute()` while
  preserving `msg.sender` as the actual challenger address
- `resolve()` reads the dispute outcome from `DisputeManager` and sets the game status

### Adapter Pattern Explanation

The adapter pattern allows Zodiac's dispute logic to be consumed by the Optimism ecosystem
without rewriting the core `DisputeManager`. Think of it as a power adapter: the appliance
(DisputeManager) has not changed, but the plug (ZKDisputeGameProxy) fits the new socket
(Optimism's IDisputeGame interface).

```
Optimism Portal / Monitoring
         │
         │  IDisputeGame interface
         ▼
  ┌─────────────────────┐
  │  ZKDisputeGameProxy  │   ← EIP-1167 clone, one per dispute
  │  (adapter / proxy)   │
  └──────────┬──────────┘
             │  initiateDispute() / triggerTimeout() / getDispute()
             ▼
  ┌─────────────────────┐
  │    DisputeManager    │   ← unchanged Zodiac core
  └─────────────────────┘
```

### Factory → Proxy → DisputeManager Flow

```
1. Owner registers ZKDisputeGameProxy implementation:
   DisputeGameFactory.setImplementation(ZK_CANNON=255, proxyImpl)

2. Challenger initiates via factory:
   DisputeGameFactory.create(ZK_CANNON, rootClaim, l2BlockNumber, extraData)
   → deploys EIP-1167 clone of ZKDisputeGameProxy
   → calls clone.initialize() + clone.setup(rootClaim, extraData, l2BlockNumber)

3. DisputeManager authorizes the clone:
   DisputeManager.addAuthorizedProxy(cloneAddress)

4. Challenger challenges via clone:
   ZKDisputeGameProxy.challenge(challengerClaim) { value: bond }
   → forwards to DisputeManager.initiateDispute(batchIndex, challengerClaim)
   → DisputeManager records challenger as msg.sender (not the proxy address)

5. Sequencer responds (unchanged):
   DisputeManager.depositSequencerBond(disputeId) { value: bond }

6a. Happy path (sequencer wins):
   DisputeManager.submitProof(disputeId, proof, publicInputs)
   → ZKVerifier.verifyProofFixed() — 233,464 gas
   → DisputeManager.resolveDispute(disputeId) → DEFENDER_WINS

6b. Timeout path (challenger wins):
   DisputeManager.triggerTimeout(disputeId) → challenger wins

7. Resolve game status via proxy:
   ZKDisputeGameProxy.resolve()
   → reads dispute.status from DisputeManager
   → sets game.status = CHALLENGER_WINS or DEFENDER_WINS
   → emits Resolved(GameStatus)
```

### Gas Overhead Analysis

All values measured on Hardhat local network (Solc 0.8.24, optimizer 200 runs) and
confirmed on Ethereum Sepolia. See `docs/paper-gas-data.md` for full tables.

| Operation | Direct Path | Factory Path | Overhead |
|-----------|------------:|-------------:|----------:|
| Initiate / Challenge | 298,872 | 347,254 | +48,382 (+16.2%) |
| Factory.create() | N/A | 319,838 | one-time per game |
| addAuthorizedProxy() | N/A | 45,266 | one-time setup |
| depositSequencerBond | 46,197 | 46,197 | 0 |
| triggerTimeout | 86,480 | 86,480 | 0 |
| resolve | 86,480 | 67,312 | -19,168 (-22.2%) |
| **Total lifecycle** | **431,549** | **912,347** | +480,798 |

**Deployment costs (Sepolia)**:

| Contract | Gas |
|----------|----:|
| DisputeGameFactory | 587,176 |
| ZKDisputeGameProxy (impl) | 804,691 |
| Phase 7 overhead total | 1,391,867 |

The factory path's 480,798 additional gas per dispute lifecycle is 13.2% of the Cannon
baseline (~3,650,000 gas), remaining well within the protocol's efficiency goals.
The EIP-1167 clone mechanism keeps per-game deployment cost minimal: a clone is
~45 bytes of bytecode regardless of the proxy implementation size.
