# AGENTS Instructions

## Project Overview

Work on this repository as a Java/Maven code-generation tool, not a Swift application or web service.
Preserve its single `swiftASOS` generator, which turns OpenAPI contracts into ASOS Swift models.
Use the shell wrappers to export models or create Swift Packages; consult `README.md` and
`CodeGeneration/README.md` for usage and generator development.

## Technology Stack

- Use Java 11 and the Maven wrapper in `CodeGeneration/`.
- Preserve the existing Swagger Parser/OpenAPI model, Jackson, Lombok, SLF4J,
  Mustache/Handlebars templating, and Airlift Airline CLI dependencies.
- Use TestNG and Maven Surefire for Java tests; use Swift 5.9+ / Xcode for generated sample builds.
- Keep shell entry points compatible with their existing interpreters (`sh` for generation wrappers,
  Bash for sample regeneration).

## Source Layout

- Use `scripts/generate.sh` for the user-facing contract-to-package/models workflow.
- Use `CodeGeneration/modules/asos-codegen-core/` for the core generator API.
- Use `CodeGeneration/modules/asos-codegen/` for the engine, generator, templates, and tests.
- Use `CodeGeneration/modules/asos-codegen-cli/` for the executable CLI.
- Find sample configurations in `CodeGeneration/bin/configs/` and checked-in generated output in
  `CodeGeneration/samples/client/petstore/swiftASOS/`.

## Build, Run, Validate

- Run Maven and sample-regeneration commands from `CodeGeneration/`:
  - Build and test: `./mvnw clean package`.
  - Run generator-module tests: `./mvnw -pl modules/asos-codegen -am test`
    (include its reactor dependencies with `-am`).
  - Regenerate samples after generator/template changes: `./bin/generate-samples.sh`.
  - Compile a generated sample:
    `cd samples/client/petstore/swiftASOS/default && swift build`.
- Run the user entry point from the repository root:
  `sh scripts/generate.sh --input <contract> --output <directory> [--mode package|models]`.
- Use `sh CodeGeneration/scripts/codegen-tool.sh -i <contract> -o <directory>`
  from the repository root for lower-level generation.
- Rely on the Maven build's forbidden-API checks in `CodeGeneration/pom.xml`;
  do not invent a standalone lint/format command.

## Design Patterns

- Implement Swift-specific generation in
  `CodeGeneration/modules/asos-codegen/src/main/java/com/asos/codegen/languages/SwiftASOSClientCodegen.java`,
  following its `DefaultCodegen` / `CodegenConfig` extension pattern.
- Change generated Swift structure through the Mustache templates in
  `CodeGeneration/modules/asos-codegen/src/main/resources/swiftASOS/`,
  rather than hand-editing generated samples as the source of a fix.
- Keep schema-normalization behavior in
  `CodeGeneration/modules/asos-codegen/src/main/java/com/asos/codegen/OpenAPINormalizer.java`;
  preserve the `FILTER` and `REMOVE_UNUSED_SCHEMAS` flow used for endpoint selection.
- Follow neighboring Java code's four-space indentation, naming, and license headers;
  preserve generated model conventions exemplified by `modelObject.mustache`,
  including immutable properties and `Equatable` / `Sendable` conformance.

## Testing Guidelines

- Add focused TestNG regression tests alongside existing tests in
  `CodeGeneration/modules/asos-codegen/src/test/java/com/asos/codegen/`;
  place generator-specific tests in its `swiftASOS/` subdirectory.
- Follow `SwiftASOSClientCodegenTest.java` for descriptive `@Test` annotations,
  `Assert` assertions, and feature-grouped nested classes.
- Reuse parsed OpenAPI fixtures and test utilities; follow
  `OpenAPINormalizerRemoveUnusedSchemasTest.java` for schema-reachability tests.
- Rebuild the CLI before regenerating samples: `bin/generate-samples.sh` reuses an existing jar.
- Commit regenerated samples after generator/template changes and verify a Swift sample builds,
  as required by `CodeGeneration/README.md`.
- Run Maven tests explicitly; do not treat successful wrapper generation as a test run,
  since the low-level wrapper skips tests and specification validation.

## Guardrails & Anti-Patterns

- Preserve the trimmed, single-generator architecture rather than adding unrelated generators or frameworks.
- Account for macOS-specific Java discovery in `CodeGeneration/scripts/codegen-tool.sh`:
  it looks for Java 11 through `java_home` or Homebrew and replaces `JAVA_HOME`.
  Use the Maven wrapper directly with a suitable JDK when working outside that environment.
- Avoid concurrent generation and Maven builds: `scripts/generate.sh` cleans Maven `target/`
  directories and `CodeGeneration/out` on exit.
- Choose output directories carefully: the low-level wrapper deletes its output folder before generation.
- Preserve package manifests and tests during regeneration, and retain the distinction between full
  model replacement and additive endpoint-specific generation described in `README.md`.
- Require an `operationId` for endpoint selection and preserve deterministic generated output.

## Code Review Style

- Give specific, actionable feedback and explain its impact on generation, compatibility, or validation.
- Ask clarifying questions when intent is unclear; label comments as `issue`, `suggestion`, or `question`.
- Prioritize correctness, security, and user-impacting performance over minor stylistic preferences.
