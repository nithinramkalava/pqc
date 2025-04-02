# Chapter 4: Implementation

The 'pqc' library implements NIST's post-quantum cryptographic standards through a modular architecture that emphasizes code reusability, performance, and ease of use. This chapter details the library's structure, component interactions, implementation approach, and key considerations that guided our development process.

## 4.1 Library Architecture

The library is organized into five main JavaScript modules, each with a specific role in the implementation of the post-quantum cryptographic algorithms:

### 4.1.1 Algorithm Modules

- **ml-kem.js**: Implements the ML-KEM standard (FIPS 203) for key encapsulation
- **ml-dsa.js**: Implements the ML-DSA standard (FIPS 204) for digital signatures
- **slh-dsa.js**: Implements the SLH-DSA standard (FIPS 205) for hash-based signatures

Each algorithm module exports multiple instances corresponding to different security levels. For example, the ml-kem.js module exports:

```javascript
export const ml_kem512 = createKyber({
  ...opts,
  ...PARAMS[512],
});

export const ml_kem768 = createKyber({
  ...opts,
  ...PARAMS[768],
});

export const ml_kem1024 = createKyber({
  ...opts,
  ...PARAMS[1024],
});
```

This approach allows users to select the security level that best fits their requirements without having to understand the details of the underlying parameters.

### 4.1.2 Support Modules

- **_crystals.js**: Provides a shared foundation for both ML-KEM and ML-DSA implementations, including polynomial ring operations, NTT transformations, and bit coding operations
- **utils.js**: Offers general-purpose functions used across all implementations, such as byte manipulation, type conversion, and encoding utilities

The _crystals.js module is particularly important as it encapsulates the mathematical operations that are common to both ML-KEM and ML-DSA, reducing code duplication and ensuring consistent implementation of critical operations. It is initialized with algorithm-specific parameters:

```javascript
const { mod, nttZetas, NTT, bitsCoder } = genCrystals({
  N,
  Q,
  F,
  ROOT_OF_UNITY,
  newPoly,
  brvBits,
  isKyber: true,
});
```

### 4.1.3 Module Organization

Each module is structured to provide a clear separation of concerns:

1. **Parameters**: Defines the security parameters for different security levels
2. **Core Functions**: Implements the cryptographic operations
3. **Exported API**: Exposes a consistent interface for each algorithm

This organization makes the code easier to maintain and test, as each module has a well-defined responsibility and interface.

## 4.2 Core Components and Their Interactions

The core components of the library interact through well-defined interfaces that allow for efficient and secure implementation of the cryptographic algorithms.

### 4.2.1 Polynomial Arithmetic

Polynomial arithmetic is at the heart of the lattice-based algorithms (ML-KEM and ML-DSA). The implementation uses the Number-Theoretic Transform (NTT) for efficient polynomial multiplication:

```javascript
// Transform a polynomial to NTT domain
function toNTT(poly) {
  const result = newPoly();
  for (let i = 0; i < N; i++) {
    result[i] = poly[i];
  }
  NTT(result);
  return result;
}

// Multiply two polynomials in NTT domain
function multNTT(a, b) {
  const c = newPoly();
  for (let i = 0; i < N; i++) {
    c[i] = mod(a[i] * b[i]);
  }
  return c;
}
```

This implementation allows for efficient polynomial multiplication through coordinate-wise operations in the NTT domain, which is critical for the performance of the lattice-based algorithms.

### 4.2.2 Bit Encoding and Decoding

Both ML-KEM and ML-DSA require precise bit-level operations for compression and decompression of polynomials. The _crystals.js module provides these operations through a bitsCoder object:

```javascript
const bitsCoder = {
  // Compress a polynomial coefficient to d bits
  compress(x, d) {
    return Math.round((2**d / Q) * x) & ((1 << d) - 1);
  },
  
  // Decompress a d-bit value back to a coefficient
  decompress(x, d) {
    return Math.round((Q / 2**d) * x);
  }
};
```

These functions are used throughout the implementation to reduce the size of public keys and ciphertexts, which is important for practical use in bandwidth-constrained environments.

### 4.2.3 Hash Functions

Hash functions are used extensively in the implementation for key derivation, challenge generation, and message digest computation. The library uses the Web Crypto API when available and falls back to pure JavaScript implementations when necessary:

```javascript
// Compute a SHA-256 hash
async function sha256(data) {
  if (typeof crypto !== 'undefined' && crypto.subtle) {
    const buffer = await crypto.subtle.digest('SHA-256', toArrayBuffer(data));
    return new Uint8Array(buffer);
  } else {
    // Fallback to pure JavaScript implementation
    return jssha256(data);
  }
}
```

For SLH-DSA, which relies heavily on hash functions, the implementation includes optimized versions of SHA-2 and SHAKE to achieve acceptable performance.

### 4.2.4 Random Number Generation

Secure random number generation is critical for the security of cryptographic operations. The library uses platform-specific secure random number generators:

