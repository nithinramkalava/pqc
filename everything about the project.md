# PQC: Post-Quantum Cryptography Library

## Overview
PQC is a JavaScript implementation of NIST's Post-Quantum Cryptography standards (FIPS 203, 204, and 205). This package provides quantum-resistant cryptographic algorithms that secure against attacks from quantum computers, which could potentially break classical cryptography like RSA and ECC.

## Core Algorithms

### ML-KEM (FIPS 203, formerly CRYSTALS-Kyber)
Module Lattice-based Key Encapsulation Mechanism for secure key exchange.

| Variant | Security Level | Parameters | Recommended Usage |
|---------|---------------|------------|------------------|
| ml_kem512 | 128-bit | K=2, ETA1=3, ETA2=2 | General use until 2030 |
| ml_kem768 | 192-bit | K=3, ETA1=2, ETA2=2 | High-security applications |
| ml_kem1024 | 256-bit | K=4, ETA1=2, ETA2=2 | Long-term security (after 2030) |

**Mathematical Foundation**: Based on the Module Learning with Errors (MLWE) problem, which remains hard even for quantum computers.

**Internal Operations**:
- NTT (Number Theoretic Transform) for polynomial multiplication
- Polynomial sampling with noise from centered binomial distribution
- Key derivation using SHA3 (SHAKE)

### ML-DSA (FIPS 204, formerly CRYSTALS-Dilithium)
Module Lattice-based Digital Signature Algorithm for message authentication.

| Variant | Security Level | Parameters | Size Characteristics |
|---------|---------------|------------|---------------------|
| ml_dsa44 | 128-bit | K=4, L=4, GAMMA1=2^17, ETA=2 | Balanced |
| ml_dsa65 | 192-bit | K=6, L=5, GAMMA1=2^19, ETA=4 | Larger signatures, faster verification |
| ml_dsa87 | 256-bit | K=8, L=7, GAMMA1=2^19, ETA=2 | Post-2030 security |

**Mathematical Foundation**: Based on the hardness of finding short vectors in lattices.

**Key Functions**:
- SampleInBall: Commits to randomness
- HighBits/LowBits: Decomposition for creating and verifying hints
- MakeHint/UseHint: For signature verification

### SLH-DSA (FIPS 205, formerly SPHINCS+)
Stateless Hash-based Digital Signature Algorithm based on hash function security.

| Variant Options | Hash Function | Size/Speed Tradeoff | Security Level |
|----------------|--------------|---------------------|---------------|
| slh_dsa_sha2_* | SHA2 | */f = Fast, */s = Small | 128/192/256-bit |
| slh_dsa_shake_* | SHAKE | */f = Fast, */s = Small | 128/192/256-bit |

**Unique Properties**:
- Based solely on hash function security (minimal assumptions)
- Stateless (no need to track signing state)
- Uses combination of WOTS (Winternitz One-Time Signatures) and FORS (Forest of Random Subsets)

## Implementation Details

### Security Features
- Constant-time operations to prevent timing attacks
- Proper clearing of sensitive data (cleanBytes utility)
- Compliant with NIST standardized parameters

### Performance Characteristics
- ML-KEM: Most efficient for key exchange, smallest ciphertexts
- ML-DSA: Balanced performance with reasonable signature size
- SLH-DSA: Larger signatures but based on conservative security assumptions

### Dependencies
- @noble/hashes (v1.7.1): For cryptographic hash functions

## Usage Patterns

### KEM Pattern
```javascript
// Key generation
const keys = ml_kem.ml_kem768.keygen();

// Encapsulation (by sender)
const { cipherText, sharedSecret } = ml_kem.ml_kem768.encapsulate(keys.publicKey);

// Decapsulation (by receiver)
const recoveredSecret = ml_kem.ml_kem768.decapsulate(cipherText, keys.secretKey);
```

### Signature Pattern
```javascript
// Key generation
const keys = ml_dsa.ml_dsa65.keygen();

// Signing
const signature = ml_dsa.ml_dsa65.sign(keys.secretKey, message);

// Verification
const isValid = ml_dsa.ml_dsa65.verify(keys.publicKey, message, signature);
```

## Security Considerations
- ML-KEM/ML-DSA: Some concerns exist regarding side-channel attacks
- No algorithm should be used with static keys for long periods
- Security degrades if randomness is poor or compromised
- SLH-DSA offers the most conservative security but with larger signatures

## Future Extensions
- Integration with Web Crypto API
- WebAssembly implementations for better performance
- Hardware acceleration support
- Additional test vectors and validation

## Internal Architecture
The library is organized into modules by FIPS standard:
- FIPS_203: ML-KEM implementation
- FIPS_204: ML-DSA implementation
- FIPS_205: SLH-DSA implementation
- utilities: Common cryptographic and helper functions

## Utilities
- UTF-8 conversion
- Byte manipulation functions
- Random number generation
- Constant-time comparison operations

## Testing and Benchmarking
The package includes comprehensive test suites and benchmarking tools to verify correctness and measure performance across all implemented algorithms. 