# AGENTS.md — SchemaCrawler-Web-Application

A Spring Boot web application that turns an uploaded SQLite database into an entity-relationship diagram and optionally sends an email notification.

## Build

Run `mvn clean package` (Java 21).

## Working Rules

- State assumptions. If the request is unclear or has several readings, ask. Say so if there is a simpler approach.
- Write the minimum code that solves the problem: no unrequested features, abstractions, configurability or handling of impossible cases.
- Change only what the request needs, in the existing style. Remove what your change orphans; mention other dead code without deleting it.
- Define how you will check success (usually a test), state a brief plan for multi-step work, and verify before finishing.

## Always

- Never use `var`; declare the actual Java type.
- Import classes instead of using fully qualified names, unless two names clash in the file.
- Format Java with Google Java style.
- In Markdown, keep each paragraph on a single line.

## More

- [Running and Docker](.agents/docs/running.md): local and container commands
- [Architecture](.agents/docs/architecture.md): stack, layers, backends
- [Java style](.agents/docs/java-style.md): code conventions
- [Testing](.agents/docs/testing.md): test classes
