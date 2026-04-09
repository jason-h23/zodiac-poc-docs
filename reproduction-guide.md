# Experiment Reproduction Guide

Step-by-step instructions for reproducing all experimental results presented in the dissertation.

## Prerequisites

```bash
# Node.js 20+ (tested with v22.13.0)
node --version

# Python 3.10+ (for chart generation)
python --version

# circom 2.1.x (for circuit compilation)
circom --version

# Required Python packages
pip install matplotlib numpy
```

## Step 1: Environment Setup

```bash
# Install all dependencies (from repo root)
cd contracts && npm install && cd ..
cd circuits && npm install && cd ..
cd node && npm install && cd ..
```

## Step 2: Circuit Compilation and Trusted Setup

```bash
cd circuits

# Compile the MIPS single-step circuit
circom src/mips_single_step.circom --r1cs --wasm --sym -o build

# Powers of Tau ceremony (if not exists)
snarkjs powersoftau new bn128 14 build/pot14_0000.ptau -v
snarkjs powersoftau contribute build/pot14_0000.ptau build/pot14_0001.ptau --name="First contribution" -v
snarkjs powersoftau prepare phase2 build/pot14_0001.ptau build/pot14_final.ptau -v

# Generate proving/verification keys
snarkjs groth16 setup build/mips_single_step.r1cs build/pot14_final.ptau build/mips_single_step_0000.zkey
snarkjs zkey contribute build/mips_single_step_0000.zkey build/mips_single_step_final.zkey --name="1st Contributor" -v
snarkjs zkey export verificationkey build/mips_single_step_final.zkey build/verification_key.json

# Generate Solidity verifier
snarkjs zkey export solidityverifier build/mips_single_step_final.zkey ../contracts/src/ZKVerifier.sol
```

## Step 3: Run Contract Tests

```bash
cd contracts

# Run all 105 tests
npm test

# Expected output:
#   RollupManager: 19 passing
#   DisputeManager: 18 passing
#   ZKVerifier: 6 passing
#   ZKVerifier On-chain Verification: 6 passing
#   DisputeGameFactory (Phase 7): passing
#   ZKDisputeGameProxy (Phase 7): passing
#   Gas Benchmark (Phase 7): 4 passing
```

## Step 4: Run ZK Proof Generation Tests

```bash
cd circuits

# Run proof generation tests (measures actual proof time)
npm test -- --grep "Groth16"

# Expected results:
#   Proof generation: ~600-800ms
#   Verification: ~20ms
```

## Step 5: Run On-chain Verification Tests

```bash
cd contracts

# Run on-chain verification test
npx hardhat test test/ZKVerifier.onchain.test.ts

# Expected results:
#   ZK verification gas: ~233,464
#   Dispute gas (timeout): ~431,549
#   Dispute gas (with proof): ~658,533
```

## Step 6: Run Comprehensive Benchmark

```bash
cd circuits

# Run full benchmark suite (5 iterations per program size)
npm test -- --grep "Benchmark"

# Results saved to: build/benchmark_results.json
# Program sizes tested: 10, 25, 50, 100, 200 instructions
```

## Step 7: Generate Dissertation Charts

```bash
cd circuits/build

# Generate high-resolution charts (PNG/PDF)
python generate_charts.py

# Output files:
#   figure1_gas_comparison.png/pdf
#   figure2_gas_reduction.png/pdf
#   figure3_proof_time.png/pdf
#   figure4_overall_comparison.png/pdf
#   figure5_bisection_rounds.png/pdf
#   dissertation_tables.tex
```

## Step 8: View Interactive Charts (Optional)

Open `circuits/build/dissertation_charts.html` in a web browser for interactive chart exploration.

## Expected Key Results

| Metric | Expected Value | Environment | Notes |
|--------|---------------|-------------|-------|
| ZK Proof Generation | 550-700ms | Local (ARM64) | Consistent across program sizes |
| ZK Verification Gas | ~233,464 | Hardhat / Sepolia | 16.6% better than 280K target |
| Dispute Gas (timeout path) | ~431,549 | Hardhat | initiateDispute + bond + timeout |
| Dispute Gas (proof path) | ~658,533 | Hardhat | initiateDispute + bond + proof + resolve |
| Gas Reduction (73 rounds) | 84.8% | Hardhat | vs. Traditional on-chain bisection |
| Time Reduction | 99.5% | Sepolia | 7 days → ~47 minutes |
| On-chain TX Reduction | 95.9% | Hardhat / Sepolia | 73 → 3 transactions |

## Troubleshooting

**Issue**: `snarkjs` command not found
```bash
npm install -g snarkjs
```

**Issue**: Circuit compilation fails
```bash
# Ensure circom is installed via cargo (npm circom is v1, incompatible)
cargo install --git https://github.com/iden3/circom.git --tag v2.1.9
```

**Issue**: Python matplotlib error
```bash
pip install matplotlib numpy
```

**Issue**: Test proof file not found
```bash
# Generate test proof first
cd circuits && npm test -- --grep "Groth16"
```
