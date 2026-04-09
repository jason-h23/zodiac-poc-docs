# Cannon FPVM 분석 및 POC 통합 가이드

## 1. Cannon FPVM 아키텍처 개요

Cannon은 Optimism의 Fault Proof Virtual Machine으로, MIPS 아키텍처 기반의 결정론적 실행 환경을 제공합니다.

### 1.1 핵심 컴포넌트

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

### 1.2 MIPS CPU 상태 구조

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
    uint64[32] registers;  // 32개 범용 레지스터
}
```

**전체 VM 상태 - `MIPS64.sol:50-66`:**
```solidity
struct State {
    bytes32 memRoot;           // 메모리 Merkle Root
    bytes32 preimageKey;       // Preimage oracle key
    uint64 preimageOffset;
    uint64 heap;
    uint8 llReservationStatus; // Load-Linked 상태
    uint64 llAddress;
    uint64 llOwnerThread;
    uint8 exitCode;
    bool exited;
    uint64 step;               // 현재 스텝 번호
    uint64 stepsSinceLastContextSwitch;
    bool traverseRight;
    bytes32 leftThreadStack;   // 스레드 스택 (left)
    bytes32 rightThreadStack;  // 스레드 스택 (right)
    uint64 nextThreadID;
}
```

## 2. MIPS 명령어 집합 분석

### 2.1 ALU 연산 (`mips_instructions.go:185-336`)

| 카테고리 | 명령어 | Function Code | 연산 |
|---------|--------|---------------|------|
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

### 2.2 분기 명령어 (`mips_instructions.go:490-536`)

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

### 2.3 메모리 연산

| Opcode | 명령어 | 설명 |
|--------|--------|------|
| 0x20 | LB | Load Byte (signed) |
| 0x21 | LH | Load Halfword |
| 0x23 | LW | Load Word |
| 0x24 | LBU | Load Byte (unsigned) |
| 0x25 | LHU | Load Halfword (unsigned) |
| 0x28 | SB | Store Byte |
| 0x29 | SH | Store Halfword |
| 0x2B | SW | Store Word |

## 3. Dispute Game 분석

### 3.1 FaultDisputeGame 구조 (`FaultDisputeGame.sol:79-87`)

```solidity
struct ClaimData {
    uint32 parentIndex;    // 부모 클레임 인덱스
    address counteredBy;   // 반박자 주소
    address claimant;      // 클레임 제출자
    uint128 bond;          // 스테이킹된 보증금
    Claim claim;           // 클레임 값 (state root)
    Position position;     // 이진 트리 위치
    Clock clock;           // 체스 시계 (남은 시간)
}
```

### 3.2 핵심 파라미터

```solidity
uint256 internal immutable MAX_GAME_DEPTH;    // 전체 게임 깊이 (약 73)
uint256 internal immutable SPLIT_DEPTH;        // Output/Execution 분리 깊이
Duration internal immutable MAX_CLOCK_DURATION; // 최대 시계 시간
Duration internal immutable CLOCK_EXTENSION;   // 시계 연장 시간
```

### 3.3 Bisection 로직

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
   SPLIT_DEPTH (Output Bisection 종료)
       │
   Execution Trace Bisection 시작
       │
     ...
       │
   MAX_GAME_DEPTH (단일 명령어 실행)
```

## 4. POC 통합 설계

### 4.1 아키텍처 매핑

| Cannon (현재) | POC (목표) | 변경사항 |
|--------------|------------|---------|
| On-chain Bisection | Off-chain Bisection | State Channel로 이동 |
| MIPS64.step() | ZK Circuit | circom으로 재구현 |
| Merkle Proof | ZK State Proof | Groth16 증명 |
| 7일 Challenge Period | 1-2시간 | ZK 증명으로 단축 |

### 4.2 State Hash 구조

**Cannon (현재):**
```solidity
// Memory root + Thread state 조합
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
// 기존 FaultDisputeGame의 move() 로직을 off-chain으로
interface BisectionMessage {
    round: number;           // 0-72
    position: bigint;        // 이진 트리 위치
    claim: string;           // state root hash
    signature: string;       // ECDSA 서명
}

class OffchainBisection {
    // Cannon의 MAX_GAME_DEPTH에 해당
    static readonly MAX_ROUNDS = 73;

    async processMove(msg: BisectionMessage): Promise<BisectionMessage> {
        // 1. 서명 검증
        // 2. 위치 검증 (attack or defend)
        // 3. State 실행 및 새 클레임 생성
        // 4. 응답 생성
    }
}
```

