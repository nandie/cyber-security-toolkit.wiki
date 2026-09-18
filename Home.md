Welcome to the cyber-security-toolkit wiki!
# Cyber Security Toolkit

A Java toolkit of five hands-on security utilities, built to demonstrate practical, real-world security concepts — not just theory.

## What This Project Does

This toolkit covers four core pillars of applied security:

- 🔒 **Cryptographic Hashing** — turning data into secure, tamper-evident fingerprints
- 🗂️ **Data Integrity** — proving a file hasn't been altered
- 🔑 **Authentication Strength** — measuring and generating strong passwords
- 📚 **Security Awareness** — practical guidance on common threats

Each tool is small and focused, but together they demonstrate an understanding of *why* these practices exist, not just how to call a library function.

## The Five Tools

| Tool | Purpose |
|---|---|
| [`FileIntegrityChecker`](Architecture) | Detects whether a file has been tampered with |
| [`HashGenerator`](Architecture) | Generates SHA-256 and MD5 hashes of text |
| [`PasswordAnalyzer`](Architecture) | Scores password strength (0–5) |
| [`PasswordGenerator`](Architecture) | Generates strong, random passwords with guaranteed character variety |
| [`SecurityTips`](Architecture) | Returns practical security advice by topic |

## Explore the Wiki

- **[Architecture](Architecture)** — how the five tools fit together
- **[Design Decisions](Design-Decisions)** — why SHA-256 over MD5, why `SecureRandom`, and the password-generator fix
- **[Setup & Usage](Setup-and-Usage)** — how to build, run, and use each tool
- **[Testing](Testing)** — what's covered and why

## Quick Start

```bash
git clone <your-repo-url>
cd cyber-security-toolkit
mvn test
```

## Author

Built by **Nandipha** as a cybersecurity portfolio and competition project.