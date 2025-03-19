# Chapter 3: Concepts & Methods

## 3.1 Problem Description

The central problem addressed by this research is the development of a comprehensive, efficient, and secure JavaScript implementation of NIST-standardized post-quantum cryptographic algorithms. This challenge can be broken down into several specific sub-problems:

1. **Mathematical Complexity**: Post-quantum cryptographic algorithms rely on sophisticated mathematical structures and operations, such as lattice-based operations, number-theoretic transforms, and specialized cryptographic hash functions. Implementing these complex mathematical operations correctly and efficiently in JavaScript presents significant challenges.

2. **Performance Constraints**: JavaScript, particularly in browser environments, faces performance limitations compared to lower-level languages like C or C++. Post-quantum cryptographic operations tend to be computationally intensive, requiring careful optimization to achieve acceptable performance.

3. **API Design Challenges**: Creating intuitive, consistent APIs across diverse cryptographic primitives requires balancing usability with security considerations. The API must be accessible to developers without specialized cryptographic knowledge while preventing misuse that could compromise security.

4. **Cross-Environment Compatibility**: The implementation must function correctly across various JavaScript environments, including modern browsers and different versions of Node.js, each with its own quirks and limitations.

5. **Security Considerations**: Cryptographic implementations must address security concerns beyond algorithmic security, including protection against side-channel attacks, proper management of sensitive data, and secure random number generation.

6. **Testing and Validation**: Ensuring the correctness and security of a cryptographic implementation requires comprehensive testing methodologies, including testing against established test vectors and validation of security properties.

## 3.2 Proposed Solution

The proposed solution is the "pqc" library, a pure JavaScript implementation of NIST's standardized post-quantum cryptographic algorithms. The library offers:

1. **Complete Implementation**: Full coverage of ML-KEM, ML-DSA, and SLH-DSA algorithms across all standardized security levels and variants.

2. **Mathematical Correctness**: Precise implementation of complex mathematical operations with careful validation against test vectors and specifications.

3. **Optimized Performance**: Strategic optimizations of critical operations to achieve acceptable performance in JavaScript environments.

4. **Developer-Friendly API**: Consistent, intuitive API design across all algorithms, with clear documentation and examples to guide proper usage.

5. **Security Features**: Implementation of security best practices, including constant-time operations, secure random number generation, and proper clearing of sensitive data.

6. **Comprehensive Testing**: Extensive test suites covering correctness, security properties, and performance characteristics.

The architectural design of the "pqc" library emphasizes modularity, with distinct modules for each algorithm and shared utility functions for common operations. This design facilitates independent testing, optimization, and evolution of each component while maintaining a consistent overall structure.

## 3.3 System Analysis Methods

### 3.3.1 Use Case Diagram

The use case diagrams illustrate the primary interactions between actors (users) and the "pqc" library for key encapsulation and digital signature operations.

**Figure 3.1: Use Case Diagram - Key Encapsulation Mechanism**

```
+-----------------+        +-------------------------------+
|                 |        |                               |
|   Alice (User)  |        |     ML-KEM Key Exchange       |
|                 |        |                               |
+-----------------+        +-------------------------------+
        |                  |                               |
        +------------------+--> Generate Key Pair          |
        |                  |                               |
        |                  +-------------------------------+
        |                                   ^
        |                                   |
+-----------------+                         |
|                 |                         |
|   Bob (User)    +---------------------------> Encapsulate Shared Secret
|                 |                         |
+-----------------+        +-------------------------------+
        |                  |                               |
        |                  |      Alice (User)             |
        |                  |                               |
        |                  +-------------------------------+
        |                                   ^
        +----------------------------------+---> Decapsulate Shared Secret
```

This use case diagram shows the key encapsulation process:
1. Alice generates a key pair (public and secret keys)
2. Bob uses Alice's public key to encapsulate a shared secret, producing a ciphertext
3. Alice uses her secret key and the ciphertext to decapsulate and recover the shared secret

**Figure 3.2: Use Case Diagram - Digital Signature Algorithm**

```
+-----------------+        +-------------------------------+
|                 |        |                               |
|   Signer        |        |       Digital Signature       |
|                 |        |                               |
+-----------------+        +-------------------------------+
        |                  |                               |
        +------------------+--> Generate Key Pair          |
        |                  |                               |
        +------------------+--> Sign Message               |
        |                  |                               |
        |                  +-------------------------------+
        |                                   ^
        |                                   |
+-----------------+                         |
|                 |                         |
|   Verifier      +-------------------------+--> Verify Signature
|                 |                         |
+-----------------+        +-------------------------------+
```

