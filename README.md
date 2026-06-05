# 🔐 PRINCE — Low-Latency Block Cipher Implementation

> **Authors:** Sourour & Majdeline  
> **GitHub:** [sourourha266](https://github.com/sourourha266)  
> **Reference:** *"PRINCE – A Low-latency Block Cipher for Pervasive Computing"* — Borghoff et al., ASIACRYPT 2012

---

## 📌 Project Overview

This project presents a **full Python implementation** of the **PRINCE block cipher**, a lightweight symmetric encryption algorithm designed for pervasive and embedded computing environments where low latency is critical.

The implementation covers the complete cipher from scratch — including all internal layers, key expansion, the 12-round PRINCEcore, and official test vector validation — accompanied by a detailed PowerPoint presentation and a written report.

---

## 📁 Repository Structure

```
PRINCE-Cipher/
│
├── PRINCE_Cipher.ipynb                   # Full Python implementation (Jupyter Notebook)
├── PRINCE_Low_Latency_Block_Cipher.pptx  # Presentation slides
├── cry.docx                              # Written report / documentation
└── README.md                             # This file
```

---

## 🔧 Cipher Specifications

| Parameter     | Value                                          |
|---------------|------------------------------------------------|
| Block size    | 64 bits                                        |
| Key size      | 128 bits (`k0 \|\| k1`, each 64 bits)          |
| Rounds        | 12 (inside PRINCEcore)                         |
| Structure     | FX construction with α-reflection property     |
| Reference     | Borghoff et al., ASIACRYPT 2012                |

---

## 🧠 What's Implemented

### 1. Constants & S-Box
- 4-bit S-box permutation (and its inverse) applied across all 16 nibbles of the 64-bit state
- 12 round constants (RC0–RC11) derived from the digits of π, satisfying: `RC_i ⊕ RC_{11-i} = α`

### 2. M0 Matrix Construction
- Full **64×64 GF(2) linear layer** built from 4×4 building-block matrices
- M' is an **involution**: `M' · M' = Identity`
- Block-diagonal structure: `(M̂₀, M̂₁, M̂₁, M̂₀)` operating on 16-bit chunks

### 3. Low-Level Operations
- `apply_sbox(state)` / inverse
- `apply_shift_rows(state)` / inverse — permutes 16 nibbles
- `apply_m_prime(state)` — the M'-layer (involution)
- `apply_m(state)` = ShiftRows ∘ M'
- `apply_m_inv(state)` = M' ∘ ShiftRows⁻¹

### 4. Key Expansion
Expands 128-bit key `(k0 || k1)` into three 64-bit subkeys:
```
k0' = (k0 >>> 1) ⊕ (k0 >>> 63)
```

### 5. PRINCEcore — 12-Round Core
```
k1-add → RC0-add
5 forward rounds  (R1–R5):  S → M → k1-add → RCi-add
Middle round:                S → M' → S⁻¹
5 backward rounds (R7–R11): RCi-add → k1-add → M⁻¹ → S⁻¹
RC11-add → k1-add
```
**α-reflection property:** `PRINCEcore_decrypt(k1) = PRINCEcore_encrypt(k1 ⊕ α)`

### 6. Full PRINCE Encrypt / Decrypt (FX Construction)
- **Encrypt:** `(plaintext ⊕ k0) → PRINCEcore(·, k1) → (· ⊕ k0')`
- **Decrypt:** `(ciphertext ⊕ k0') → PRINCEcore(·, k1 ⊕ α) → (· ⊕ k0)`

### 7. Test Vectors
Validated against all 5 official test vectors from **Appendix A** of the paper:

| Plaintext          | k0                 | k1                 | Expected Ciphertext |
|--------------------|--------------------|--------------------|---------------------|
| `0000000000000000` | `0000000000000000` | `0000000000000000` | `818665aa0d02dfda`  |
| `ffffffffffffffff` | `0000000000000000` | `0000000000000000` | `604ae6ca03c20ada`  |
| `0000000000000000` | `ffffffffffffffff` | `0000000000000000` | `9fb51935fc3df524`  |
| `0000000000000000` | `0000000000000000` | `ffffffffffffffff` | `78a54cbe737bb7ef`  |
| `0123456789abcdef` | `0000000000000000` | `fedcba9876543210` | `ae25ad3ca8fa9ccf`  |

### 8. Convenience API
Hex-string wrappers for easy use:
```python
ct = encrypt_hex("0123456789abcdef", "0000000000000000fedcba9876543210")
pt = decrypt_hex(ct,                 "0000000000000000fedcba9876543210")
```

### 9. Verbose Mode
Step-by-step internal state trace for every round — useful for debugging and understanding.

### 10. Batch Encryption
Encrypt multiple 64-bit blocks with a single key call.

---

## ▶️ How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/sourourha266/PRINCE-Cipher.git
   cd PRINCE-Cipher
   ```

2. **Open the notebook:**
   ```bash
   jupyter notebook PRINCE_Cipher.ipynb
   ```
   Or open it directly in [Google Colab](https://colab.research.google.com/).

3. **Run all cells** from top to bottom — no external dependencies required beyond Python 3.

---

## 📚 References

- Borghoff, J., et al. *"PRINCE – A Low-latency Block Cipher for Pervasive Computing Applications."* ASIACRYPT 2012. [Link](https://eprint.iacr.org/2012/529.pdf)

---

## 📄 License

This project was developed for academic purposes as part of a cryptography course.