```javascript
function getRandomBytes(length) {
  const bytes = new Uint8Array(length);
  if (typeof crypto !== 'undefined' && crypto.getRandomValues) {
    crypto.getRandomValues(bytes);
  } else if (typeof require !== 'undefined') {
    const nodeCrypto = require('crypto');
    const nodeBytes = nodeCrypto.randomBytes(length);
    bytes.set(new Uint8Array(nodeBytes.buffer));
  } else {
    throw new Error('No secure random number generator available');
  }
  return bytes;
}
```

This approach ensures that the implementation uses the best available source of randomness on each platform.

## 4.3 Algorithm Implementations

Each algorithm is implemented according to its respective NIST standard, with careful attention to security, performance, and compliance with the specifications.

### 4.3.1 ML-KEM Implementation

The ML-KEM implementation follows FIPS 203, providing key generation, encapsulation, and decapsulation functions:

```javascript
const ml_kem = {
  ml_kem768: {
    // Generate a key pair
    keygen() {
      // Implementation follows FIPS 203
      // ...
      return { publicKey, secretKey };
    },
    
    // Encapsulate a shared secret
    encapsulate(publicKey) {
      // Implementation follows FIPS 203
      // ...
      return { cipherText, sharedSecret };
    },
    
    // Decapsulate a shared secret
    decapsulate(cipherText, secretKey) {
      // Implementation follows FIPS 203
      // ...
      return sharedSecret;
    }
  }
  // Other security levels...
};
```

The implementation includes all three parameter sets specified in FIPS 203: ML-KEM-512, ML-KEM-768, and ML-KEM-1024.

### 4.3.2 ML-DSA Implementation

The ML-DSA implementation follows FIPS 204, providing key generation, signing, and verification functions:

```javascript
const ml_dsa = {
  ml_dsa65: {
    // Generate a key pair
    keygen() {
      // Implementation follows FIPS 204
      // ...
      return { publicKey, secretKey };
    },
    
    // Sign a message
    sign(secretKey, message) {
      // Implementation follows FIPS 204
      // ...
      return signature;
    },
    
    // Verify a signature
    verify(publicKey, message, signature) {
      // Implementation follows FIPS 204
      // ...
      return isValid;
    }
  }
  // Other security levels...
};
```

The implementation includes all three parameter sets specified in FIPS 204: ML-DSA-44, ML-DSA-65, and ML-DSA-87. It also supports both deterministic and hedged variants of the signing algorithm, with the hedged variant being the default to mitigate side-channel attacks.

### 4.3.3 SLH-DSA Implementation

The SLH-DSA implementation follows FIPS 205, providing key generation, signing, and verification functions:

```javascript
const slh_dsa = {
  sha2_192f: {
    // Generate a key pair
    keygen() {
      // Implementation follows FIPS 205
      // ...
      return { publicKey, secretKey };
    },
    
    // Sign a message
    sign(secretKey, message) {
      // Implementation follows FIPS 205
      // ...
      return signature;
    },
    
    // Verify a signature
    verify(publicKey, message, signature) {
      // Implementation follows FIPS 205
      // ...
      return isValid;
    }
  }
  // Other variants...
};
```

The implementation includes both SHA-2 and SHAKE variants for hash-based signatures, with 'small' and 'fast' options for different use cases. The 'small' variants trade performance for reduced signature size, while the 'fast' variants prioritize performance at the cost of larger signatures.

## 4.4 Integration and Usage

The library is designed to be easily integrated into JavaScript projects through NPM, providing a simple and consistent API for all algorithms.

### 4.4.1 Installation

The library can be installed using NPM:

```bash
npm install pqc
```

Once installed, it can be imported into a JavaScript project:

```javascript
import { ml_kem, ml_dsa, slh_dsa, utils } from "pqc";
```

### 4.4.2 Basic Usage Examples

The following examples demonstrate the basic usage of each algorithm:

#### ML-KEM Example

```javascript
// Generate a key pair
const aliceKeys = ml_kem.ml_kem768.keygen();

// Bob encapsulates a shared secret using Alice's public key
const { cipherText, sharedSecret: bobShared } = ml_kem.ml_kem768.encapsulate(aliceKeys.publicKey);

// Alice decapsulates the shared secret using her private key
const aliceShared = ml_kem.ml_kem768.decapsulate(cipherText, aliceKeys.secretKey);

// aliceShared and bobShared are now equal and can be used as a symmetric key
```

#### ML-DSA Example

```javascript
// Generate a key pair
const keys = ml_dsa.ml_dsa65.keygen();

// Sign a message
const msg = utils.utf8ToBytes('Post Quantum Cryptography');
const sig = ml_dsa.ml_dsa65.sign(keys.secretKey, msg);

// Verify the signature
const isValid = ml_dsa.ml_dsa65.verify(keys.publicKey, msg, sig);
```