This use case diagram shows the digital signature process:
1. The Signer generates a key pair (public and secret keys)
2. The Signer uses their secret key to sign a message, producing a signature
3. The Verifier uses the Signer's public key to verify the signature on the message

#### Key Use Cases

**UC1: Generate Key Pair**
- **Actor**: User (Alice/Signer)
- **Description**: User generates a public and secret key pair for either key encapsulation or digital signature purposes.
- **Preconditions**: None
- **Flow**:
  1. User selects algorithm and security level
  2. User calls key generation function
  3. System generates random seed or uses provided seed
  4. System executes algorithm-specific key generation process
  5. System returns public and secret key pair
- **Postconditions**: User has valid key pair for selected algorithm

**UC2: Encapsulate Shared Secret**
- **Actor**: User (Bob)
- **Description**: User encapsulates a shared secret using the recipient's public key.
- **Preconditions**: Recipient's (Alice's) public key is available
- **Flow**:
  1. User selects ML-KEM variant matching the public key
  2. User calls encapsulate function with recipient's public key
  3. System generates random message or uses provided message
  4. System computes ciphertext and shared secret
  5. System returns ciphertext and shared secret
- **Postconditions**: User has ciphertext to send to recipient and shared secret for later use

**UC3: Decapsulate Shared Secret**
- **Actor**: User (Alice)
- **Description**: User recovers shared secret from ciphertext using their secret key.
- **Preconditions**: User has valid secret key and received ciphertext
- **Flow**:
  1. User selects ML-KEM variant matching their key pair
  2. User calls decapsulate function with ciphertext and secret key
  3. System computes shared secret from ciphertext using secret key
  4. System returns shared secret
- **Postconditions**: User has recovered shared secret matching the sender's

**UC4: Sign Message**
- **Actor**: User (Signer)
- **Description**: User generates digital signature for a message using their secret key.
- **Preconditions**: User has valid secret key
- **Flow**:
  1. User selects ML-DSA or SLH-DSA variant
  2. User prepares message for signing
  3. User calls sign function with message and secret key
  4. System computes digital signature
  5. System returns signature
- **Postconditions**: User has signature to attach to the message

**UC5: Verify Signature**
- **Actor**: User (Verifier)
- **Description**: User verifies digital signature on a message using signer's public key.
- **Preconditions**: User has signer's public key, message, and signature
- **Flow**:
  1. User selects ML-DSA or SLH-DSA variant matching the signature
  2. User calls verify function with message, signature, and public key
  3. System verifies signature against message using public key
  4. System returns Boolean verification result
- **Postconditions**: User knows whether signature is valid

### 3.3.2 Activity Diagram

The activity diagrams illustrate the sequence of activities and decisions in key operations of the "pqc" library.

**Figure 3.3: Activity Diagram - ML-KEM Key Exchange Process**

