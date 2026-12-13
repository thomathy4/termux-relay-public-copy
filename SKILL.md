---
name: termux-relay-public-copy
description: Use when you need to inspect or extend the Termux relay shell script in this repository.
---

# Termux Relay

This skill is the installable entry point for the repository's Termux relay script.

## Scope

- Read `run.sh` and review its network, process, filesystem, and permission effects before use.
- Keep endpoints, credentials, and device-specific values out of source control.
- Document relay assumptions and failure modes when changing the script.

## Limitations

The repository has no verified runtime contract beyond the checked-in script. Do not execute it or claim a working relay service without an environment-specific test.
