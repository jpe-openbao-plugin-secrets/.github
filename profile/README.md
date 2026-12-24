# jpe-openbao-plugin-secrets 🐻

**Keeping secrets is our Bao-nus.** OpenBao secrets-engine plugins and their
project guidance.

[![Documentation](https://img.shields.io/badge/docs-docs.jacobpevans.com-4FB3A9?style=flat-square)](https://docs.jacobpevans.com)
[![Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-2F7E78?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)
[![Conventional Commits](https://img.shields.io/badge/commits-Conventional-E06B4A?style=flat-square)](https://www.conventionalcommits.org)

## What lives here

- The OpenRouter plugin `openbao-plugin-secrets-openrouter` is listed in the
Cloud section below.

- Shared project guidance lives in
  [`.agents`](https://github.com/jpe-openbao-plugin-secrets/.agents) and
  [`.github`](https://github.com/jpe-openbao-plugin-secrets/.github).

The full table below is regenerated every week from each repository's own
description and topics, so it never goes stale. (It also never takes a day
off.)

<!-- org-index:start -->

## Repositories

### Other

- [openbao-plugin-secrets-backblaze](https://github.com/jpe-openbao-plugin-secrets/openbao-plugin-secrets-backblaze): OpenBao secrets engine that issues
  short-lived Backblaze B2 application keys (topics: backblaze, openbao, openbao-plugin, secrets-engine)
- [openbao-plugin-secrets-proxmox](https://github.com/jpe-openbao-plugin-secrets/openbao-plugin-secrets-proxmox): —

### cloud

- [openbao-plugin-secrets-openrouter](https://github.com/jpe-openbao-plugin-secrets/openbao-plugin-secrets-openrouter): An OpenBao plugin for managing
  OpenRouter credentials. (topics: openbao, openbao-plugin, openrouter, secrets-management, vault-plugin)

### profile

- [.agents](https://github.com/jpe-openbao-plugin-secrets/.agents): Shared agent skills and reusable guidance for secrets-management projects. (topics:
  agent-skills, ai-agents, automation, openbao, secrets-management)
- [.github](https://github.com/jpe-openbao-plugin-secrets/.github): Organization profile and community defaults for secrets management integrations. (topics:
  community-health-files, github, openbao, organization-defaults, secrets-management)

## Archived repositories (0)

No archived repositories.

<!-- org-index:end -->

## How to use it

Register the plugin binary from the repository’s Releases page with OpenBao’s
plugin catalog.

Every repository releases with
[release-please](https://github.com/googleapis/release-please). Pin the moving
major tag `v0` to get fixes and features as they land; pin an exact `vX.Y.Z`
tag when you need the same bytes forever.

## Contributing

Issues and pull requests are welcome. Use
[Conventional Commits](https://www.conventionalcommits.org), sign your
commits, and let CI finish before asking for review: every pull request is
linted, tested and reviewed by more than one model before a human signs off.
Found a security problem? Follow
[`SECURITY.md`](https://github.com/JacobPEvans/.github/blob/main/SECURITY.md)
instead of opening an issue.

## The family 👪

| Organization | What it holds |
| --- | --- |
| [JacobPEvans](https://github.com/JacobPEvans) | The front door: shared workflows, org defaults, docs. Commit on in. |
| [JacobPEvans-ai](https://github.com/JacobPEvans-ai) | AI coding-agent tooling, plugins and evals. The robots' workshop. |
| [jpe-ansible](https://github.com/jpe-ansible) | Ansible collections. Playbooks, not play-by-ear. |
| [jpe-opentofu](https://github.com/jpe-opentofu) | OpenTofu and Terraform modules and stacks. Plan twice, apply once. |
| [jpe-nix](https://github.com/jpe-nix) | Composable Nix flakes. Upstream defaults, your choices. |
| [jpe-splunk](https://github.com/jpe-splunk) | Splunk apps and configuration. A well-organized dump. |
| [jpe-cribl](https://github.com/jpe-cribl) | Cribl Stream and Edge packs. Nobody gets Cribl'd. |
| [jpe-siem-observability](https://github.com/jpe-siem-observability) | Dashboards, alert rules and wall displays. We watch the watchers. |
| [jpe-openbao-plugin-secrets](https://github.com/jpe-openbao-plugin-secrets) | OpenBao secrets-engine plugins. Keeping secrets is our Bao-nus. |

Architecture, decisions and how the pieces connect:
[docs.jacobpevans.com](https://docs.jacobpevans.com).

## License

[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) unless a repository
says otherwise.
