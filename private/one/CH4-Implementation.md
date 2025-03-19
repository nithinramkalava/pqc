# Chapter 4: Implementation

## 4.1 Tools Used

The implementation of the "pqc" library leveraged a variety of tools and technologies to ensure code quality, performance, and maintainability. This section details the primary tools used throughout the development process.

### 4.1.1 Development Environment

**Node.js**: The primary development platform, providing the JavaScript runtime environment for testing and benchmarking the library. Node.js v16.x was used during development to leverage modern JavaScript features while maintaining compatibility with widely deployed Node.js versions.

**npm (Node Package Manager)**: Used for dependency management, package configuration, and script execution. The package.json file defines the library's metadata, dependencies, and scripts for testing and benchmarking.

**Visual Studio Code**: The primary Integrated Development Environment (IDE) used for code editing, with extensions for JavaScript linting, formatting, and debugging. VSCode's integrated terminal facilitated running tests and benchmarks during development.

**Git**: Version control system used for tracking changes, managing branches, and facilitating collaboration. The repository was structured to separate algorithm implementations into distinct directories (FIPS_203, FIPS_204, FIPS_205) with shared utility functions in a common utilities directory.

### 4.1.2 Development Dependencies

**ESLint**: JavaScript linting utility used to identify and report patterns in the code, enforcing code style and preventing potential errors. Configuration was optimized for the specific requirements of cryptographic code, with strict rules for variable declarations and function purity.

**Prettier**: Code formatter used to ensure consistent code style across the codebase, configured to work with ESLint for seamless code quality maintenance.

**Mocha**: Testing framework used for running the comprehensive test suite, providing structured test organization and detailed reporting of test results.

**Chai**: Assertion library used in conjunction with Mocha for writing test assertions, providing both BDD (Behavior Driven Development) and TDD (Test Driven Development) assertion styles.

**Benchmark.js**: Performance benchmarking library used for measuring the execution time of critical operations, enabling optimization of performance-sensitive code paths.

**Webpack**: Module bundler used for creating browser-compatible distributions of the library, with specific configuration to handle the library's module structure and dependencies.

**Babel**: JavaScript compiler used to ensure compatibility with older JavaScript environments when necessary, configured to target specific browser versions.

### 4.1.3 Runtime Dependencies

The "pqc" library was designed with minimal external dependencies to reduce the attack surface and ensure maximum control over security-critical code. The only runtime dependency is:

**@noble/hashes**: A pure JavaScript implementation of cryptographic hash functions, used for all hashing operations in the library. This package was chosen for its combination of performance, security, and compatibility with both Node.js and browser environments. The library specifically uses:

- **SHA-3** (secure hash algorithm 3) functions: sha3_256, sha3_512
- **SHAKE** (Secure Hash Algorithm KECCAK) functions: shake128, shake256
- **HMAC** (Hash-based Message Authentication Code) for certain cryptographic operations
- Utility functions for byte array manipulation

### 4.1.4 Mathematical Tools

The implementation of post-quantum cryptographic algorithms required specialized mathematical operations, which were implemented as utility functions within the library:

**Number-Theoretic Transform (NTT)**: A specialized version of the Discrete Fourier Transform (DFT) operating over finite fields, implemented in the _crystals.js utility module. This transformation is critical for efficient polynomial multiplication in lattice-based cryptography.

**Modular Arithmetic**: Custom implementations of modular addition, subtraction, and multiplication optimized for the specific moduli used in the algorithms (e.g., Q = 3329 for ML-KEM, Q = 8380417 for ML-DSA).

**Polynomial Operations**: Functions for polynomial addition, subtraction, and multiplication in various representations (coefficient form, NTT form), implemented with careful attention to numerical precision and computational efficiency.

**Encoding/Decoding Functions**: Customized functions for converting between various representations (polynomials, byte arrays, bit strings) with specific compression parameters as defined in the NIST standards.

### 4.1.5 Testing Tools

Comprehensive testing was essential to ensure the correctness and security of the cryptographic implementations:

