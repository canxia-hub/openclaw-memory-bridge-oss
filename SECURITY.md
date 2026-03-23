# Security

## Scope

This repository is a sanitized documentation/specification export, not a production runtime.

## Security posture

- no credentials should be committed
- no private runtime logs should be committed
- no local machine-specific paths should be committed
- no private user archives should be committed

## Reporting

If you find a publication hygiene issue or a leaked secret pattern in this repository, please report it privately to the maintainer before opening a public issue.

## Release hygiene rule

Public releases should always be generated from a dedicated sanitized export repository, never directly from a live private workspace.
