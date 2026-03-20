# LAB 1 - Introduction to OpenSSL: Asymmetric Cryptography

**Course:** Introduction to Cybersecurity  
**Date:** March 20, 2026

---

## 1. Introduction & Setup

### 1.1 Directory Structure

```
LAB1/
├── Alice/
│   ├── AliceDocument
│   ├── AliceDocumentEncrypted
│   ├── AlicePrivateKey
│   ├── AlicePublicKey
│   ├── AliceSignature
│   ├── AuthData
│   ├── BobPublicKey
│   ├── HashAuthData
│   ├── LargeFile
│   └── LargeFileEncrypted
└── Bob/
    ├── AliceDocumentDecrypted
    ├── AliceDocumentEncrypted
    ├── AlicePublicKey
    ├── AliceSignature
    ├── AuthData
    ├── BobPrivateKey
    ├── BobPublicKey
    ├── HashAuthData
    └── HashBob
```

### 1.2 Creating Alice's Key Pair

```bash
# Generate RSA key pair (2048 bits)
openssl genrsa -out AliceKeyPair 2048

# Extract public key
openssl rsa -in AliceKeyPair -pubout -out AlicePublicKey

# Rename key pair file to private key
mv AliceKeyPair AlicePrivateKey
```

**Result:** Two files created: `AlicePrivateKey` (1708 bytes) and `AlicePublicKey` (451 bytes).

### 1.3 Creating Alice's Document

```bash
echo "Hello Bob, I'm Alice" > AliceDocument
```

---

## 2. Exercise: Asymmetric Cryptography (10 points)

### 2.1 Creating Bob's Key Pair (1.5 pt)

Same procedure as Alice:

```bash
cd /home/nicog/SSL/LAB1/Bob

# Generate RSA key pair
openssl genrsa -out BobKeyPair 2048

# Extract public key
openssl rsa -in BobKeyPair -pubout -out BobPublicKey

# Rename to private key
mv BobKeyPair BobPrivateKey
```

**Result:** Two files created: `BobPrivateKey` (1704 bytes) and `BobPublicKey` (451 bytes).

```
$ ls -la
-rw------- 1 nicog nicog 1704 BobPrivateKey
-rw-rw-r-- 1 nicog nicog  451 BobPublicKey
```

### 2.2 Encrypting AliceDocument with Bob's Public Key

#### Go back to LAB1 and access Alice's folder (0.25 pt)

```bash
cd ..
cd Alice
```

#### Copy Bob's public key to Alice's folder and verify (0.25 pt)

```bash
cp /home/nicog/SSL/LAB1/Bob/BobPublicKey /home/nicog/SSL/LAB1/Alice/
ls -la
```

**Result:** `BobPublicKey` is now present in Alice's folder.

#### Encrypt AliceDocument

```bash
openssl rsautl -encrypt -in AliceDocument -pubin -inkey BobPublicKey -out AliceDocumentEncrypted
```

#### Check AliceDocumentEncrypted created (0.25 pt)

```bash
$ ls -la AliceDocumentEncrypted
-rw-rw-r-- 1 nicog nicog 256 AliceDocumentEncrypted
```

**Result:** File created successfully (256 bytes, matching RSA 2048-bit key output size).

#### Check content of AliceDocumentEncrypted (0.25 pt)

```bash
$ xxd AliceDocumentEncrypted | head -5
00000000: 9c46 9a1f 66ee 777c f490 0e03 0bed d661  .F..f.w|.......a
00000010: f4ea dfac 1c08 ff80 e518 27e6 1a7c 3fde  ..........'..|?.
00000020: 3e0e d4b2 76cc 7ba9 b825 3660 dac9 ce34  >...v.{..%6`...4
00000030: 75b4 0f85 c90a 8eea 14e6 2a97 35a3 a177  u.........*.5..w
00000040: 022f 2b0b 2362 855e e7c7 e175 135c c740  ./+.#b.^...u.\.@
```

**Observation:** The content of `AliceDocumentEncrypted` is unintelligible binary data. This is expected because the file has been encrypted with RSA using Bob's public key. The original plaintext "Hello Bob, I'm Alice" has been transformed into ciphertext that can only be decrypted with Bob's private key.

### 2.3 Decrypting AliceDocumentEncrypted with Bob's Private Key

#### Copy AliceDocumentEncrypted to Bob's folder (0.5 pt)

```bash
cp /home/nicog/SSL/LAB1/Alice/AliceDocumentEncrypted /home/nicog/SSL/LAB1/Bob/
```

#### Go back to LAB1 and access Bob's folder (0.25 pt)

```bash
cd ..
cd Bob
```

#### Check AliceDocumentEncrypted copied correctly (0.25 pt)

```bash
$ ls -la AliceDocumentEncrypted
-rw-rw-r-- 1 nicog nicog 256 AliceDocumentEncrypted
```

#### Decrypt AliceDocumentEncrypted using BobPrivateKey (2 pt)

```bash
openssl rsautl -decrypt -in AliceDocumentEncrypted -inkey BobPrivateKey -out AliceDocumentDecrypted
```

#### Check AliceDocumentDecrypted created (0.25 pt)

```bash
$ ls -la AliceDocumentDecrypted
-rw-rw-r-- 1 nicog nicog 20 AliceDocumentDecrypted
```

#### Check content of AliceDocumentDecrypted (0.25 pt)

```bash
$ cat AliceDocumentDecrypted
Hello Bob, I'm Alice
```

**Observation:** The decrypted content is identical to the original `AliceDocument`. This confirms that asymmetric encryption works correctly: Alice encrypted the document with Bob's public key, and only Bob (with his private key) could decrypt it. This demonstrates the confidentiality property of asymmetric cryptography.

### 2.4 Large File Encryption Limitation

#### Go back to LAB1 and access Alice's folder (0.25 pt)

```bash
cd ..
cd Alice
```

#### Create a large file and attempt encryption (0.5 pt)

```bash
# Create a large file (1024 bytes base64)
openssl rand -out LargeFile -base64 1024

