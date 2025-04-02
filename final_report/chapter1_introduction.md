# Chapter 1: Introduction

## 1.1 Background

The foundation of modern internet security relies heavily on public-key cryptography, particularly Rivest-Shamir-Adleman (RSA) encryption. This system, developed in 1977, revolutionized secure communication by enabling private information exchange without requiring pre-shared secret keys. RSA's security is based on the mathematical challenge of factoring large numbers into their prime components. For instance, while multiplying two prime numbers is computationally straightforward, the reverse operation—finding the original prime factors of their product—becomes exponentially more difficult as the numbers grow larger.

Modern RSA implementations typically utilize prime numbers approximately 313 digits in length. Using classical computers and the most efficient known algorithm (the General Number Field Sieve), factoring products of such primes would require approximately 16 million years. However, quantum computers fundamentally alter this security landscape through their unique computational capabilities.

Unlike classical bits that exist in either 0 or 1 state, quantum bits (qubits) can exist in a superposition of both states simultaneously. This property enables quantum computers to perform parallel computations that are impossible for classical computers. With n qubits, a quantum computer can represent 2^n states simultaneously, allowing for the processing of an exponentially large number of possibilities. For example:

- 2 qubits: 4 simultaneous states
- 3 qubits: 8 simultaneous states
- 20 qubits: Over 1 million simultaneous states
- 300 qubits: More states than particles in the observable universe

## 1.2 The Quantum Threat

In 1994, Peter Shor demonstrated that quantum computers could efficiently factor large numbers using quantum Fourier transforms, essentially breaking RSA encryption. This capability has led to a concerning security threat known as "Store Now, Decrypt Later" (SNDL), where adversaries collect and store currently encrypted data, anticipating future quantum capabilities to decrypt it.

The quantum approach to factoring uses Shor's algorithm, which can be simplified into these key steps:

1. Creation of quantum superposition
2. Application of quantum Fourier transform
3. Period finding in modular arithmetic
4. Classical post-processing to derive prime factors

This quantum advantage applies not only to RSA but also to other widely deployed public-key cryptosystems like Elliptic Curve Cryptography (ECC). These systems form the backbone of secure communication across the internet, protecting everything from financial transactions to personal data. Current NIST public-key cryptographic standards, including SP 800-56A (Diffie-Hellman, ECDH), SP 800-56B (RSA encryption), and FIPS 186 (RSA, DSA, and ECDSA signatures), are all vulnerable to attacks from large-scale quantum computers.

While symmetric-key cryptography (AES, SHA) would also be affected by quantum computing through Grover's algorithm, the impact is less dramatic. Doubling the key length is sufficient to maintain security levels against quantum attacks for these algorithms.

## 1.3 Post-Quantum Cryptography Solutions

To address these vulnerabilities, the National Institute of Standards and Technology (NIST) initiated a standardization process for post-quantum cryptographic algorithms. According to a recent directive, "The United States must prioritize the transition of cryptographic systems to quantum-resistant cryptography, with the goal of mitigating as much of the quantum risk as is feasible by 2035."

Among the selected solutions, lattice-based cryptography has emerged as a promising approach, particularly through the CRYSTALS-Kyber and CRYSTALS-Dilithium algorithms, which form the basis for two of the recently standardized FIPS algorithms: ML-KEM (Module-Lattice-based Key Encapsulation Mechanism) and ML-DSA (Module-Lattice-based Digital Signature Algorithm).

Lattice-based cryptography operates on mathematical structures called lattices, which are sets of points in n-dimensional space with a periodic structure. The security of these systems relies on two computationally hard problems:

- The Shortest Vector Problem (SVP): Finding the shortest non-zero vector in a lattice
- The Closest Vector Problem (CVP): Finding the lattice point closest to a given point in space

These problems become exponentially harder as the dimension of the lattice increases, making them resistant to both classical and quantum attacks. In practical implementations:

- ML-KEM (based on CRYSTALS-Kyber) uses Module Learning With Errors (MLWE) for key encapsulation
- ML-DSA (based on CRYSTALS-Dilithium) employs Module Learning With Rounding (MLWR) for digital signatures

Additionally, NIST has standardized SLH-DSA (based on SPHINCS+), which uses hash-based cryptography as an alternative approach to quantum-resistant security.

## 1.4 Problem Statement

Despite the advancement in post-quantum cryptographic algorithms and their standardization by NIST, there remains a significant gap in the availability of practical, ready-to-use implementations for web developers. The transition to quantum-resistant cryptography requires not only theoretical advancements but also practical tools that can be integrated into existing systems with minimal disruption.

Current web applications rely heavily on JavaScript for cryptographic operations, yet there is a lack of comprehensive JavaScript libraries that implement the newly standardized NIST post-quantum algorithms with sufficient performance for practical use. This gap hampers the adoption of quantum-resistant cryptography in web applications, leaving them vulnerable to future quantum attacks.

## 1.5 Research Objectives

This project aims to bridge the gap between theoretical post-quantum cryptography and practical web application security by developing a comprehensive JavaScript implementation of NIST's standardized post-quantum algorithms. Specifically, our objectives include:

1. Implementing ML-KEM, ML-DSA, and SLH-DSA algorithms in JavaScript following NIST's Federal Information Processing Standards (FIPS)

2. Optimizing the implementation for performance while maintaining security guarantees, making it suitable for real-world web applications

3. Creating a developer-friendly API that allows seamless integration with existing web development frameworks and practices

4. Providing comprehensive documentation and usage examples to facilitate adoption

5. Conducting performance benchmarking to assess the practicality of the implementation across different use cases

6. Packaging the implementation as an NPM module for easy distribution and integration into JavaScript projects

By achieving these objectives, we aim to contribute to the broader effort of transitioning cryptographic systems to quantum-resistant alternatives before large-scale quantum computers become a reality, helping to secure the digital infrastructure against future quantum threats.
