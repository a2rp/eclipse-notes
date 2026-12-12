# Chapter 117 — Apply Secure Development Practices in IDE Projects

An IDE has access to source code, local files, credentials, and build tools. Secure habits include installing trusted plug-ins, keeping dependencies controlled, protecting secrets, reviewing launch configurations, and checking what Git stages. Build processors and plug-ins can execute code, so treat them as software with privileges.

Do not commit passwords, API keys, private certificates, personal tokens, or production connection strings. Use environment-specific secret management and rotate a credential if it is accidentally published. Review dependencies for purpose and maintenance, and avoid running unfamiliar scripts with elevated permissions.

## Worked examples

**Example 1 — Find a secret before commit.** Inspect staged diffs and configuration files; move secrets to a secure local/environment configuration.

**Example 2 — Review a plug-in.** Confirm its source, compatibility, permissions, and maintenance before installation.

**Example 3 — Avoid unsafe shell.** Read a command before running it, especially if it recursively deletes or uploads files.

## Exercises with answers

1. Is a private repository a safe place for a committed password? **Answer:** No. Access can broaden, history can persist, and credentials should not be committed.
2. Why are build plugins security-sensitive? **Answer:** They may execute code during builds with access to the developer's machine and project.

## Coding challenge — Remove an exposed key

A staged `config.properties` contains `api.key=abc123`. What steps should you take?

**Solution:** Remove the key from the file and staging area, replace it with an environment/secret-store lookup, verify the staged diff, and ensure the credential is revoked/rotated if it was ever committed or shared. Add an appropriate ignore/configuration rule without hiding required examples.

A secret removed in a later commit can still exist in Git history; rotate it rather than assuming deletion is enough.

## References

- [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)
