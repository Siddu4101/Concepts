# 🔐 HTTPS, TLS & Digital Certificates

> Understand how HTTPS works internally: certificates, public/private keys, Certificate Authorities, Diffie-Hellman, TLS handshake, encryption, and Docker CA certificates.

---

## 📚 Table of Contents

- [Public Key vs Private Key](#public-key-vs-private-key)
- [Digital Certificates](#digital-certificates)
- [Certificate Authorities (CA)](#certificate-authorities-ca)
- [Certificate Chain of Trust](#certificate-chain-of-trust)
- [TLS Authentication: HTTPS vs mTLS](#tls-authentication-https-vs-mtls)
- [TLS 1.3 Handshake](#tls-13-handshake)
- [Symmetric Encryption](#symmetric-encryption)
- [Docker and CA Certificates](#docker-and-ca-certificates)
- [Java Keystore vs Truststore](#java-keystore-vs-truststore)
- [Final Recap](#final-recap)

---

<p align="center">
  <img src="TLS_HTTPS Architecture Infographic.png" alt="TLS and HTTPS Architecture Infographic">
</p>

<a id="public-key-vs-private-key"></a>
## 🔑 Public Key vs Private Key

Asymmetric cryptography uses a mathematically related pair of keys.

### Public Key
- Can be shared with anyone.
- Used to verify digital signatures.
- Can encrypt data in encryption schemes that support public-key encryption.

### Private Key
- Must remain secret.
- Used to create digital signatures.
- Used to decrypt data in applicable public-key encryption schemes.

### Two important operations

**A. Encryption and Decryption**

```text
Sender                         Receiver

Public Key ------------------> Private Key
   |                               |
Encrypt data                  Decrypt data
   |                               |
   +-------- Encrypted Data ------>+
```

**B. Digital Signatures**

```text
Sender                         Receiver

Private Key                    Public Key
   |                               |
Sign data                     Verify signature
   |                               |
   +-------- Signed Data -------->+
```

📌 Remember:

- Encryption provides confidentiality.
- Digital signatures provide authenticity and integrity.
- These are different cryptographic operations.

---

<a id="digital-certificates"></a>
## 📜 Digital Certificates

A digital certificate is an electronic document that binds an identity (such as a domain name) to a public key.

For example:

```text
Website: api.github.com

Certificate contains:
-----------------------------
Subject / Domain: api.github.com
Public Key:       Server's public key
Issuer:           Certificate Authority
Valid From:       Certificate start date
Valid Until:      Certificate expiry
Signature:        CA's digital signature
SAN:              Subject Alternative Names
```

### Why do we need certificates?

Imagine an attacker creates a fake website:

```text
https://api-github.com
```

The attacker can generate a public/private key pair and create a certificate.

But how can your application know whether that certificate is trustworthy?

This is where Certificate Authorities come into the picture.

---

<a id="certificate-authorities-ca"></a>
## 🏛️ Certificate Authorities (CA)

A Certificate Authority is a trusted organization that issues and signs digital certificates after validating the requested identity according to its policies.

Examples:

- DigiCert
- Let's Encrypt
- GlobalSign

### What does a CA do?

1. Verifies the identity of the certificate applicant.
2. Issues a digital certificate containing the applicant's public key and identity.
3. Digitally signs the certificate using its private key.

Your client verifies that signature using the CA's public key.

### Where does the client get the CA public key?

Operating systems and applications maintain collections of trusted CA root certificates.

These collections are called:

**CA Certificate Store / Trust Store**

Examples:

- Windows Certificate Store
- Linux CA certificate bundle
- Java Truststore
- Container CA certificate bundle

📌 The website sends its certificate, but the client uses its locally trusted CA certificates to validate the certificate chain.

---

<a id="certificate-chain-of-trust"></a>
## 🔗 Certificate Chain of Trust

Certificates generally form a hierarchy.

```text
          Root CA Certificate
          (Trusted by client)
                   |
                   | Signs
                   |
          Intermediate CA
                   |
                   | Signs
                   |
          Website Certificate
          (api.github.com)
```
If root is already trusted and signed why we need intermediate signs to avoid the risk of compromise of root cert private key and can cause big disaster
if we add intermediate multiple CA which can sign and add extra layer of validation it avoids that and client does the multi layer varification 

### How verification works

1. The server provides its website certificate and usually the intermediate certificates.
2. The client verifies the website certificate's signature using the intermediate CA's public key.
3. The client verifies the intermediate certificate against its issuing CA.
4. The chain eventually reaches a trusted root CA.
5. The client checks the domain name, validity period, certificate constraints and other requirements.

If verification succeeds, the client can trust the server's identity.

📌 Important:

The root CA certificate does not necessarily need to be sent by the server. It is normally already available in the client's trusted certificate store.

This process is called the **Chain of Trust**.

---

<a id="tls-authentication-https-vs-mtls"></a>
## 🤝 TLS Authentication: HTTPS vs mTLS

There are two common authentication models.

### A. Normal HTTPS — One-way authentication

```text
          CLIENT                         SERVER
      (Go Application)                (GitHub API)
             |                             |
             | ---- HTTPS Request -------> |
             |                             |
             | <---- Server Certificate -- |
             |                             |
             | Verify Server Identity      |
             |                             |
             | <---- Secure Connection --->|
```

- Server provides its certificate.
- Client validates the server certificate.
- Client generally does not provide its own certificate.

This is what happens when your application calls most public HTTPS APIs.

### B. Mutual TLS (mTLS) — Two-way authentication

```text
          CLIENT                         SERVER
             |                             |
             | <---- Server Certificate -- |
             |                             |
             | Verify Server Identity      |
             |                             |
             | ---- Client Certificate --> |
             |                             |
             |              Verify Client  |
             |                             |
             | <---- Secure Connection --->|
```

Both parties authenticate each other.

### Where is mTLS used?

- Banking APIs
- Internal microservice communication
- Enterprise applications
- Service-to-service communication
- Kubernetes service environments

### Who provides the client certificate?

Usually, the organization operating the API or its designated CA issues client certificates to authorized applications.

A client certificate is generally accompanied by its corresponding private key.

---

<a id="tls-13-handshake"></a>
## 🤝 TLS 1.3 Handshake

Now let's combine certificates, authentication and Diffie-Hellman(symmetric key generation algo).

Suppose your Go application connects to GitHub.

### TLS 1.3 Handshake Flow

```text
       CLIENT                           SERVER
  (Go Application)                  (GitHub API)
        |                                |
        |                                |
        | -------- ClientHello --------> |
        |                                |
        |     TLS version                |
        |     Cipher suites               |
        |     Random value                |
        |     ECDHE public key share      |
        |                                |
        | <-------- ServerHello -------- |
        |                                |
        |     Selected cipher suite       |
        |     ECDHE public key share      |
        |                                |
        |                                |
        |   Both calculate shared secret |
        |                                |
        |                                |
        | <--------- Certificate ------- |
        | <------ CertificateVerify ---- |
        | <---------- Finished --------- |
        |                                |
        | Verify certificate chain       |
        | Verify server signature        |
        | Verify Finished message        |
        |                                |
        | -------- Finished -----------> |
        |                                |
        |                                |
        |   SECURE CONNECTION ESTABLISHED|
        |                                |
        | <====== Encrypted HTTP =======>|
        |                                |
```

### What happens in each step?

**1. ClientHello**

Client sends:

- Supported TLS versions.
- Supported cipher suites.
- Random value.
- ECDHE public key share.

**2. ServerHello**

Server responds with:

- Selected TLS version.
- Selected cipher suite.
- Its ECDHE public key share.

**3. Shared Secret Generation**

Both independently calculate the same shared secret using ECDHE.

**4. Server Authentication**

Server sends:

- Certificate.
- CertificateVerify: proves possession of the certificate's private key by signing handshake data.
- Finished: verifies the integrity of the handshake using derived key material.

**5. Client Verification**

Client:

- Validates the certificate chain.
- Checks the domain and certificate validity.
- Verifies the server's signature.
- Verifies the Finished message.

**6. Client Finished**

Client sends its Finished message.

Both parties now have matching traffic keys and can exchange encrypted application data.

📌 Note: TLS 1.3 encrypts some handshake messages, including the server authentication messages after ServerHello. This is a simplified logical flow.

---

<a id="symmetric-encryption"></a>
## 🔐 Symmetric Encryption

Now comes an important question.

If public/private key cryptography is secure, why don't we use it for all HTTP communication?

Because asymmetric cryptography is computationally more expensive than symmetric encryption.

After the handshake, TLS uses symmetric encryption to protect application data.

### Comparison

| Asymmetric Cryptography | Symmetric Cryptography |
|---|---|
| Public/private key pair | Shared secret key |
| Computationally expensive | Very fast |
| Authentication and key exchange | Bulk data encryption |
| RSA, ECDSA, ECDHE | AES-GCM, ChaCha20-Poly1305 |

### How does it work?

```text
           CLIENT                        SERVER

              |                            |
              | HTTP Request               |
              |                            |
              | Encrypt using client       |
              | traffic key                |
              |                            |
              | -------- Encrypted ------> |
              |                            |
              |                  Decrypt using
              |                  server's matching
              |                  client-traffic key
              |                            |
              |                            |
              | <------- Encrypted ------- |
              |                            |
              | Decrypt using server       |
              | traffic key                |
              |                            |
```

In reality, TLS derives separate traffic keys(K1, K2) for each direction.
- K1 : key for server -> client communication (shared between both client and server) uses same key for both encrypt and decrypt
- K2 : key for client -> server communication (same as above)

### How are the actual encryption keys derived?

TLS 1.3 uses:

**HKDF = HMAC-based Key Derivation Function**

It derives traffic secrets and encryption keys from the handshake secret and other handshake information.

The shared secret itself is not directly used as the HTTP encryption key.

---

<a id="docker-and-ca-certificates"></a>
## 🐳 Docker and CA Certificates

Now let's connect everything to Docker.

Suppose you're building a Go application.

Go can compile an application into a standalone executable.

This allows us to use Docker Multi-Stage Builds.

### Build Stage

```dockerfile
FROM golang:1.24 AS builder

WORKDIR /app

COPY main.go .

RUN CGO_ENABLED=0 GOOS=linux go build -o myapp main.go
```

This image contains:

- Go compiler.
- Go SDK.
- Source code.
- Build dependencies.

### Runtime Stage

```dockerfile
FROM scratch

COPY --from=builder /app/myapp /myapp

ENTRYPOINT ["/myapp"]
```

`scratch` is a completely empty base image.

It contains:

- No Go compiler.
- No Go SDK.
- No shell.
- No traditional OS userland.

Yet the compiled Go executable can run directly.

### ⚠️ Important: HTTPS and CA certificates

Imagine your Go application calls:

```text
https://api.github.com
```

The server provides its certificate.

Your Go application needs trusted CA certificates to verify the certificate chain.

But your `scratch` image doesn't contain them!

Your application might fail with:

```text
x509: certificate signed by unknown authority
```

### Solution: Copy CA certificates

```dockerfile
FROM golang:1.24 AS builder

WORKDIR /app

COPY main.go .

RUN CGO_ENABLED=0 GOOS=linux go build -o myapp main.go


FROM scratch

COPY --from=builder /app/myapp /myapp

### Copy CA certificates from builder
COPY --from=builder /etc/ssl/certs/ca-certificates.crt \
    /etc/ssl/certs/ca-certificates.crt

ENTRYPOINT ["/myapp"]
```

Now the Go application has access to trusted CA certificates.

📌 Remember:

- Windows host has its own certificate store.
- Docker container has its own filesystem and trust configuration.
- Container certificates are not automatically inherited from Windows.
- `scratch` has no CA certificates by default.
- Copy or install the appropriate CA certificates into your runtime image.

Also, `scratch` doesn't mean the container runs without an operating system kernel. Docker containers share the host's Linux kernel.

---

<a id="java-keystore-vs-truststore"></a>
## ☕ Java Keystore vs Truststore

An important topic for Java and Spring Boot developers.

| Keystore | Truststore |
|---|---|
| Stores your application's private key and certificate | Stores trusted CA certificates |
| Used to identify your application | Used to verify remote parties |
| Commonly used for mTLS server/client identity | Used for HTTPS certificate validation |

### Example

Imagine your Spring Boot application calls an external HTTPS API.

```text
Spring Boot Application
          |
          |
          v
   External HTTPS API
          |
          |
   Server Certificate
          |
          v
   Spring Truststore
          |
          v
   Validate Certificate
```

For normal HTTPS, your application typically needs a truststore containing the relevant trusted CA certificates.

For mTLS, it additionally needs a keystore containing its client certificate and private key.

📌 In Java, the default truststore is commonly provided through the Java runtime's CA configuration. You can also configure custom truststores.

---

<a id="final-recap"></a>
## 🎯 Final Recap

| Concept | Purpose                                                                                               |
|---|-------------------------------------------------------------------------------------------------------|
| Public Key | Shared key used for verification or applicable encryption operations                                  |
| Private Key | Secret key used for signing or applicable decryption operations                                       |
| Digital Certificate | Binds identity to a public key                                                                        |
| Certificate Authority | Issues and signs trusted certificates                                                                 |
| Truststore | Stores certificates trusted by an application                                                         |
| Certificate Chain | Establishes trust from a website certificate to a trusted root                                        |
| Diffie-Hellman | Establishes a shared secret                                                                           |
| HKDF | Derives cryptographic keys from secret material using above key with extra matrial to secure the keys |
| TLS | Establishes secure communication                                                                      |
| AES-GCM | Provides authenticated symmetric encryption uses above HKDF key and does encrypt and decrypt     |
| mTLS | Authenticates both client and server                                                                  |
| Forward Secrecy | Protects past sessions if a long-term private key is compromised                                      |

### 🧠 The Most Important Mental Model

```text
       CERTIFICATES
            |
            v
   Establish TRUST and
   authenticate identity
            |
            v
       ECDHE
            |
            v
   Establish SHARED SECRET
            |
            v
         HKDF
            |
            v
   Derive TRAFFIC KEYS
            |
            v
   SYMMETRIC ENCRYPTION
            |
            v
    SECURE HTTP DATA
```

> 🔑 Certificates establish trust. ECDHE establishes a shared secret. HKDF derives traffic keys. Symmetric encryption protects the actual HTTP communication.

---
