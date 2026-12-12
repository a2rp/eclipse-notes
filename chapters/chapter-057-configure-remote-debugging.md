# Chapter 057 — Configure Remote Debugging

Remote debugging connects Eclipse to a Java process running in another process or machine. The target JVM must start with debugging enabled and expose a debugging port. Eclipse then attaches a Remote Java Application launch configuration using the target host, port, and matching project source.

Remote debugging grants powerful access to the running process. Bind the debug port only to a trusted interface, restrict network access, and disable it when finished. Never expose an unauthenticated debug port to an untrusted network. Source and compiled classes should match or breakpoints may land on incorrect lines.

## Worked examples

**Example 1 — Local attach.** Start a test JVM with JDWP listening on localhost port `5005`, then create a Remote Java Application configuration with host `localhost` and port `5005`.

**Example 2 — Source mapping.** Add the project that matches the deployed classes to the remote configuration so Eclipse can display source.

**Example 3 — Disconnect.** Use Disconnect after investigation; the remote application may continue running.

## Exercises with answers

1. What must match for source-level debugging to be reliable? **Answer:** The source code and compiled classes on the target should correspond.
2. Why restrict the debug port? **Answer:** Anyone who can attach may inspect or control program execution.

## Coding challenge — Attach safely to a local test process

Run a disposable Java process with debugging bound to localhost on port `5005`, attach Eclipse, pause at a breakpoint, then disconnect and stop the process.

**Solution:** Configure the JVM's documented JDWP options for your Java version, use `localhost:5005` in Eclipse, and confirm the breakpoint is reached. Keep the port local; do not copy this setup to a public server.

If Eclipse says connection refused, verify the JVM is listening, host/port are correct, and firewall policy permits the local connection.

## References

- [Remote Java application launch](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/ref-remotejava-app.htm)
