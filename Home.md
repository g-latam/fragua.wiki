<p align="center">
  <img src="https://raw.githubusercontent.com/g-latam/fragua/main/docs/assets/fragua-logo.png" alt="Fragua logo" width="96" />
</p>

# Fragua Wiki

Welcome to the **Fragua** documentation wiki. Fragua is an open-source, self-hosted AI coding factory built in zero-dependency Go that executes coding agents inside isolated ephemeral sandboxes with mandatory human-in-the-loop approvals.

---

## Choose Your Path

| I am a... | Start here | Goal |
| --- | --- | --- |
| **New User / Operator** | [**Getting Started**](Getting-Started) | Build the CLI, run `fragua doctor`, manage tasks & approvals, launch the local API, and set up the Lima/VZ sandbox. |
| **New Developer / Contributor** | [**Developer Guide**](Developer-Guide) | Understand the codebase layout, run the test suites, follow TDD & security rules, and implement new providers or commands. |
| **Architect / Reviewer** | [**Architecture**](Architecture) | Review the execution pipeline, state machine, Go contracts, and crash-recovery design. |
| **Security Engineer** | [**Security Model**](Security-Model) | Inspect threat boundaries, sandbox invariants, secret egress guards, and approval guarantees. |
| **Integrator / Power User** | [**CLI & API Reference**](CLI-and-API-Reference) | Look up exact CLI flags, exit codes, HTTP endpoints, required headers, and JSON schemas. |

---

## Wiki Structure

- [**Home**](Home) — You are here
- [**Getting Started**](Getting-Started) — End-to-end onboarding for new users
- [**Developer Guide**](Developer-Guide) — Onboarding, codebase tour, and extension recipes for contributors
- [**Architecture**](Architecture) — Pipeline, state model, contracts, and crash reconciliation
- [**CLI & API Reference**](CLI-and-API-Reference) — Exhaustive reference for `fragua` commands and loopback HTTP API
- [**Security Model**](Security-Model) — Defense-in-depth invariants and threat model

---

## Maintaining & Syncing This Wiki

This wiki lives directly in `docs/wiki/` so documentation changes go through normal pull requests, code review, and CI alongside code changes.

If you enable the repository's **GitHub Wiki**, you can copy [`docs/ci/sync-wiki.yml`](https://github.com/g-latam/fragua/blob/main/docs/ci/sync-wiki.yml) to `.github/workflows/sync-wiki.yml` (after initializing the first Wiki page on GitHub) to mirror `docs/wiki/*.md` automatically on every push to `main`—including automatic rewriting of logo and repository links.
