# 8. Appendices

## Appendix A: API Documentation

### A.1 Core API

#### A.1.1 ML-KEM API

```javascript
/**
 * Generates a key pair for the ML-KEM algorithm.
 * 
 * @param {string} params - Parameter set to use: "512", "768", or "1024"
 * @returns {Promise<{publicKey: Uint8Array, secretKey: Uint8Array}>} The generated key pair
 */
mlkem.generateKeyPair(params = "768")

/**
 * Encapsulates a shared secret using the recipient's public key.
 * 
 * @param {Uint8Array} publicKey - Recipient's ML-KEM public key
 * @param {string} params - Parameter set to use: "512", "768", or "1024"
 * @returns {Promise<{ciphertext: Uint8Array, sharedSecret: Uint8Array}>} The ciphertext and shared secret
 */
mlkem.encapsulate(publicKey, params = "768")

/**
 * Decapsulates a shared secret using the recipient's secret key.
 * 
 * @param {Uint8Array} ciphertext - Ciphertext encapsulating the shared secret
 * @param {Uint8Array} secretKey - Recipient's ML-KEM secret key
 * @param {string} params - Parameter set to use: "512", "768", or "1024"
 * @returns {Promise<Uint8Array>} The decapsulated shared secret
 */
mlkem.decapsulate(ciphertext, secretKey, params = "768")
```

#### A.1.2 ML-DSA API

```javascript
/**
 * Generates a key pair for the ML-DSA algorithm.
 * 
 * @param {string} params - Parameter set to use: "44", "65", or "87"
 * @returns {Promise<{publicKey: Uint8Array, secretKey: Uint8Array}>} The generated key pair
 */
mldsa.generateKeyPair(params = "65")

/**
 * Signs a message using the ML-DSA algorithm.
 * 
 * @param {Uint8Array} message - Message to sign
 * @param {Uint8Array} secretKey - Signer's ML-DSA secret key
 * @param {string} params - Parameter set to use: "44", "65", or "87"
 * @param {Object} options - Optional parameters
 * @param {boolean} options.deterministic - Whether to use deterministic signing (default: false)
 * @returns {Promise<Uint8Array>} The generated signature
 */
mldsa.sign(message, secretKey, params = "65", options = {})

/**
 * Verifies a signature using the ML-DSA algorithm.
 * 
 * @param {Uint8Array} message - Message that was signed
 * @param {Uint8Array} signature - Signature to verify
 * @param {Uint8Array} publicKey - Signer's ML-DSA public key
 * @param {string} params - Parameter set to use: "44", "65", or "87"
 * @returns {Promise<boolean>} Whether the signature is valid
 */
mldsa.verify(message, signature, publicKey, params = "65")
```

#### A.1.3 SLH-DSA API

```javascript
/**
 * Generates a key pair for the SLH-DSA algorithm.
 * 
 * @param {string} params - Parameter set to use: "128s", "128f", "192s", "192f", "256s", or "256f"
 * @returns {Promise<{publicKey: Uint8Array, secretKey: Uint8Array}>} The generated key pair
 */
slhdsa.generateKeyPair(params = "128s")

/**
 * Signs a message using the SLH-DSA algorithm.
 * 
 * @param {Uint8Array} message - Message to sign
 * @param {Uint8Array} secretKey - Signer's SLH-DSA secret key
 * @param {string} params - Parameter set to use: "128s", "128f", "192s", "192f", "256s", or "256f"
 * @returns {Promise<Uint8Array>} The generated signature
 */
slhdsa.sign(message, secretKey, params = "128s")

/**
 * Verifies a signature using the SLH-DSA algorithm.
 * 
 * @param {Uint8Array} message - Message that was signed
 * @param {Uint8Array} signature - Signature to verify
 * @param {Uint8Array} publicKey - Signer's SLH-DSA public key
 * @param {string} params - Parameter set to use: "128s", "128f", "192s", "192f", "256s", or "256f"
 * @returns {Promise<boolean>} Whether the signature is valid
 */
slhdsa.verify(message, signature, publicKey, params = "128s")
```

### A.2 Utility API

#### A.2.1 Random Number Generation

