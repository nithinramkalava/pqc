# Chapter 3: Concept and Methods; Algorithms used and Design

## 3.1 NIST Post-Quantum Cryptography Standards

The standardization of post-quantum cryptographic algorithms by NIST represents a crucial milestone in cryptographic history. The journey began in 2016 when NIST called for quantum-resistant cryptographic algorithms for new public-key crypto standards, including digital signatures and encryption/key-establishment mechanisms. The process was designed to achieve community consensus in a transparent and timely manner, acknowledging that unlike past competitions such as AES and SHA-3, there would not be a single "winner," but rather several algorithms would emerge as good choices for different use cases.

NIST's standardization process involved multiple rounds of evaluation, with each round narrowing down the candidates based on security analysis, performance characteristics, and implementation considerations. After six years of rigorous evaluation, NIST announced the first set of quantum-resistant cryptographic algorithms in August 2024, resulting in three Federal Information Processing Standards (FIPS):

1. **FIPS 203: ML-KEM** (based on CRYSTALS-Kyber)
2. **FIPS 204: ML-DSA** (based on CRYSTALS-Dilithium)
3. **FIPS 205: SLH-DSA** (based on SPHINCS+)

A fourth standard, FIPS 206: FN-DSA (based on Falcon), is still under development and expected to be published by the end of 2024.

The standardization process included not only the selection of algorithms but also the specification of parameter sets, hash functions, and other symmetric primitives to ensure consistent security properties and interoperability across implementations. The standards also include important requirements for implementation, such as the prohibition of floating-point arithmetic (except in FN-DSA) to prevent rounding errors and the mandate for secure destruction of intermediate values to prevent potential security compromises.

In parallel with algorithm standardization, NIST is also working on transition guidance to help organizations migrate from quantum-vulnerable cryptography to post-quantum alternatives. This guidance includes recommendations for hybrid approaches that combine classical and post-quantum algorithms during the transition period.

## 3.2 FIPS 203: ML-KEM Standard

FIPS 203 standardizes ML-KEM as a key encapsulation mechanism enabling two parties to establish a shared secret key over a public channel. The scheme's security is based on the computational difficulty of the Module Learning with Errors (MLWE) problem, making it resistant to both classical and quantum attacks.

### 3.2.1 Mathematical Foundation

ML-KEM operates in a polynomial ring Rq = Zq[X]/(X^n + 1), where:

- n is the polynomial degree (fixed at 256)
- q is the modulus (7681)
- X^n + 1 is the polynomial used for the quotient ring (in this case, the 2^9-th cyclotomic polynomial)

The scheme employs an efficient Number-Theoretic Transform (NTT) that maps polynomials from Rq to their NTT representation in an isomorphic ring Tq. This transformation enables significantly faster polynomial multiplication through coordinate-wise operations in Tq, making it an integral part of ML-KEM rather than just an optimization.

### 3.2.2 Parameter Sets

ML-KEM defines three parameter sets offering different security-performance trade-offs:

1. **ML-KEM-512** (Category 1): Provides approximately 128 bits of security against classical attacks and 64 bits against quantum attacks
2. **ML-KEM-768** (Category 3): Provides approximately 192 bits of security against classical attacks and 96 bits against quantum attacks
3. **ML-KEM-1024** (Category 5): Provides approximately 256 bits of security against classical attacks and 128 bits against quantum attacks

These parameter sets differ in their matrix dimension parameter k (2, 3, and 4 respectively) and other internal parameters that affect noise sampling. All variants demonstrate extremely low decapsulation failure rates (< 2^-138.8), ensuring reliability in practical applications.

### 3.2.3 Core Operations

ML-KEM consists of three main operations:

1. **Key Generation**: Generates a public encapsulation key and a private decapsulation key
2. **Encapsulation**: Uses the public key to encapsulate a random shared secret
3. **Decapsulation**: Uses the private key to recover the shared secret from the encapsulation

The key generation process involves sampling a secret polynomial vector s and an error polynomial vector e from a centered binomial distribution. These vectors are used along with a randomly generated matrix A to compute the public key t = As + e. The encapsulation process creates a ciphertext consisting of a vector u = A^T r + e1 and a scalar v = t^T r + e2 + ⌈q/2⌉·m, where r, e1, and e2 are newly sampled from the error distribution and m is the message to be encapsulated.

### 3.2.4 Implementation Requirements

Implementation requirements specify that random bytes must be generated using an approved Random Bit Generator (RBG) with security strength of at least 128 bits for ML-KEM-512, 192 bits for ML-KEM-768, and 256 bits for ML-KEM-1024. The standard prohibits floating-point arithmetic to prevent rounding errors and mandates secure destruction of intermediate values.

## 3.3 FIPS 204: ML-DSA Standard

