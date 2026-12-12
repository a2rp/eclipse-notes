# Chapter 097 — Connect to Databases with Eclipse Tooling

Database support in Eclipse typically comes from Data Tools Platform or another database plug-in. It can provide connection profiles, SQL editors, schema browsers, and query results. These tools are optional; Java applications can also connect to databases through libraries configured by Maven or Gradle.

Store connection settings securely and prefer local development databases for practice. Avoid committing passwords or production connection strings. A successful IDE connection proves only that the tool reached the database; application code still needs correct transactions, parameterized queries, and error handling.

## Worked examples

**Example 1 — Create a profile.** Select a database type, driver, host, port, database, and secure credentials, then test the connection.

**Example 2 — Inspect schema.** Expand the connection to view tables and columns, then write a read-only query first.

**Example 3 — Add JDBC dependency.** Add the correct database driver using the project build tool and configure application connection settings outside source code.

## Exercises with answers

1. Should a database password be committed in `application.properties`? **Answer:** No; use a secret store or environment-specific secure configuration.
2. Does an IDE connection replace JDBC configuration in an app? **Answer:** No. The application requires its own driver and connection setup.

## Coding challenge — Practice a safe query

Given table `books(id, title)`, write a query to retrieve titles without modifying data.

**Solution:** `SELECT title FROM books ORDER BY title;`. This query reads rows and sorts the result; it does not alter the database.

Use parameterized SQL for user-supplied values in application code; do not concatenate raw input into a query.

## References

- [Eclipse Data Tools Platform](https://projects.eclipse.org/projects/technology.datatools)
