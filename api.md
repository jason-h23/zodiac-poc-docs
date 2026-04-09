# Zodiac API Reference

## Smart Contracts

### RollupManager

#### State Variables

```solidity
mapping(uint256 => Batch) public batches;
uint256 public latestBatchIndex;
address public disputeManager;
```

#### Functions

##### `proposeStateRoot`
Proposes a new state root for a batch.

```solidity
function proposeStateRoot(bytes32 stateRoot, uint256 batchIndex) external
```

**Parameters**:
- `stateRoot`: The proposed state root hash
- `batchIndex`: The batch index (must be sequential)

**Emits**: `StateRootProposed(batchIndex, stateRoot, prevStateRoot, proposer)`

##### `finalizeBatch`
Finalizes a batch after the challenge period.

```solidity
function finalizeBatch(uint256 batchIndex) external
```

**Parameters**:
- `batchIndex`: The batch index to finalize

**Requirements**: Batch must exist and challenge period must have passed

**Emits**: `BatchFinalized(batchIndex, stateRoot)`

##### `markDisputed`
Marks a batch as disputed. Only callable by DisputeManager.

```solidity
function markDisputed(uint256 batchIndex) external
```

---

### DisputeManager

#### State Variables

```solidity
mapping(uint256 => Dispute) public disputes;
uint256 public disputeCount;
uint256 public requiredBond;
uint256 public timeout;
```

#### Functions

##### `initiateDispute`
Initiates a dispute for an invalid state root.

```solidity
function initiateDispute(
    uint256 batchIndex,
    bytes32 challengerClaim
) external payable returns (uint256)
```

**Parameters**:
- `batchIndex`: The batch index being challenged
- `challengerClaim`: The challenger's proposed correct state root

**Value**: Must include the required bond amount

**Returns**: The dispute ID

**Emits**: `DisputeInitiated(disputeId, batchIndex, challenger, challengerClaim)`

##### `depositSequencerBond`
Deposits the sequencer's bond for a dispute.

```solidity
function depositSequencerBond(uint256 disputeId) external payable
```

**Parameters**:
- `disputeId`: The dispute ID

**Value**: Must include the required bond amount

**Emits**: `SequencerBondDeposited(disputeId, sequencer, amount)`

##### `submitProof`
Submits a ZK proof for the disputed step.

```solidity
function submitProof(
    uint256 disputeId,
    uint256[8] calldata proof,
    uint256[] calldata publicInputs
) external
```

**Parameters**:
- `disputeId`: The dispute ID
- `proof`: The Groth16 proof (8 elements: a[2], b[2][2], c[2])
- `publicInputs`: The public inputs for the circuit

**Emits**: `ProofSubmitted(disputeId, submitter, valid)`

##### `resolveDispute`
Resolves a dispute and distributes bonds.

```solidity
function resolveDispute(uint256 disputeId) external
```

**Parameters**:
- `disputeId`: The dispute ID

**Emits**: `DisputeResolved(disputeId, winner, reward)`

##### `triggerTimeout`
Triggers a timeout if the other party is unresponsive.

```solidity
function triggerTimeout(uint256 disputeId) external
```

**Parameters**:
- `disputeId`: The dispute ID

---

### ZKVerifier

#### Functions

##### `verifyProof`
Verifies a Groth16 proof.

```solidity
function verifyProof(
    uint256[8] memory proof,
    uint256[] memory publicInputs
) external view returns (bool)
```

**Parameters**:
- `proof`: The Groth16 proof
- `publicInputs`: The public inputs

**Returns**: `true` if proof is valid

---

## TypeScript API

### MipsExecutor

#### Constructor

```typescript
const executor = new MipsExecutor();
```

#### Methods

##### `executeStep`
Executes a single MIPS instruction.

```typescript
executeStep(state: MipsState, instruction: bigint): MipsState
```

**Parameters**:
- `state`: Current MIPS state
- `instruction`: 32-bit MIPS instruction

**Returns**: New state after execution

##### `createInitialState` (static)
Creates an initial MIPS state.

```typescript
static createInitialState(): MipsState
```

### MipsInstructionBuilder

Static helper for building MIPS instructions.

```typescript
// ALU instructions
MipsInstructionBuilder.add(rd: number, rs: number, rt: number): bigint
MipsInstructionBuilder.addi(rt: number, rs: number, imm: number): bigint
MipsInstructionBuilder.sub(rd: number, rs: number, rt: number): bigint
MipsInstructionBuilder.and(rd: number, rs: number, rt: number): bigint
MipsInstructionBuilder.or(rd: number, rs: number, rt: number): bigint
MipsInstructionBuilder.xor(rd: number, rs: number, rt: number): bigint
MipsInstructionBuilder.nor(rd: number, rs: number, rt: number): bigint
MipsInstructionBuilder.slt(rd: number, rs: number, rt: number): bigint
MipsInstructionBuilder.lui(rt: number, imm: number): bigint
```

---

### BisectionProtocol

#### Constructor

```typescript
const protocol = new BisectionProtocol(maxDepth?: number, timeout?: number);
```

#### Methods

##### `createCommitment`
Creates a state commitment.

```typescript
createCommitment(state: MipsState, step: bigint): StateCommitment
```

