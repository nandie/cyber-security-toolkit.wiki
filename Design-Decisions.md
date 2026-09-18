# Design Decisions

This page explains the *why* behind specific technical choices in the toolkit — not just what the code does, but the reasoning that led to each decision.

## Why SHA-256 Instead of MD5 (for anything security-sensitive)

Both SHA-256 and MD5 are hash functions — they take any input and produce a fixed-length "fingerprint" of it. Three properties make a hash function useful for security: it's deterministic (same input always gives the same output), one-way (you can't reverse it back to the original input), and collision-resistant (it should be practically impossible to find two different inputs that produce the same hash).

MD5 fails at collision resistance. Researchers have found practical ways to deliberately construct two different files that produce the same MD5 hash. That breaks the whole point of integrity checking — an attacker could craft a malicious file with the same hash as a legitimate one, and the check would falsely say "this file is fine."

SHA-256 produces a longer hash (256 bits vs. MD5's 128) and has no known practical collision attack. That's why `FileIntegrityChecker` uses SHA-256 exclusively, and why `HashGenerator` treats SHA-256 as the recommended option even though it also offers MD5.

**Why does `HashGenerator` include MD5 at all, then?** Not as an oversight — as a deliberate comparison. Including a broken algorithm alongside a secure one, and being able to explain why one is trustworthy and the other isn't, demonstrates an understanding that hash algorithms aren't interchangeable. The algorithm choice is itself a security decision.

## Why SecureRandom Instead of Random (in PasswordGenerator)

Java's standard `Random` class is not cryptographically secure — its output is predictable if an attacker knows (or can guess) the seed value it started with. For anything tied to security, like generating passwords, that predictability is a real vulnerability.

`SecureRandom` draws from a cryptographically strong source of randomness, making its output effectively unpredictable. This is the standard choice any time randomness has security implications (password generation, session tokens, encryption keys).

## The Character-Guarantee Fix in PasswordGenerator

**The original problem:** Early versions of `generatePassword()` picked every character independently from the full combined character pool (uppercase + lowercase + numbers + symbols). Because each pick was independent, it was technically possible — though unlikely — to generate a password made up of only one character type, such as all lowercase letters. That would produce a weak password despite coming from a "strong password generator."

**The fix:** The method now:
1. Picks one guaranteed character from each of the four categories (uppercase, lowercase, number, symbol) first
2. Fills the remaining length randomly from the full combined pool
3. Shuffles the final result, so the guaranteed characters aren't predictably placed at the start

This guarantees every generated password contains at least one character from each category, closing the gap without sacrificing randomness.

## Why Java 21 (and the Maven Configuration Fix)

The project initially had `maven.compiler.source` and `target` both set to 26 — an unusually recent, non-LTS Java version. Combined with an outdated default Maven compiler plugin, this caused build failures. The fix was twofold: switching to the single modern `maven.compiler.release` property, and explicitly pinning a current version of `maven-compiler-plugin` (3.13.0) rather than relying on Maven's very old default (3.1, from 2013).

Java 21 was chosen specifically because it's the current LTS (Long-Term Support) release — the version most tooling, documentation, and environments are built around, which matters more for a demo-ready project than using the newest possible version.

## Related Pages

- **Architecture** — how the classes are structured and relate to each other
- **Setup & Usage** — how to build and run everything
- **Testing** — how each class is verified