```javascript
/**
 * Generates cryptographically secure random bytes.
 * 
 * @param {number} length - Number of random bytes to generate
 * @returns {Uint8Array} The generated random bytes
 */
utils.random.getRandomBytes(length)

/**
 * Generates a random integer within the specified range.
 * 
 * @param {number} min - Minimum value (inclusive)
 * @param {number} max - Maximum value (exclusive)
 * @returns {number} The generated random integer
 */
utils.random.getRandomInt(min, max)
```

#### A.2.2 Encoding and Serialization

```javascript
/**
 * Encodes a key object to bytes.
 * 
 * @param {Object} key - Key object to encode
 * @param {string} algorithm - Algorithm: "mlkem", "mldsa", or "slhdsa"
 * @param {string} keyType - Key type: "public" or "secret"
 * @returns {Uint8Array} The encoded key
 */
utils.encoding.encodeKey(key, algorithm, keyType)

/**
 * Decodes bytes to a key object.
 * 
 * @param {Uint8Array} bytes - Encoded key bytes
 * @param {string} algorithm - Algorithm: "mlkem", "mldsa", or "slhdsa"
 * @param {string} keyType - Key type: "public" or "secret"
 * @returns {Object} The decoded key object
 */
utils.encoding.decodeKey(bytes, algorithm, keyType)
```

### A.3 Advanced API

#### A.3.1 Hybrid Cryptography

```javascript
/**
 * Performs hybrid key encapsulation using both post-quantum and classical algorithms.
 * 
 * @param {Object} pqPublicKey - Post-quantum public key
 * @param {Object} classicPublicKey - Classical public key
 * @param {Object} options - Options for the encapsulation
 * @returns {Promise<{ciphertext: Uint8Array, sharedSecret: Uint8Array}>} The ciphertext and shared secret
 */
hybrid.encapsulate(pqPublicKey, classicPublicKey, options)

/**
 * Decapsulates a hybrid ciphertext to recover the shared secret.
 * 
 * @param {Uint8Array} ciphertext - Hybrid ciphertext
 * @param {Object} pqSecretKey - Post-quantum secret key
 * @param {Object} classicSecretKey - Classical secret key
 * @param {Object} options - Options for the decapsulation
 * @returns {Promise<Uint8Array>} The decapsulated shared secret
 */
hybrid.decapsulate(ciphertext, pqSecretKey, classicSecretKey, options)
```

## Appendix B: Sample Applications

### B.1 Secure File Encryption

```javascript
// Example: Using ML-KEM for secure file encryption
async function encryptFile(file, recipientPublicKey) {
  // Read file as ArrayBuffer
  const fileBuffer = await readFileAsArrayBuffer(file);
  
  // Generate a random data encryption key
  const dataKey = window.crypto.getRandomValues(new Uint8Array(32));
  
  // Encapsulate the data key using ML-KEM
  const { ciphertext, sharedSecret } = await pqc.mlkem.encapsulate(recipientPublicKey);
  
  // Derive encryption key from shared secret
  const encryptionKey = await deriveKey(sharedSecret);
  
  // Encrypt file with derived key using AES-GCM
  const iv = window.crypto.getRandomValues(new Uint8Array(12));
  const encryptedContent = await window.crypto.subtle.encrypt(
    { name: 'AES-GCM', iv },
    encryptionKey,
    fileBuffer
  );
  
  // Combine ciphertext, IV, and encrypted content
  return combineResults(ciphertext, iv, new Uint8Array(encryptedContent));
}

async function decryptFile(encryptedData, secretKey) {
  // Extract ciphertext, IV, and encrypted content
  const { ciphertext, iv, encryptedContent } = extractComponents(encryptedData);
  
  // Decapsulate the shared secret
  const sharedSecret = await pqc.mlkem.decapsulate(ciphertext, secretKey);
  
  // Derive decryption key from shared secret
  const decryptionKey = await deriveKey(sharedSecret);
  
  // Decrypt file with derived key
  const decryptedContent = await window.crypto.subtle.decrypt(
    { name: 'AES-GCM', iv },
    decryptionKey,
    encryptedContent
  );
  
  return new Uint8Array(decryptedContent);
}
```

