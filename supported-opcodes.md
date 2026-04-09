# Zodiac - Supported MIPS Opcodes

Zodiac supports MIPS instructions at two levels:

- **ZK Circuit (circom)**: Opcodes supported by the Groth16 circuit that proves single instruction execution
- **Node Executor (TypeScript)**: Opcodes supported by the off-chain MIPS program executor

---

## ZK Circuit Supported Opcodes (27)

These instructions can be proven within the ZK circuit. On-chain ZK verification is available for these opcodes during disputes.

### R-Type ALU (15)

| Instruction | Funct | Operation | Description | Proof (ms) |
|-------------|-------|-----------|-------------|:----------:|
| `ADD` | 0x20 | `rd = rs + rt` | Addition (signed, overflow trap) | 335 |
| `ADDU` | 0x21 | `rd = rs + rt` | Addition (unsigned, no trap) | 307 |
| `SUB` | 0x22 | `rd = rs - rt` | Subtraction (signed, overflow trap) | 318 |
| `SUBU` | 0x23 | `rd = rs - rt` | Subtraction (unsigned, no trap) | 320 |
| `AND` | 0x24 | `rd = rs & rt` | Bitwise AND | 313 |
| `OR` | 0x25 | `rd = rs \| rt` | Bitwise OR | 324 |
| `XOR` | 0x26 | `rd = rs ^ rt` | Bitwise XOR | 305 |
| `NOR` | 0x27 | `rd = ~(rs \| rt)` | Bitwise NOR | 307 |
| `SLT` | 0x2A | `rd = (rs < rt) ? 1 : 0` | Set Less Than (signed) | 300 |
| `SLTU` | 0x2B | `rd = (rs < rt) ? 1 : 0` | Set Less Than (unsigned) | 302 |
| `SLL` | 0x00 | `rd = rt << shamt` | Shift Left Logical | 304 |
| `SRL` | 0x02 | `rd = rt >>> shamt` | Shift Right Logical | 304 |
| `SRA` | 0x03 | `rd = rt >> shamt` | Shift Right Arithmetic | 306 |
| `SLLV` | 0x04 | `rd = rt << rs[4:0]` | Shift Left Logical Variable | 315 |
| `SRLV` | 0x06 | `rd = rt >>> rs[4:0]` | Shift Right Logical Variable | 307 |

### R-Type Special (2)

| Instruction | Funct | Operation | Description | Proof (ms) |
|-------------|-------|-----------|-------------|:----------:|
| `MFHI` | 0x10 | `rd = HI` | Move From HI register | 316 |
| `MFLO` | 0x12 | `rd = LO` | Move From LO register | 309 |

### I-Type ALU (8)

| Instruction | Opcode | Operation | Immediate Extension | Proof (ms) |
|-------------|--------|-----------|---------------------|:----------:|
| `ADDI` | 0x08 | `rt = rs + sign_ext(imm)` | Sign-extended | 316 |
| `ADDIU` | 0x09 | `rt = rs + sign_ext(imm)` | Sign-extended | 317 |
| `SLTI` | 0x0A | `rt = (rs < sign_ext(imm)) ? 1 : 0` | Sign-extended | 320 |
| `SLTIU` | 0x0B | `rt = (rs < sign_ext(imm)) ? 1 : 0` | Sign-extended | 309 |
| `ANDI` | 0x0C | `rt = rs & zero_ext(imm)` | Zero-extended | 315 |
| `ORI` | 0x0D | `rt = rs \| zero_ext(imm)` | Zero-extended | 319 |
| `XORI` | 0x0E | `rt = rs ^ zero_ext(imm)` | Zero-extended | 342 |
| `LUI` | 0x0F | `rt = imm << 16` | Upper 16-bit load | 331 |

### Memory (2)

| Instruction | Opcode | Operation | Description | Proof (ms) |
|-------------|--------|-----------|-------------|:----------:|
| `LW` | 0x23 | `rt = mem[rs + offset]` | Load Word (Merkle proof verification) | 900 |
| `SW` | 0x2B | `mem[rs + offset] = rt` | Store Word (Merkle root update) | 900 |

> Memory instructions use a depth-20 Poseidon Merkle tree with `MemoryWriteVerify`. LW performs an identity write (root unchanged); SW computes a new root.

---

## Node Executor Only Opcodes (additional 20)

These instructions are not yet supported in the ZK circuit, but are available for off-chain MIPS program execution in the node executor.

### R-Type

