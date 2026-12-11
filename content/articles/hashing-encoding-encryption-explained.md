---
title: "Hashing vs Encoding vs Encryption: What Every Developer Should Know"
seoTitle: "Hashing vs Encoding vs Encryption for Developers"
description: "Base64, URL encoding, MD5, SHA-256 and AES are often confused. Learn what each does, when to use it, and the security mistakes that come from mixing them."
date: 2026-12-11
weight: 22
category: "Security"
thumbnail: "/images/articles/hashing-encoding-encryption-explained.svg"
icon: "lock"
area: "tools"
author: "Srikanth"
---

"We encrypted the passwords with Base64." Variations of this sentence have appeared in real code reviews and real security incidents. Encoding, hashing and encryption all transform data, so they are easy to confuse, but they solve completely different problems. Mixing them up can expose user data.

This guide explains each one in plain terms, with the question it answers and when to use it.

## The short version

| Technique | Purpose | Reversible? | Needs a key? | Examples |
|---|---|---|---|---|
| Encoding | Represent data in a different format so a system can carry it | Yes, by anyone | No | Base64, URL encoding, UTF-8 |
| Hashing | Create a fixed-size fingerprint of data | No (one-way) | No | SHA-256, SHA-3, MD5 (legacy) |
| Encryption | Keep data secret from anyone without the key | Yes, with the key | Yes | AES, RSA, ChaCha20 |

If you remember one thing: **encoding is about format, hashing is about integrity, and encryption is about confidentiality.**

## Encoding: changing the format

Encoding converts data into a different representation so it can travel safely through a system that expects a particular format. There is no secret involved. Anyone who knows the scheme can reverse it.

### Base64

Base64 represents binary data using 64 printable characters (A–Z, a–z, 0–9, `+` and `/`, with `=` for padding). It is used to embed images in CSS or HTML as data URLs, carry binary attachments in email, and transport binary values inside JSON.

Base64 output is about **33% larger** than the input, because every 3 bytes become 4 characters.

```java
String encoded = Base64.getEncoder()
        .encodeToString("hello".getBytes(StandardCharsets.UTF_8));   // aGVsbG8=
String decoded = new String(Base64.getDecoder().decode(encoded), StandardCharsets.UTF_8);
```

**Base64 is not security.** Anyone can decode it instantly. JSON Web Tokens, for example, are Base64URL-encoded, which means their payload can be read by anyone who holds the token. Never put secrets in a JWT payload expecting them to be hidden.

Try it with the [Base64 Encoder/Decoder](https://tools.csrgo.com/tools/base64-encoder-decoder/) or turn an image into a data URL with [Image to Base64](https://tools.csrgo.com/tools/convert-image-to-base64/).

### URL encoding

URLs may only contain a limited set of characters. URL encoding (percent-encoding) replaces unsafe characters with `%` followed by their hexadecimal byte value, so a space becomes `%20` and `&` becomes `%26`.

Use it whenever you put user input into a query string; otherwise a value containing `&` or `=` will break the URL or change its meaning. In Java, use `URLEncoder.encode(value, StandardCharsets.UTF_8)` for query parameter values. Try the [URL Encoder/Decoder](https://tools.csrgo.com/tools/url-encoder-decoder/).

## Hashing: a one-way fingerprint

A cryptographic hash function takes input of any size and produces a fixed-size output, the **digest**. Good hash functions have three key properties:

- **Deterministic:** the same input always produces the same digest.
- **One-way:** you cannot feasibly recover the input from the digest.
- **Collision-resistant:** it is infeasible to find two different inputs with the same digest.

Change a single character of the input and the digest changes completely.

### What hashing is used for

- **Verifying downloads.** Software projects publish the SHA-256 of their releases. Hash the file you downloaded and compare; if the values match, the file was not corrupted or tampered with in transit.
- **Detecting changes.** Build tools and caches hash file contents to know whether something changed.
- **Data structures.** Hash maps use (non-cryptographic) hash functions to place keys into buckets.
- **Digital signatures**, which sign a hash of a document rather than the whole document.

```java
MessageDigest md = MessageDigest.getInstance("SHA-256");
byte[] digest = md.digest(data);
String hex = HexFormat.of().formatHex(digest);   // Java 17+
```

You can generate digests in your browser with the [SHA-256 Hash Generator](https://tools.csrgo.com/tools/sha256-hash-generator/) and the [MD5 Hash Generator](https://tools.csrgo.com/tools/md5-hash-generator/).

### MD5 and SHA-1 are broken for security

Practical collision attacks exist for MD5 and SHA-1. They are still acceptable as quick checksums against *accidental* corruption, but they must not be used where an attacker could benefit from creating a collision, such as signatures or certificates. Use SHA-256 or SHA-3 instead.

### Passwords need a special kind of hash

Fast hashes like SHA-256 are the **wrong** tool for passwords. Because they are fast, an attacker who steals a database of SHA-256 password hashes can try billions of guesses per second on modern hardware.

Password storage needs a deliberately slow, salted algorithm designed for the job:

- **Argon2id** (recommended for new systems)
- **bcrypt**
- **scrypt** or **PBKDF2** with a high iteration count

A **salt** is a random value stored alongside each hash so that two users with the same password get different hashes, which defeats precomputed lookup tables. In Spring applications, `BCryptPasswordEncoder` or `Argon2PasswordEncoder` handle salting for you.

## Encryption: keeping data secret

Encryption transforms data so that only someone holding the right **key** can read it. Unlike hashing, it is designed to be reversed by the intended recipient.

### Symmetric encryption

The same key encrypts and decrypts. It is fast and used for bulk data: files on disk, database fields and the data inside an HTTPS connection. **AES** is the standard. Use an authenticated mode such as **AES-GCM**, which also detects tampering, and never reuse a nonce with the same key.

### Asymmetric encryption

A **public key** encrypts (or verifies), and only the matching **private key** decrypts (or signs). RSA and elliptic-curve cryptography are common. Asymmetric cryptography is slower, so real systems such as TLS use it to agree on a symmetric key securely, then switch to fast symmetric encryption for the actual data.

### Practical rules

- **Never invent your own encryption scheme.** Use well-reviewed libraries and their high-level APIs.
- **Protect the keys.** Encryption is only as strong as key management. Keep keys out of source code; use a secrets manager or environment-specific configuration.
- **Use HTTPS everywhere.** It encrypts data in transit between the browser and your server.

## Choosing the right one

Ask what you are trying to achieve:

- "I need to send binary data through a text-only channel." → **Encoding** (Base64).
- "I need to put user input in a URL." → **Encoding** (URL encoding).
- "I need to check that a file has not changed." → **Hashing** (SHA-256).
- "I need to store user passwords." → **Password hashing** (Argon2id or bcrypt).
- "I need to keep data secret and read it again later." → **Encryption** (AES-GCM).

## Common mistakes

1. **Treating Base64 as protection.** It hides nothing.
2. **Storing passwords with MD5 or plain SHA-256.** Use a slow, salted password hash.
3. **Encrypting passwords instead of hashing them.** If you can decrypt them, so can an attacker who steals the key.
4. **Hard-coding keys in source code**, where they end up in version control.
5. **Using MD5 or SHA-1 for signatures or integrity against attackers.**

While you are thinking about secrets, make sure the passwords themselves are strong. The [Password Generator](https://tools.csrgo.com/tools/password-generator/) creates random passwords locally in your browser, and our guide to [why browser-based tools protect your privacy](/articles/client-side-tools-and-privacy/) explains why that matters.