```
+---------------------------+      +---------------------------+      +---------------------------+
|                           |      |                           |      |                           |
|       Alice (Init)        |      |          Bob             |      |         Alice (Final)     |
|                           |      |                           |      |                           |
+---------------------------+      +---------------------------+      +---------------------------+
           |                               |                                  |
           v                               |                                  |
+---------------------------+              |                                  |
| Generate random seed      |              |                                  |
+---------------------------+              |                                  |
           |                               |                                  |
           v                               |                                  |
+---------------------------+              |                                  |
| Hash seed to create       |              |                                  |
| expanded seed             |              |                                  |
+---------------------------+              |                                  |
           |                               |                                  |
           v                               |                                  |
+---------------------------+              |                                  |
| Sample secret polynomials |              |                                  |
| (s) from seed             |              |                                  |
+---------------------------+              |                                  |
           |                               |                                  |
           v                               |                                  |
+---------------------------+              |                                  |
| Sample error polynomials  |              |                                  |
| (e) from seed             |              |                                  |
+---------------------------+              |                                  |
           |                               |                                  |
           v                               |                                  |
+---------------------------+              |                                  |
| Apply NTT to s            |              |                                  |
+---------------------------+              |                                  |
           |                               |                                  |
           v                               |                                  |
+---------------------------+              |                                  |
| Compute public key t      |              |                                  |
| t = A·s + e               |              |                                  |
+---------------------------+              |                                  |
           |                               |                                  |
           v                               |                                  |
+---------------------------+              |                                  |
| Output keypair            |              |                                  |
| (t as public key,         |              |                                  |
|  s as secret key)         |              |                                  |
+---------------------------+              |                                  |
           |                               |                                  |
           |------------------------------>|                                  |
           |                               v                                  |
           |                     +---------------------------+                |
           |                     | Generate random message m |                |
           |                     +---------------------------+                |
           |                               |                                  |
           |                               v                                  |
           |                     +---------------------------+                |
           |                     | Hash m to derive randomness|               |
           |                     +---------------------------+                |
           |                               |                                  |
           |                               v                                  |
           |                     +---------------------------+                |
           |                     | Sample r polynomials      |                |
           |                     +---------------------------+                |
           |                               |                                  |
           |                               v                                  |
           |                     +---------------------------+                |
           |                     | Sample error polynomials  |                |
           |                     +---------------------------+                |
           |                               |                                  |
           |                               v                                  |
           |                     +---------------------------+                |
           |                     | Compute u = A·r + e1      |                |
           |                     +---------------------------+                |
           |                               |                                  |
           |                               v                                  |
           |                     +---------------------------+                |
           |                     | Compute v = t·r + e2 + m  |                |
           |                     +---------------------------+                |
           |                               |                                  |
           |                               v                                  |
           |                     +---------------------------+                |
           |                     | Derive shared secret K    |                |
           |                     | from message m            |                |
           |                     +---------------------------+                |
           |                               |                                  |
           |                               |                                  |
           |                               | Send ciphertext (u,v)            |
           |                               |--------------------------------->|
           |                                                                  v
           |                                                        +---------------------------+
           |                                                        | Compute m' = v - s·u     |
           |                                                        +---------------------------+
           |                                                                  |
           |                                                                  v
           |                                                        +---------------------------+
           |                                                        | Derive shared secret K'   |
           |                                                        | from recovered m'         |
           |                                                        +---------------------------+
           |                                                                  |
           |                                                                  v
           |                                                        +---------------------------+
           |                                                        | K' equals Bob's K         |
           |                                                        +---------------------------+
```

**Figure 3.4: Activity Diagram - ML-DSA Signing Process**

```
+---------------------------+      +---------------------------+
|                           |      |                           |
|       Signer              |      |        Verifier          |
|                           |      |                           |
+---------------------------+      +---------------------------+
           |                                  |
           v                                  |
+---------------------------+                 |
| Generate key pair         |                 |
+---------------------------+                 |
           |                                  |
           v                                  |
+---------------------------+                 |
| Hash message M to μ       |                 |
+---------------------------+                 |
           |                                  |
           v                                  |
+---------------------------+                 |
| Generate random vector y  |                 |
+---------------------------+                 |
           |                                  |
           v                                  |
+---------------------------+                 |
| Compute w = Ay            |                 |
+---------------------------+                 |
           |                                  |
           v                                  |
+---------------------------+                 |
| Extract high bits w₁      |                 |
+---------------------------+                 |
           |                                  |
           v                                  |
+---------------------------+                 |
| Compute challenge c       |                 |
| c = H(μ, w₁)              |                 |
+---------------------------+                 |
           |                                  |
           v                                  |
+---------------------------+                 |
| Compute z = y + c·s       |                 |
+---------------------------+                 |
           |                                  |
           v                                  |
+---------------------------+                 |
| Check if z is small enough|                 |
+---------------------------+                 |
           |                                  |
           v                                  |
+---------------------------+                 |
| Compute hint h            |                 |
+---------------------------+                 |
           |                                  |
           v                                  |
+---------------------------+                 |
| Output signature (z,h,c)  |----+            |
+---------------------------+    |            |
           |                     |            |
           | Send signature      |            |
           |-------------------->|            |
           |                     |            |
           | Send message M      |            |
           |-------------------->|            |
           |                     v            |
           |             +---------------------------+
           |             | Hash message M to μ'      |
           |             +---------------------------+
           |                     |                    
           |                     v                    
           |             +---------------------------+
           |             | Compute Az - c·t          |
           |             +---------------------------+
           |                     |                    
           |                     v                    
           |             +---------------------------+
           |             | Use hint h to get w₁'     |
           |             +---------------------------+
           |                     |                    
           |                     v                    
           |             +---------------------------+
           |             | Compute c' = H(μ', w₁')   |
           |             +---------------------------+
           |                     |                    
           |                     v                    
           |             +---------------------------+
           |             | Check if c' equals c      |
           |             +---------------------------+
           |                     |                    
           |                     v                    
           |             +---------------------------+
           |             | Return verification result |
           |             +---------------------------+
```

