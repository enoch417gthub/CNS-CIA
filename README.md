# CryptoLab — Cryptography Algorithm Demonstrations

An interactive, single-page website demonstrating classical and modern cryptographic algorithms. All algorithms run entirely in the browser — no server, no dependencies.

## Live Demo

> Deploy via GitHub Pages: `Settings → Pages → Deploy from branch (main) → / (root)`

---

## Algorithms Covered

### Classical Substitution Ciphers
| Algorithm | Type | Task |
|-----------|------|------|
| Caesar Cipher | Mono-alphabetic | Task 1 |
| Multiplicative Cipher | Mono-alphabetic | Task 1 |
| Vigenère Cipher | Poly-alphabetic | Task 1 |
| Playfair Cipher | Digraph Substitution | Task 1 |
| Hill Cipher | Matrix Substitution | Task 1 |

### Modern Symmetric Ciphers
| Algorithm | Type | Task |
|-----------|------|------|
| DES (Data Encryption Standard) | 64-bit Feistel Block Cipher | Task 4 |
| AES (Advanced Encryption Standard) | 128-bit Substitution-Permutation | Task 5 |

### Asymmetric / Public-Key Cryptography
| Algorithm | Type | Task |
|-----------|------|------|
| RSA | Asymmetric (factoring hardness) | Task 6 |
| Diffie-Hellman Key Exchange | Key Agreement (DLP hardness) | Task 7 |
| ElGamal Cryptography | Asymmetric (DLP hardness) | Task 8 |
| Elliptic Curve Cryptography (ECC/ECDH) | Asymmetric (ECDLP hardness) | Task 8 |

---

## Features

- **Live step-by-step trace** for every algorithm
- **Real AES S-box** and full 10-round AES-128 transformation
- **16-round DES Feistel** simulation with key scheduling
- **RSA** with modular exponentiation via BigInt
- **Diffie-Hellman** with visual Alice ↔ Bob flow diagram
- **ECC curve visualisation** — plots all points on y²≡x³+ax+b (mod p)
- All inputs are editable live — results update instantly
- Dark terminal aesthetic, fully responsive

---

## How to Run Locally

```bash
git clone https://github.com/YOUR_USERNAME/cryptolab.git
cd cryptolab
# Just open index.html in your browser — no build step needed
open index.html
```

## Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit — CryptoLab"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/cryptolab.git
git push -u origin main
```
Then go to: **Repository → Settings → Pages → Source: Deploy from branch → main → / (root) → Save**

Your site will be live at: `https://YOUR_USERNAME.github.io/cryptolab`

---

## Tech Stack

- **Vanilla HTML5 / CSS3 / JavaScript** — zero dependencies
- **Google Fonts** — Share Tech Mono + DM Sans
- **Canvas API** — ECC curve visualisation
- **BigInt** — large number modular exponentiation for RSA

---

## Academic Notes

- DES S-box tables are simulated for educational purposes; real DES requires the full 8 S-boxes
- AES uses the official FIPS 197 S-box and GF(2⁸) MixColumns
- RSA uses small primes for demonstration; production RSA uses 2048–4096 bit keys
- ECC demonstrates ECDH over small finite fields for visibility; production uses curves like P-256 or Curve25519

---

*Built for Information Security / Cryptography coursework.*
