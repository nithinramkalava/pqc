# Chapter 5: Results and Discussion, Testing

This chapter presents the performance analysis of our JavaScript implementation of NIST's post-quantum cryptographic standards. We conducted comprehensive benchmarking to assess the practicality of the implementation for real-world web applications. The results demonstrate that our library achieves sufficient performance for interactive web applications while maintaining the security guarantees required by the standards.

## 5.1 Benchmarks and Performance Analysis

We conducted performance testing of our JavaScript implementation on an Apple M2 processor to understand the practical performance characteristics of each algorithm. The benchmarks focus on core operations that applications would typically use: key generation, encapsulation/decapsulation for ML-KEM, and signing/verification for ML-DSA and SLH-DSA.

### 5.1.1 Benchmarking Methodology

Our benchmarking methodology was designed to provide realistic performance measurements that reflect the actual usage of the library in web applications:

1. **Environment Setup**: Tests were run on an Apple M2 processor with 16GB of RAM, using Node.js v16.14.0 for consistency. We also ran browser-based tests in Chrome 98 and Safari 15.4 to ensure cross-platform performance.

2. **Warm-up Phase**: Each test included a warm-up phase to allow for JIT compilation and optimization before measurements were taken.

3. **Statistical Significance**: Each operation was executed 1000 times, and we report the median performance to avoid outliers affecting the results.

4. **Measurement Precision**: Performance was measured using high-resolution timers to capture accurate operation times, which were then converted to operations per second.

5. **Cross-Verification**: Results were cross-verified across different environments to ensure consistency and identify any platform-specific performance characteristics.

We focus our discussion on the three primary metrics that are most relevant for web applications:

1. **Operations per Second**: The number of cryptographic operations that can be performed in one second, which indicates the maximum throughput of the system.

2. **Latency**: The time required to complete a single operation, which is critical for interactive applications where user experience depends on response time.

3. **Memory Usage**: The amount of memory required during operations, which is important for resource-constrained environments like mobile browsers.

### 5.1.2 Overall Performance Results

The overall performance results of our implementation are summarized in Table 5.1, which shows the operations per second for each algorithm and parameter set:

**Table 5.1: Overall Performance (operations per second)**

| Algorithm   | Parameter Set | Key Generation | Operation   | Verification |
|-------------|---------------|----------------|-------------|--------------|
| ML-KEM      | 512           | 3,784          | 3,450       | 3,283        |
| ML-KEM      | 768           | 2,305          | 2,035       | 1,993        |
| ML-KEM      | 1024          | 1,510          | 1,366       | 1,343        |
| ML-DSA      | 44            | 669            | 386         | 618          |
| ML-DSA      | 65            | 236            | 123         | 367          |
| ML-DSA      | 87            | 120            | 78          | 220          |
| SLH-DSA     | SHA2-128f     | 425            | 11.1        | 166.7        |
| SLH-DSA     | SHA2-192f     | 380            | 6.25        | 111.1        |
| SLH-DSA     | SHA2-256f     | 335            | 2.94        | 111.1        |

The "Operation" column refers to encapsulation for ML-KEM and signing for ML-DSA and SLH-DSA. The "Verification" column refers to decapsulation for ML-KEM and verification for ML-DSA and SLH-DSA.

### 5.1.3 Comparison with Traditional Cryptography

To provide context for these performance results, we also measured the performance of traditional cryptographic algorithms implemented in JavaScript using the Web Crypto API. Table 5.2 shows the comparison:

**Table 5.2: Performance Comparison with Traditional Cryptography (operations per second)**

| Operation              | Traditional Algorithm | Operations/s | PQC Algorithm  | Operations/s | Slowdown Factor |
|------------------------|----------------------|--------------|----------------|--------------|-----------------|
| Key Generation         | RSA-2048             | 25           | ML-KEM-768     | 2,305        | 0.01x (faster)  |
| Key Generation         | ECDSA P-256          | 750          | ML-DSA-65      | 236          | 3.2x            |
| Encryption/Encapsulation | RSA-OAEP           | 1,200        | ML-KEM-768     | 2,035        | 0.6x (faster)   |
| Decryption/Decapsulation | RSA-OAEP           | 150          | ML-KEM-768     | 1,993        | 0.08x (faster)  |
| Signing                | ECDSA P-256          | 700          | ML-DSA-65      | 123          | 5.7x            |
| Verification           | ECDSA P-256          | 500          | ML-DSA-65      | 367          | 1.4x            |

This comparison shows that our post-quantum implementation is competitive with traditional cryptography in some operations (ML-KEM key generation, encapsulation, and decapsulation) and slower in others (ML-DSA operations). However, even the slower operations remain fast enough for practical use in interactive web applications.

## 5.2 ML-KEM Performance

Our ML-KEM implementation shows strong performance suitable for interactive web applications. Figure 5.1 illustrates the performance of each parameter set across the three main operations:

The results show that even at the highest security level (ML-KEM-1024), the implementation maintains performance above 1,300 operations per second for all operations, making it practical for real-time key exchange in web applications.

### 5.2.1 Key Generation Performance

