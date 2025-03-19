# PQC: A JavaScript Implementation of NIST-Standardized Post-Quantum Cryptographic Algorithms

**A Research Project**

By: Nithin Ramkalava

## Copyright

© 2023 Nithin Ramkalava. All rights reserved.

This research represents the author's original work. No part of this research may be reproduced, distributed, or transmitted in any form or by any means, without the prior written permission of the author, except in the case of brief quotations embodied in critical reviews and certain other noncommercial uses permitted by copyright law.

## Acknowledgments

I would like to express my sincere gratitude to the cryptographic community at large, whose open research and dedication to advancing the field of post-quantum cryptography has made this work possible. Special thanks to the researchers behind the CRYSTALS-Kyber, CRYSTALS-Dilithium, and SPHINCS+ algorithms, whose pioneering work forms the foundation of the NIST standards that this research implements.

I am grateful to the NIST Post-Quantum Cryptography Standardization team for their rigorous process in evaluating and standardizing quantum-resistant cryptographic algorithms. Their detailed specifications and requirements have provided invaluable guidance for this implementation.

Thanks also to the developers of the open-source cryptographic libraries and tools that have informed this work, particularly the @noble/hashes library which provided essential cryptographic primitives for this implementation.

Finally, I would like to acknowledge the broader JavaScript community, whose commitment to making advanced technology accessible through web platforms continues to inspire my work in bringing post-quantum cryptography to web developers.

## Abstract

This research presents the development and implementation of "pqc," a comprehensive JavaScript library that implements the post-quantum cryptographic algorithms standardized by the National Institute of Standards and Technology (NIST). The library implements three distinct algorithms: ML-KEM (Module Lattice-based Key Encapsulation Mechanism, previously known as Kyber), ML-DSA (Module Lattice-based Digital Signature Algorithm, previously known as Dilithium), and SLH-DSA (Stateless Hash-based Digital Signature Algorithm, previously known as SPHINCS+).

The emergence of quantum computing poses a significant threat to current public-key cryptographic systems, which rely on mathematical problems that are vulnerable to quantum algorithms such as Shor's algorithm. This research addresses this challenge by providing a complete implementation of quantum-resistant algorithms in JavaScript, ensuring compatibility with both browser and Node.js environments.

The implementation follows the specifications outlined in FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA), with a focus on correctness, security, and usability. All standardized security levels of each algorithm are implemented, providing developers with flexibility in balancing security and performance requirements.

A key contribution of this research is the adaptation of these complex cryptographic algorithms to JavaScript, navigating challenges related to type limitations, numeric precision, and performance optimization in an interpreted language environment. The library employs techniques such as constant-time operations where possible and careful memory management to mitigate side-channel vulnerabilities, within the constraints of the JavaScript runtime.

Extensive testing validates the implementation's correctness against published test vectors, compatibility across different JavaScript environments, and performance characteristics under various operational scenarios. Performance analysis reveals acceptable performance for most practical applications, with key operations completing in milliseconds to seconds depending on the algorithm and security level.

The "pqc" library aims to facilitate the adoption of post-quantum cryptography in web applications by providing an accessible, standards-compliant implementation that developers can easily integrate into their projects. As quantum computing continues to advance, the availability of such implementations will become increasingly critical for maintaining the security of digital communications.

This research contributes to the broader effort of transitioning cryptographic systems to quantum-resistant algorithms, providing both a practical tool for developers and insights into the challenges and solutions involved in implementing post-quantum cryptography in JavaScript environments. 