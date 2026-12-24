# Orbit Cache: development

This repository defines the shared asynchronous cache contract, not a backend. Keep provider SDKs
and network behavior in provider adapter repositories. Contract changes affect every adapter, so
review the workspace consumers before changing method signatures or semantics.

## Local setup and checks

From this repository's root:

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
pip-audit --skip-editable --progress-spinner off
python -m build
```

Tests in this repository check public typing, exports, and structural compatibility without a cache
service. They do not verify provider-specific TTL precision, resource cleanup, or network failure
handling. Run the corresponding adapter tests separately when changing a shared contract.

## Contract contribution guidance

- Keep values opaque `bytes` and avoid adding serialization assumptions to this layer.
- Document a guarantee only when every conforming adapter can meet it. Call out limits that vary by
  backend instead of implying uniform behavior.
- Preserve cancellation as cancellation and keep provider error details out of public exceptions.
- Add tests for protocol shape, exported names, defaults, and error inheritance when those change.
- Update the README, docstrings, architecture, operations, security, and development guides for a
  user-visible contract change. Include migration notes for every affected adapter.

Follow [CONTRIBUTING.md](../../CONTRIBUTING.md), project governance, code of conduct, and security
policy. Keep examples runnable and fixtures free of secrets or real cache contents. Distinguish
local validation from hosted CI and provider release evidence.

## Release readiness

Before publishing, align the alpha version in `pyproject.toml`, `CHANGELOG.md`, and release notes.
CI installs the built wheel and source distribution into isolated targets and imports the package
outside the checkout on CPython 3.11–3.14. Inspect the archives for the public async protocol,
exported names, license, typing marker, and dependency metadata, and confirm the shared contract has
no provider SDK or network dependency.

Review contract changes against every adapter and consumer. Preserve non-empty string keys, opaque
byte values, `None` for missing values, deletion result semantics, positive integer TTLs, and the
async close lifecycle. Keep serialization, cache-aside policy, eviction, consistency, and distributed
locking outside this contract. Document a guarantee only if every conforming backend can provide it;
state TTL precision, expiration timing, and other provider-varying behavior in the relevant adapter
guides instead of promoting an adapter detail to the shared API.

Verify error boundaries and resource ownership: invalid arguments map to `CacheConfigurationError`,
backend failures map to `CacheOperationError` without provider or credential detail, cancellation
propagates unchanged, and the application or adapter that creates the cache closes it. Review any
contract change for downstream adapter compatibility and include migration guidance before
publication.

Separate protocol/type tests from provider-backed evidence. A release claim about TTL precision,
expiry, network failure, or resource cleanup must identify the adapter and backend/version tested.
Structural compatibility in this repository cannot establish those behaviors for Redis or another
provider; report unverified adapters explicitly.