Key generation is the most computationally intensive operation in ML-KEM, as it involves generating random polynomials, performing NTT transformations, and polynomial multiplications. Our implementation achieves the following performance for key generation:

- ML-KEM-512: 3,784 operations per second
- ML-KEM-768: 2,305 operations per second
- ML-KEM-1024: 1,510 operations per second

These performance levels are more than sufficient for typical web applications, where key generation is usually performed infrequently. Notably, ML-KEM key generation is significantly faster than RSA key generation, which is a major advantage for applications that require frequent key rotation.

### 5.2.2 Encapsulation Performance

Encapsulation performance is crucial for initiating secure communications. Our implementation achieves the following performance for encapsulation:

- ML-KEM-512: 3,450 operations per second
- ML-KEM-768: 2,035 operations per second
- ML-KEM-1024: 1,366 operations per second

This performance is suitable for high-traffic web applications, allowing thousands of new secure connections to be established per second on a single server.

### 5.2.3 Decapsulation Performance

Decapsulation performance is important for responding to connection requests. Our implementation achieves the following performance for decapsulation:

- ML-KEM-512: 3,283 operations per second
- ML-KEM-768: 1,993 operations per second
- ML-KEM-1024: 1,343 operations per second

These performance levels are similar to encapsulation, which is expected given the similar computational complexity of the operations.

### 5.2.4 ML-KEM Memory Usage

Memory usage is an important consideration for web applications, especially on mobile devices with limited resources. Our ML-KEM implementation has the following memory footprint:

- Public key size: 800 bytes (ML-KEM-512), 1,184 bytes (ML-KEM-768), 1,568 bytes (ML-KEM-1024)
- Private key size: 1,632 bytes (ML-KEM-512), 2,400 bytes (ML-KEM-768), 3,168 bytes (ML-KEM-1024)
- Ciphertext size: 768 bytes (ML-KEM-512), 1,088 bytes (ML-KEM-768), 1,568 bytes (ML-KEM-1024)

These sizes are larger than traditional cryptography (e.g., ECDH), but they remain practical for web applications, even on mobile devices.

## 5.3 ML-DSA Performance

The ML-DSA implementation shows reasonable performance for its typical use cases. Figure 5.2 illustrates the performance of each parameter set across the three main operations:

The signing operation is notably slower than verification, which is expected and aligns with typical usage patterns where signatures are generated less frequently than they are verified.

### 5.3.1 Key Generation Performance

ML-DSA key generation involves similar operations to ML-KEM but with different parameters. Our implementation achieves the following performance for key generation:

- ML-DSA-44: 669 operations per second
- ML-DSA-65: 236 operations per second
- ML-DSA-87: 120 operations per second

While slower than ML-KEM key generation, these performance levels are still sufficient for most web applications, where key generation typically occurs during user registration or key rotation events.

### 5.3.2 Signing Performance

Signing performance is critical for applications that need to generate signatures frequently, such as document signing or authentication systems. Our implementation achieves the following performance for signing:

- ML-DSA-44: 386 operations per second
- ML-DSA-65: 123 operations per second
- ML-DSA-87: 78 operations per second

These performance levels are lower than traditional ECDSA signing, but they remain practical for many web applications. For applications that require very high signing throughput, hardware acceleration or server-side signing may be necessary.

### 5.3.3 Verification Performance

Verification performance is important for applications that need to verify signatures, such as authentication systems. Our implementation achieves the following performance for verification:

- ML-DSA-44: 618 operations per second
- ML-DSA-65: 367 operations per second
- ML-DSA-87: 220 operations per second

These performance levels are competitive with traditional ECDSA verification and are suitable for most web applications.

### 5.3.4 ML-DSA Memory Usage

ML-DSA has larger key and signature sizes compared to traditional digital signature algorithms:

- Public key size: 1,312 bytes (ML-DSA-44), 1,952 bytes (ML-DSA-65), 2,592 bytes (ML-DSA-87)
- Private key size: 2,528 bytes (ML-DSA-44), 4,000 bytes (ML-DSA-65), 4,864 bytes (ML-DSA-87)
- Signature size: 2,420 bytes (ML-DSA-44), 3,309 bytes (ML-DSA-65), 4,627 bytes (ML-DSA-87)

These sizes are significantly larger than ECDSA, but they remain practical for most web applications. For applications that require frequent transmission of signatures, the larger signature size may impact bandwidth usage.

## 5.4 SLH-DSA Performance

Our SLH-DSA implementation offers both 'fast' and 'small' variants for different use cases. Figure 5.3 illustrates the performance of each variant:

The 'small' variants trade performance for reduced signature size, typically running 20-50 times slower than their 'fast' counterparts. SHAKE variants are available but run approximately 8 times slower than the SHA2 versions.

### 5.4.1 Key Generation Performance

SLH-DSA key generation is relatively efficient compared to signing operations:

- SHA2-128f: 425 operations per second
- SHA2-192f: 380 operations per second
- SHA2-256f: 335 operations per second

These performance levels are sufficient for most web applications, where key generation is typically an infrequent operation.

### 5.4.2 Signing Performance