### B.2 Secure Messaging Protocol

```javascript
// Example: Post-quantum secure messaging protocol
class SecureMessenger {
  async initialize() {
    // Generate ML-KEM key pair for key exchanges
    const kemPair = await pqc.mlkem.generateKeyPair("768");
    this.kemPublicKey = kemPair.publicKey;
    this.kemSecretKey = kemPair.secretKey;
    
    // Generate ML-DSA key pair for message signing
    const dsaPair = await pqc.mldsa.generateKeyPair("65");
    this.dsaPublicKey = dsaPair.publicKey;
    this.dsaSecretKey = dsaPair.secretKey;
    
    // Initialize session cache
    this.sessions = new Map();
  }
  
  // Establish secure session with another user
  async establishSession(recipientKemPublicKey, recipientDsaPublicKey) {
    // Generate and encapsulate a session key
    const { ciphertext, sharedSecret } = await pqc.mlkem.encapsulate(recipientKemPublicKey);
    
    // Derive session keys from shared secret
    const { encryptionKey, macKey } = await this.deriveSessionKeys(sharedSecret);
    
    // Store session information
    const sessionId = generateSessionId();
    this.sessions.set(sessionId, {
      encryptionKey,
      macKey,
      recipientDsaPublicKey
    });
    
    return {
      sessionId,
      ciphertext
    };
  }
  
  // Accept a session from another user
  async acceptSession(ciphertext, senderDsaPublicKey) {
    // Decapsulate the shared secret
    const sharedSecret = await pqc.mlkem.decapsulate(ciphertext, this.kemSecretKey);
    
    // Derive session keys from shared secret
    const { encryptionKey, macKey } = await this.deriveSessionKeys(sharedSecret);
    
    // Store session information
    const sessionId = generateSessionId();
    this.sessions.set(sessionId, {
      encryptionKey,
      macKey,
      recipientDsaPublicKey: senderDsaPublicKey
    });
    
    return sessionId;
  }
  
  // Send a secure message
  async sendMessage(sessionId, message) {
    const session = this.sessions.get(sessionId);
    if (!session) throw new Error("Invalid session");
    
    // Encrypt the message
    const iv = window.crypto.getRandomValues(new Uint8Array(12));
    const messageBytes = new TextEncoder().encode(message);
    const encryptedMessage = await window.crypto.subtle.encrypt(
      { name: 'AES-GCM', iv },
      session.encryptionKey,
      messageBytes
    );
    
    // Sign the encrypted message
    const dataToSign = concatBytes(iv, new Uint8Array(encryptedMessage));
    const signature = await pqc.mldsa.sign(dataToSign, this.dsaSecretKey);
    
    return {
      iv,
      encryptedMessage: new Uint8Array(encryptedMessage),
      signature
    };
  }
  
  // Receive and verify a secure message
  async receiveMessage(sessionId, { iv, encryptedMessage, signature }) {
    const session = this.sessions.get(sessionId);
    if (!session) throw new Error("Invalid session");
    
    // Verify the signature
    const dataToVerify = concatBytes(iv, encryptedMessage);
    const isValid = await pqc.mldsa.verify(
      dataToVerify,
      signature,
      session.recipientDsaPublicKey
    );
    
    if (!isValid) throw new Error("Invalid signature");
    
    // Decrypt the message
    const decryptedMessage = await window.crypto.subtle.decrypt(
      { name: 'AES-GCM', iv },
      session.encryptionKey,
      encryptedMessage
    );
    
    return new TextDecoder().decode(decryptedMessage);
  }
  
  // Helper method to derive session keys
  async deriveSessionKeys(sharedSecret) {
    const keyMaterial = await window.crypto.subtle.importKey(
      'raw',
      sharedSecret,
      { name: 'HKDF' },
      false,
      ['deriveBits', 'deriveKey']
    );
    
    const encryptionKey = await window.crypto.subtle.deriveKey(
      { name: 'HKDF', info: new TextEncoder().encode('encryption'), salt: new Uint8Array(0), hash: 'SHA-256' },
      keyMaterial,
      { name: 'AES-GCM', length: 256 },
      false,
      ['encrypt', 'decrypt']
    );
    
    const macKeyBits = await window.crypto.subtle.deriveBits(
      { name: 'HKDF', info: new TextEncoder().encode('mac'), salt: new Uint8Array(0), hash: 'SHA-256' },
      keyMaterial,
      256
    );
    
    const macKey = await window.crypto.subtle.importKey(
      'raw',
      macKeyBits,
      { name: 'HMAC', hash: 'SHA-256' },
      false,
      ['sign', 'verify']
    );
    
    return { encryptionKey, macKey };
  }
}
```

