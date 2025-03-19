# Chapter 2: Aim & Scope

## 2.1 Existing System

### 2.1.1 Current Cryptographic Landscape

The contemporary cryptographic infrastructure relies predominantly on three classes of public-key cryptographic algorithms:

1. **RSA (Rivest–Shamir–Adleman)**: Based on the practical difficulty of factoring the product of two large prime numbers. RSA is widely used for secure data transmission, digital signatures, and key exchange. With appropriate key sizes (typically 2048 or 4096 bits), RSA provides adequate security against classical computational attacks.

2. **DSA (Digital Signature Algorithm)**: Based on the discrete logarithm problem, DSA is specifically designed for digital signature applications. It is standardized in FIPS 186 and widely implemented in cryptographic libraries and security protocols.

3. **ECC (Elliptic Curve Cryptography)**: Based on the algebraic structure of elliptic curves over finite fields, ECC offers equivalent security to RSA with significantly smaller key sizes. Popular ECC implementations include ECDSA (Elliptic Curve Digital Signature Algorithm) and ECDH (Elliptic Curve Diffie-Hellman) for key exchange.

These algorithms are deeply embedded in the global digital infrastructure, securing communications in protocols such as:

- **TLS/SSL**: Protecting web traffic, email, and other internet communications
- **SSH**: Securing remote access to servers and network devices
- **S/MIME and PGP**: Encrypting and signing email communications
- **PKI (Public Key Infrastructure)**: Supporting digital certificates for authentication

### 2.1.2 Limitations and Vulnerabilities

While current cryptographic systems provide robust security against classical computational attacks, they suffer from fundamental vulnerabilities in the post-quantum computing context:

1. **Quantum Algorithmic Attacks**: Shor's algorithm, running on a sufficiently powerful quantum computer, can efficiently solve the integer factorization and discrete logarithm problems, effectively breaking RSA, DSA, and ECC. Grover's algorithm, another quantum algorithm, can accelerate brute-force attacks against symmetric cryptography, though its impact is less severe (effectively halving the security level).

2. **Implementation Complexity**: The theoretical security of cryptographic algorithms depends on their correct implementation. Current implementations may contain vulnerabilities due to side-channel attacks, timing attacks, or programming errors.

3. **Performance Tradeoffs**: Classical cryptographic algorithms often require significant computational resources when implemented with security parameters sufficient to resist advanced attacks, leading to performance challenges in resource-constrained environments.

4. **Transition Challenges**: Existing systems are designed around the properties of classical cryptographic algorithms (key sizes, performance characteristics, etc.). Transitioning to new algorithms requires coordinated changes across multiple layers of the technology stack.

### 2.1.3 Existing Post-Quantum Cryptography Libraries

Several initiatives have begun implementing post-quantum cryptographic algorithms:

1. **liboqs**: The Open Quantum Safe project's C library provides implementations of post-quantum algorithms. While comprehensive, its use requires C language expertise and integration effort for higher-level languages.

2. **BoringSSL/OpenSSL**: These fundamental SSL/TLS libraries have experimental support for some post-quantum algorithms, but they are primarily focused on C/C++ environments and require complex integration.

3. **PQCRYPTO**: This European Union project has developed some implementations, but primarily focuses on research rather than production-ready libraries.

4. **PQClean**: Provides clean implementations of post-quantum algorithms, serving as reference implementations rather than optimized, application-ready libraries.

The JavaScript ecosystem has particularly limited options for post-quantum cryptography:

1. **node-liboqs**: Provides Node.js bindings for liboqs, but requires native compilation and is not suitable for browser environments.

2. **Experimental libraries**: Several experimental JavaScript implementations exist for specific algorithms, but they lack comprehensive coverage of the NIST standards, thorough testing, or production-ready quality.

This landscape reveals a significant gap: there is no comprehensive, well-documented, thoroughly tested JavaScript library implementing the full suite of NIST-standardized post-quantum algorithms suitable for both browser and Node.js environments.

## 2.2 Literature Survey

### 2.2.1 Post-Quantum Cryptographic Approaches

Research into quantum-resistant cryptographic algorithms has explored several mathematical approaches:

1. **Lattice-based Cryptography**: Based on the hardness of lattice problems such as Learning With Errors (LWE) and its variants. Notable schemes include NTRU, CRYSTALS-Kyber (now ML-KEM), and CRYSTALS-Dilithium (now ML-DSA).

   - Peikert, C. (2016). "A Decade of Lattice Cryptography." Foundations and Trends in Theoretical Computer Science, 10(4), 283-424.
   - Ducas, L., et al. (2018). "CRYSTALS-Dilithium: A Lattice-Based Digital Signature Scheme." IACR Transactions on Cryptographic Hardware and Embedded Systems, 2018(1), 238-268.
   - Bos, J., et al. (2018). "CRYSTALS-Kyber: A CCA-Secure Module-Lattice-Based KEM." IEEE European Symposium on Security and Privacy (EuroS&P), 353-367.