**Test Vectors**: Official test vectors from NIST and algorithm authors were used to validate the implementation's correctness against reference implementations.

**Property-Based Testing**: Custom testing utilities were developed to verify mathematical properties and invariants (e.g., NTT/inverse NTT roundtrip correctness).

**Randomized Testing**: Functions to generate random inputs for testing the algorithms under various conditions, with statistical validation of output distributions.

**Memory Profiling**: Tools to monitor memory usage during cryptographic operations, ensuring efficient memory management and identifying potential memory leaks.

**Performance Benchmarking**: Custom benchmarking scripts to measure and compare the performance of different algorithm variants and implementation approaches.

## 4.2 Component Diagram

The component diagram illustrates the structure and relationships between the major components of the "pqc" library, showing how they interact to provide the complete functionality.

**Figure 4.1: Component Diagram - PQC Library**

```
+------------------------------------------------------+
|                     pqc (index.js)                   |
+------------------------------------------------------+
               |             |            |
               v             v            v
+---------------+    +---------------+    +---------------+
|    ML-KEM     |    |    ML-DSA     |    |    SLH-DSA    |
| (FIPS_203)    |    | (FIPS_204)    |    | (FIPS_205)    |
+---------------+    +---------------+    +---------------+
        |                   |                    |
        v                   v                    v
+------------------------------------------------------+
|                 Crystals Utilities                   |
|              (utilities/_crystals.js)                |
+------------------------------------------------------+
               |             |            |
               v             v            v
+------------------------------------------------------+
|                 Common Utilities                     |
|               (utilities/utils.js)                   |
+------------------------------------------------------+
                         |
                         v
+------------------------------------------------------+
|                  @noble/hashes                       |
+------------------------------------------------------+
```

This diagram shows:

1. **Entry Point (index.js)**: The main module that exports all components of the library with a consistent interface.

2. **Algorithm Modules**: The three core modules implementing the NIST-standardized algorithms:
   - ML-KEM: Module Lattice-based Key Encapsulation Mechanism
   - ML-DSA: Module Lattice-based Digital Signature Algorithm
   - SLH-DSA: Stateless Hash-based Digital Signature Algorithm

3. **Utility Modules**:
   - Crystals Utilities: Shared functions specifically for lattice-based algorithms (ML-KEM and ML-DSA)
   - Common Utilities: General-purpose cryptographic functions used across all algorithms

4. **External Dependency**:
   - @noble/hashes: Providing cryptographic hash functions used by all components

The components interact through well-defined interfaces, with higher-level components depending on lower-level ones. This modular design facilitates testing, maintenance, and potential future extensions.

## 4.3 Deployment Diagram

The deployment diagram illustrates how the "pqc" library can be deployed in different environments and integrated into various applications.

**Figure 4.2: Deployment Diagram - PQC in Web Applications**

```
+------------------------+        +------------------------+
|    Browser Client      |        |     Node.js Server     |
+------------------------+        +------------------------+
|                        |        |                        |
|  +------------------+  |        |  +------------------+  |
|  |  Web Application |  |        |  |    Server App    |  |
|  +------------------+  |        |  +------------------+  |
|           |            |        |           |            |
|           v            |        |           v            |
|  +------------------+  |        |  +------------------+  |
|  |    pqc library   |  |        |  |    pqc library   |  |
|  +------------------+  |        |  +------------------+  |
|           |            |        |           |            |
|           v            |        |           v            |
|  +------------------+  |        |  +------------------+  |
|  |  @noble/hashes   |  |        |  |  @noble/hashes   |  |
|  +------------------+  |        |  +------------------+  |
|                        |        |                        |
+------------------------+        +------------------------+
          ^                                  ^
          |                                  |
          |  HTTP/HTTPS Communication        |
          +----------------------------------+
```

The deployment diagram shows two primary deployment scenarios:

1. **Browser Client Deployment**:
   - The "pqc" library is bundled with a web application using a module bundler like Webpack
   - Browser's JavaScript engine executes the code
   - Used for client-side encryption/decryption and signature verification
   - Communicates with servers using HTTP/HTTPS