### B.3 Document Signing Application

```javascript
// Example: Post-quantum document signing application
class DocumentSigner {
  async initialize() {
    // Generate ML-DSA key pair for document signing
    const dsaPair = await pqc.mldsa.generateKeyPair("65");
    this.dsaPublicKey = dsaPair.publicKey;
    this.dsaSecretKey = dsaPair.secretKey;
    
    // Also generate SLH-DSA key pair for long-term document signing
    const slhPair = await pqc.slhdsa.generateKeyPair("128s");
    this.slhPublicKey = slhPair.publicKey;
    this.slhSecretKey = slhPair.secretKey;
  }
  
  // Sign a document with ML-DSA (faster, slightly larger signatures)
  async signDocumentFast(document) {
    const documentHash = await this.hashDocument(document);
    const signature = await pqc.mldsa.sign(documentHash, this.dsaSecretKey);
    
    return {
      document,
      signature,
      publicKey: this.dsaPublicKey,
      algorithm: 'mldsa',
      params: '65',
      timestamp: new Date().toISOString()
    };
  }
  
  // Sign a document with SLH-DSA (slower, more conservative security)
  async signDocumentConservative(document) {
    const documentHash = await this.hashDocument(document);
    const signature = await pqc.slhdsa.sign(documentHash, this.slhSecretKey);
    
    return {
      document,
      signature,
      publicKey: this.slhPublicKey,
      algorithm: 'slhdsa',
      params: '128s',
      timestamp: new Date().toISOString()
    };
  }
  
  // Verify a signed document
  async verifySignedDocument(signedDoc) {
    const { document, signature, publicKey, algorithm, params } = signedDoc;
    const documentHash = await this.hashDocument(document);
    
    let isValid;
    if (algorithm === 'mldsa') {
      isValid = await pqc.mldsa.verify(documentHash, signature, publicKey, params);
    } else if (algorithm === 'slhdsa') {
      isValid = await pqc.slhdsa.verify(documentHash, signature, publicKey, params);
    } else {
      throw new Error(`Unsupported algorithm: ${algorithm}`);
    }
    
    return {
      isValid,
      document,
      timestamp: signedDoc.timestamp
    };
  }
  
  // Helper method to hash a document
  async hashDocument(document) {
    let documentData;
    if (typeof document === 'string') {
      documentData = new TextEncoder().encode(document);
    } else if (document instanceof Uint8Array) {
      documentData = document;
    } else if (document instanceof ArrayBuffer) {
      documentData = new Uint8Array(document);
    } else if (document instanceof Blob) {
      documentData = new Uint8Array(await document.arrayBuffer());
    } else {
      throw new Error('Unsupported document type');
    }
    
    const hashBuffer = await window.crypto.subtle.digest('SHA-256', documentData);
    return new Uint8Array(hashBuffer);
  }
}
```

## Appendix C: Implementation Details

### C.1 Polynomial Arithmetic Implementation

The core of the lattice-based algorithms (ML-KEM and ML-DSA) relies on efficient polynomial arithmetic. Below is the implementation of key polynomial operations:

