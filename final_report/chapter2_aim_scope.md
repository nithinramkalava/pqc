# Chapter 2: Aim and Scope of the Present Investigation

## 2.1 Introduction

This chapter outlines the primary aims and scope of our investigation into post-quantum cryptography, specifically focusing on the implementation of NIST-standardized algorithms for web applications. As quantum computing continues to advance at a rapid pace, the need for quantum-resistant cryptographic solutions becomes increasingly urgent. The cryptographic community has responded to this challenge with various post-quantum cryptographic approaches, and NIST has recently completed its first round of standardization efforts, resulting in three approved algorithms: ML-KEM, ML-DSA, and SLH-DSA.

Our project addresses the critical gap between theoretical cryptographic research and practical implementation needs in the context of web applications. By focusing on JavaScript implementations, we aim to provide tools that can be directly integrated into the web ecosystem, which forms the backbone of modern digital infrastructure.

## 2.2 Aim of Present Investigation

The primary aim of this investigation is to develop a high-performance, secure, and developer-friendly JavaScript implementation of NIST's standardized post-quantum cryptographic algorithms. Specifically, we aim to:

1. **Create a comprehensive JavaScript library** that implements ML-KEM (based on CRYSTALS-Kyber), ML-DSA (based on CRYSTALS-Dilithium), and SLH-DSA (based on SPHINCS+) according to their respective FIPS standards.

2. **Optimize the implementation for performance** in web environments, ensuring that the cryptographic operations can be performed efficiently enough for practical use in interactive web applications.

3. **Ensure compliance with NIST standards** by closely following the specifications in FIPS 203, FIPS 204, and FIPS 205, including parameter sets, encoding formats, and validation procedures.

4. **Provide a simple, intuitive API** that abstracts the complexity of the underlying cryptographic operations, making it accessible to web developers without specialized cryptographic knowledge.

5. **Document and benchmark the implementation** to facilitate adoption and enable informed decisions about which algorithms and parameter sets are suitable for different use cases.

6. **Package the implementation as an NPM module** to leverage the existing JavaScript ecosystem and provide a familiar distribution mechanism for web developers.

7. **Contribute to the broader transition to post-quantum cryptography** by providing a practical tool that can be used in real-world applications today, helping to prepare the web infrastructure for the quantum era.

## 2.3 Scope of Present Investigation

The scope of our investigation encompasses several aspects of post-quantum cryptography implementation for web applications:

### 2.3.1 Algorithms and Standards

Our investigation focuses specifically on the three algorithms standardized by NIST in their first round of post-quantum cryptography standards:

- **ML-KEM (FIPS 203)**: A module lattice-based key encapsulation mechanism derived from CRYSTALS-Kyber, used for establishing shared secret keys.
- **ML-DSA (FIPS 204)**: A module lattice-based digital signature algorithm derived from CRYSTALS-Dilithium, used for authentication and data integrity.
- **SLH-DSA (FIPS 205)**: A stateless hash-based digital signature algorithm derived from SPHINCS+, providing an alternative approach to quantum-resistant signatures.

While other post-quantum approaches exist (such as code-based, multivariate, and isogeny-based cryptography), our investigation is limited to these three standardized algorithms to provide a focused, production-ready implementation that aligns with regulatory requirements.

### 2.3.2 Implementation Platform

Our implementation targets JavaScript environments, specifically:

- Modern web browsers supporting ECMAScript 2015 (ES6) and above
- Node.js environments for server-side applications
- WebView implementations in mobile applications

We do not address implementations for other programming languages or platforms, although our design principles and optimization techniques may be applicable to implementations in other contexts.

### 2.3.3 Security Considerations

Our investigation includes security considerations specific to JavaScript implementations, such as:

- Constant-time operations to prevent timing attacks
- Secure generation and management of cryptographic material
- Protection against side-channel attacks in browser environments
- Validation of inputs and outputs to prevent incorrect usage

We do not claim to address all possible security concerns, particularly those that may emerge in the future as quantum computing and cryptanalysis advance.

### 2.3.4 Performance Optimization

Our investigation includes performance optimization for:

- Key generation operations
- Encapsulation and decapsulation (for ML-KEM)
- Signing and verification operations (for ML-DSA and SLH-DSA)
- Memory usage considerations in browser environments

## 2.4 Existing System

The current landscape of cryptographic implementations for web applications primarily relies on traditional, quantum-vulnerable algorithms. These existing systems can be categorized as follows:

### 2.4.1 Browser-Native Cryptography

Modern web browsers provide the Web Cryptography API, which offers implementations of various cryptographic primitives, including:

- RSA for key exchange and digital signatures
- ECDSA and ECDH using elliptic curves like P-256
- AES for symmetric encryption
- SHA-2 and SHA-3 for hashing