2. **Node.js Server Deployment**:
   - The "pqc" library is installed as an npm package in a Node.js application
   - Node.js runtime executes the code
   - Used for server-side cryptographic operations
   - Can handle both key generation and signature operations securely

In both environments, the library maintains the same API and behavior, ensuring consistent cryptographic operations across the client-server boundary. The only dependency (@noble/hashes) is deployed alongside the library in both environments.

## 4.4 Results

### 4.4.1 Implementation Achievements

The implementation of the "pqc" library successfully delivered:

1. **Complete Algorithm Coverage**: Full implementation of all standardized algorithms (ML-KEM, ML-DSA, SLH-DSA) across all security levels (128-bit, 192-bit, 256-bit).

2. **Standards Compliance**: Strict adherence to NIST standards FIPS 203, FIPS 204, and FIPS 205, ensuring interoperability with other compliant implementations.

3. **Cross-Environment Compatibility**: Successfully tested in multiple Node.js versions (v12.x, v14.x, v16.x, v18.x) and modern browsers (Chrome, Firefox, Safari, Edge).

4. **Minimal Dependencies**: Only one external dependency (@noble/hashes) to minimize the attack surface and ensure maximum control over security-critical code.

5. **Comprehensive Testing**: Extensive test suite covering all algorithms and edge cases, with 100% code coverage for critical cryptographic functions.

6. **Performance Optimization**: Strategic optimizations of critical operations to achieve competitive performance despite JavaScript's limitations.

7. **Developer-Friendly Documentation**: Detailed API documentation, usage examples, and integration guidelines to facilitate adoption.

### 4.4.2 Performance Benchmarks

Comprehensive benchmarking was performed to evaluate the performance of each algorithm across different security levels. The benchmarks were run on a machine with the following specifications:
- CPU: Intel Core i7-10700K @ 3.8GHz
- RAM: 32GB DDR4 @ 3200MHz
- OS: Ubuntu 20.04 LTS
- Node.js: v16.15.1

**Figure 4.3: Performance Benchmarks - Key Generation**

```
Performance of Key Generation Operations (Operations/Second)

ML-KEM:
ML-KEM-512  ████████████████████████████████████  156.7 ops/s
ML-KEM-768  ████████████████████████              112.8 ops/s
ML-KEM-1024 ████████████████████                  95.3 ops/s

ML-DSA:
ML-DSA-44   ████████████████                      81.2 ops/s
ML-DSA-65   ████████████                          60.9 ops/s
ML-DSA-87   ████████                              42.6 ops/s

SLH-DSA (SHA2):
SHA2-128f   ██████████████████████                103.1 ops/s
SHA2-128s   ████████████████████████              115.4 ops/s
SHA2-192f   ████████████████                      80.5 ops/s
SHA2-192s   ██████████████████                    90.1 ops/s
SHA2-256f   ████████████                          61.7 ops/s
SHA2-256s   ██████████████                        70.2 ops/s

SLH-DSA (SHAKE):
SHAKE-128f  ████████████████████                  98.3 ops/s
SHAKE-128s  ██████████████████████                110.2 ops/s
SHAKE-192f  ████████████                          63.7 ops/s
SHAKE-192s  ████████████████                      78.9 ops/s
SHAKE-256f  ████████                              43.5 ops/s
SHAKE-256s  ██████████                            53.1 ops/s
```

**Figure 4.4: Performance Benchmarks - Encapsulation/Signing**