| Instruction | Funct | Operation | Description |
|-------------|-------|-----------|-------------|
| `JR` | 0x08 | `PC = rs` | Jump Register |
| `JALR` | 0x09 | `rd = PC+4; PC = rs` | Jump And Link Register |
| `MTHI` | 0x11 | `HI = rs` | Move To HI register |
| `MTLO` | 0x13 | `LO = rs` | Move To LO register |
| `MULT` | 0x18 | `HI:LO = rs * rt` | Multiply (signed) |
| `MULTU` | 0x19 | `HI:LO = rs * rt` | Multiply (unsigned) |
| `DIV` | 0x1A | `LO = rs/rt; HI = rs%rt` | Divide (signed) |
| `DIVU` | 0x1B | `LO = rs/rt; HI = rs%rt` | Divide (unsigned) |

### I-Type

| Instruction | Opcode | Operation | Description |
|-------------|--------|-----------|-------------|
| `BEQ` | 0x04 | `if (rs == rt) PC += offset<<2` | Branch if Equal |
| `BNE` | 0x05 | `if (rs != rt) PC += offset<<2` | Branch if Not Equal |
| `BLEZ` | 0x06 | `if (rs <= 0) PC += offset<<2` | Branch if <= Zero |
| `BGTZ` | 0x07 | `if (rs > 0) PC += offset<<2` | Branch if > Zero |
| `LB` | 0x20 | `rt = sign_ext(mem[rs+offset])` | Load Byte (signed) |
| `LH` | 0x21 | `rt = sign_ext(mem[rs+offset])` | Load Halfword (signed) |
| `LBU` | 0x24 | `rt = zero_ext(mem[rs+offset])` | Load Byte (unsigned) |
| `LHU` | 0x25 | `rt = zero_ext(mem[rs+offset])` | Load Halfword (unsigned) |
| `SB` | 0x28 | `mem[rs+offset] = rt[7:0]` | Store Byte |
| `SH` | 0x29 | `mem[rs+offset] = rt[15:0]` | Store Halfword |

### J-Type

| Instruction | Opcode | Operation | Description |
|-------------|--------|-----------|-------------|
| `J` | 0x02 | `PC = (PC & 0xF0000000) \| (target<<2)` | Jump |
| `JAL` | 0x03 | `r31 = PC+4; PC = target` | Jump And Link |

---

## ZK ALU Internal Mapping

Inside the ZK circuit, MIPS instructions are mapped to 12 ALU operations:

| ALU Op | Operation | R-Type (funct) | I-Type (opcode) |
|--------|-----------|----------------|-----------------|
| 0 | ADD | ADD(32), ADDU(33) | ADDI(8), ADDIU(9) |
| 1 | SUB | SUB(34), SUBU(35) | - |
| 2 | AND | AND(36) | ANDI(12) |
| 3 | OR | OR(37) | ORI(13) |
| 4 | XOR | XOR(38) | XORI(14) |
| 5 | NOR | NOR(39) | - |
| 6 | SLT | SLT(42) | SLTI(10) |
| 7 | SLTU | SLTU(43) | SLTIU(11) |
| 8 | SLL | SLL(0), SLLV(4) | - |
| 9 | SRL | SRL(2), SRLV(6) | - |
| 10 | SRA | SRA(3) | - |
| 11 | LUI | - | LUI(15) |

---

## ZK Proof Benchmark

Groth16 proof generation time (Apple M-series ARM64, Node v20):

| Category | Opcodes | Avg Proof (ms) |
|----------|:-------:|:--------------:|
| R-Type ALU | 15 | 870 |
| R-Type Special | 2 | 876 |
| I-Type ALU | 8 | 899 |
| Memory | 2 | 900 |
| **Overall** | **27** | **880** |

> Times increased ~3x after memory wiring added `MemoryWriteVerify(20)` to the circuit (16,176 → 16,857 constraints, PTAU upgraded from 2^15 to 2^16).
> Proof verification averages **8ms** across all opcodes, negligible compared to proof generation.
> Detailed benchmark results: `npx mocha circuits/test/opcode_benchmark.test.js --timeout 3600000`

---

## Summary

| Category | ZK Circuit | Node Executor |
|----------|:----------:|:-------------:|
| R-Type ALU | 15 | 15 |
| R-Type Special | 2 (MFHI, MFLO) | 8 (+ JR, JALR, MTHI, MTLO, MULT, MULTU, DIV, DIVU) |
| I-Type ALU | 8 | 8 |
| I-Type Branch | 0 | 4 (BEQ, BNE, BLEZ, BGTZ) |
| I-Type Memory | 2 (LW, SW) | 8 (+ LB, LH, LBU, LHU, SB, SH) |
| J-Type | 0 | 2 (J, JAL) |
| **Total** | **27** | **47** |

> ZK circuit opcode support is being expanded incrementally. LW/SW memory operations added via `MemoryWriteVerify(20)` with Poseidon Merkle tree (16,857 constraints, 37K wires).
> Proof times are based on Groth16 `fullProve()`. Variance across opcodes is minimal (~870-900ms).
