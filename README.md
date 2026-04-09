# Zodiac PoC — Public Technical Documentation

Public technical documentation for the **Zodiac PoC**, an implementation of a ZK State Channel based hybrid dispute resolution protocol for optimistic rollups.

This repository serves as the **public documentation appendix** for the PhD dissertation:

> **"옵티미스틱 롤업의 분쟁 해결 지연 문제 극복을 위한 하이브리드 프로토콜 설계 및 응용에 관한 연구"**
> (Design and Application of a Hybrid Protocol for Overcoming Dispute Resolution Delays in Optimistic Rollups)
>
> 황재승 (Jae-seung Hwang), 숭실대학교 대학원 AI IT 융합학과, 지도교수 김영한

The PoC source code itself is currently maintained in a private repository and will be released in phases (see dissertation §6.3.5).

---

## Documents

### Measurements & Data
- **[paper-gas-data.md](./paper-gas-data.md)** — Hardhat local network and Sepolia testnet gas measurements, contract deployment addresses, end-to-end transaction hashes, USD cost tables, MIPS executor performance statistics, P2P message sizes and bandwidth measurements

### System Design
- **[architecture.md](./architecture.md)** — Three-layer architecture (on-chain contracts, ZK circuits, off-chain nodes)
- **[api.md](./api.md)** — Smart contract and node API reference
- **[supported-opcodes.md](./supported-opcodes.md)** — 27 MIPS opcodes currently supported by the ZK circuit (R-Type ALU, I-Type ALU, Memory, Special)

### Security & Verification
- **[security-argument.md](./security-argument.md)** — Security argument and threat model
- **[reproduction-guide.md](./reproduction-guide.md)** — How to reproduce the measurement results

### Comparative Analysis
- **[cannon-analysis.md](./cannon-analysis.md)** — Analysis of Optimism Cannon dispute resolution mechanism (English)
- **[cannon-analysis-kr.md](./cannon-analysis-kr.md)** — Cannon analysis (Korean)

### Operational Parameters
- **[poc-constants.md](./poc-constants.md)** — PoC operational constants (timeouts, round limits, gas limits)

---

## Key Measurements (Dissertation §5.8.2)

| Metric | Measured Value | Source |
|---|---:|---|
| Dispute lifecycle (timeout path) | 431,549 gas | Sepolia measurement |
| Dispute lifecycle (proof submission) | 658,533 gas | Sepolia measurement |
| ZK proof verification (standalone) | 233,464 gas | Sepolia measurement |
| Cannon baseline (estimated) | ~3,650,000 gas | Public spec (73 rounds × ~50K gas/round average) |
| **Gas reduction** | **82~88%** (uncertainty band 75~93%) | Calculated |
| On-chain TX count reduction | 73+ → 3 (96% reduction) | Structural |
| ZK proof generation time | 313~880 ms (per opcode) | Apple M-series ARM64 |
| ZK proof verification time | 7~8 ms (EVM) | Hardhat measurement |
| P2P bandwidth (73 rounds) | 124.4 KB / 151 messages | Measured |
| ZK circuit | 16,857 R1CS constraints, ~37K wires | Circom 2.1.0 |
| Supported MIPS opcodes | 27 | Circuit implementation |

## Sepolia Deployment Addresses

| Contract | Address |
|---|---|
| Groth16Verifier | [`0xd554A04207dE9BC33De245FCC16F76a105D9f2Fb`](https://sepolia.etherscan.io/address/0xd554A04207dE9BC33De245FCC16F76a105D9f2Fb) |
| ZKVerifier | [`0x66eC412CC375EdbaF5f58Fc867D1b54DFf8eEf5e`](https://sepolia.etherscan.io/address/0x66eC412CC375EdbaF5f58Fc867D1b54DFf8eEf5e) |
| RollupManager | [`0x552fa1Fa994108326Ba51202f7A797bffBa12B8f`](https://sepolia.etherscan.io/address/0x552fa1Fa994108326Ba51202f7A797bffBa12B8f) |
| DisputeManager | [`0x643adE2d8f33b1E3D29b54b785C67092B25540CC`](https://sepolia.etherscan.io/address/0x643adE2d8f33b1E3D29b54b785C67092B25540CC) |
| ZKDisputeGameProxy | [`0xAeb354514CcbBB47aDaaE2afBA7BaC9d34049dA4`](https://sepolia.etherscan.io/address/0xAeb354514CcbBB47aDaaE2afBA7BaC9d34049dA4) |
| DisputeGameFactory | [`0x2714cC2c244aFbbd7375d714E6373f7aE462F516`](https://sepolia.etherscan.io/address/0x2714cC2c244aFbbd7375d714E6373f7aE462F516) |
| Game instance (clone) | [`0x4118D635F80Da5D918BC0B04F775a7A03Ff9b4A2`](https://sepolia.etherscan.io/address/0x4118D635F80Da5D918BC0B04F775a7A03Ff9b4A2) |

All addresses are independently verifiable on [Sepolia Etherscan](https://sepolia.etherscan.io/).

---

## PoC Source Code Release Plan (Dissertation §6.3.5)

The Zodiac PoC source code is currently maintained in a private repository. Phased public release plan:

1. **Phase 1 (this repository)**: Measurement data, deployment addresses, technical documentation
2. **Phase 2**: Smart contract source code
3. **Phase 3**: Full node implementation (MIT or Apache 2.0 license)

Reviewers who need early access to the source code may request read-only access from the author.

---

## Author

**황재승 (Jae-seung Hwang)**
Department of AI·IT Convergence, Graduate School of Soongsil University
Advisor: Prof. Young-Han Kim (김영한)

---

## License

All documentation in this repository is released under **CC BY 4.0** (Creative Commons Attribution 4.0 International).