### 4.4 ZK Circuit 설계

**MIPS Single Step Circuit:**
```circom
template MipsSingleStep() {
    // 입력: 이전 상태
    signal input preStateHash;
    signal input pc;
    signal input nextPC;
    signal input hi;
    signal input lo;
    signal input registers[32];
    signal input memValue;      // 메모리에서 읽은 값
    signal input instruction;   // 실행할 명령어

    // 출력: 다음 상태
    signal output postStateHash;
    signal output newPc;
    signal output newNextPc;
    signal output newHi;
    signal output newLo;
    signal output newRegisters[32];
    signal output memWriteValue;
    signal output memWriteAddr;

    // 명령어 디코딩
    component decoder = MipsDecoder();
    decoder.instruction <== instruction;

    // ALU 실행
    component alu = MipsAlu();
    alu.opcode <== decoder.opcode;
    alu.func <== decoder.func;
    alu.rs <== registers[decoder.rsIdx];
    alu.rt <== registers[decoder.rtIdx];
    alu.shamt <== decoder.shamt;
    alu.imm <== decoder.imm;

    // 상태 업데이트
    // ...
}
```

### 4.5 통합 워크플로우

```
┌─────────────────────────────────────────────────────────────────┐
│                    ZK State Channel POC                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Happy Path (분쟁 없음)                                      │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Sequencer → submitBatch() → Challenge Period → Finalize │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  2. Dispute Path (분쟁 발생)                                    │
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

## 5. 구현 우선순위

### Phase 1: 핵심 데이터 구조 (1주)
- [ ] Cannon State 구조를 circom/TypeScript로 포팅
- [ ] Poseidon 기반 state hash 구현
- [ ] 단위 테스트

### Phase 2: ALU Circuit (2주)
- [ ] 기본 ALU 연산 (ADD, SUB, AND, OR, XOR, shifts)
- [ ] 비교 연산 (SLT, SLTU)
- [ ] HI/LO 레지스터 연산 (MULT, DIV)

### Phase 3: 전체 명령어 (2주)
- [ ] 분기 명령어 (BEQ, BNE, J, JAL)
- [ ] 메모리 연산 (LW, SW, LB, SB)
- [ ] MipsSingleStep 통합

### Phase 4: State Channel (2주)
- [ ] Off-chain bisection protocol
- [ ] ECDSA 서명 검증
- [ ] 타임아웃 처리

### Phase 5: 온체인 통합 (1주)
- [ ] DisputeManager ZK 검증
- [ ] 보증금 분배 로직
- [ ] End-to-end 테스트

## 6. 파일 참조

### Cannon FPVM 소스
| 파일 | 경로 | 설명 |
|------|------|------|
| mips_instructions.go | `cannon/mipsevm/exec/` | MIPS 명령어 실행 (Go) |
| state.go | `cannon/mipsevm/` | CPU 상태 구조 |
| MIPS64.sol | `contracts-bedrock/src/cannon/` | 온체인 단일 스텝 |
| FaultDisputeGame.sol | `contracts-bedrock/src/dispute/` | 분쟁 게임 로직 |
| Types.sol | `contracts-bedrock/src/dispute/lib/` | 타입 정의 |

### POC 소스
| 파일 | 경로 | 설명 |
|------|------|------|
| mips_alu.circom | `circuits/src/` | ALU circom 회로 |
| mips_single_step.circom | `circuits/src/` | 단일 스텝 회로 |
| DisputeManager.sol | `contracts/src/` | 분쟁 관리 컨트랙트 |
| bisection.ts | `node/src/common/` | Off-chain 이등분 |

## 7. 주요 차이점 요약

| 항목 | Cannon (Optimism) | POC (ZK State Channel) |
|------|-------------------|------------------------|
| Bisection 위치 | On-chain | Off-chain (State Channel) |
| 증명 방식 | Re-execution | ZK Proof (Groth16) |
| Hash 함수 | Keccak256 | Poseidon |
| Challenge Period | 7일 | 1-2시간 |
| Gas 비용 | 높음 (매 move마다 tx) | 낮음 (최종 증명만) |
| 복잡도 | 낮음 | 높음 (ZK 회로) |
