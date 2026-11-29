# Project roles

| Scope | Person | Role |
| --- | --- | --- |
| Soytec organization | [zeSchlausKwab](https://github.com/zeSchlausKwab) | Owner; inherited Admin access to all organization repositories. |
| soyLI | [hzrd149](https://github.com/hzrd149) | Project lead, with repository Admin access on `soytec/soyli` through `soyli-maintainers`. |
| napplet.soy web shell and Browser Studio | [hzrd149](https://github.com/hzrd149) | Repository Maintain access on `soytec/napplet-soy` through `shell-maintainers`. |
| napplet-services | [hzrd149](https://github.com/hzrd149) | Direct repository Maintain access on `soytec/napplet-services`. |
| Organization profile and governance | [zeSchlausKwab](https://github.com/zeSchlausKwab) | Maintains this repository. |

`hzrd149` is an organization Member, not an organization Owner. Project leadership, repository Admin access and repository Maintain access do not grant organization ownership or production deployment access.

## Migration status

- Standalone CLI source lives in [soytec/soyli](https://github.com/soytec/soyli) (verified baseline `main` @ [`0711ec1`](https://github.com/soytec/soyli/tree/0711ec1312ba3543da0fb1c44a664dff4fab060d)). Its [migration notes](https://github.com/soytec/soyli/blob/0711ec1312ba3543da0fb1c44a664dff4fab060d/docs/MIGRATION.md) distinguish source extraction from release-channel migration. Phase 1 reconciles unported `napplet-soy` `main` commits (`a732a92`, [`soyli-v0.35.0`](https://github.com/soytec/napplet-soy/releases/tag/soyli-v0.35.0)), publishes pure-ESM `@soytec/protocol`, `@soytec/runtime` and `@soytec/creator` on npm, moves Nix packaging (`flake.nix`, `nix/*`) to `soytec/soyli`, and ships a dual-published `soyli-v0.36.0` bridge release while preserving `https://napplet.soy/install.sh` and `/cli/download/*`.
- The existing repository transferred to [soytec/napplet-soy](https://github.com/soytec/napplet-soy) after publishing and testing soyLI 0.31.1 updater compatibility. Its history, issues, pull requests and releases are preserved.
- Hosted Studio, Catalog/Site API/OG/Previews/Indexer and protocol infrastructure packaging remain in `napplet-soy` until extracted into [soytec/napplet-services](https://github.com/soytec/napplet-services) with Git history preserved via `git filter-repo`. The stateless web shell and Zero-Server Browser Studio stay in `soytec/napplet-soy`. See [Architecture](ARCHITECTURE.md) for the finalized 3-repo package DAG, Studio creation modes and phased cutover plan.
- `hzrd149` already holds direct repository `Maintain` access on `soytec/napplet-services`. Production deployment credentials and promotion authorization remain assigned explicitly and separately from GitHub repository roles; this documentation does not change existing permissions.
- [soytec/cartridges](https://github.com/soytec/cartridges) is an open specification repository maintained under the Soytec organization, independent of the runtime service extraction.
