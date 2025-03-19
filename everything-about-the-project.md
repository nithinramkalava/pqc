# PQC: A JavaScript Implementation of NIST-Standardized Post-Quantum Cryptographic Algorithms

This document serves as the central index for the comprehensive research project on the implementation of NIST-standardized post-quantum cryptographic algorithms in JavaScript.

## Document Structure

The research project is organized into the following documents:

1. [Table of Contents](TOC.md)
2. [Front Matter and Abstract](Front-Matter-Abstract.md)
3. [Chapter 1: Introduction](CH1-Introduction.md)
4. [Chapter 2: Aim and Scope](CH2-Aim-and-Scope.md)
5. [Chapter 3: Concepts and Methods](CH3-Concepts-and-Methods.md)
6. [Chapter 4: Implementation](CH4-Implementation.md)
7. [Chapter 5: Testing](CH5-Testing.md)
8. [Chapter 6: Conclusion, Summary, and Bibliography](CH6-Conclusion-Summary-Bibliography.md)

## Project Overview

The "pqc" library implements three NIST-standardized post-quantum cryptographic algorithms:

1. **ML-KEM** (Module Lattice-based Key Encapsulation Mechanism, formerly Kyber)
   - A lattice-based key encapsulation mechanism
   - Implemented at security levels 2, 3, and 5 (NIST Levels 1, 3, and 5)
   - Used for secure key exchange that is resistant to quantum attacks

2. **ML-DSA** (Module Lattice-based Digital Signature Algorithm, formerly Dilithium)
   - A lattice-based digital signature algorithm
   - Implemented at security levels 2, 3, and 5 (NIST Levels 2, 3, and 5)
   - Used for creating quantum-resistant digital signatures

3. **SLH-DSA** (Stateless Hash-based Digital Signature Algorithm, formerly SPHINCS+)
   - A hash-based digital signature algorithm
   - Implemented with SHA-256 and SHAKE-256 variants
   - Provides conservative security based solely on hash function properties

## Key Features

- **Standards Compliance**: Full implementation of FIPS 203, FIPS 204, and FIPS 205 specifications
- **Cross-Environment Compatibility**: Works in both Node.js and browser environments
- **Comprehensive Security Levels**: Implements all standardized security levels
- **Developer-Friendly API**: Consistent API design across algorithms
- **Security Focus**: Implements constant-time operations where possible and careful memory management
- **Minimal Dependencies**: Relies only on @noble/hashes for cryptographic primitives
- **Extensive Testing**: Comprehensive test suite ensuring correctness and performance

## Implementation Approach

The library uses a modular architecture with:

- Core algorithm implementations following NIST specifications
- Utility functions for common mathematical operations
- Wrappers providing consistent API interfaces
- Browser-specific adaptations for cross-environment compatibility

## Performance Characteristics

The JavaScript implementation achieves reasonable performance for practical use:

- **ML-KEM**: Key generation, encapsulation, and decapsulation operations complete in milliseconds
- **ML-DSA**: Signature generation takes milliseconds to seconds depending on security level
- **SLH-DSA**: Most resource-intensive algorithm, with operations taking seconds to complete

While native code implementations (C, Rust) are faster, the JavaScript implementation provides acceptable performance for most web application scenarios.

## Security Considerations

The implementation addresses several security considerations:

- Constant-time operations where possible within JavaScript constraints
- Secure memory management practices
- Resistance to side-channel attacks
- Proper randomness generation

## Resources

- [GitHub Repository](https://github.com/nithinramkalava/pqc)
- [NPM Package](https://www.npmjs.com/package/pqc)
- [NIST Standards](https://csrc.nist.gov/projects/post-quantum-cryptography/selected-algorithms-2022)

## Usage Examples

Basic usage examples for each algorithm:

```javascript
// ML-KEM (Key Encapsulation)
import { MLKEM } from 'pqc';

// Generate keypair
const keyPair = MLKEM.keyGen(MLKEM.securityLevels.L3);
const { publicKey, privateKey } = keyPair;

// Encapsulate a shared secret
const { ciphertext, sharedSecret } = MLKEM.encaps(publicKey);

// Decapsulate to retrieve the same shared secret
const decapsulatedSecret = MLKEM.decaps(privateKey, ciphertext);
// decapsulatedSecret equals sharedSecret

// ML-DSA (Digital Signatures)
import { MLDSA } from 'pqc';

// Generate keypair
const keyPair = MLDSA.keyGen(MLDSA.securityLevels.L3);
const { publicKey, privateKey } = keyPair;

// Sign a message
const message = new Uint8Array([1, 2, 3, 4, 5]);
const signature = MLDSA.sign(privateKey, message);

// Verify the signature
const isValid = MLDSA.verify(publicKey, message, signature);
// isValid equals true

// SLH-DSA (Hash-based Signatures)
import { SLHDSA } from 'pqc';

// Generate keypair
const keyPair = SLHDSA.keyGen(SLHDSA.parameterSets.SHA256_128F);
const { publicKey, privateKey } = keyPair;

// Sign a message
const message = new Uint8Array([1, 2, 3, 4, 5]);
const signature = SLHDSA.sign(privateKey, message);

// Verify the signature
const isValid = SLHDSA.verify(publicKey, message, signature);
// isValid equals true
```

This comprehensive research project thoroughly documents the design, implementation, testing, and evaluation of the "pqc" JavaScript library for post-quantum cryptography. 