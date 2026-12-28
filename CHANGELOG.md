# Changelog

All notable changes to Orbit Config Server HTTP are recorded here.

## [Unreleased]

### Fixed

- Replace unavailable public PyPI installation commands with local Orbit workspace paths.
- Serialize client shutdown behind active fetches and retain one cleanup task across cancellation.
- Correct the CI test-step indentation so the Python matrix runs tests, and add dependency auditing.
- Document the supported Python 3.11–3.14 range.