These browser-native implementations offer good performance and security against classical attacks but are fundamentally vulnerable to quantum attacks using Shor's algorithm.

### 2.4.2 JavaScript Cryptography Libraries

Several JavaScript libraries provide cryptographic functionality for web applications, including:

- **Forge**: A pure JavaScript implementation of various cryptographic algorithms
- **SJCL (Stanford JavaScript Crypto Library)**: A secure, powerful, fast, small, and easy-to-use library
- **crypto-js**: A collection of cryptographic algorithms implemented in JavaScript
- **TweetNaCl.js**: A port of the TweetNaCl library to JavaScript

While these libraries provide excellent implementations of classical cryptographic algorithms, they generally lack support for post-quantum algorithms, especially the recently standardized NIST algorithms.

### 2.4.3 Experimental Post-Quantum Implementations

There have been some experimental implementations of post-quantum algorithms in JavaScript, including:

- **liboqs-javascript**: JavaScript bindings for the Open Quantum Safe (OQS) library
- **CRYSTALS-Kyber.js**: Individual implementations of specific algorithms
- **pqcrypto.js**: A collection of various post-quantum algorithms

However, these implementations often lack completeness, are not optimized for performance, do not follow the finalized NIST standards, or require complex setup procedures that hinder adoption.

## 2.5 Proposed System

Our proposed system, 'pqc', is a comprehensive JavaScript implementation of NIST's standardized post-quantum cryptographic algorithms, designed specifically for web applications. The key components of our proposed system include:

### 2.5.1 Core Cryptographic Modules

- **ML-KEM Module**: Implements FIPS 203 with all parameter sets (ML-KEM-512, ML-KEM-768, ML-KEM-1024) for key encapsulation.
- **ML-DSA Module**: Implements FIPS 204 with all parameter sets (ML-DSA-44, ML-DSA-65, ML-DSA-87) for digital signatures.
- **SLH-DSA Module**: Implements FIPS 205 with both SHA-2 and SHAKE variants for hash-based signatures.

### 2.5.2 API Design

- **Simple, Function-Based API**: Provides intuitive functions for key generation, encapsulation/decapsulation, and signing/verification.
- **Parameter Set Selection**: Allows developers to choose appropriate security levels based on their requirements.
- **Consistent Interface**: Maintains a consistent interface across all algorithms to simplify adoption.

### 2.5.3 Performance Optimizations

- **Efficient Polynomial Arithmetic**: Optimized implementation of Number-Theoretic Transform (NTT) for lattice-based operations.
- **Memory Management**: Careful handling of memory to prevent excessive allocation and garbage collection.
- **Vectorized Operations**: Utilization of JavaScript typed arrays for efficient numeric operations.
- **Precomputation**: Strategic use of precomputation to accelerate repetitive operations.

### 2.5.4 Security Features

- **Constant-Time Operations**: Implementation of critical operations in constant time to prevent timing attacks.
- **Secure Random Number Generation**: Proper use of browser and Node.js secure random number generators.
- **Input Validation**: Comprehensive validation of inputs to prevent misuse and potential vulnerabilities.

### 2.5.5 Documentation and Examples

- **Comprehensive API Documentation**: Detailed documentation of all functions, parameters, and return values.
- **Usage Examples**: Ready-to-use examples for common scenarios such as key exchange and document signing.
- **Security Guidance**: Guidelines for secure usage of the library in different contexts.

## 2.6 Advantages of Proposed System

The proposed 'pqc' system offers several advantages over existing cryptographic implementations for web applications:

### 2.6.1 Quantum Resistance

The primary advantage of our system is resistance to quantum attacks. Unlike traditional cryptographic implementations, our algorithms are designed to withstand attacks using quantum computers, protecting sensitive information from both current and future threats.

### 2.6.2 Standards Compliance

By strictly adhering to NIST's FIPS standards, our implementation provides assurance of correctness and interoperability. This compliance is crucial for organizations subject to regulatory requirements and for future compatibility with other systems implementing the same standards.

### 2.6.3 Performance Optimization

Our implementation is specifically optimized for JavaScript environments, ensuring that cryptographic operations can be performed efficiently in web browsers. This optimization makes post-quantum cryptography practical for interactive web applications where performance is critical.

### 2.6.4 Ease of Integration

The NPM packaging system and simple API design allow for straightforward integration into existing web applications with minimal changes to application code. This ease of integration reduces the barrier to adoption of post-quantum cryptography.

### 2.6.5 Flexibility and Forward Compatibility

The modular design of our system allows for easy updates as standards evolve and new parameter sets are defined. This flexibility ensures that applications using our library can adapt to changing security requirements without major code changes.

### 2.6.6 Educational Value

Beyond its practical utility, our implementation serves as an educational resource for developers interested in understanding post-quantum cryptography. The clear code structure and comprehensive documentation provide insights into the algorithms and their implementation considerations.
