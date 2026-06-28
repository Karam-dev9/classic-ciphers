# Classic Ciphers

A collection of classic cryptographic cipher implementations in Python, covering both historical and modern stream cipher algorithms. These projects were developed as academic assignments focused on cryptography concepts.

## Overview

Cryptographic ciphers are algorithms used to encrypt and decrypt information, transforming readable text (plaintext) into an unreadable format (ciphertext) and back. This repository implements three well-known ciphers, ranging from classical substitution ciphers to a modern stream cipher.

## Projects

### 1. Affine Cipher (`affine_cipher.ipynb`)
A classical substitution cipher that encrypts letters using a mathematical formula based on two keys (`a` and `b`). Each letter is mapped to another using modular arithmetic. Includes both encryption and decryption, with validation to ensure the keys are mathematically compatible.

### 2. Playfair Cipher (`playfair_cipher.ipynb`)
A classical digraph substitution cipher that encrypts pairs of letters at a time using a 5x5 matrix built from a keyword. More secure than simple substitution ciphers since it operates on letter pairs rather than individual characters. Includes matrix generation, text preparation, encryption, and decryption.

### 3. RC4 Cipher (`rc4_cipher.ipynb`)
A modern symmetric stream cipher that was widely used in real-world protocols such as SSL and WEP. Implements the full RC4 algorithm including Key Scheduling Algorithm (KSA) and Pseudo-Random Generation Algorithm (PRGA). Encrypts data by XORing plaintext bytes with a generated keystream.

## Tech Stack

- **Python**
- **String** module — for alphabet handling in Playfair and Affine ciphers
- No external libraries required — all implementations use Python built-ins only

## Installation

1. Clone this repository:
```bash
git clone https://github.com/Karam-dev9/classic-ciphers.git
cd classic-ciphers
```

2. No additional dependencies needed — just Python 3 is required to run all notebooks.

## Usage

Open any notebook using Jupyter Notebook or VS Code:

```bash
jupyter notebook affine_cipher.ipynb
jupyter notebook playfair_cipher.ipynb
jupyter notebook rc4_cipher.ipynb
```

Each notebook is self-contained and can be run independently. You can change the key and plaintext values at the bottom of each notebook to test different inputs.

## Files

| File | Description |
|------|-------------|
| `affine_cipher.ipynb` | Affine cipher encryption and decryption implementation |
| `playfair_cipher.ipynb` | Playfair cipher encryption and decryption implementation |
| `rc4_cipher.ipynb` | RC4 stream cipher encryption implementation |

## Notes

- The Affine cipher requires that the key `a` and the alphabet size (26) are coprime — the code automatically validates this before decryption
- The Playfair cipher treats `J` as `I` following the standard convention, and adds `X` as padding for repeated or odd-length letter pairs
- RC4 is considered cryptographically broken for modern security use but remains an important cipher to study for understanding stream cipher concepts

## Limitations

- The Affine and Playfair ciphers only support uppercase English letters — numbers, symbols, and spaces are either ignored or handled as padding
- RC4 only implements encryption; decryption uses the same function with the same key (symmetric property of XOR)
- These implementations are for educational purposes only and should not be used for real security applications

## Future Improvements

- Add support for lowercase letters and special characters in the Affine and Playfair ciphers
- Complete the Playfair cipher with a visual 5x5 matrix display
- Add decryption demonstration to the RC4 notebook
- Implement additional ciphers such as Vigenère, Caesar, or AES for a more complete cryptography reference
