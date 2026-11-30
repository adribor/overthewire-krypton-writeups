# OverTheWire Krypton Writeups (Levels 0–7)

[![OverTheWire](https://img.shields.io/badge/OverTheWire-Krypton-orange?style=flat-square)](https://overthewire.org/wargames/krypton/)
[![Status](https://img.shields.io/badge/status-completed-brightgreen?style=flat-square)](#)
[![Focus](https://img.shields.io/badge/focus-classical%20cryptography-blue?style=flat-square)](#)

Personal solutions and learning notes for the [OverTheWire Krypton](https://overthewire.org/wargames/krypton/) wargame, covering the transitions from level 0 to level 7 (0 → 1 through 6 → 7).

> **Spoiler warning:** These notes contain hints and solutions for all levels. Try each challenge yourself before opening its writeup.

## What I Practiced

- Decoding Base64 and recognizing non-standard ciphertext alphabets
- Applying ROT13 and Caesar shifts
- Using known plaintext and frequency analysis to reason about substitution ciphers
- Understanding polyalphabetic ciphers, including Vigenère key-length analysis
- Exploring the weaknesses of repeating-key encryption and pseudo-random keystreams
- Using command-line tools and small experiments to inspect ciphertext

## Writeups

Each file documents one transition. Open only the level you are currently working on if you want to avoid spoilers.

| Transition | Writeup |
|---|---|
| 0 → 1 | [Krypton 0 → 1](Krypton%200-%3E1.txt) |
| 1 → 2 | [Krypton 1 → 2](Krypton%201-%3E2.txt) |
| 2 → 3 | [Krypton 2 → 3](Krypton%202-%3E3.txt) |
| 3 → 4 | [Krypton 3 → 4](Krypton%203-%3E4.txt) |
| 4 → 5 | [Krypton 4 → 5](Krypton%204-%3E5.txt) |
| 5 → 6 | [Krypton 5 → 6](Krypton%205-%3E6.txt) |
| 6 → 7 | [Krypton 6 → 7](Krypton%206-%3E7.txt) |

## Useful Commands

| Command | Purpose |
|---|---|
| `base64 -d` | Decode Base64 input |
| `tr 'A-Za-z' 'N-ZA-Mn-za-m'` | Apply ROT13 to text |
| `tr 'A-Z' 'O-ZA-N'` | Apply a 12-character Caesar shift to uppercase text |
| `hexdump -C <file>` | Inspect file bytes in hexadecimal and ASCII |

## Passwords and Sensitive Data

Challenge passwords are intentionally omitted or redacted. Do not publish credentials or other sensitive values.

## Disclaimer

This repository is for learning and documentation. Use these techniques only within OverTheWire or other environments where you have explicit authorization. Follow the platform's rules.

## Resources

- [OverTheWire Krypton](https://overthewire.org/wargames/krypton/)
