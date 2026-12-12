# Chapter 040 — Configure Java Compiler Compliance and Language Levels

Compiler compliance controls which Java language features are accepted and which class-file compatibility level is produced. A project can use a newer JDK to compile while targeting an older supported language level, but the configured compiler must support the chosen level. Project settings can override workspace defaults.

Set the level intentionally. If it is too old, newer syntax produces errors. If it is newer than the runtime used in production, the program may fail to load there. Align source, target, installed JDK, and deployment runtime with the project's support policy.

## Worked examples

**Example 1 — New syntax rejected.** A record declaration fails under a compiler level that predates records; select a suitable supported Java level or use a class instead.

**Example 2 — API mismatch.** Code compiles but uses an API absent from the target runtime. Compiler API checks can help detect this when the correct execution environment is configured.

**Example 3 — Inspect project override.** Open Java Compiler settings and confirm whether project-specific compliance is enabled.

## Exercises with answers

1. Does changing the language level install a new JDK? **Answer:** No. It changes compiler rules; the required JDK must already be installed/configured.
2. Why avoid targeting a Java version newer than deployment supports? **Answer:** The deployed runtime may not understand the generated class files or APIs.

## Coding challenge — Pick a compatible level

A team deploys on Java 17 and wants to use only features and APIs available there. What should be configured?

**Solution:** Configure the project's execution environment and compiler/API compliance to Java 17 or a compatible supported target. Build and test with that environment, and ensure dependencies also support it.

Do not raise compliance just to silence an error without checking the target runtime and team requirements.

## References

- [Java compiler preferences](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/preferences/java/compiler/ref-preferences-compliance.htm)
