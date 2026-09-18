# Architecture

## Package Structure

All five tools live in a single, focused package:

za.co.nandipha.cybersecurity.service
├── FileIntegrityChecker.java
├── HashGenerator.java
├── PasswordAnalyzer.java
├── PasswordGenerator.java
└── SecurityTips.java


Each class is a **standalone service** — none of them depend on each other. This is deliberate: each tool does one job well (the Single Responsibility Principle), and any tool can be used, tested, or reused independently of the others.

## How the Tools Relate

Even though the classes are independent, they group naturally into four security pillars:

┌─────────────────────────────────────────────┐
│ Cyber Security Toolkit │
├───────────────┬───────────────┬──────────────┤
│ Integrity & │ Authentication │ Awareness │
│ Hashing │ Strength │ │
├───────────────┼───────────────┼──────────────┤
│ FileIntegrity │ PasswordAnalyzer│ SecurityTips │
│ Checker │ │ │
│ │ PasswordGenerator│ │
│ HashGenerator │ │ │
└───────────────┴───────────────┴──────────────┘


- **Integrity & Hashing** (`FileIntegrityChecker`, `HashGenerator`) both rely on Java's `MessageDigest` API to turn data into a fixed-length fingerprint. `FileIntegrityChecker` applies this specifically to files; `HashGenerator` applies it generally to any text.
- **Authentication Strength** (`PasswordAnalyzer`, `PasswordGenerator`) are a natural pair — one *measures* password strength, the other *produces* strong passwords. A generated password from `PasswordGenerator` should always score at or near the maximum on `PasswordAnalyzer`.
- **Awareness** (`SecurityTips`) stands alone as a knowledge/reference tool rather than a functional utility — it's the "human factor" pillar alongside the three technical ones.

## Design Pattern

The toolkit doesn't use a complex architecture on purpose — for a portfolio/competition project, a **flat, well-tested set of static/instance utility classes** is the right level of complexity. It's easy to explain, easy to verify, and each class can be understood in isolation without tracing through layers of abstraction.

- `FileIntegrityChecker` uses static methods (no internal state needed between calls).
- `HashGenerator`, `PasswordAnalyzer`, `PasswordGenerator`, and `SecurityTips` are instance-based (or static, for `SecurityTips`), reflecting whether they hold reusable state (`PasswordGenerator` holds a `SecureRandom` instance for efficiency — creating a new one per call would be wasteful and slightly weaken randomness quality).

## How It Comes Together

`Main.java` (in progress) acts as the single entry point that ties all five tools into one interactive CLI — the user picks a tool from a menu, and `Main` delegates to the relevant service class. This keeps `Main` itself thin: it's a coordinator, not where any actual logic lives.

## Related Pages

- **[Design Decisions](Design-Decisions)** — the *why* behind specific technical choices
- **[Setup & Usage](Setup-and-Usage)** — how to build and run everything
- **[Testing](Testing)** — how each class is verified