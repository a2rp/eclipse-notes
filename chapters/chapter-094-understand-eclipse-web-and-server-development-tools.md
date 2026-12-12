# Chapter 094 — Understand Eclipse Web and Server Development Tools

Eclipse can support web development through plug-ins that provide web project structures, XML/HTML editors, server adapters, and deployment tools. These capabilities are not included in every Eclipse package. A Java web project may use a servlet container or application server, and its build system controls dependencies and packaging.

Distinguish IDE support from the server itself. Installing a server adapter does not install or configure a server runtime automatically. Match the adapter, project API level, Java version, and server version. For modern projects, build-tool configuration may be more portable than workspace-only server settings.

## Worked examples

**Example 1 — Check web tooling.** Look for web project wizards and server views; install compatible tooling if absent.

**Example 2 — Configure runtime.** Add a local server installation to Eclipse's server settings and select it for the project.

**Example 3 — Validate deployment.** Build the web artifact and deploy to a local test server, then inspect server logs and browser response.

## Exercises with answers

1. Does a server adapter equal a running server? **Answer:** No. It connects Eclipse to a separately installed/configured runtime.
2. Why verify compatible versions? **Answer:** Project APIs, adapter support, and server runtimes must work together.

## Coding challenge — Map the web app components

For a simple web app, identify the IDE tooling, build file, server runtime, deployable artifact, and browser/client.

**Solution:** IDE tooling edits/builds/deploys; Maven/Gradle describes dependencies; server executes the web application; WAR or configured artifact is deployed; browser sends requests and displays responses. Each piece has a separate role.

Do not deploy an unknown project to a shared production server while learning; use a local or isolated test environment.

## References

- [Eclipse Web Tools Platform](https://eclipse.dev/webtools/)
