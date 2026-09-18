
Supported topics: `password`, `phishing`, `wifi`, `updates`. Any unrecognized topic (or `null`) returns a general fallback tip.

## Troubleshooting

**Build fails with a Java version error:** Confirm your installed JDK matches what `pom.xml` expects (`maven.compiler.release`). Check with `java -version` in your terminal.

**Maven can't find dependencies:** Make sure you have an internet connection on first build — Maven downloads dependencies (like JUnit) from Maven Central the first time.

## Related Pages

- **Architecture** — how the classes are structured and relate to each other
- **Design Decisions** — the why behind specific technical choices
- **Testing** — how each class is verified