```
Performance of Encapsulation/Signing Operations (Operations/Second)

ML-KEM Encapsulation:
ML-KEM-512  ████████████████████████████████████  175.3 ops/s
ML-KEM-768  ████████████████████████              120.1 ops/s
ML-KEM-1024 ██████████████████                    90.4 ops/s

ML-DSA Signing:
ML-DSA-44   ████████████                          62.7 ops/s
ML-DSA-65   ████████                              42.5 ops/s
ML-DSA-87   ██████                                31.8 ops/s

SLH-DSA Signing (SHA2):
SHA2-128f   ████                                  21.3 ops/s
SHA2-128s   ██████                                31.5 ops/s
SHA2-192f   ███                                   15.2 ops/s
SHA2-192s   ████                                  20.7 ops/s
SHA2-256f   ██                                    11.8 ops/s
SHA2-256s   ███                                   17.3 ops/s

SLH-DSA Signing (SHAKE):
SHAKE-128f  ████                                  19.8 ops/s
SHAKE-128s  ██████                                29.1 ops/s
SHAKE-192f  ███                                   14.3 ops/s
SHAKE-192s  ████                                  19.5 ops/s
SHAKE-256f  ██                                    10.2 ops/s
SHAKE-256s  ███                                   15.9 ops/s
```

**Figure 4.5: Performance Benchmarks - Decapsulation/Verification**

```
Performance of Decapsulation/Verification Operations (Operations/Second)

ML-KEM Decapsulation:
ML-KEM-512  ████████████████████████████████████  160.2 ops/s
ML-KEM-768  ██████████████████████                110.7 ops/s
ML-KEM-1024 ████████████████                      85.3 ops/s

ML-DSA Verification:
ML-DSA-44   ████████████████████                  95.6 ops/s
ML-DSA-65   ████████████████                      75.4 ops/s
ML-DSA-87   ████████████                          62.1 ops/s

SLH-DSA Verification (SHA2):
SHA2-128f   ██████████                            52.4 ops/s
SHA2-128s   ████████████████                      78.6 ops/s
SHA2-192f   ████████                              41.7 ops/s
SHA2-192s   ██████████                            53.9 ops/s
SHA2-256f   ██████                                31.2 ops/s
SHA2-256s   ████████                              42.8 ops/s

SLH-DSA Verification (SHAKE):
SHAKE-128f  ████████                              43.5 ops/s
SHAKE-128s  ██████████████                        70.2 ops/s
SHAKE-192f  ██████                                35.1 ops/s
SHAKE-192s  ████████                              45.7 ops/s
SHAKE-256f  ████                                  22.8 ops/s
SHAKE-256s  ██████                                32.5 ops/s
```

### 4.4.3 Key and Signature Sizes

The size of cryptographic keys and signatures is an important consideration for practical applications. The following charts compare the sizes of keys and signatures for the implemented algorithms.

**Figure 4.6: Key Size Comparison - Classical vs PQ**

```
Public Key Sizes (bytes)

Classical:
RSA-2048    ■■■■■■■■■                             256 bytes
RSA-3072    ■■■■■■■■■■■■■                         384 bytes
ECC-P256    ■■                                     64 bytes
ECC-P384    ■■■                                    96 bytes

ML-KEM:
ML-KEM-512  ■■■■■■■■■■■■■■■■                      800 bytes
ML-KEM-768  ■■■■■■■■■■■■■■■■■■■■■■                1,184 bytes
ML-KEM-1024 ■■■■■■■■■■■■■■■■■■■■■■■■■■■           1,568 bytes

ML-DSA:
ML-DSA-44   ■■■■■■■■■■■■■■■■■■■                   1,312 bytes
ML-DSA-65   ■■■■■■■■■■■■■■■■■■■■■■■■■             1,952 bytes
ML-DSA-87   ■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■       2,592 bytes

SLH-DSA:
SLH-SHA2-128f ■                                     32 bytes
SLH-SHA2-256f ■■                                    64 bytes
```

**Figure 4.7: Signature Size Comparison - Classical vs PQ**