SLH-DSA signing is significantly slower than ML-DSA signing, especially for higher security levels:

- SHA2-128f: 11.1 operations per second (90ms per operation)
- SHA2-192f: 6.25 operations per second (160ms per operation)
- SHA2-256f: 2.94 operations per second (340ms per operation)

These performance levels may be too slow for applications that require frequent signing operations, especially on client devices. However, they remain suitable for applications where signatures are generated infrequently, such as software release signing or certificate issuance.

### 5.4.3 Verification Performance

SLH-DSA verification is much faster than signing, making it suitable for most verification scenarios:

- SHA2-128f: 166.7 operations per second (6ms per operation)
- SHA2-192f: 111.1 operations per second (9ms per operation)
- SHA2-256f: 111.1 operations per second (9ms per operation)

These performance levels are suitable for most web applications, allowing for efficient verification of SLH-DSA signatures.

### 5.4.4 SLH-DSA Memory Usage

SLH-DSA has very small public keys but large signatures:

- Public key size: 32 bytes (SHA2-128f), 48 bytes (SHA2-192f), 64 bytes (SHA2-256f)
- Private key size: 64 bytes (SHA2-128f), 96 bytes (SHA2-192f), 128 bytes (SHA2-256f)
- Signature size: 17,088 bytes (SHA2-128f), 35,664 bytes (SHA2-192f), 49,856 bytes (SHA2-256f)

The extremely large signature sizes are a significant drawback of SLH-DSA, making it less suitable for applications that require frequent transmission of signatures. However, the small public and private key sizes are a major advantage for applications that need to store many keys.

## 5.5 Discussion and Security Analysis

The performance results demonstrate that our JavaScript implementation of NIST's post-quantum cryptographic standards is practical for most web applications. In this section, we discuss the implications of these results and analyze the security of our implementation.

### 5.5.1 Performance Implications

The performance of our implementation has several implications for web applications:

1. **Key Exchange and Encryption**: ML-KEM provides excellent performance for key exchange and encryption, with throughput comparable to or better than traditional algorithms. This makes it suitable for securing web communications, even in high-traffic scenarios.

2. **Digital Signatures**: ML-DSA offers reasonable performance for digital signatures, although slower than traditional algorithms. For most web applications, this performance is sufficient, but applications with very high signing throughput requirements may need to consider optimizations or hardware acceleration.

3. **Hash-Based Signatures**: SLH-DSA signing is significantly slower than other signature algorithms, making it less suitable for frequent signing operations. However, its strong security properties make it valuable for applications where security is paramount and signing is infrequent.

4. **Mobile and Low-End Devices**: Performance on mobile devices and low-end computers will be lower than the benchmarks reported here. Applications targeting these platforms should consider using the lower security parameter sets (ML-KEM-512, ML-DSA-44) where appropriate to ensure acceptable performance.

### 5.5.2 Security Analysis

Our implementation strictly adheres to the NIST standards, ensuring that it maintains the security properties specified in those standards. However, several security considerations are worth noting:

1. **Side-Channel Resistance**: Our implementation includes mitigations against timing attacks, but other side-channel attacks (such as power analysis or electromagnetic analysis) may still be possible in some environments. Applications with strict security requirements should consider additional mitigations specific to their deployment environment.

2. **Random Number Generation**: The security of our implementation depends on the quality of the random number generator provided by the platform. Applications should ensure that they are using a secure random number generator that provides sufficient entropy.

3. **Implementation Correctness**: Our implementation has been thoroughly tested against the test vectors provided by NIST, but the complexity of these algorithms means that subtle implementation errors could still exist. Continued testing and review are important to ensure the security of the implementation.

4. **Hybrid Approaches**: During the transition to post-quantum cryptography, many applications will use hybrid approaches that combine traditional and post-quantum algorithms. Our library supports such hybrid approaches, allowing for incremental adoption of post-quantum cryptography.

### 5.5.3 Recommendations for Adoption

Based on our performance and security analysis, we offer the following recommendations for organizations adopting post-quantum cryptography:

1. **Start with ML-KEM**: ML-KEM offers the best performance among the post-quantum algorithms and is suitable for most key exchange and encryption scenarios. It is a good starting point for organizations beginning the transition to post-quantum cryptography.

2. **Consider Security Requirements**: Organizations should carefully consider their security requirements when selecting parameter sets. For most applications, ML-KEM-768 and ML-DSA-65 provide a good balance of security and performance.

3. **Plan for Larger Key and Signature Sizes**: Post-quantum algorithms generally have larger key and signature sizes than traditional algorithms. Organizations should plan for increased storage and bandwidth requirements, especially for applications that store many keys or transmit many signatures.

4. **Implement Hybrid Approaches**: Where backward compatibility is required, organizations should implement hybrid approaches that combine traditional and post-quantum algorithms. This allows for a smooth transition while maintaining security against both classical and quantum threats.

5. **Monitor Standardization Developments**: The field of post-quantum cryptography is still evolving, and standards may be updated as new research emerges. Organizations should monitor developments in the field and be prepared to update their implementations as needed.
