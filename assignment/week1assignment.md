# Week 1 Assignment

### Question 1
Characterize the difference between a database hack and a database leak.

**Answer:**  
A database hack involves deliberately gaining unauthorized access to a database. A database leak occurs when sensitive data is unintentionally exposed, such as through a configuration error or careless handling.

---

### Question 2
In what sense might files not actually be deleted even if you empty the recycle bin on Windows or empty the trash on macOS?

**Answer:**  
Emptying the recycle bin or trash usually removes the file’s reference and marks its storage space as available. The underlying data may remain recoverable until it is overwritten or erased by the storage device.

---

### Question 3
How do quantum computers differ from traditional (non-quantum) computers?

**Answer:**  
Traditional computers process information using bits, which represent either 0 or 1. Quantum computers use qubits, which can exist in superpositions of these states and use quantum effects to perform certain computations differently.

---

### Question 4
What is the term for the prevailing method via which public-key (i.e., asymmetric) cryptography enables two parties to establish a shared secret, even over an insecure (i.e., unencrypted) channel?

**Answer:**  
Diffie–Hellman key exchange.

---

### Question 5
What is a salt, in the context of this lecture?

**Answer:**  
A salt is a unique, randomly generated value combined with a password before hashing it. Using different salts makes identical passwords produce different hashes and prevents attackers from reusing precomputed hash tables.

---

### Question 6
Suppose that Alice and Bob need to coordinate a meeting, as by exchanging emails using Microsoft Outlook, a popular client for email.

If their emails are encrypted in-transit, who (besides Alice and Bob, or anyone with access to their computer) might nonetheless be able to read the emails, if anyone?

**Answer:**  
The email service providers operating the servers that handle their messages may be able to read them. Encryption in transit protects messages while they travel between systems, but does not necessarily prevent providers from accessing their contents.

---

### Question 7
Suppose that you have been hired to perform some work for Charlie. After agreeing to terms, you send the contract to Charlie via email, and, later that day, you receive a digitally signed copy from an email address that appears to belong to Charlie but isn't the one to which you sent the contract originally.

How can you be as certain as possible, technologically (that is, without consulting Charlie) that Charlie was the one who digitally signed the contract?

**Answer:**  
Verify the digital signature using the public key in the signing certificate. Check that the certificate identifies Charlie, chains to a trusted certificate authority, is valid, and has not been revoked. A valid signature also confirms that the contract has not changed since it was signed.

---

### Question 8
MD5 is an example of a still popular hashing algorithm that has been in use since the early 1990s.

Note that MD5 is a 128-bit algorithm, meaning its digests (i.e., hash values) are always 128 bits in length, and therefore there are $2^{128}$ unique digests available.

Suppose that a company has made a large file available for download via its website. Why might they also make available the MD5 hash of that file?

**Answer:**  
Users can calculate the downloaded file’s MD5 hash and compare it with the published hash to check for accidental corruption during downloading. However, MD5 is unsuitable for reliably protecting against deliberate tampering because it has known collision vulnerabilities.

---

### Question 9
Identify one or more significant differences between a cipher and a hash.

**Answer:**  
A cipher encrypts information using a key, and the resulting ciphertext can be decrypted using the appropriate key. A cryptographic hash produces a fixed-length digest and is designed to be one-way. Ordinary cryptographic hashing does not require a secret key.

---

### Question 10
Otkz **D zvmizy v amzz kjdio!** di ocz wjs wzgjr.  
No, the above isn't random typing! :)

**Answer:**  
I earned a free point.
