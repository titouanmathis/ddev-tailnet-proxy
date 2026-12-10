# AGENTS.md

Guide for coding agents that work in this repository. Read `README.md` first for what the tool does and how users install it.

## Project

- One Bash script: `bin/ddev-tailnet-proxy`. It runs as root from a systemd timer, finds running DDEV web containers with Docker labels, writes an Nginx configuration, runs one Nginx container on the DDEV network, and adds Tailscale Serve routes.
- No build step and no package manager. Runtime dependencies: Bash, Docker, Tailscale, `jq`, `flock`, systemd. Do not add other dependencies.
- The tool does not call the DDEV CLI and does not read a user home directory. Keep it that way.

## State

All state is in `/var/lib/ddev-tailnet-proxy` (override with `DDEV_TAILNET_PROXY_STATE_DIR` for tests):

- `ports.tsv`: stable port assignments. The key is the project name for the main site, or `project:PORT` for an extra router port from `HTTPS_EXPOSE` (Mailpit, `web_extra_exposed_ports`). Entries are kept when a project stops, so a project gets the same port when it starts again.
- `active.tsv`: running projects of the last refresh. The proxy, the Serve routes and the `status` output come from this file.
- `served-ports.tsv`: Tailscale Serve ports that this tool owns. Never remove a Serve route that is not in this file.
- `status`: public summary, readable without root.

## Rules

- Nginx uses the first `sub_filter` string that matches at a position. Write the strings with an extra port (`host:5173`) before the bare host.

- Keep `set -euo pipefail`. A command that can fail in normal operation needs an explicit `|| true` or a check.
- The script must pass `shellcheck` with no warnings.
- Validate all values that come from Docker, Tailscale or the config file before you use them in generated configuration.
- Keep user-facing text (README, help, log messages, commit messages) short and in plain English.
- This repository is public. Do not commit internal data: client or project names, host names, IP addresses, tailnet names. Use invented values such as `my-node.example.ts.net`.

## Checks

Run before each commit:

```sh
tests/validate.sh
shellcheck bin/ddev-tailnet-proxy scripts/release.sh tests/validate.sh
```

When you change runtime behavior and you can use a host with Docker, DDEV and Tailscale, also run `sudo bin/ddev-tailnet-proxy refresh` and `bin/ddev-tailnet-proxy status`, and report the result.

## Git and releases

- Do not push to `main`. Use a branch and a pull request. CI (`.github/workflows/ci.yml`) must pass before merge.
- Commit messages: imperative subject line in sentence case, no prefix (for example `Show only running projects in status`).
- A change that users can see adds a changelog fragment `.changelog/<slug>.md`, where `<slug>` is the branch name without its prefix. CI requires one when a pull request changes `bin/`. For a change without user impact (CI, docs, tests), set the label `no-changelog` instead.
- A fragment holds only `###` sections from Keep a Changelog, in English (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`, `Dependencies`), each with `- ` entries. No other heading, and no pull request number: the release adds it. Start an entry with `Breaking:` for a breaking change.
- Do not edit `VERSION`, `CHANGELOG.md`, or the version strings in `README.md`, and do not push tags. On each merge to `main`, `.github/workflows/release.yml` folds the fragments with `@weareikko/changelog`, computes the version, updates these files, tags `vX.Y.Z`, and publishes the GitHub release with the archive from `scripts/release.sh`.
