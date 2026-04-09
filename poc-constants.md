# Zodiac POC Constants

Constants hardcoded for POC. Production values will differ.

## Contract Constants

| Constant | POC Value | Production Value | Contract | Notes |
|----------|-----------|-----------------|----------|-------|
| CHALLENGE_PERIOD | 10 minutes | 7 days | RollupManager | Time window for challenger to dispute a proposed batch |
| GENESIS_STATE_ROOT | bytes32(0) | TBD | RollupManager | Initial state root; zero hash for POC |
| BOND_AMOUNT | 0.01 ETH | TBD | DisputeManager | Required stake for challenger and sequencer |
| PROOF_DEADLINE | 1 hour | TBD | DisputeManager | Deadline for sequencer to submit ZK proof after dispute initiation |
| BISECTION_DEADLINE | 30 minutes | TBD | DisputeManager | Deadline for off-chain bisection to complete |

## Network Configuration

| Parameter | POC Value | Production Value | Notes |
|-----------|-----------|-----------------|-------|
| Network | Sepolia | Ethereum Mainnet | |
| Gas multiplier | 1.2x | 1.0x | Buffer for testnet |

## Deployed Addresses (Sepolia)

| Contract | Address |
|----------|---------|
| Groth16Verifier | 0xb5357247b4e876585F738D3f073DD74fdC391273 |
| ZKVerifier | 0xC5A9Cb7153d5bf3Fd745B270f2a30b60e1823eF7 |
| RollupManager | 0xAF494bc538794BA4e435e2bfD061E0f4221b0Fe8 |
| DisputeManager | 0x38A11159aB2B9aaD7E1D8b70f8c96d1Acc53763E |
