# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

This project has not cut a tagged release; changes since the repo was created
are not recorded here. Entries accrue from 2026-09-19 forward (RT #1484).

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).
- Gatehouse triage gets `review_result` from the review job, so a pull request
  whose review died before posting anything is held instead of passing.
- Constitution is now a v1.18.0 manifest: fleet and profile rules apply by
  reference, and the file keeps only what is specific to this repo.
- Constitution validation is pinned to the inherited release via
  `.github/workflows/constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.
- `SKILL.md` synced from `crunchtools/josui-skills`, where the skill is
  maintained. This also replaces the stale Zabbix phase with Nagios. The retired `MCP_ARCHITECTURE.md` is gone; Nagios is the MCP port
  registry (next port from `check_tcp_*` in `crunchtools/nagios-agent`
  `deploy/nagios-agent/nrpe-host.cfg`).

### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

