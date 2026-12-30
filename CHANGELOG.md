# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Remove source-tree and manifest references from the architecture guide.

- Document installation from the Orbit workspace because `orbit-cache` is not available on public
  PyPI.
- Define the provider-neutral `AsyncCache` contract for byte values, positive integer TTLs,
  missing-key results, and explicit asynchronous cleanup.
- Add typed configuration and operation errors for cache implementations.
