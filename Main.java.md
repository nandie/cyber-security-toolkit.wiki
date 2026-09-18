# Testing

This page covers what's tested in the toolkit, how, and why it matters for a security-focused project.

## Current Test Coverage

The project has 17 passing tests across the five service classes, run via JUnit 5:

- `FileIntegrityCheckerTest`
- `HashGeneratorTest`
- `PasswordAnalyzerTest`
- `PasswordGeneratorTest`
- `SecurityTipsTest`

Run them with:

mvn test


## Why Testing Matters More for a Security Project

For most software, tests catch bugs. For a security toolkit specifically, tests are also proof of correctness for the exact guarantees the tools claim to provide — a test isn't just "does this work," it's "does this tool actually do the security-relevant thing it's supposed to do."

Two examples worth highlighting:

**PasswordGenerator's category-guarantee test.** After fixing the bug where a generated password could theoretically contain only one character type, the meaningful test isn't just "does this method return a string of the right length" — it's specifically checking that every generated password contains at least one uppercase letter, one lowercase letter, one number, and one symbol. That test is what actually proves the fix works, not just that the code runs without crashing.

**FileIntegrityChecker's verification logic.** A meaningful test here checks both directions: that `verifyIntegrity` returns `true` when the file is unchanged, and `false` when the file (or the expected hash) doesn't match. Testing only the "happy path" (unchanged file) wouldn't prove the check can actually catch tampering.

## What Good Tests Cover, Beyond the Happy Path

- **Normal/expected input** — does the method do what it's supposed to for typical input?
- **Edge cases** — empty strings, null values, minimum/maximum lengths (e.g. `PasswordGenerator.generatePassword(8)` at the exact minimum allowed length)
- **Invalid input handling** — does `PasswordGenerator` correctly throw an `IllegalArgumentException` for a length below 8, as designed?
- **Security-specific guarantees** — the category-guarantee test above is a case where the test isn't just checking output shape, but checking a specific security property.

## Related Pages

- **Architecture** — how the classes are structured and relate to each other
- **Design Decisions** — the why behind specific technical choices
- **Setup & Usage** — how to build and run everything