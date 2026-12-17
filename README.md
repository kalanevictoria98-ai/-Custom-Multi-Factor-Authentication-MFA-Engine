# Custom Multi-Factor Authentication (MFA) Engine

A lightweight, Python-based Multi-Factor Authentication (MFA) system built from scratch using standard cryptographic libraries. This project demonstrates how layered security controls validate user identity across three distinct authentication factors before granting access.

---

## Overview

Single-factor authentication (such as a password alone) leaves systems vulnerable to credential theft and brute-force attacks. This engine enforces **defense-in-depth** by requiring a user to pass three sequential verification stages:

1. **Knowledge Factor (Something You Know):** Password verification using SHA-256 cryptographic hashing.
2. **Possession Factor (Something You Have):** Time-based One-Time Password (TOTP) generation and validation using HMAC-SHA1 and Base32 encoding (RFC 6238 standard).
3. **Inherence Factor (Something You Are):** Simulated biometric key verification using SHA-256 hashing.

If any single step fails, the authentication flow immediately terminates and denies access.

---

## Tech Stack & Libraries

Built entirely with Python's built-in standard library—no external dependencies required:

* **`hashlib`**: Generates SHA-256 cryptographic hashes for password and biometric verification, and provides the SHA-1 algorithm for HMAC.
* **`hmac`**: Computes keyed-hash message authentication codes for TOTP generation.
* **`base64`**: Decodes the Base32-encoded TOTP secret key.
* * **`struct`**: Packs the Unix time-step counter into an 8-byte big-endian binary format.
* **`time`**: Retrieves the current Unix timestamp to calculate 30-second authentication windows.

---

## How It Works

### 1. Password Verification (`verify_password`)
* Prompts the user to enter their password.
* Encodes the plaintext input in UTF-8 and hashes it with **SHA-256** (`hash_input()`).
* Compares the resulting hexadecimal digest against `STORED_PASSWORD_HASH`.

### 2. TOTP Verification (`generate_totp` & `verify_otp`)
* Decodes the Base32 `TOTP_SECRET` into raw bytes.
* Divides the current Unix timestamp by a `30`-second interval to determine the active time step.
* Packs the time step into an 8-byte big-endian integer and computes an **HMAC-SHA1** digest.
* Applies dynamic truncation to extract a 4-byte integer and reduces it to a **6-digit** zero-padded passcode.
* Validates the user's 6-digit input against the generated code.

### 3. Biometric Verification (`verify_biometric`)
* Simulates a hardware biometric scan by prompting for a biometric key string.
* Hashes the input using **SHA-256** and compares it against `STORED_BIOMETRIC_HASH`.

---

## Getting Started

### Prerequisites
* Python 3.6 or higher

### Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Custom-Multi-Factor-Authentication-MFA-Engine
   ```

2. **Run the authentication engine:**
   ```bash
   python mfa_engine.py
   ```
   *(Note: Replace `mfa_engine.py` with your actual Python filename if named differently.)*

3. **Test Credentials (Default Demo Values):**
   * **Password:** `MySecurePassword123`
   *  * **6-Digit TOTP:** Generate using any standard authenticator app or TOTP tool with the Base32 secret `JBSWY3DPEHPK3PXP`
   * **Biometric Key:** `fingerprint-key-01`

---

## Sample Output

```text
Welcome to the MFA Authentication System
You must pass all three authentication factors.

Enter your password: MySecurePassword123
Enter your 6-digit TOTP code: 482910
Enter your biometric key: fingerprint-key-01
Authentication successful! Access granted.
```

---

## Security Considerations & Future Improvements

This project was developed for educational and portfolio demonstration purposes. To harden this engine for a production environment, the following upgrades would be implemented:
* **Salted Password Hashing:** Replace raw SHA-256 with salted **Argon2** or **bcrypt** to defend against rainbow table and GPU brute-force attacks.
* **Constant-Time Comparisons:** Use `hmac.compare_digest()` instead of `==` when comparing hashes and OTP codes to prevent timing side-channel attacks.
* **Environment Variables:** Move `TOTP_SECRET` and stored hashes out of source code and into secure environment variables or a secrets manager.