**Figure 3.5: Activity Diagram - SLH-DSA Verification Process**

```
+----------------------------------+
|            Verifier              |
+----------------------------------+
                |
                v
+----------------------------------+
| Parse signature components:      |
| - Randomizer R                   |
| - FORS signature                 |
| - WOTS+ signatures & auth paths  |
+----------------------------------+
                |
                v
+----------------------------------+
| Compute message digest           |
| using randomizer R               |
+----------------------------------+
                |
                v
+----------------------------------+
| Derive message indices from      |
| message digest                   |
+----------------------------------+
                |
                v
+----------------------------------+
| Verify FORS signature:           |
| - Compute FORS leaf nodes        |
| - Use auth paths to compute root |
+----------------------------------+
                |
                v
+----------------------------------+
| Use FORS root as message for     |
| bottom WOTS+ signature           |
+----------------------------------+
                |
                v
+----------------------------------+
| For each WOTS+ signature:        |
| - Verify signature               |
| - Compute WOTS+ public key       |
| - Use auth path to compute node  |
| - Use node as msg for next level |
+----------------------------------+
                |
                v
+----------------------------------+
| Compute root of top-level tree   |
+----------------------------------+
                |
                v
+----------------------------------+
| Compare computed root with       |
| public key                       |
+----------------------------------+
                |
                v
+----------------------------------+
| Return verification result       |
+----------------------------------+
```

## 3.4 System Requirements

### 3.4.1 Hardware Requirements

The "pqc" library is designed to operate within JavaScript environments, which imposes minimal direct hardware requirements. However, the performance of cryptographic operations is influenced by hardware capabilities. The following hardware specifications represent recommended configurations for different usage scenarios:

**Table 3.1: Hardware Requirements**

| Usage Scenario | CPU Requirements | Memory Requirements | Storage Requirements |
|----------------|------------------|---------------------|----------------------|
| Development    | Modern multi-core CPU (4+ cores) | 8+ GB RAM | 1+ GB available storage |
| Testing        | Modern multi-core CPU (4+ cores) | 8+ GB RAM | 1+ GB available storage |
| Production (Low Volume) | Any modern CPU | 2+ GB RAM | 100+ MB available storage |
| Production (High Volume) | Modern multi-core CPU (4+ cores) | 4+ GB RAM | 100+ MB available storage |
| Browser Client | Any modern CPU with basic JavaScript support | 2+ GB RAM | 50+ MB available storage |

For certain algorithms, particularly the higher security levels of SLH-DSA, increased memory requirements should be expected due to the size of the cryptographic operations involved.

### 3.4.2 Software Requirements

The "pqc" library has specific software requirements to ensure proper operation across different environments:

**Table 3.2: Software Requirements**

| Environment | Minimum Version | Recommended Version | Notes |
|-------------|----------------|---------------------|-------|
| Node.js     | v12.0.0        | v16.0.0 or later    | For server-side applications |
| npm         | v6.0.0         | v8.0.0 or later     | Package management |
| Browsers    | - Chrome 67+<br>- Firefox 63+<br>- Safari 12+<br>- Edge 79+ | Latest versions | For client-side applications |
| JavaScript  | ES2015 (ES6)   | ES2020 or later     | The codebase uses modern JavaScript features |
| Dependencies| @noble/hashes 1.7.1 | Latest version | For cryptographic hash functions |

The library is designed as a pure JavaScript implementation with minimal dependencies to ensure maximum compatibility across environments. The only external dependency is the @noble/hashes library, which provides optimized implementations of cryptographic hash functions used in the algorithms.

## 3.5 System Design

The system design of the "pqc" library follows a modular architecture, separating concerns into distinct components while maintaining a consistent API across algorithms. The design emphasizes:

1. **Modularity**: Each algorithm is implemented as a separate module with well-defined interfaces.
2. **Reusability**: Common operations are implemented as shared utility functions.
3. **Consistency**: Similar operations across different algorithms maintain consistent interfaces.
4. **Encapsulation**: Implementation details are encapsulated within modules, exposing only necessary interfaces.
5. **Minimal Dependencies**: The library has minimal external dependencies to reduce vulnerability surface area.