2. **Code-based Cryptography**: Based on the hardness of decoding random linear codes. Notable schemes include McEliece and Classic McEliece.

   - McEliece, R. J. (1978). "A Public-Key Cryptosystem Based on Algebraic Coding Theory." DSN Progress Report, 42-44, 114-116.
   - Bernstein, D. J., et al. (2017). "Classic McEliece: Conservative Code-Based Cryptography." NIST Post-Quantum Cryptography Standardization Process.

3. **Hash-based Cryptography**: Based on the security of cryptographic hash functions. Notable schemes include SPHINCS+ (now SLH-DSA), XMSS, and LMS.

   - Bernstein, D. J., et al. (2019). "SPHINCS+: Robust Post-Quantum Signatures." NIST Post-Quantum Cryptography Standardization Process.
   - Buchmann, J., et al. (2011). "XMSS - A Practical Forward Secure Signature Scheme Based on Minimal Security Assumptions." International Workshop on Post-Quantum Cryptography, 117-129.

4. **Multivariate Cryptography**: Based on the difficulty of solving systems of multivariate polynomial equations. Notable schemes include Rainbow and GeMSS.

   - Ding, J., & Schmidt, D. (2005). "Rainbow, a New Multivariable Polynomial Signature Scheme." Applied Cryptography and Network Security, 164-175.
   - Casanova, A., et al. (2017). "GeMSS: A Great Multivariate Short Signature." NIST Post-Quantum Cryptography Standardization Process.

5. **Isogeny-based Cryptography**: Based on the hardness of finding isogenies between elliptic curves. Notable schemes include SIKE (which was later broken).

   - De Feo, L., et al. (2014). "Towards Quantum-Resistant Cryptosystems from Supersingular Elliptic Curve Isogenies." Journal of Mathematical Cryptology, 8(3), 209-247.

### 2.2.2 NIST Post-Quantum Cryptography Standardization

The NIST Post-Quantum Cryptography Standardization Process has been a pivotal effort in evaluating and standardizing quantum-resistant cryptographic algorithms:

1. **Initial Round (2017-2019)**:
   - 69 candidate algorithms were submitted
   - Evaluation focused on security, performance, and algorithm characteristics
   - 26 algorithms advanced to the second round

2. **Second Round (2019-2020)**:
   - More detailed cryptanalysis was performed
   - Implementation aspects and performance were evaluated in greater detail
   - 7 finalists and 8 alternate candidates were selected for the third round

3. **Third Round (2020-2022)**:
   - Intensive cryptanalysis of remaining candidates
   - Focus on practical implementation aspects and side-channel resistance
   - Four algorithms were selected for standardization

4. **Final Standards (2022-2023)**:
   - FIPS 203: ML-KEM (formerly CRYSTALS-Kyber)
   - FIPS 204: ML-DSA (formerly CRYSTALS-Dilithium)
   - FIPS 205: SLH-DSA (formerly SPHINCS+)
   - FIPS 204: ML-DSA-FORS (formerly Falcon) - to be standardized later

Key references for the NIST process include:

- Alagic, G., et al. (2022). "Status Report on the Third Round of the NIST Post-Quantum Cryptography Standardization Process." NISTIR 8413.
- NIST. (2023). "FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard." Federal Information Processing Standards Publication.
- NIST. (2023). "FIPS 204: Module-Lattice-Based Digital Signature Standard." Federal Information Processing Standards Publication.
- NIST. (2023). "FIPS 205: Stateless Hash-Based Digital Signature Standard." Federal Information Processing Standards Publication.

### 2.2.3 Implementation Challenges and Approaches

Implementing post-quantum cryptographic algorithms presents unique challenges:

1. **Performance Optimization**:
   - Struhsaker, P., et al. (2021). "Optimizing CRYSTALS-Kyber for Low-Power Devices." IACR Transactions on Cryptographic Hardware and Embedded Systems, 2021(4), 97-127.
   - Kannwischer, M. S., et al. (2019). "Benchmarking Post-Quantum Cryptography in TLS." NIST Post-Quantum Cryptography Standardization Workshop.

2. **Side-Channel Resistance**:
   - Ravi, P., et al. (2022). "Side-Channel Attacks on CRYSTALS-Kyber." IACR Transactions on Cryptographic Hardware and Embedded Systems, 2022(1), 171-195.
   - Amiet, D., et al. (2020). "Defeating NewHope with a Single Trace." International Workshop on Post-Quantum Cryptography, 189-205.

3. **Implementation Verification**:
   - Barbosa, M., et al. (2021). "Formal Verification of Post-Quantum Cryptography." ACM SIGSAC Conference on Computer and Communications Security, 1759-1776.
   - Almeida, J. B., et al. (2020). "Jasmin: High-Assurance and High-Speed Cryptography." Journal of Cryptology, 33(4), 1763-1821.

4. **JavaScript-Specific Challenges**:
   - Katz, J., et al. (2020). "Implementing Cryptographic Primitives in JavaScript." Real-World Cryptography Conference.
   - Fischlin, M., et al. (2012). "Is JavaScript Cryptography Safe?" ACM Conference on Computer and Communications Security, 977-988.

### 2.2.4 Summary of Research Gaps

The literature survey identifies several significant gaps:

1. **Limited JavaScript Implementations**: Despite JavaScript's ubiquity in web applications, there is a scarcity of comprehensive JavaScript implementations of NIST-standardized post-quantum algorithms.

2. **Performance Optimization**: Existing implementations often prioritize correctness over performance, resulting in suboptimal performance characteristics crucial for practical adoption.

3. **API Design**: There is limited research on designing intuitive APIs for post-quantum cryptography that align with developer expectations and usage patterns.

4. **Educational Resources**: The complexity of post-quantum algorithms creates barriers to adoption, highlighting the need for accessible educational materials.

5. **Testing Methodologies**: There is insufficient research on comprehensive testing methodologies specific to post-quantum cryptographic implementations.

## 2.3 Proposed System

### 2.3.1 Overall Architecture

The proposed "pqc" library addresses the identified gaps by providing a comprehensive JavaScript implementation of NIST's standardized post-quantum cryptographic algorithms. The architecture follows these key design principles:

1. **Standards Compliance**: Strict adherence to the FIPS 203, FIPS 204, and FIPS 205 specifications ensures interoperability and security.

2. **Modular Design**: Each algorithm is implemented as a separate module, allowing for independent use, testing, and optimization.

3. **Consistent API**: A unified API design across all algorithms simplifies integration and reduces the learning curve.

4. **Pure JavaScript Implementation**: Using only JavaScript ensures compatibility with both browser and Node.js environments without requiring native compilation.

5. **Performance Optimization**: Careful implementation of critical operations, such as Number-Theoretic Transforms and polynomial operations, maximizes performance.

6. **Comprehensive Testing**: Extensive test suites verify correctness, security properties, and performance characteristics.

The high-level architecture comprises the following components:

- **Core Modules**:
  - ML-KEM (FIPS 203): Implementation of the Module Lattice-based Key Encapsulation Mechanism
  - ML-DSA (FIPS 204): Implementation of the Module Lattice-based Digital Signature Algorithm
  - SLH-DSA (FIPS 205): Implementation of the Stateless Hash-based Digital Signature Algorithm

- **Utility Modules**:
  - Common mathematical operations (e.g., modular arithmetic, polynomial operations)
  - Encoding/decoding functions
  - Random number generation
  - Byte manipulation utilities

- **Testing Framework**:
  - Test vectors for each algorithm
  - Correctness verification
  - Performance benchmarking

- **Documentation and Examples**:
  - API documentation
  - Usage examples
  - Integration guidelines

### 2.3.2 Key Features and Capabilities

The "pqc" library offers the following key features:

1. **Complete Algorithm Coverage**:
   - ML-KEM: ml_kem512, ml_kem768, ml_kem1024
   - ML-DSA: ml_dsa44, ml_dsa65, ml_dsa87
   - SLH-DSA: Multiple variants using SHA2 and SHAKE hash functions

2. **Comprehensive API**:
   - Key generation functions
   - Encapsulation/decapsulation for ML-KEM
   - Signing/verification for ML-DSA and SLH-DSA
   - Optional context binding for enhanced security

3. **Performance Optimization**:
   - Efficient implementation of critical operations
   - Memory usage optimization
   - Constant-time operations where security-critical

4. **Security Features**:
   - Protection against side-channel attacks
   - Secure random number generation
   - Proper clearing of sensitive data

5. **Developer Experience**:
   - Clear, consistent API design
   - Comprehensive documentation
   - Extensive examples

### 2.3.3 Scope and Limitations

The scope of the "pqc" library encompasses:

1. **Algorithm Implementation**: Complete implementation of ML-KEM, ML-DSA, and SLH-DSA according to NIST standards.

2. **Primitive Operations**: Core cryptographic primitives required by these algorithms.

3. **Testing and Validation**: Comprehensive testing against published test vectors and security properties.

4. **Documentation and Examples**: Clear documentation and usage examples to facilitate adoption.

The current implementation has the following limitations:

1. **Protocol Integration**: The library provides primitive cryptographic operations but does not include direct integration with protocols like TLS or SSH, which would require additional components.

2. **Web Crypto API Integration**: While compatible with JavaScript environments, the library does not currently integrate with the Web Crypto API, which would require additional adapters.

3. **Hardware Acceleration**: The pure JavaScript implementation does not leverage hardware acceleration capabilities that might be available in some environments.

4. **Formal Verification**: While thoroughly tested, the implementation has not undergone formal verification, which could provide additional assurance of correctness.

### 2.3.4 Implementation Strategy

The implementation strategy follows these key steps:

1. **Specification Analysis**: Careful study of the FIPS standards to understand the algorithms, their parameters, and security requirements.

2. **Modular Design**: Development of core mathematical operations as reusable components to ensure consistency and reduce duplication.

3. **Algorithm Implementation**: Implementation of each algorithm according to the specifications, with attention to security considerations.

4. **Testing and Validation**: Comprehensive testing against published test vectors and security properties, with continuous integration to maintain quality.

5. **Performance Optimization**: Profiling and optimization of critical operations to maximize performance without compromising security.

6. **Documentation and Examples**: Development of clear documentation and usage examples to facilitate adoption.

This strategy ensures a high-quality implementation that balances security, performance, and usability considerations. 