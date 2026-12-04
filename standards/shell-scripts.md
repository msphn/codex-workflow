# Shell script standards

Apply to maintained shell scripts and substantial shell bodies embedded in CI configuration. These defaults complement software-design.md; preserve explicit repository conventions.

## Readability

- Make the top-level sequence read like the procedure being performed. Keep application choices visible there; put shared mechanics in cohesive, named functions.
- Use descriptive variables. Assign function arguments to named local variables before using them. Avoid positional relationships between separate arrays and strings that must be split to recover structured data. Ordinary arrays of one kind of value are fine.
- Prefer ordinary multiline conditionals over packed condition/action expressions. Do not add dynamic dispatch, eval or a configuration language for a small set of known operations.
- Explain purpose, constraints and non-obvious tool behavior in comments. Do not narrate obvious syntax or claim guarantees the implementation does not provide.
- Format embedded JSON queries across readable lines near the operation that owns them. Use a JSON tool to construct JSON from arguments; do not interpolate shell values into JSON text.

## Inputs, output and failures

- Quote expansions and preserve argument boundaries. State supported shell/tool versions and runtime inputs.
- Separate returned values on stdout from progress and diagnostics on stderr when functions are used in command substitution.
- Handle failures explicitly where execution must stop, particularly inside command substitutions and conditional function calls. Strict shell options alone are not a complete error-handling strategy.
- Report the failed operation and useful resource identifiers. Retain underlying diagnostics without printing credentials or secret-bearing payloads.
- Explain partial success and whether retry is safe. Do not add automatic retry, rollback or cleanup of remote state as incidental refactoring.
- Give temporary resources a clear cleanup owner; restrict permissions for credential files.

## Shared scripts and verification

- Keep shared behavior independent of application naming and lifecycle choices. Prefer explicit inputs over caller-specific switches.
- For vendored helpers, identify the maintained source and version; verify intended copies are identical. Avoid runtime downloads of a floating implementation.
- Run shell syntax checks, ShellCheck and the agreed formatter. Test observable contracts, including failed subprocesses and partial results, using isolated fixtures where appropriate.
- Test in the intended runtime when tool or shell behavior matters. Distinguish fixture-based checks from real external-service integration.