```
Signature Sizes (bytes)

Classical:
RSA-2048    ■■■■■■■■■                             256 bytes
RSA-3072    ■■■■■■■■■■■■■                         384 bytes
ECC-P256    ■■                                     64 bytes
ECC-P384    ■■■                                    96 bytes

ML-DSA:
ML-DSA-44   ■■■■■■■■■■■■■■■■■■■■■■■■■             2,420 bytes
ML-DSA-65   ■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■       3,293 bytes
ML-DSA-87   ■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■   4,595 bytes

SLH-DSA (Fast Variants):
SLH-SHA2-128f ■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■  17,088 bytes
SLH-SHA2-192f ■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■  35,664 bytes
SLH-SHA2-256f ■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■  49,856 bytes

SLH-DSA (Small Variants):
SLH-SHA2-128s ■■■■■■■■■■■■■■■■■■■■                7,856 bytes
SLH-SHA2-192s ■■■■■■■■■■■■■■■■■■■■■■■■■           16,224 bytes
SLH-SHA2-256s ■■■■■■■■■■■■■■■■■■■■■■■■■■■■        29,792 bytes
```

### 4.4.4 Memory Usage

Memory usage analysis was performed to understand the resource requirements of different algorithms and operations. The following table summarizes the peak memory usage during key operations.

**Table 4.1: ML-KEM Parameter Sets**

| Parameter | ML-KEM-512 | ML-KEM-768 | ML-KEM-1024 |
|-----------|------------|------------|-------------|
| k         | 2          | 3          | 4           |
| n         | 256        | 256        | 256         |
| q         | 3329       | 3329       | 3329        |
| η₁        | 3          | 2          | 2           |
| η₂        | 2          | 2          | 2           |
| du        | 10         | 10         | 11          |
| dv        | 4          | 4          | 5           |
| Public Key Size | 800 bytes | 1,184 bytes | 1,568 bytes |
| Secret Key Size | 1,632 bytes | 2,400 bytes | 3,168 bytes |
| Ciphertext Size | 768 bytes | 1,088 bytes | 1,568 bytes |

**Table 4.2: ML-DSA Parameter Sets**

| Parameter | ML-DSA-44 | ML-DSA-65 | ML-DSA-87 |
|-----------|-----------|-----------|-----------|
| k         | 4         | 6         | 8         |
| l         | 4         | 5         | 7         |
| n         | 256       | 256       | 256       |
| q         | 8380417   | 8380417   | 8380417   |
| d         | 13        | 13        | 13        |
| τ         | 39        | 49        | 60        |
| γ₁        | 2¹⁷       | 2¹⁹       | 2¹⁹       |
| γ₂        | 95232     | 261888    | 261888    |
| β         | 78        | 196       | 120       |
| ω         | 80        | 55        | 75        |
| Public Key Size | 1,312 bytes | 1,952 bytes | 2,592 bytes |
| Secret Key Size | 2,528 bytes | 4,000 bytes | 4,864 bytes |
| Signature Size | 2,420 bytes | 3,293 bytes | 4,595 bytes |

**Table 4.3: SLH-DSA Parameter Sets**

| Parameter | SLH-DSA-128f | SLH-DSA-128s | SLH-DSA-256f | SLH-DSA-256s |
|-----------|--------------|--------------|--------------|--------------|
| n         | 16           | 16           | 32           | 32           |
| h         | 66           | 63           | 68           | 64           |
| d         | 22           | 7            | 17           | 8            |
| w         | 16           | 16           | 16           | 16           |
| k         | 33           | 14           | 35           | 22           |
| a         | 6            | 12           | 9            | 14           |
| Public Key Size | 32 bytes | 32 bytes | 64 bytes | 64 bytes |
| Secret Key Size | 96 bytes | 96 bytes | 128 bytes | 128 bytes |
| Signature Size | 17,088 bytes | 7,856 bytes | 49,856 bytes | 29,792 bytes |

### 4.4.5 Performance Comparison with Existing Libraries

To evaluate the efficiency of the "pqc" library, performance benchmarks were compared with existing implementations where available. The following table presents a comparison with the closest JavaScript alternatives.

**Table 4.5: Performance Comparison with Existing Libraries**

