# EVM (Ethereum Virtual Machine)

## 🟢 Beginner

### Opcode Reference
- **[EVM Codes](https://www.evm.codes/)** - Interactive opcode explorer with gas costs and examples (interactive reference)
- **[EVM Codes - Precompiles](https://www.evm.codes/precompiled)** - Interactive reference for all precompiled contracts with examples and gas costs

---

## 🟡 Intermediate

### EVM Architecture
- **[Mastering Ethereum - Chapter 14: EVM](https://masteringethereum.xyz/chapter_14.html)** - Stack, memory, storage, execution model (book chapter)

### Consensus Mechanisms
- **[Mastering Ethereum - Chapter 15: Consensus](https://masteringethereum.xyz/chapter_15.html)** - PoW, PoS, finality, fork choice (book chapter)

### Scaling Solutions
- **[Mastering Ethereum - Chapter 16: Scaling](https://masteringethereum.xyz/chapter_16.html)** - L2, rollups, state channels (book chapter)

### Yul Documentation
- **[Yul Documentation](https://docs.soliditylang.org/en/latest/yul.html)** - Yul language (official documentation)

### EIPs: Scaling & Data Availability
- **[EIP-4844: Proto-Danksharding](https://eips.ethereum.org/EIPS/eip-4844)** - Blob transactions to drastically reduce zkRollup costs (activated March 2024)
- **[EIP-1559: Fee Market](https://eips.ethereum.org/EIPS/eip-1559)** - Fee mechanism, foundation for blob market

### EIPs: Gas Optimizations
- **[EIP-1108: Reduce alt_bn128 Gas Costs](https://eips.ethereum.org/EIPS/eip-1108)** - ~10x gas cost reduction for ZK cryptographic operations (Istanbul fork)
- **[EIP-2565: ModExp Gas Cost](https://eips.ethereum.org/EIPS/eip-2565)** - Modular exponentiation precompile gas cost reduction (Berlin fork)

### EIPs: Hash Function Precompiles
- **[EIP-152: BLAKE2b Hash Function](https://eips.ethereum.org/EIPS/eip-152)** - BLAKE2b compression function precompile (Istanbul fork)

### Precompile Deep Dives
- **[RareSkills - Understanding Ethereum Precompiled Contracts](https://www.rareskills.io/post/solidity-precompiles)** - Technical article explaining precompiles implementation and usage

---

## 🔴 Advanced

### Zero Knowledge Proofs in Ethereum
- **[Mastering Ethereum - Chapter 17: ZK Proofs](https://masteringethereum.xyz/chapter_17.html)** - Introduction to ZK in the EVM context (book chapter)

### EIPs: Cryptographic Primitives for ZK
- **[EIP-197: alt_bn128 Pairing Check](https://eips.ethereum.org/EIPS/eip-197)** - Fundamental precompile for on-chain zkSNARK verification (Byzantium fork)
- **[EIP-196: alt_bn128 EC Operations](https://eips.ethereum.org/EIPS/eip-196)** - Addition and scalar multiplication on elliptic curves (Byzantium fork)

### EIPs: Standards & Privacy Applications
- **[EIP-1922: zk-SNARK Verifier Standard](https://eips.ethereum.org/EIPS/eip-1922)** - Standardized interface for zkSNARK verifiers (Draft/Stagnant)
- **[EIP-7503: Zero-Knowledge Wormholes](https://eips.ethereum.org/EIPS/eip-7503)** - Privacy solution for anonymous ETH burn/mint (Draft)

### Reference Implementation
- **[Go-Ethereum Precompiles Source](https://github.com/ethereum/go-ethereum/tree/master/core/vm/contracts.go)** - Canonical implementation of all precompiles in Geth
- **[Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf)** - Formal specification (Section 5 & Appendix E for precompiles)

---

**Evolution of ZK support in Ethereum:**
- **Byzantium (2017)**: EIP-196/197 enable on-chain zkSNARK verification
- **Istanbul (2019)**: EIP-1108 reduces costs to democratize usage
- **Dencun (2024)**: EIP-4844 revolutionizes zkRollup economics with blobs

EIP-197 is THE EIP to understand deeply - it's the cornerstone that enabled the entire ZK ecosystem on Ethereum.