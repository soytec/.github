# Soytec architecture and service extraction

**Status: finalized architecture decisions for phased extraction, 29 November 2026.** The `napplet-services` repository is currently a bootstrap. No runtime code, production state or deployment has been moved by this document. This document records the agreed 3-repository package DAG, Studio creation modes, contract seams and phased cutover plan; implemented, verified and deployed state are tracked separately as each phase ships.

## Purpose

Let the web shell, hosted services and soyLI evolve and ship independently while keeping one coherent creation experience. A shell UI change should not rebuild or restart Studio workers, Git hosting, storage or relays. A hosted worker or catalog update should not require a web shell release.

The architecture preserves the product's protocol boundaries: the browser remains a Nostr client, the shell owns the user's account and signatures, Zero-Server Browser Studio keeps local builds and provider keys on the user's device, and Hosted Studio provides private server-side workspaces and isolated execution.

## What exists today

These are verified source snapshots, not assertions about the live production checkout. Before each extraction phase, reconcile deployed fixes and open PRs with the chosen source baseline.

| Repository | Verified source baseline | Remaining boundary work |
| --- | --- | --- |
| [napplet-soy](https://github.com/soytec/napplet-soy/tree/a732a92986d8a375b45dcbb9cc048ab16631b310) (`main` @ `a732a92`, [`soyli-v0.35.0`](https://github.com/soytec/napplet-soy/releases/tag/soyli-v0.35.0)) | Web shell, Studio, backend services, Nix packaging (`flake.nix`, `nix/*`) and an in-repo CLI copy share one checkout. | Studio imports CLI internals (including per-draft `startPreviewServer`) and uses a ping-pong `build.sock` / CVM+transfer-spill hybrid; web server functions import backend SQLite, `sharp`/`resvg`, OG fonts and media caches. |
| [soyli](https://github.com/soytec/soyli/tree/0711ec1312ba3543da0fb1c44a664dff4fab060d) (`main` @ `0711ec1`) | Standalone CLI source extracted under `src/` with Bun 1.4.3 build scripts. | Reconcile unported `napplet-soy` `main` commits, move `flake.nix` / `nix/*` here, publish pure-ESM `@soytec/*` npm packages instead of private `#src/*` aliases, and complete release-channel migration. |
| [napplet-services](https://github.com/soytec/napplet-services) | Repository bootstrap (`hzrd149` holds direct repository `Maintain` access). | No hosted runtime, contracts package or deployment manifest has been moved yet. |
| [cartridges](https://github.com/soytec/cartridges) | Open specification for portable, sandboxed backend cartridges executed in remote ContextVM slots. | Independent draft specification repo; outside the runtime package DAG. |

The standalone [soyLI migration notes](https://github.com/soytec/soyli/blob/0711ec1312ba3543da0fb1c44a664dff4fab060d/docs/MIGRATION.md) still describe installer/updater compatibility with the monorepo release channel and predate the latest `napplet-soy` commits. Source extraction alone does not establish a published npm SDK or migrated release channel.

Concrete coupling to remove includes [Studio's CLI imports](https://github.com/soytec/napplet-soy/blob/a732a92986d8a375b45dcbb9cc048ab16631b310/apps/studio/studio.ts), [catalog server functions](https://github.com/soytec/napplet-soy/blob/a732a92986d8a375b45dcbb9cc048ab16631b310/apps/web/src/lib/catalog.functions.ts), and browser imports of [backend public models](https://github.com/soytec/napplet-soy/blob/a732a92986d8a375b45dcbb9cc048ab16631b310/packages/backend/src/public-model.ts).

## Strictly acyclic 3-repo package DAG

There is **no 4th shared-runtime repository**. Shared protocol, runtime, creator and service-contract code flows strictly one way through public npmjs.org packages:

```mermaid
flowchart LR
  SOYLI["soytec/soyli (DAG root)"]
  SERVICES["soytec/napplet-services"]
  WEB["soytec/napplet-soy (stateless web shell)"]

  SOYLI -->|"@soytec/protocol, @soytec/runtime, @soytec/creator (npm pure-ESM)"| SERVICES
  SOYLI -->|"@soytec/protocol, @soytec/runtime (npm pure-ESM)"| WEB
  SERVICES -->|"@soytec/service-contracts (npm, browser-safe)"| WEB
```

| Home | Owns | Runtime & package boundary |
| --- | --- | --- |
| `soytec/soyli` (DAG root) | Pure-ESM public npm packages `@soytec/protocol`, `@soytec/runtime` and `@soytec/creator`; end-user `soyli` standalone binaries; creator templates and guides; Nix packaging (`flake.nix`, `nix/*`). | Packages must remain compatible with both **Bun 1.3.8 (`legacy-x64`)** and **Bun 1.4.3**. End-user `soyli` binaries build with **Bun 1.4.3**. Zero dependencies on `napplet-services` or `napplet-soy`; consumers never import private `#src/*` paths. |
| `soytec/napplet-services` | Hosted Studio (controller, workspace/Git persistence, job queue, inference broker, ephemeral Docker worker engine); Catalog, Site API, OG, Previews and Indexer; Relay, Blossom, GRASP, Public-CVM and TURN packaging; Caddy templates and deployment manifest; browser-safe `@soytec/service-contracts` on npm; Phase 4 `napplet-cvm-v1` market adapter. | Consumes `@soytec/{protocol,runtime,creator}` **in-process under Bun 1.3.8 (`legacy-x64`)**, avoiding shelling out to a Bun 1.4.3 compiled binary on legacy VPS CPUs. Several independently deployable processes in one repo; zero dependencies on `napplet-soy`. |
| `soytec/napplet-soy` | Stateless SSR/SPA web shell, Studio UI, **True Zero-Server Browser Studio**, account/signing context, Cashu wallet UI, browser protocol clients and native NIP-5D player. | Consumes `@soytec/{protocol,runtime}` and `@soytec/service-contracts`. Drops SQLite, `sharp`/`resvg`, OG fonts, media caches, hosted job execution and the in-repo CLI copy. SSR calls a thin private loopback read API on `napplet-services`. |
| `soytec/cartridges` | Open specification for portable, sandboxed backend cartridges executed in remote ContextVM slots. | Specification repository only; no runtime package dependency. |
| Existing private product repos | Proprietary CVM business logic, prompts and product-specific deployment. | Interoperate through public service descriptions and standard CVM protocols without publishing private implementation or credentials. |

Keeping operator packaging and configuration templates for relay, Blossom, GRASP, public CVM and TURN in `napplet-services` does not mean rewriting upstream services or releasing them together. Their binaries/images, versions, state and restart policies remain independent.

## Runtime layout and edge routing

```mermaid
flowchart LR
  subgraph B["Browser - napplet-soy"]
    UI["Shell and Studio UI"]
    SIGN["Account signing and Cashu wallet"]
    BSTUDIO["Zero-Server Browser Studio (browser-compiler, browser-git, BYOK LLM loop)"]
    PLAY["Native NIP-5D player (local and hosted draft previews)"]
    UI --- SIGN
    UI --> BSTUDIO
    BSTUDIO --> PLAY
    UI --> PLAY
  end

  subgraph H["Hosted components"]
    EDGE["Caddy - existing public origins"]
    WEB["Stateless SSR/SPA web server - napplet-soy"]
    STUDIO["Hosted Studio - NIP-98 HTTPS and SSE - napplet-services"]
    WORKER["Ephemeral Docker workers (--rm --network=none --read-only, RO node_modules)"]
    STATE[("Private workspaces, Git and receipts")]
    CATALOG["Catalog, Site API, OG, Previews and Indexer - napplet-services"]
    MCVM["Phase 4 napplet-cvm-v1 adapter - napplet-services"]
    EDGE -->|"Pages, SSR, static assets, install.sh"| WEB
    EDGE -->|"/api/studio/*"| STUDIO
    EDGE -->|"/api/*, /api/og/*, /api/previews/*, /cli/download/*, /.well-known/napplet.json"| CATALOG
    WEB -->|"Thin private loopback read API"| CATALOG
    STUDIO --> WORKER
    STUDIO --> STATE
    MCVM --> WORKER
  end

  RELAYS["Nostr relays"]
  STORAGE["Blossom and CORS-enabled GRASP"]
  LLM["User-selected LLM provider"]
  EXTERNAL["External shells, AI agents and product CVMs"]

  UI -->|"HTTPS pages and static assets"| EDGE
  UI <-->|"NIP-98 HTTPS and SSE"| EDGE
  BSTUDIO -->|"Direct BYOK LLM fetch (keys stay in browser)"| LLM
  BSTUDIO -->|"Direct Blossom upload and GRASP NIP-34 proposal refs"| STORAGE
  UI <-->|"Public protocol reads and signed events"| RELAYS
  UI <-->|"Direct protocol access"| STORAGE
  STUDIO -->|"Reviewed source and shell-signed release"| STORAGE
  STUDIO -->|"Shell-signed publication"| RELAYS
  STUDIO -->|"Brokered inference"| LLM
  EXTERNAL <-->|"Pure ContextVM (napplet-cvm-v1)"| RELAYS
  UI <-->|"Cashu / ContextVM market builds (Phase 4) and NAP-CVM"| RELAYS
  RELAYS <-->|"napplet-cvm-v1 (Phase 4)"| MCVM
```

Caddy terminates existing public origins (see baseline [`infra/Caddyfile`](https://github.com/soytec/napplet-soy/blob/a732a92986d8a375b45dcbb9cc048ab16631b310/infra/Caddyfile)) and routes:

- `/api/*`, `/api/og/*`, `/api/previews/*`, `/cli/download/*`, `/api/studio/*` and `/.well-known/napplet.json` directly to `napplet-services`.
- Page requests, SSR and static web assets to the stateless `napplet-soy` web server, which calls a thin private loopback read API on `napplet-services` for SSR data.
- `https://napplet.soy/install.sh` and `/cli/download/*` continuously across the `soyli` release-channel migration so existing installers and updaters do not break.
- `/relay` to the Nostr relay, dedicated origins to Blossom and GRASP, and explicit CORS headers (including `OPTIONS` preflight, while keeping `/metrics` blocked) on GRASP smart-HTTP endpoints so browser clients can clone and push NIP-34 proposal refs directly.

Public protocol services may run on our infrastructure or elsewhere. The catalog is an accelerator and SSR read source; it must never become the authority for signed Nostr data or a requirement to play an otherwise valid unindexed napplet.

## Studio creation modes

The extraction replaces the current ping-pong `build.sock` browser/server hybrid and Hosted Studio's CVM+transfer-spill hybrid (documented at baseline in [`docs/STUDIO-HOSTING.md`](https://github.com/soytec/napplet-soy/blob/a732a92986d8a375b45dcbb9cc048ab16631b310/docs/STUDIO-HOSTING.md)) with **three clean, non-overlapping creation modes**:

1. **True Zero-Server Browser Studio** (100% inside `napplet-soy`): combines browser `browser-compiler` (`esbuild-wasm` + `typescript-browser`), `browser-git` (`isomorphic-git` in IndexedDB), a browser-native BYOK LLM tool loop (API keys stay in browser-local storage/memory and are never sent to `napplet.soy` servers), the native NIP-5D player, and direct Blossom publish plus forkless GRASP-01 NIP-34 proposals (`refs/nostr/<event-id>` using GRASP smart-HTTP CORS). Zero VPS compute and zero server/browser ping-pong. Dependency-free HTML imports retain their direct validation path without requiring the compiler.
2. **Server-Only Hosted Studio** (inside `napplet-services`): uses NIP-98 authenticated HTTPS + SSE streaming on `/api/studio/*` (retiring Studio's CVM+transfer-spill hybrid), ephemeral `--rm --network=none --read-only` Docker containers with read-only mounted/symlinked `node_modules` (eliminating per-turn `cp -r`), and native `napplet.soy` shell draft previews (eliminating per-draft loopback `startPreviewServer`). All draft workspaces, Git history, compilation, release validation and gameplay capture run on the server while the shell keeps account ownership and signs reviewed events.
3. **Market "Napplets by CVM"** (Phase 4 in `napplet-services`): layers a [`napplet-cvm-v1`](https://github.com/napplet/cvm)-compatible ContextVM builder adapter over the extracted Docker worker engine, enabling external shells, AI/MCP agents and `napplet.soy` Cashu wallet users to purchase verified napplet builds over pure ContextVM.

| Dimension | Zero-Server Browser Studio | Server-Only Hosted Studio | Market "Napplets by CVM" (Phase 4) |
| --- | --- | --- | --- |
| Owning repository | `soytec/napplet-soy` | `soytec/napplet-services` | `soytec/napplet-services` |
| Control & transport | Local in-browser execution; zero `napplet-services` calls | NIP-98 authenticated HTTPS + SSE (`/api/studio/*`) | Pure ContextVM over Nostr (`napplet-cvm-v1`) |
| Workspace & Git | IndexedDB via `browser-git` (`isomorphic-git`) | Private server workspace, Git repos and receipts | Ephemeral paid build sessions on worker engine |
| LLM & payment | Browser-local BYOK provider fetch (CORS-capable endpoints) | Server-brokered user provider credentials | Funded CVM sessions (including `napplet.soy` Cashu wallet) |
| Build & execution | In-browser `browser-compiler` (`esbuild-wasm` + `typescript-browser`) | Ephemeral `--rm --network=none --read-only` Docker with RO mounted/symlinked `node_modules` | Shared extracted Docker worker engine |
| Draft preview | Native `napplet.soy` NIP-5D player | Native `napplet.soy` NIP-5D player (no per-draft `startPreviewServer`) | Verified build preview artifact returned via CVM contract |
| Publishing & NIP-34 | Direct browser Blossom upload + forkless GRASP-01 `refs/nostr/<event-id>` push | Server coordinates source/capture; shell signs reviewed events | Caller signs publication manifest itself |

## Contracts between repositories

1. **Shared packages from `soytec/soyli` (`@soytec/*`):** publish `@soytec/protocol`, `@soytec/runtime` and `@soytec/creator` as pure-ESM public npmjs.org packages verified under both Bun 1.3.8 (`legacy-x64`) and Bun 1.4.3. Preserve a single canonical implementation of NIP-5D validation, runtime primitives and creator checks; neither duplicate them across repos nor import `#src/*` aliases. `napplet-services` imports these packages in-process under Bun 1.3.8 instead of shelling out to a Bun 1.4.3 `soyli` executable on legacy VPS CPUs.
2. **Browser-safe service contracts (`@soytec/service-contracts`):** owned and published on npm by `soytec/napplet-services`. Contains versioned request/response schemas, SSE event schemas, capability handshakes and browser-safe client types for Hosted Studio and Catalog/Site APIs. No filesystem, database, Bun or server credential dependency may enter these exports. Test schemas with shared contract fixtures at both ends rather than relying on TypeScript types alone.
3. **Hosted Studio HTTPS + SSE boundary:** NIP-98 authenticated HTTPS and SSE streaming over `/api/studio/*` behind Caddy. Preserve canonical signed URLs, session revocation, account-bound private transfer checks, exact-event signing by the shell and same-origin behavior. Moving code must not introduce a second account or publishing identity.
4. **Catalog, edge routing and SSR boundary:** Caddy forwards `/api/*`, `/api/og/*`, `/api/previews/*`, `/cli/download/*`, `/api/studio/*` and `/.well-known/napplet.json` directly to `napplet-services`. SSR in `napplet-soy` calls a thin private loopback read API on `napplet-services`. SQLite schemas, OG fonts/rendering and media caches belong strictly to `napplet-services`; browser protocol reads stay direct to Nostr relays, Blossom and GRASP.
5. **GRASP smart-HTTP CORS for browser proposals:** expose explicit CORS headers and `OPTIONS` preflight support on GRASP smart-HTTP endpoints (`/info/refs`, `/git-upload-pack`, `/git-receive-pack`) while keeping `/metrics` blocked, enabling forkless browser NIP-34 pushes to `refs/nostr/<event-id>` with clear fallback diagnostics when a third-party Git host lacks CORS.
6. **Market CVM contract (Phase 4):** implement `napplet-cvm-v1` compatibility ([`napplet/cvm`](https://github.com/napplet/cvm)) over pure ContextVM atop the extracted Docker worker engine, keeping CVM billing/session logic cleanly decoupled from Hosted Studio's HTTPS+SSE transport.
7. **Compatibility and idempotency:** maintain a capability/version handshake and fixtures covering the current and previous supported client/service pair. An older open browser tab must either remain supported or receive an actionable upgrade response before any mutation starts. Retrying an uncertain mutation must not repeat inference, publication or payment.

## Deployment architecture

Keep the existing VPS, Caddy, process supervision and Docker isolation while migrating from monolithic rebuilds ([`scripts/deploy-remote.sh`](https://github.com/soytec/napplet-soy/blob/a732a92986d8a375b45dcbb9cc048ab16631b310/scripts/deploy-remote.sh)) to independent per-component CI builds and deploys rehearsed on isolated staging.

| Deployment unit | Owner & artifact | Activation policy |
| --- | --- | --- |
| Stateless SSR/SPA web shell | `napplet-soy` immutable web release | Deploy independently after `@soytec/service-contracts` checks; no Studio restart required. |
| Hosted Studio controller & inference broker | `napplet-services` versioned Bun 1.3.8 (`legacy-x64`) release | Drain active turns and preserve operation receipts before replacing the single controller. |
| Ephemeral Docker worker profiles | `napplet-services` images pinned by digest (`--rm --network=none --read-only`, RO `node_modules`) | Validate profile on target CPU before assigning new jobs; retain the previous compatible digest. |
| Catalog, Site API, OG, Previews & Indexer | `napplet-services` versioned Bun 1.3.8 (`legacy-x64`) release + schema version | Independent activation with additive migration and health checks. |
| Market `napplet-cvm-v1` adapter (Phase 4) | `napplet-services` ContextVM service over shared worker engine | Independent process activation; isolated CVM identity and billing ledger. |
| Relay, Blossom, GRASP, Public-CVM & TURN | `napplet-services` operator packaging & pinned upstream/custom artifacts | Restart only when that component or its configuration changes. |

Build immutable release artifacts in CI, then promote the exact tested artifacts to isolated staging and production through explicit operator-triggered deploys. Keep component deployment scripts with the owning component and maintain a reviewed deployment manifest and Caddy templates in `napplet-services` recording web, service, worker, `@soytec/*`, `@soytec/service-contracts`, `soyli` and state-schema versions. Store only templates and references publicly; secrets remain host-provisioned.

The `legacy-x64` CPU profile is a hard acceptance gate. A passing Linux amd64 CI build does not prove compatibility with the production VPS. Test exact `napplet-services` controller, catalog and worker artifacts under **Bun 1.3.8 (`legacy-x64`)**, including child processes and recovery. End-user `soyli` binaries remain on **Bun 1.4.3** and must not silently replace the VPS legacy-CPU runtime profile.

A UI release must not require a Studio restart. A controller release must never run two controllers against the same mutable workspace. Distributed cross-host worker scheduling remains a separate later decision.

## State, authority and rollback

- Keep persistent data outside release directories: draft metadata and Git repos, job receipts, encrypted provider credentials and their master key, service identities, relay data, Blossom objects, GRASP repos, moderation/configuration state and caches. Classify which stores are reconstructible rather than assuming every database is disposable.
- Assign one authoritative owner to each mutable store. After Phase 3, `napplet-soy` has no SQLite mount, `sharp`/`resvg`, OG fonts, media cache or Studio workspace access. Preserve existing workspace IDs, ownership, Git bindings, source revisions and public URLs.
- Carry forward session isolation, credential redaction, ephemeral `--rm --network=none --read-only` container restrictions and private transfer checks. Staging uses completely isolated state and identities and must never borrow production signing/payment credentials or replay live mutations.
- Preserve the selected NIP-5D proposal and upstream pins in [`docs/PROTOCOL.md`](https://github.com/soytec/napplet-soy/blob/a732a92986d8a375b45dcbb9cc048ab16631b310/docs/PROTOCOL.md). Treat all publishers equally; optional Space presentation and source metadata must never become playback requirements.
- Use additive schema changes during compatibility windows. Retain previous artifacts and a tested backup; roll back code only when the previous version can read current state, and verify restore before any destructive migration.
- Expose health and version endpoints per service and retain operation IDs and actionable, redacted diagnostics across boundaries so signing, capture, source import, CORS and publication failures remain distinguishable.

## Phased cutover and acceptance

Git history for code moved into `soytec/napplet-services` is preserved via `git filter-repo` (retaining authorship, licenses and provenance). Every runtime phase is rehearsed with independent per-component CI deploys on isolated staging before production activation.

| Phase | Scope & deliverables | Exit condition |
| --- | --- | --- |
| **Phase 0** — Architecture & governance | Finalize 3-repo DAG, Studio creation modes, phased cutover and governance roles in `soytec/.github` (this document). | Maintainers agree on boundaries, package ownership and baselines (`a732a92` / `0711ec1`). |
| **Phase 1** — `soyli` reconciliation, `@soytec/*` npm, Nix & bridge release | Reconcile unported `napplet-soy` `main` commits into `soytec/soyli`; publish pure-ESM `@soytec/protocol`, `@soytec/runtime` and `@soytec/creator` on npmjs.org (verified on Bun 1.3.8 `legacy-x64` and Bun 1.4.3); move `flake.nix` / `nix/*` and Nix validation to `soytec/soyli`; ship one bridge release (`soyli-v0.36.0`) to both `soytec/soyli` and `soytec/napplet-soy` while preserving `https://napplet.soy/install.sh` and `/cli/download/*`. | Clean `soytec/soyli` builds and `nix flake check` pass with no sibling checkout; `@soytec/*` packages install and pass tests on both Bun 1.3.8 `legacy-x64` and Bun 1.4.3; existing CLI updaters resolve `soyli-v0.36.0` cleanly. |
| **Phase 2A** — Hosted Studio extraction & `@soytec/service-contracts` | Simplify Hosted Studio to server-only NIP-98 HTTPS + SSE, ephemeral `--rm --network=none --read-only` Docker workers with RO mounted/symlinked `node_modules`, and native shell draft previews (removing `build.sock` ping-pong, CVM+transfer-spill and per-draft `startPreviewServer`); extract Hosted Studio into `soytec/napplet-services` with `git filter-repo`; publish browser-safe `@soytec/service-contracts` on npm and wire `napplet-soy` to it plus `@soytec/{protocol,runtime}`. | Hosted Studio runs in-process on `@soytec/*` under Bun 1.3.8 `legacy-x64`; `@soytec/service-contracts` carries zero server/Bun/fs/db dependencies; contract fixtures, draft/Git survival, cancellation, capture and older-tab compatibility checks pass on staging. |
| **Phase 2B** — Zero-Server Browser Studio & GRASP CORS | Ship True Zero-Server Browser Studio inside `napplet-soy` (`browser-compiler`, `browser-git`, browser BYOK LLM tool loop, native NIP-5D player, direct Blossom publish and forkless GRASP-01 NIP-34 proposals via `refs/nostr/<event-id>`); deploy explicit GRASP smart-HTTP CORS + `OPTIONS` preflight (keeping `/metrics` blocked). | End-to-end browser create, remix, compile, preview, Blossom publish and GRASP `refs/nostr/<event-id>` proposal push pass with zero VPS compute, plus actionable diagnostics when a third-party Git host lacks CORS. |
| **Phase 3** — Catalog/API/OG/Infra extraction & stateless web | Extract Catalog, Site API, OG, Previews, Indexer, Relay/Blossom/GRASP/Public-CVM/TURN packaging, Caddy templates and deployment manifest into `soytec/napplet-services` with `git filter-repo`; route `/api/*`, `/api/og/*`, `/api/previews/*`, `/cli/download/*`, `/api/studio/*` and `/.well-known/napplet.json` via Caddy directly to `napplet-services` and switch `napplet-soy` SSR to the thin private loopback read API; remove SQLite, `sharp`/`resvg`, OG fonts and media caches from `napplet-soy`. | Stateless web shell builds and runs with no backend DB or imaging dependencies; staging proves at least one web-only deploy and one service-only deploy plus backup/restore and rollback rehearsal with zero public URL regressions. |
| **Phase 4** — Market "Napplets by CVM" adapter | Add a `napplet-cvm-v1`-compatible ([`napplet/cvm`](https://github.com/napplet/cvm)) ContextVM builder adapter in `soytec/napplet-services` over the extracted Docker worker engine for external shells, AI agents and `napplet.soy` Cashu wallet users. | Isolated protocol fixture tests verify paid quote/build/preview/manifest-return flows over pure ContextVM without regressing Hosted Studio or spending live funds. |

Acceptance testing across phases must cover Git-backed and source-less remixes, expired/disconnected accounts, cancelled and interrupted jobs, capture errors, non-CORS external Git hosts and an already-open older browser tab. Use isolated protocol fixtures for signing, publication and payment checks so deployment verification never spends live funds or publishes user work.

Do not infer a successful migration from passing unit tests or repository creation alone. Record separately what has been implemented, verified and deployed.

## Finalized architecture decisions

| Area | Finalized decision |
| --- | --- |
| Package graph | Strictly acyclic 3-repo DAG (`soyli` -> `napplet-services` -> `napplet-soy`, plus `soyli` -> `napplet-soy`); no 4th shared repo. |
| Reusable `soyli` interface | Pure-ESM public npm packages `@soytec/protocol`, `@soytec/runtime` and `@soytec/creator` compatible with Bun 1.3.8 `legacy-x64` and Bun 1.4.3; `napplet-services` consumes them in-process under Bun 1.3.8 while end-user `soyli` binaries and `flake.nix` / `nix/*` stay in `soytec/soyli` on Bun 1.4.3. |
| Service contracts | `soytec/napplet-services` owns and publishes browser-safe `@soytec/service-contracts` on npm; Caddy routes `/api/*`, `/api/og/*`, `/api/previews/*`, `/cli/download/*`, `/api/studio/*` and `/.well-known/napplet.json` directly to services while SSR uses a thin private loopback read API. |
| Studio creation modes | Replace the `build.sock` / CVM+transfer-spill hybrid with three clean modes: Zero-Server Browser Studio (`napplet-soy`), Server-Only Hosted Studio (NIP-98 HTTPS + SSE + ephemeral read-only Docker + native shell previews in `napplet-services`), and Phase 4 Market `napplet-cvm-v1` (`napplet-services`). |
| Release & deployment flow | Preserve Git history via `git filter-repo`; build immutable per-component artifacts in CI; rehearse independent deploys and rollbacks on isolated staging before operator-triggered production promotion; bridge `soyli-v0.36.0` to both `soyli` and `napplet-soy`. |
| Repository access & deploy authority | `hzrd149` holds Admin on `soytec/soyli`, Maintain on `soytec/napplet-soy`, and direct Maintain access on `soytec/napplet-services` (see [GOVERNANCE.md](GOVERNANCE.md)). Production deployment credentials and host promotion access remain assigned explicitly and separately from GitHub repository roles. |

This document serves as the organization-level architecture map. Component-specific operational runbooks, schemas and implemented limits remain in their owning repositories.