# Attempt to encrypt
$ openssl rsautl -encrypt -in LargeFile -pubin -inkey BobPublicKey -out LargeFileEncrypted
RSA operation error
40E7F47D7D7B0000:error:0200006E:rsa routines:ossl_rsa_padding_add_PKCS1_type_2_ex:data too large for key size:../crypto/rsa/rsa_pk1.c:133:
```

**Observation:** The encryption fails with the error "data too large for key size". RSA with a 2048-bit key can only encrypt data up to 245 bytes (256 bytes minus 11 bytes for PKCS#1 v1.5 padding). Asymmetric encryption is computationally expensive and designed for encrypting small amounts of data (like symmetric keys). For large files, symmetric encryption (e.g., AES) should be used instead, typically in a hybrid encryption scheme where RSA encrypts the symmetric key.

### 2.5 Digital Signature

#### Create AuthData file (0.25 pt)

```bash
echo "This is Alice's authenticated data for Bob. Confidential message number 42." > AuthData
```

#### Check AuthData created (0.25 pt)

```bash
$ ls -la AuthData
-rw-rw-r-- 1 nicog nicog 75 AuthData
```

#### Copy AlicePublicKey to Bob's folder (0.25 pt)

```bash
cp AlicePublicKey /home/nicog/SSL/LAB1/Bob/
```

#### Hash AuthData with SHA-256

```bash
openssl dgst -sha256 -out HashAuthData AuthData
```

#### Check HashAuthData created (0.25 pt)

```bash
$ ls -la HashAuthData
-rw-rw-r-- 1 nicog nicog 85 HashAuthData
```

#### Check content of HashAuthData (0.25 pt)

```bash
$ cat HashAuthData
SHA2-256(AuthData)= 8bdac35af0f229c76832abed99b1d7959bb8821fb9295eb448e2ff4250e65364
```

#### Sign HashAuthData with AlicePrivateKey (2 pt)

```bash
openssl rsautl -sign -in HashAuthData -inkey AlicePrivateKey -out AliceSignature
```

**Result:** `AliceSignature` created (256 bytes).

#### Copy signature and data to Bob's folder, then verify

```bash
# Copy files to Bob
cp AliceSignature AuthData /home/nicog/SSL/LAB1/Bob/

# Switch to Bob's folder
cd ..
cd Bob

# Verify: retrieve HashAuthData from signature using Alice's public key
openssl rsautl -verify -in AliceSignature -pubin -inkey AlicePublicKey -out HashAuthData

# Calculate a new hash on AuthData
openssl dgst -sha256 -out HashBob AuthData

# Compare the two hashes
$ diff HashBob HashAuthData
(no output - hashes are identical)
```

**Observation:** The `diff` command returns no output, meaning the two hashes are identical:
- `HashAuthData` (extracted from Alice's signature) = `SHA2-256(AuthData)= 8bdac35af0f229c76832abed99b1d7959bb8821fb9295eb448e2ff4250e65364`
- `HashBob` (independently computed by Bob) = `SHA2-256(AuthData)= 8bdac35af0f229c76832abed99b1d7959bb8821fb9295eb448e2ff4250e65364`

This verification confirms three security properties:
1. **Authentication:** The signature was created by Alice (only she possesses AlicePrivateKey).
2. **Non-repudiation:** Alice cannot deny having signed the data, since only her private key could have produced this signature.
3. **Integrity:** The data has not been modified in transit, as the hash computed by Bob matches the hash signed by Alice.

---

## Summary

| Step | Operation | Result |
|------|-----------|--------|
| 1 | Key pair generation (Alice & Bob) | RSA 2048-bit keys generated |
| 2 | Encryption with public key | AliceDocument encrypted successfully |
| 3 | Decryption with private key | Original message recovered: "Hello Bob, I'm Alice" |
| 4 | Large file encryption | Failed - RSA cannot encrypt large data |
| 5 | Digital signature & verification | Signature verified - hashes match |
