# Chapter 095 — Create and Run a Web Application on a Local Server

A web application runs inside a compatible server runtime. Eclipse can manage local servers when appropriate server tooling is installed. Create or import the project with the supported web framework/build system, configure the server runtime, add the project to the server, start it, and inspect both the client response and server logs.

The exact project wizard and deployment model depend on the chosen Java web stack. Keep server-specific configuration separate from portable application code when possible. Use a local server for practice and stop it when finished.

## Worked examples

**Example 1 — Start local server.** Add the installed runtime in the Servers view, select Start, and wait for its startup status.

**Example 2 — Deploy project.** Add the web project to the server and publish; check server console for deployment errors.

**Example 3 — Test endpoint.** Open the local application path in a browser or HTTP client and inspect the response.

## Exercises with answers

1. Where do startup/deployment errors commonly appear? **Answer:** The server Console or server log, as well as Problems view.
2. Why test on localhost first? **Answer:** It isolates learning and avoids exposing unfinished code to external users.

## Coding challenge — Verify a local endpoint

Deploy a minimal page that displays `Local server is ready`, then load it from the configured local server.

**Solution:** Create the page in the web root, publish the project, and request its local URL. The expected response contains the message. If deployment fails, check project facet/API level, server runtime, and logs.

Do not hard-code local server ports into shared code when they belong in environment configuration.

## References

- [Eclipse server tools](https://help.eclipse.org/latest/topic/org.eclipse.wst.server.ui.doc.user/topics/overview.html)
