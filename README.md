# HTU-MedSecure - Secure Communication for HTU Medical Clinic

Cryptography assignment (HTU course **10203340**, Academic Year 2025-2026): a collection of
Python notebooks implementing the core cryptographic functions of **HTU-MedSecure**, a secure
digital messaging system that lets doctors at the HTU Medical Clinic send encrypted, authenticated
medical messages to patients.

## The scenario

Doctors at the HTU Medical Clinic frequently share sensitive information (diagnoses,
prescriptions, vaccination records, follow-up instructions) with patients over email or basic
messaging platforms, which is insecure. HTU-MedSecure protects those messages so that:

- **Confidentiality** - only the intended patient can read the message,
- **Integrity** - any modification during transmission is detected,
- **Authentication** - the receiver can confirm the message really came from the clinic,
- **Secure key exchange** - keys are never sent in plaintext (Diffie-Hellman),
- **Replay prevention** - old captured messages cannot be resent successfully.

Example medical message used throughout the activities:

```
Patient: Ali Ahmad | Diagnosis: Seasonal Flu | Prescription: Paracetamol 500mg twice daily
```

## Repository structure

Each notebook maps to an activity in the assignment brief:

| Notebook | Activity | Cryptographic technique | Security goal |
| --- | --- | --- | --- |
| `A1.ipynb` | A1 | SHA-256 hashing | Integrity |
| `A2.ipynb` | A2 | DES in ECB mode | Confidentiality |
| `A3.ipynb` | A3 | AES in CTR mode | Confidentiality |
| `A4.ipynb` | A4 | AES-CBC vs AES-CTR error propagation | Integrity / error analysis |
| `B1.ipynb` | B1 | RSA key generation (2048-bit) + PEM export | Key management |
| `B2.ipynb` | B2 | RSA digital signature over SHA-256 hash | Authentication + Integrity |
| `B3.ipynb` | B3 | RSA short-message encryption/decryption | Confidentiality |
| `C1.ipynb` | C1 | Diffie-Hellman key exchange | Secure key exchange |
| `C2.ipynb` | C2 | AES-CTR session encryption + freshness (nonce/timestamp) | Freshness / anti-replay |
| `D2.ipynb` | D2 | End-to-end workflow: DH + AES-CTR + RSA-PSS signature | All goals combined |

Activity **D1** (Square-and-Multiply worked example) is written documentation only; a
Square-and-Multiply implementation can be seen in `B2.ipynb` and `B3.ipynb` (`square_and_multiply`).

## Getting started

1. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

2. Open the notebooks (Jupyter / VS Code / Google Colab) and run them in order:
   `A1` -> `A2` -> `A3` -> `A4` -> `B1` -> `B2` -> `B3` -> `C1` -> `C2` -> `D2`.

   `B1` must run first because it generates the RSA key files (`private_key.txt`,
   `public_key.txt`) that `B2` and `B3` load.

3. `A1`-`A4` prompt you for the message and/or key - paste the example message above and use
   keys such as `133457799BBCDFF1` (DES, 64-bit) or `133457799BBCDFF1133457799BBCDFF1`
   (AES, 128-bit).

## Notes

- `private_key.txt` / `public_key.txt` are committed so that `B2`/`B3` run out of the box.
  They are throwaway demo keys protected by the passphrase `Crypto_Final_2026` - never use them
  (or a hard-coded passphrase) in production.
- The key files are demo material for the assignment, not real secrets.
