# Soytec organization profile

This repository contains Soytec's public [organization profile](profile/README.md), [project roles](GOVERNANCE.md) and [architecture and service extraction plan](ARCHITECTURE.md).

The profile uses the existing Soybert mascot, copied without modification from [`apps/web/public/brand/soy-mascot.png`](https://github.com/soytec/napplet-soy/blob/b5acb199a8f49a443a153a9d036ee642f7f8460d/apps/web/public/brand/soy-mascot.png). The original repository's MIT license is preserved in [LICENSE](LICENSE).

## Repositories and migration status

- [soytec/napplet-soy](https://github.com/soytec/napplet-soy) (verified baseline `main` @ [`a732a92`](https://github.com/soytec/napplet-soy/tree/a732a92986d8a375b45dcbb9cc048ab16631b310), [`soyli-v0.35.0`](https://github.com/soytec/napplet-soy/releases/tag/soyli-v0.35.0)): transferred repository with preserved history, issues, pull requests and releases; target home for the stateless SSR/SPA web shell and True Zero-Server Browser Studio.
- [soytec/soyli](https://github.com/soytec/soyli) (verified baseline `main` @ [`0711ec1`](https://github.com/soytec/soyli/tree/0711ec1312ba3543da0fb1c44a664dff4fab060d)): standalone `soyli` CLI source (Bun 1.4.3); target DAG root for Nix packaging (`flake.nix`, `nix/*`) and pure-ESM npm packages `@soytec/protocol`, `@soytec/runtime` and `@soytec/creator`.
- [soytec/napplet-services](https://github.com/soytec/napplet-services): repository bootstrap for Hosted Studio, Catalog/Site API/OG/Previews/Indexer, protocol infrastructure packaging, Caddy templates, deployment manifest, browser-safe `@soytec/service-contracts` and the Phase 4 `napplet-cvm-v1` builder adapter. No hosted runtime has been moved or deployed from there yet.
- [soytec/cartridges](https://github.com/soytec/cartridges): open specification for portable, sandboxed backend cartridges executed in remote ContextVM slots.