The high-level architecture consists of:

1. **Core Algorithm Modules**:
   - ML-KEM module (FIPS_203/ml-kem.js)
   - ML-DSA module (FIPS_204/ml-dsa.js)
   - SLH-DSA module (FIPS_205/slh-dsa.js)

2. **Utility Modules**:
   - Crystals utilities (utilities/_crystals.js) - Shared functions for ML-KEM and ML-DSA
   - General utilities (utilities/utils.js) - Common cryptographic operations

3. **Main Entry Point**:
   - index.js - Exports all modules with a consistent interface

4. **Testing and Benchmarking**:
   - test.js - Comprehensive test suite
   - benchmark.js - Performance benchmarking

### 3.5.1 Class Diagram

The following class diagrams illustrate the structure of the main components of the "pqc" library. Note that while JavaScript is not a class-based language in the traditional sense, these diagrams use class notation to represent the object structures and relationships.

**Figure 3.6: Class Diagram - ML-KEM Implementation**

```
+------------------------+       +-------------------------+
|        ml_kem          |       |       CrystalsUtils     |
+------------------------+       +-------------------------+
| +ml_kem512             |------>| +genCrystals()          |
| +ml_kem768             |       | +XOF128()               |
| +ml_kem1024            |       | +XOF256()               |
| +PARAMS                |       +-------------------------+
+------------------------+              ^
        |                               |
        v                               |
+------------------------+       +-------------------------+
|     KyberInstance      |       |       Utils             |
+------------------------+       +-------------------------+
| +publicKeyLen: number  |------>| +randomBytes()          |
| +secretKeyLen: number  |       | +ensureBytes()          |
| +cipherTextLen: number |       | +equalBytes()           |
| +keygen()              |       | +cleanBytes()           |
| +encapsulate()         |       | +splitCoder()           |
| +decapsulate()         |       | +vecCoder()             |
+------------------------+       | +polyCoder()            |
                                 +-------------------------+
```

**Figure 3.7: Class Diagram - ML-DSA Implementation**

```
+------------------------+       +-------------------------+
|        ml_dsa          |       |       CrystalsUtils     |
+------------------------+       +-------------------------+
| +ml_dsa44              |------>| +genCrystals()          |
| +ml_dsa65              |       | +XOF128()               |
| +ml_dsa87              |       | +XOF256()               |
| +PARAMS                |       +-------------------------+
+------------------------+              ^
        |                               |
        v                               |
+------------------------+       +-------------------------+
|    DilithiumInstance   |       |       Utils             |
+------------------------+       +-------------------------+
| +internal              |------>| +randomBytes()          |
| +seedLen: number       |       | +ensureBytes()          |
| +keygen()              |       | +equalBytes()           |
| +sign()                |       | +cleanBytes()           |
| +verify()              |       | +splitCoder()           |
| +prehash()             |       | +vecCoder()             |
+------------------------+       | +polyCoder()            |
                                 | +getMessage()           |
                                 | +getMessagePrehash()    |
                                 +-------------------------+
```

**Figure 3.8: Class Diagram - SLH-DSA Implementation**

```
+------------------------+       +-------------------------+
|        slh_dsa         |       |       Utils             |
+------------------------+       +-------------------------+
| +slh_dsa_shake_128f    |------>| +randomBytes()          |
| +slh_dsa_shake_128s    |       | +ensureBytes()          |
| +slh_dsa_shake_192f    |       | +equalBytes()           |
| +slh_dsa_shake_192s    |       | +cleanBytes()           |
| +slh_dsa_shake_256f    |       | +splitCoder()           |
| +slh_dsa_shake_256s    |       | +vecCoder()             |
| +slh_dsa_sha2_128f     |       | +getMessage()           |
| +slh_dsa_sha2_128s     |       | +getMessagePrehash()    |
| +slh_dsa_sha2_192f     |       | +getMask()              |
| +slh_dsa_sha2_192s     |       | +utf8ToBytes()          |
| +slh_dsa_sha2_256f     |       +-------------------------+
| +slh_dsa_sha2_256s     |
| +PARAMS                |
+------------------------+
        |
        v
+------------------------+
|    SPHINCSInstance     |
+------------------------+
| +internal              |
| +seedLen: number       |
| +keygen()              |
| +signRandBytes: number |
| +sign()                |
| +verify()              |
| +prehash()             |
+------------------------+
```