FIPS 204 standardizes ML-DSA for digital signatures that remain secure against quantum adversaries. Like ML-KEM, it is based on the Module Learning With Errors (MLWE) problem but uses a nonstandard variant called SelfTargetMSIS for the signature scheme. ML-DSA provides strong unforgeability under chosen message attacks (SUF-CMA).

### 3.3.1 Mathematical Foundation

ML-DSA uses the same polynomial ring structure as ML-KEM (Rq = Zq[X]/(X^n + 1)) and also implements optimization techniques including the Number-Theoretic Transform (NTT) for efficient polynomial arithmetic. The security of ML-DSA relies on the difficulty of finding short vectors in module lattices, a problem believed to be hard even for quantum computers.

### 3.3.2 Parameter Sets

The standard offers three parameter sets with increasing security levels:

1. **ML-DSA-44** (Category 2): Features a 1,312-byte public key and 2,420-byte signatures
2. **ML-DSA-65** (Category 3): Features a 1,952-byte public key and 3,309-byte signatures
3. **ML-DSA-87** (Category 5): Features a 2,592-byte public key and 4,627-byte signatures

The matrix dimensions (k,ℓ) for these sets are (4,4), (6,5), and (8,7) respectively, offering different security-performance trade-offs.

### 3.3.3 Core Operations

ML-DSA consists of three main operations:

1. **Key Generation**: Generates a verification key (public key) and a signing key (private key)
2. **Signing**: Uses the private key to generate a signature for a message
3. **Verification**: Uses the public key to verify the signature on a message

The key generation process involves sampling a secret polynomial vector s and error polynomial vectors e from a centered binomial distribution. The public key is computed as t = As + e. The signing process uses the secret key to create a signature that consists of a commitment, a challenge, and a response. The verification process checks the validity of the signature by reconstructing and verifying the commitment.

### 3.3.4 Implementation Variants

The specification includes both deterministic and hedged variants of signing:

- **Deterministic**: Always produces the same signature for a given message and key
- **Hedged**: Incorporates additional randomness to mitigate side-channel attacks

The hedged variant is the default, providing better protection against implementation attacks while maintaining the security properties of the scheme.

### 3.3.5 Implementation Requirements

Implementation requirements mandate random bit generation with security strength of at least 192 bits for ML-DSA-65 and 256 bits for ML-DSA-87, while ML-DSA-44 requires a minimum of 128 bits. The standard emphasizes protection against timing attacks by prohibiting floating-point arithmetic and mandates proper destruction of intermediate values to prevent potential security compromises.

## 3.4 FIPS 205: SLH-DSA Standard

FIPS 205 standardizes SLH-DSA, a stateless hash-based signature scheme that offers a fundamentally different approach to post-quantum security compared to the lattice-based ML-KEM and ML-DSA. The algorithm is based solely on the security of cryptographic hash functions, providing a conservative approach with minimal security assumptions.

### 3.4.1 Components and Structure

SLH-DSA combines two main components:

1. **FORS (Few-time Signature Scheme)**: Used for signing message digests
2. **XMSS (eXtended Merkle Signature Scheme)**: A multi-time signature scheme that uses WOTS+ (Winternitz One-Time Signature Plus) for its internal operations

This combination allows SLH-DSA to achieve stateless operation while maintaining strong security properties, making it resistant to quantum attacks through the computational difficulty of finding preimages for hash functions.

### 3.4.2 Parameter Sets

The standard specifies twelve parameter sets with six sets of core parameters, each instantiated with either SHA-2 or SHAKE hash functions:

- **SLH-DSA-SHA2-128s/f**: Category 1 security with small/fast variants
- **SLH-DSA-SHA2-192s/f**: Category 3 security with small/fast variants
- **SLH-DSA-SHA2-256s/f**: Category 5 security with small/fast variants

For instance, SHA2-192f offers Category 3 security with 48-byte public keys and 35,664-byte signatures, demonstrating the characteristic trade-off of hash-based signatures between signature size and performance.

### 3.4.3 Core Operations

SLH-DSA consists of three main operations:

1. **Key Generation**: Generates a verification key (public key) and a signing key (private key)
2. **Signing**: Uses the private key to generate a signature for a message
3. **Verification**: Uses the public key to verify the signature on a message

The key generation process creates a root node of a hyper-tree structure and establishes the private key. The signing process traverses this structure to create a signature, while verification reconstructs the path to ensure the signature's validity.

### 3.4.4 Implementation Requirements

Implementation requirements mandate the use of approved random bit generators with security strength of at least 8n bits, where n is 16, 24, or 32 depending on the parameter set. The standard prohibits floating-point arithmetic to prevent rounding errors and emphasizes the importance of proper destruction of sensitive intermediate data.