#### SLH-DSA Example

```javascript
// Generate a key pair
const keys = slh_dsa.sha2_192f.keygen();

// Sign a message
const msg = utils.utf8ToBytes('Post Quantum Cryptography');
const sig = slh_dsa.sha2_192f.sign(keys.secretKey, msg);

// Verify the signature
const isValid = slh_dsa.sha2_192f.verify(keys.publicKey, msg, sig);
```

### 4.4.3 Advanced Usage

The library also supports more advanced use cases, such as hybrid encryption and key exchange protocols:

#### Hybrid Encryption

```javascript
function encrypt(publicKey, message) {
  // Encapsulate a symmetric key
  const { cipherText, sharedSecret } = ml_kem.ml_kem768.encapsulate(publicKey);
  
  // Use the shared secret to encrypt the message with AES-GCM
  const iv = utils.getRandomBytes(12);
  const key = await crypto.subtle.importKey('raw', sharedSecret, { name: 'AES-GCM' }, false, ['encrypt']);
  const encrypted = await crypto.subtle.encrypt(
    { name: 'AES-GCM', iv },
    key,
    utils.utf8ToBytes(message)
  );
  
  // Return the encapsulated key and the encrypted message
  return {
    cipherText,
    iv,
    encrypted: new Uint8Array(encrypted)
  };
}

function decrypt(secretKey, { cipherText, iv, encrypted }) {
  // Decapsulate the symmetric key
  const sharedSecret = ml_kem.ml_kem768.decapsulate(cipherText, secretKey);
  
  // Use the shared secret to decrypt the message with AES-GCM
  const key = await crypto.subtle.importKey('raw', sharedSecret, { name: 'AES-GCM' }, false, ['decrypt']);
  const decrypted = await crypto.subtle.decrypt(
    { name: 'AES-GCM', iv },
    key,
    encrypted
  );
  
  // Return the decrypted message
  return utils.bytesToUtf8(new Uint8Array(decrypted));
}
```

#### Key Exchange Protocol

```javascript
// Alice generates a key pair
const aliceKeys = ml_kem.ml_kem768.keygen();

// Alice sends her public key to Bob
// ...

// Bob encapsulates a shared secret
const { cipherText, sharedSecret: bobShared } = ml_kem.ml_kem768.encapsulate(aliceKeys.publicKey);

// Bob sends the cipherText to Alice
// ...

// Alice decapsulates the shared secret
const aliceShared = ml_kem.ml_kem768.decapsulate(cipherText, aliceKeys.secretKey);

// Both Alice and Bob now have the same shared secret
```

## 4.5 Performance and Security Considerations

Throughout the implementation process, we made careful trade-offs between performance, security, and usability to ensure that the library is suitable for practical use in web applications.

### 4.5.1 Performance Optimizations

Several performance optimizations were applied to make the library efficient enough for practical use:

- **Efficient NTT Implementation**: The NTT implementation was optimized for JavaScript, using precomputed tables and efficient algorithms to minimize the computational cost of polynomial multiplication.

- **TypedArrays**: All byte operations use JavaScript TypedArrays for efficient memory management and manipulation.

- **Minimal Copying**: The implementation minimizes unnecessary copying of data, especially for large structures like the matrices used in ML-KEM and ML-DSA.

- **Precomputation**: Wherever possible, values that would be repeatedly computed are precomputed and stored for later use.

- **Optimized Hash Functions**: The hash functions, which are extensively used in all algorithms, were optimized for performance while maintaining security.

### 4.5.2 Security Considerations

Security was a primary concern throughout the implementation process, leading to several important design decisions:

- **Constant-Time Operations**: Critical operations that involve secret values are implemented in constant time to prevent timing attacks.

- **Secure Random Number Generation**: The implementation uses secure random number generators provided by the platform, rather than implementing its own.

- **Parameter Validation**: All inputs are validated to ensure they meet the requirements of the standards and to prevent misuse.

- **Memory Clearing**: Sensitive data is cleared from memory as soon as it is no longer needed to prevent potential exposure.

- **Error Handling**: Errors are handled in a way that does not reveal sensitive information or leave the system in an insecure state.

### 4.5.3 Trade-offs and Considerations

Several trade-offs were made during the implementation process:

- **Browser Compatibility**: The implementation prioritizes compatibility with modern browsers and Node.js environments, which may limit performance in some older environments.

- **Size vs. Performance**: In some cases, code size was traded for performance, especially in performance-critical operations like the NTT.

- **API Simplicity vs. Flexibility**: The API was designed to be simple and intuitive, which may limit flexibility for advanced use cases.

- **Synchronous vs. Asynchronous**: The API is primarily synchronous for simplicity, but asynchronous alternatives are provided for operations that may be slow or that use browser APIs that are only available asynchronously.

These trade-offs were carefully considered to ensure that the library is suitable for its intended purpose: providing practical, secure post-quantum cryptography for web applications.