```javascript
// Polynomial multiplication using NTT
function multiplyPolynomials(a, b, context) {
  // Convert to NTT domain if not already
  const aNTT = a.isNTT ? a : context.ntt.toNTT(a);
  const bNTT = b.isNTT ? b : context.ntt.toNTT(b);
  
  // Point-wise multiplication in NTT domain
  const resultNTT = new Int32Array(context.n);
  for (let i = 0; i < context.n; i++) {
    resultNTT[i] = context.montMul(aNTT.coeffs[i], bNTT.coeffs[i]);
  }
  
  // Convert back from NTT domain
  const result = context.ntt.fromNTT({
    coeffs: resultNTT,
    isNTT: true
  });
  
  return result;
}

// Optimized Number Theoretic Transform implementation
class NTT {
  constructor(n, q) {
    this.n = n;
    this.q = q;
    
    // Precompute twiddle factors
    this.zetas = this.precomputeTwiddles();
    this.zetasInv = this.precomputeInverseTwiddles();
    
    // Precompute bit-reversal table
    this.bitrevTable = this.precomputeBitReversal();
  }
  
  toNTT(poly) {
    const result = new Int32Array(this.n);
    result.set(poly.coeffs);
    
    // Apply bit-reversal permutation
    this.bitReverseArray(result);
    
    // Cooley-Tukey butterfly
    let len = 2;
    while (len <= this.n) {
      const halfLen = len >> 1;
      const tableOffset = this.n / len;
      
      for (let start = 0; start < this.n; start += len) {
        const zeta = this.zetas[tableOffset];
        
        for (let j = start; j < start + halfLen; j++) {
          const t = this.montMul(zeta, result[j + halfLen]);
          result[j + halfLen] = this.montSub(result[j], t);
          result[j] = this.montAdd(result[j], t);
        }
      }
      
      len <<= 1;
    }
    
    return {
      coeffs: result,
      isNTT: true
    };
  }
  
  fromNTT(poly) {
    const result = new Int32Array(this.n);
    result.set(poly.coeffs);
    
    // Inverse NTT algorithm (Gentleman-Sande butterfly)
    let len = this.n;
    while (len >= 2) {
      const halfLen = len >> 1;
      const tableOffset = this.n / len;
      
      for (let start = 0; start < this.n; start += len) {
        const zetaInv = this.zetasInv[tableOffset];
        
        for (let j = start; j < start + halfLen; j++) {
          const t = result[j];
          result[j] = this.montAdd(t, result[j + halfLen]);
          result[j + halfLen] = this.montSub(t, result[j + halfLen]);
          result[j + halfLen] = this.montMul(zetaInv, result[j + halfLen]);
        }
      }
      
      len >>= 1;
    }
    
    // Apply bit-reversal permutation
    this.bitReverseArray(result);
    
    // Multiply by n^-1 mod q
    const nInv = this.computeNInverse();
    for (let i = 0; i < this.n; i++) {
      result[i] = this.montMul(result[i], nInv);
    }
    
    return {
      coeffs: result,
      isNTT: false
    };
  }
  
  // Helper methods
  montMul(a, b) {
    // Montgomery multiplication
    const res = (a * b) % this.q;
    return res >= 0 ? res : res + this.q;
  }
  
  montAdd(a, b) {
    const res = (a + b) % this.q;
    return res >= 0 ? res : res + this.q;
  }
  
  montSub(a, b) {
    const res = (a - b) % this.q;
    return res >= 0 ? res : res + this.q;
  }
  
  // Additional helper methods for precomputation omitted for brevity
}
```

### C.2 Hash Tree Implementation for SLH-DSA

The stateless hash-based signature algorithm (SLH-DSA) relies on efficient hash tree operations:

```javascript
// Merkle tree implementation for SLH-DSA
class MerkleTree {
  constructor(height, hashFunction) {
    this.height = height;
    this.hashFunction = hashFunction;
    this.layers = new Array(height + 1);
  }
  
  // Generate a tree from a seed
  async generateFromSeed(seed) {
    // Generate leaf values from seed
    const leafCount = 1 << this.height;
    this.layers[this.height] = new Array(leafCount);
    
    for (let i = 0; i < leafCount; i++) {
      const leafSeed = await this.expandSeed(seed, i);
      this.layers[this.height][i] = await this.hashFunction(leafSeed);
    }
    
    // Build tree from bottom up
    for (let layer = this.height - 1; layer >= 0; layer--) {
      const nodeCount = 1 << layer;
      this.layers[layer] = new Array(nodeCount);
      
      for (let i = 0; i < nodeCount; i++) {
        const left = this.layers[layer + 1][2 * i];
        const right = this.layers[layer + 1][2 * i + 1];
        this.layers[layer][i] = await this.hashFunction(
          this.concatWithIndex(layer, i, left, right)
        );
      }
    }
    
    return this.layers[0][0]; // Root hash
  }
  
  // Generate authentication path for a leaf
  getAuthPath(index) {
    const authPath = new Array(this.height);
    
    for (let layer = this.height; layer > 0; layer--) {
      const siblingIndex = index ^ 1; // XOR with 1 to get sibling
      authPath[this.height - layer] = this.layers[layer][siblingIndex];
      index >>= 1; // Move up one layer
    }
    
    return authPath;
  }
  
  // Verify an authentication path
  async verifyAuthPath(rootHash, index, leafValue, authPath) {
    let currentHash = leafValue;
    
    for (let i = 0; i < authPath.length; i++) {
      const layer = this.height - i;
      const nodeIndex = index >> i;
      const isRightChild = nodeIndex & 1;
      
      const left = isRightChild ? authPath[i] : currentHash;
      const right = isRightChild ? currentHash : authPath[i];
      
      currentHash = await this.hashFunction(
        this.concatWithIndex(layer - 1, nodeIndex >> 1, left, right)
      );
    }
    
    return this.constantTimeEquals(currentHash, rootHash);
  }
  
  // Helper methods
  async expandSeed(seed, index) {
    const indexBuffer = new Uint8Array(4);
    new DataView(indexBuffer.buffer).setUint32(0, index, true);
    return await this.hashFunction(this.concatBytes(seed, indexBuffer));
  }
  
  concatWithIndex(layer, index, left, right) {
    const result = new Uint8Array(left.length + right.length + 6);
    result.set(new Uint8Array([layer, 0]));
    new DataView(result.buffer).setUint32(2, index, true);
    result.set(left, 6);
    result.set(right, 6 + left.length);
    return result;
  }
  
  concatBytes(...arrays) {
    const totalLength = arrays.reduce((sum, arr) => sum + arr.length, 0);
    const result = new Uint8Array(totalLength);
    let offset = 0;
    for (const arr of arrays) {
      result.set(arr, offset);
      offset += arr.length;
    }
    return result;
  }
  
  constantTimeEquals(a, b) {
    if (a.length !== b.length) return false;
    let result = 0;
    for (let i = 0; i < a.length; i++) {
      result |= a[i] ^ b[i];
    }
    return result === 0;
  }
}
```

### C.3 Constant-Time Operations

To protect against timing side-channel attacks, the library implements constant-time operations for critical functions:

```javascript
// Constant-time comparison of two Uint8Arrays
function constantTimeEquals(a, b) {
  if (a.length !== b.length) return false;
  
  let result = 0;
  for (let i = 0; i < a.length; i++) {
    result |= a[i] ^ b[i];
  }
  
  return result === 0;
}

// Constant-time selection between two values
function constantTimeSelect(condition, a, b) {
  // Convert boolean condition to 0xFF (true) or 0x00 (false)
  const mask = -(condition ? 1 : 0);
  
  return (mask & a) | (~mask & b);
}

// Constant-time conditional swap of array elements
function constantTimeConditionalSwap(arr, i, j, condition) {
  const mask = -(condition ? 1 : 0);
  
  const temp = (arr[i] ^ arr[j]) & mask;
  arr[i] ^= temp;
  arr[j] ^= temp;
}

// Constant-time bounds check for polynomial coefficients
function isWithinBoundsConstantTime(coeffs, lowerBound, upperBound) {
  let result = 1;
  
  for (let i = 0; i < coeffs.length; i++) {
    // Check if coeff < lowerBound or coeff > upperBound
    const belowLower = coeffs[i] < lowerBound ? 1 : 0;
    const aboveUpper = coeffs[i] > upperBound ? 1 : 0;
    
    // OR the result with any out-of-bounds condition
    result &= ~(belowLower | aboveUpper);
  }
  
  return result === 1;
}
``` 