Unlike stateful hash-based signature schemes, SLH-DSA eliminates the need for state management, making it more practical for typical digital signature applications while maintaining strong security properties.

## 3.5 Cryptographic Design Principles

In designing our implementation of the NIST post-quantum standards, we adhered to several key cryptographic design principles to ensure security, performance, and usability:

### 3.5.1 Side-Channel Resistance

Side-channel attacks exploit information leaked during the execution of cryptographic operations, such as timing variations, power consumption, or electromagnetic emissions. To mitigate these risks, our implementation includes:

- **Constant-time operations** for critical functions like polynomial comparison and secret key operations
- **Proper handling of sensitive data** with secure memory clearing after use
- **Avoidance of branch conditions** that depend on secret values

### 3.5.2 Proper Randomness Generation

Secure random number generation is crucial for the security of cryptographic operations. Our implementation:

- **Uses platform-specific secure random number generators** (Web Crypto API in browsers, crypto module in Node.js)
- **Applies appropriate domain separation** when deriving multiple values from a seed
- **Implements expansion functions** that are indistinguishable from true randomness

### 3.5.3 Modular Design

Our implementation follows a modular design approach to enhance maintainability, security, and flexibility:

- **Separation of cryptographic primitives** from higher-level operations
- **Clear interfaces between components** to minimize the potential for unexpected interactions
- **Encapsulation of implementation details** to prevent misuse

### 3.5.4 Error Handling

Proper error handling is essential to prevent security vulnerabilities and ensure correct operation:

- **Comprehensive input validation** to detect and reject invalid parameters
- **Clear error messages** that provide information without revealing sensitive details
- **Graceful failure** that doesn't compromise security when errors occur

## 3.6 System Architecture and Design

The 'pqc' library is designed with a modular architecture that emphasizes code reusability, performance, and security. The architecture consists of several key components organized to provide a clear separation of concerns while maintaining efficient operation.

### 3.6.1 Library Architecture

The library is organized into five main JavaScript modules:

1. **ml-kem.js**: Implements the ML-KEM standard (FIPS 203)
2. **ml-dsa.js**: Implements the ML-DSA standard (FIPS 204)
3. **slh-dsa.js**: Implements the SLH-DSA standard (FIPS 205)
4. **_crystals.js**: Provides a shared foundation for both ML-KEM and ML-DSA implementations
5. **utils.js**: Offers general-purpose functions used across all implementations

The _crystals.js module serves as a common foundation for the lattice-based algorithms, providing polynomial operations, NTT transformations, and bit coding operations. This shared codebase reduces duplication and ensures consistent implementation of critical operations.

### 3.6.2 Component Interactions

The components of the library interact through well-defined interfaces:

- **Cryptographic Algorithms ↔ Core Libraries**: The high-level algorithm implementations (ml-kem.js, ml-dsa.js, slh-dsa.js) use the functionality provided by the core libraries (_crystals.js, utils.js)
- **Parameter Sets ↔ Algorithm Implementations**: Each algorithm exposes multiple parameter sets (e.g., ML-KEM-512, ML-KEM-768, ML-KEM-1024) that configure the algorithm with different security levels
- **User Code ↔ Library API**: Applications interact with the library through a consistent API that abstracts the complexity of the underlying algorithms

This architecture enables code reuse while maintaining algorithm-specific optimizations. For example, the _crystals.js module manages polynomial ring operations, NTT transformations, and bit coding operations, adapting its behavior based on whether it's being used for ML-KEM or ML-DSA through configuration parameters.

### 3.6.3 Data Flow

The data flow within the library follows a consistent pattern:

1. **Input Processing**: User inputs are validated and converted to appropriate internal formats
2. **Cryptographic Processing**: Core cryptographic operations are performed using the validated inputs
3. **Output Formatting**: Results are formatted according to the standards' specifications before being returned to the user

This consistent data flow ensures that all operations follow the same pattern, making the library easier to understand, use, and maintain.

### 3.6.4 API Design

The API is designed to be simple and intuitive, following consistent patterns across all algorithms:

- **Key Generation**: Creates public and private key pairs
- **Operation**: Performs the main cryptographic operation (encapsulation or signing)
- **Verification**: Validates or decrypts the result (decapsulation or verification)

All byte operations are handled through TypedArrays for efficiency and security, with the utils module providing convenient conversion functions for different data formats.

### 3.6.5 Error Handling and Validation

The library includes comprehensive error handling and validation:

- **Parameter validation** to ensure that inputs meet the requirements of the standards
- **Internal consistency checks** to detect implementation errors
- **Clear error messages** to help developers identify and fix issues

This approach ensures that the library fails safely when used incorrectly, preventing security vulnerabilities that could arise from improper use.
