# GPG / OpenPGP Encryption Lab

## Overview

A hands-on cybersecurity lab focused on public-key cryptography, file encryption, decryption, digital signatures and data integrity verification using GnuPG on Windows.

Both graphical and command-line interfaces were used to understand practical cryptographic operations and key management.

## Objectives

- Generate an OpenPGP key pair.
- Encrypt files using public-key cryptography.
- Decrypt files using a private key.
- Create and verify digital signatures.
- Detect file tampering through signature verification.
- Understand private key and passphrase management.

## Environment

| Component | Technology |
|---|---|
| Operating System | Windows 11 |
| Cryptographic Software | Gpg4win / GnuPG |
| Graphical Interface | Kleopatra |
| Command-Line Interface | Windows PowerShell |
| Encryption Standard | OpenPGP |
| Signing Algorithm | Ed25519 |
| Encryption Subkey | Curve25519 (cv25519) |

## 1. Gpg4win Installation

Installed Gpg4win on Windows, including GnuPG and Kleopatra.

![Gpg4win Installation](screenshots/gpg4win-installation.png)

## 2. Kleopatra Interface

Explored the Kleopatra graphical interface for certificate management, encryption, decryption and digital signatures.

![Kleopatra Interface](screenshots/kleopatra-interface.png)

## 3. OpenPGP Key Pair Creation

Generated an OpenPGP key pair using Kleopatra.

The key pair consists of:

- Public key: Used for encryption and signature verification.
- Private key: Used for decryption and digital signing.
- Passphrase: Protects access to the private key when configured.

![Key Pair Creation](screenshots/key-pair-creation.png)

## 4. GUI Encryption and Decryption

Performed file encryption and decryption using Kleopatra.

Successfully recovered the original file through decryption.

![GUI Decryption](screenshots/gui-decryption.png)

## 5. GPG Command-Line Verification

Verified the GnuPG installation using Windows PowerShell.

```powershell
gpg --version
```

Listed available public keys:

```powershell
gpg --list-keys
```

Listed available private keys:

```powershell
gpg --list-secret-keys
```

Identified the Ed25519 primary key and Curve25519 encryption subkey.

![GPG Key Verification](screenshots/gpg-key-verification.png)

## 6. File Encryption and Decryption

Created a working directory and a sample text file.

```powershell
mkdir C:\Users\User\GPG-Test
cd C:\Users\User\GPG-Test

"This is my secret file." | Out-File secret.txt
```

Encrypted the file using the recipient's public key.

```powershell
gpg --encrypt --recipient "User2" secret.txt
```

Generated encrypted file:

```text
secret.txt.gpg
```

Decrypted the file using the corresponding private key.

```powershell
gpg --output decrypted.txt --decrypt secret.txt.gpg
```

Verified the recovered content.

```powershell
Get-Content decrypted.txt
```

Expected output:

```text
This is my secret file.
```

## 7. Digital Signature Creation

Created a detached digital signature using the private key.

```powershell
gpg --detach-sign secret.txt
```

Generated signature file:

```text
secret.txt.sig
```

Verified the signature against the original file.

```powershell
gpg --verify secret.txt.sig secret.txt
```

Result:

```text
Good signature
```

## 8. File Tampering Detection

Intentionally modified the original file after creating its digital signature.

```powershell
"This file was changed." | Out-File secret.txt
```

Repeated signature verification.

```powershell
gpg --verify secret.txt.sig secret.txt
```

Result:

```text
BAD signature
```

The failed verification demonstrated that the file had been modified after signing.

![Signature Verification and Tampering Detection](screenshots/signature-verification.png)

## 9. Troubleshooting

### Issue: Forgotten Private Key Passphrase

**Problem:**

The passphrase associated with an existing OpenPGP private key was forgotten, preventing access to that key.

**Investigation:**

Reviewed the relationship between the public key, private key and passphrase.

**Resolution:**

Generated a new OpenPGP key pair and verified its availability using GPG command-line tools.

```powershell
gpg --list-keys
gpg --list-secret-keys
```

Continued encryption, decryption and signature verification using the new key pair.

**Lessons Learned:**

- A private key passphrase protects access to the locally stored private key.
- Losing the passphrase can prevent access to encrypted data.
- Key management is an essential part of cryptographic security.

## 10. Security Concepts Demonstrated

| Security Concept | Implementation |
|---|---|
| Confidentiality | Public-key encryption |
| Integrity | Digital signature verification |
| Authenticity | Verification against the signer's public key |
| Asymmetric Cryptography | Public and private key pairs |
| Key Management | Key generation and passphrase management |
| Tampering Detection | Signature verification after file modification |

## Results

- Successfully generated OpenPGP key pairs.
- Encrypted and decrypted files using Kleopatra and GnuPG.
- Verified public and private key availability using PowerShell.
- Successfully created and verified digital signatures.
- Detected unauthorised file modification through signature verification.
- Demonstrated the difference between confidentiality and integrity.
- Identified practical challenges associated with key and passphrase management.

## Skills Demonstrated

- Windows administration
- Windows PowerShell
- GnuPG / GPG
- OpenPGP
- Public-key cryptography
- File encryption and decryption
- Digital signatures
- Integrity verification
- Key management
- Security troubleshooting
- Technical documentation

## Project Information

- Project type: Personal hands-on cybersecurity lab
- Completed: August 7, 2026
- Lab duration: 1 hour