##### `createAttackMove`
Creates an attack move for the challenger.

```typescript
createAttackMove(
    disputeId: string,
    depth: number,
    position: bigint,
    claim: StateCommitment,
    signer: Wallet
): BisectionMove
```

##### `createDefendMove`
Creates a defend move for the sequencer.

```typescript
createDefendMove(
    disputeId: string,
    depth: number,
    position: bigint,
    claim: StateCommitment,
    signer: Wallet
): BisectionMove
```

##### `verifyMoveSignature`
Verifies a move's signature.

```typescript
verifyMoveSignature(move: BisectionMove, expectedSigner: string): boolean
```

---

### ChannelManager

#### Methods

##### `createChannel`
Creates a new bisection channel.

```typescript
createChannel(
    disputeId: string,
    sequencer: string,
    challenger: string,
    startStep: bigint,
    endStep: bigint
): BisectionChannel
```

##### `getChannel`
Retrieves a channel by ID.

```typescript
getChannel(channelId: string): BisectionChannel | undefined
```

##### `addMove`
Adds a move to a channel.

```typescript
addMove(channelId: string, move: BisectionMove): void
```

##### `closeChannel`
Closes a channel with a status.

```typescript
closeChannel(channelId: string, status: 'resolved' | 'timeout' | 'cancelled'): void
```

---

### P2PNode

#### Constructor

```typescript
const node = new P2PNode(wallet: Wallet, handler: P2PMessageHandler);
```

#### Methods

##### `startServer`
Starts the WebSocket server (for sequencer).

```typescript
startServer(port: number): void
```

##### `connect`
Connects to a peer (for challenger).

```typescript
connect(url: string, peerAddress: string): Promise<void>
```

##### `send`
Sends a message to a peer.

```typescript
send(to: string, type: P2PMessage['type'], payload: unknown): Promise<void>
```

##### `close`
Closes all connections.

```typescript
close(): void
```

#### Handler Interface

```typescript
interface P2PMessageHandler {
    onChannelOpen?(payload: ChannelOpenPayload, from: string): Promise<void>;
    onChannelAck?(payload: ChannelAckPayload, from: string): Promise<void>;
    onBisectionMove?(payload: BisectionMovePayload, from: string): Promise<void>;
    onProofRequest?(payload: ProofRequestPayload, from: string): Promise<void>;
    onProofSubmit?(payload: ProofSubmitPayload, from: string): Promise<void>;
}
```

---

### ZKProver

#### Constructor

```typescript
const prover = new ZKProver();
```

#### Methods

##### `initialize`
Initializes the prover with circuit files.

```typescript
async initialize(
    wasmPath?: string,
    zkeyPath?: string,
    vkeyPath?: string
): Promise<void>
```

##### `generateProof`
Generates a ZK proof.

```typescript
async generateProof(input: ProofInput): Promise<ZKProof>
```

##### `verifyProof`
Verifies a ZK proof locally.

```typescript
async verifyProof(proof: ZKProof): Promise<boolean>
```

##### `createProofInput` (static)
Creates proof input from states.

```typescript
static createProofInput(
    preState: MipsState,
    postState: MipsState,
    preStateHash: bigint,
    postStateHash: bigint,
    instruction: bigint
): ProofInput
```

---

### MetricsCollector

#### Methods

##### `recordDeploymentGas`
Records deployment gas usage.

```typescript
recordDeploymentGas(contract: string, gasUsed: bigint): void
```

##### `recordOperationGas`
Records operation gas usage.

```typescript
recordOperationGas(operation: string, gasUsed: bigint): void
```

##### `startTimer` / `stopTimer`
Timing utilities.

```typescript
startTimer(name: string): void
stopTimer(name: string): number // returns duration in ms
```

##### `recordMessage`
Records P2P message metrics.

```typescript
recordMessage(type: string, sizeBytes: number): void
```

##### `generateReport`
Generates a formatted metrics report.

```typescript
generateReport(): string
```

##### `generateComparison`
Generates comparison with traditional approach.

```typescript
generateComparison(): ComparisonMetrics
```

---

## Types

### MipsState

```typescript
interface MipsState {
    pc: bigint;
    nextPC: bigint;
    lo: bigint;
    hi: bigint;
    registers: bigint[];
    memoryRoot: string;
    step: bigint;
    exitCode: number;
    exited: boolean;
}
```

### StateCommitment

```typescript
interface StateCommitment {
    stateHash: string;
    step: bigint;
}
```

### BisectionMove

```typescript
interface BisectionMove {
    disputeId: string;
    type: 'attack' | 'defend';
    depth: number;
    position: bigint;
    claim: StateCommitment;
    signature: string;
    timestamp: number;
}
```

### ZKProof

```typescript
interface ZKProof {
    proof: {
        a: [string, string];
        b: [[string, string], [string, string]];
        c: [string, string];
    };
    publicInputs: string[];
}
```

### BisectionChannel

```typescript
interface BisectionChannel {
    channelId: string;
    sequencer: string;
    challenger: string;
    startStep: bigint;
    endStep: bigint;
    moves: BisectionMove[];
    status: 'open' | 'awaiting_proof' | 'resolved' | 'timeout' | 'cancelled';
    maxDepth: number;
    timeout: number;
    lastActivity: number;
}
```