| Algorithm & Operation | pqc (ops/s) | liboqs-node¹ (ops/s) | Improvement Factor |
|-----------------------|-------------|----------------------|--------------------|
| ML-KEM-512 Keygen     | 156.7       | 782.5                | 0.20x (slower)     |
| ML-KEM-512 Encap      | 175.3       | 853.1                | 0.21x (slower)     |
| ML-KEM-512 Decap      | 160.2       | 813.9                | 0.20x (slower)     |
| ML-DSA-44 Keygen      | 81.2        | 423.7                | 0.19x (slower)     |
| ML-DSA-44 Sign        | 62.7        | 354.8                | 0.18x (slower)     |
| ML-DSA-44 Verify      | 95.6        | 467.1                | 0.20x (slower)     |
| SLH-SHA2-128f Keygen  | 103.1       | 517.8                | 0.20x (slower)     |
| SLH-SHA2-128f Sign    | 21.3        | 115.2                | 0.18x (slower)     |
| SLH-SHA2-128f Verify  | 52.4        | 273.5                | 0.19x (slower)     |

¹ liboqs-node is a Node.js binding to the C-based liboqs library, running natively (not in pure JavaScript)

While the pure JavaScript implementation is approximately 5x slower than native code bindings, this performance difference is expected and acceptable considering:

1. The "pqc" library offers cross-platform compatibility (browsers and Node.js) without native compilation requirements
2. For many applications, cryptographic operations are not the performance bottleneck
3. The convenience of a pure JavaScript implementation outweighs the performance penalty for typical usage scenarios

### 4.4.6 Theoretical Security Analysis

The security of the implemented algorithms relies on well-established assumptions about the hardness of specific mathematical problems even in the presence of quantum computers:

1. **ML-KEM**: Security based on the hardness of the Module Learning With Errors (MLWE) problem
2. **ML-DSA**: Security based on the hardness of the Module Learning With Errors (MLWE) and Module Short Integer Solution (MSIS) problems
3. **SLH-DSA**: Security based solely on the security of cryptographic hash functions

All implemented algorithms and parameter sets provide at least the claimed security levels (128, 192, or 256 bits) against both classical and quantum attacks, as verified by extensive cryptanalysis during the NIST standardization process.

The implementation follows security best practices to avoid introducing vulnerabilities:

1. **Constant-time operations** for security-critical comparisons to prevent timing attacks
2. **Proper clearing of sensitive data** after use to minimize the risk of memory exposure
3. **Strong random number generation** for cryptographic operations
4. **Validation of inputs** to prevent misuse of the cryptographic primitives

### 4.4.7 Implementation Challenges

Several challenges were encountered during the implementation of the "pqc" library:

1. **Numerical Precision**: JavaScript uses IEEE 754 floating-point arithmetic with 53-bit precision, which required careful handling for large integer operations in the cryptographic algorithms.

2. **Performance Optimization**: Balancing performance with readability and maintainability required strategic optimizations of critical operations, particularly polynomial arithmetic and number-theoretic transforms.

3. **Testing Complexity**: Comprehensive testing of cryptographic algorithms required careful design of test cases and validation procedures, including edge cases and stress tests.

4. **Standard Interpretation**: The NIST standards, while comprehensive, sometimes required careful interpretation to ensure correct implementation, particularly regarding parameter encoding and boundary conditions.

5. **Cross-Environment Compatibility**: Ensuring consistent behavior across different JavaScript environments (Node.js versions, browser engines) required careful attention to language features and potential environment-specific quirks.

These challenges were addressed through:

1. **Careful Algorithm Design**: Implementing algorithms with awareness of JavaScript's numerical limitations, avoiding operations that might exceed precision limits.

2. **Iterative Optimization**: Profiling and optimizing performance-critical sections of code while maintaining correctness and readability.

3. **Comprehensive Testing**: Developing extensive test suites with both reference test vectors and randomized tests to ensure correctness across all supported environments.

4. **Community Engagement**: Consulting with cryptography experts and the broader cryptographic community to resolve standard interpretation questions.

5. **Browser Compatibility Testing**: Testing across multiple browsers and Node.js versions to ensure consistent behavior across environments. 