### 3.5.2 Sequence Diagram

The following sequence diagrams illustrate the interactions between components during key operations of the "pqc" library.

**Figure 3.9: Sequence Diagram - Key Generation**

```
+--------+   +------------+   +-----------+   +---------+   +--------+
| Client |   | Algorithm  |   | Utils     |   | Crystals|   | Hash   |
+--------+   +------------+   +-----------+   +---------+   +--------+
    |              |               |              |             |
    | keygen()     |               |              |             |
    |------------->|               |              |             |
    |              | randomBytes() |              |             |
    |              |-------------->|              |             |
    |              |               | getRandomValues()          |
    |              |               |------------------------->  |
    |              |               |                            |
    |              |               | random bytes               |
    |              |               |<---------------------------|
    |              | random bytes  |              |             |
    |              |<--------------|              |             |
    |              |               |              |             |
    |              | hash seed     |              |             |
    |              |---------------------------------->         |
    |              |               |              |             |
    |              | hashed seed   |              |             |
    |              |<----------------------------------|        |
    |              |               |              |             |
    |              | genCrystals() |              |             |
    |              |----------------------------->|             |
    |              |               |              |             |
    |              | crystals ops  |              |             |
    |              |<-----------------------------|             |
    |              |               |              |             |
    |              | perform key   |              |             |
    |              | generation    |              |             |
    |              |---------------|              |             |
    |              |               |              |             |
    | key pair     |               |              |             |
    |<-------------|               |              |             |
    |              |               |              |             |
```

**Figure 3.10: Sequence Diagram - Encapsulation/Signing**

```
+--------+   +------------+   +-----------+   +---------+   +--------+
| Client |   | Algorithm  |   | Utils     |   | Crystals|   | Hash   |
+--------+   +------------+   +-----------+   +---------+   +--------+
    |              |               |              |             |
    | encapsulate()|               |              |             |
    | or sign()    |               |              |             |
    |------------->|               |              |             |
    |              | ensureBytes() |              |             |
    |              |-------------->|              |             |
    |              |               |              |             |
    |              | validation result            |             |
    |              |<--------------|              |             |
    |              |               |              |             |
    |              | randomBytes() |              |             |
    |              |-------------->|              |             |
    |              |               |              |             |
    |              | random bytes  |              |             |
    |              |<--------------|              |             |
    |              |               |              |             |
    |              | hash input    |              |             |
    |              |---------------------------------->         |
    |              |               |              |             |
    |              | hash result   |              |             |
    |              |<----------------------------------|        |
    |              |               |              |             |
    |              | perform crypto|              |             |
    |              | operation     |              |             |
    |              |---------------|              |             |
    |              |               |              |             |
    | result       |               |              |             |
    |<-------------|               |              |             |
    |              |               |              |             |
```

**Figure 3.11: Sequence Diagram - Decapsulation/Verification**

```
+--------+   +------------+   +-----------+   +---------+   +--------+
| Client |   | Algorithm  |   | Utils     |   | Crystals|   | Hash   |
+--------+   +------------+   +-----------+   +---------+   +--------+
    |              |               |              |             |
    | decapsulate()|               |              |             |
    | or verify()  |               |              |             |
    |------------->|               |              |             |
    |              | ensureBytes() |              |             |
    |              |-------------->|              |             |
    |              |               |              |             |
    |              | validation result            |             |
    |              |<--------------|              |             |
    |              |               |              |             |
    |              | decode input  |              |             |
    |              |-------------->|              |             |
    |              |               |              |             |
    |              | decoded data  |              |             |
    |              |<--------------|              |             |
    |              |               |              |             |
    |              | hash data     |              |             |
    |              |---------------------------------->         |
    |              |               |              |             |
    |              | hash result   |              |             |
    |              |<----------------------------------|        |
    |              |               |              |             |
    |              | perform crypto|              |             |
    |              | operation     |              |             |
    |              |---------------|              |             |
    |              |               |              |             |
    | result       |               |              |             |
    |<-------------|               |              |             |
    |              |               |              |             |
```

These diagrams illustrate the internal interactions between components during key operations, showing how the library orchestrates complex cryptographic processes while maintaining a simple external interface. 