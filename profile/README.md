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

## Groups

Every repository, state, deployment, secret, dashboard, alert and page belongs to exactly one of these groups.
The list has [one source](https://github.com/jpe-ansible/homelab-contracts/blob/v5/schemas/groups-v1.json).

| Group | What belongs to it | Here |
| --- | --- | --- |
| [Proxmox](https://github.com/topics/group-proxmox) | Proxmox nodes, their hardware, guest images and templates, and remote consoles | 0 |
| [Networking](https://github.com/topics/group-networking) | Switches, access points, routing, name service, web entrances and mail relay | 0 |
| [Security](https://github.com/topics/group-security) | The secret store, sign-in, certificates, and who may read or change what | 0 |
| [Database](https://github.com/topics/group-database) | Shared database clusters, key-value stores and vector stores | 0 |
| [Storage](https://github.com/topics/group-storage) | Pools and drives, object storage, backup servers and archives | 0 |
| [CI/CD](https://github.com/topics/group-cicd) | GitHub settings, shared workflows, runners, deployment tools, registries and caches | 0 |
| [Observability](https://github.com/topics/group-observability) | Logs, metrics, traces, alerts, status pages and dashboards | 0 |
| [Productivity](https://github.com/topics/group-productivity) | Apps that track work, incidents and things, home pages and notifications | 0 |
| [LLM](https://github.com/topics/group-llm) | What runs a language model or leads to one: serving, router, gateways, chat, evals | 0 |
| [Hermes](https://github.com/topics/group-hermes) | Hermes agents, their web page and their memory | 0 |
| [Agents](https://github.com/topics/group-agents) | Coding agents, their sandboxes, instructions, skills and plugins | 0 |
| [Automation](https://github.com/topics/group-automation) | Workflow builders such as n8n, and what reads documents and web pages for them | 0 |
| [Media](https://github.com/topics/group-media) | Film, music, books and photos | 0 |
| [Smart home](https://github.com/topics/group-smarthome) | Home automation, voice, lights and printing | 0 |
| [Business](https://github.com/topics/group-business) | Apps that run a business, such as customer records and trading | 0 |
| [Workstation](https://github.com/topics/group-workstation) | Macs, Windows desktops and their Nix configuration | 0 |

## Repositories

### Other

- [.agents](https://github.com/jpe-openbao-plugin-secrets/.agents): Shared agent skills and reusable guidance for secrets-management projects. (topics:
  agent-skills, agents, ai-agents, automation, openbao, secrets-management)
- [.github](https://github.com/jpe-openbao-plugin-secrets/.github): Organization profile and community defaults for secrets management integrations. (topics:
  community-health-files, github, openbao, organization-defaults, secrets-management)
- [openbao-plugin-secrets-backblaze](https://github.com/jpe-openbao-plugin-secrets/openbao-plugin-secrets-backblaze): OpenBao secrets engine that issues
  short-lived Backblaze B2 application keys (topics: backblaze, openbao, openbao-plugin, secrets-engine, secrets-management, security)
- [openbao-plugin-secrets-openrouter](https://github.com/jpe-openbao-plugin-secrets/openbao-plugin-secrets-openrouter): An OpenBao plugin for managing
  OpenRouter credentials. (topics: openbao, openbao-plugin, openrouter, secrets-management, security, vault-plugin)
- [openbao-plugin-secrets-proxmox](https://github.com/jpe-openbao-plugin-secrets/openbao-plugin-secrets-proxmox): — (topics: secrets-management, security)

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
