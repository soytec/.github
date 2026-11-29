<p align="center">
  <a href="https://napplet.soy">
    <img src="https://raw.githubusercontent.com/soytec/.github/main/profile/soybert.png" width="120" alt="Soybert, the napplet.soy mascot" />
  </a>
</p>

<h1 align="center">Soytec</h1>

<p align="center"><strong>Small code. Big weird.</strong><br />Tools for creating, sharing and remixing napplets.</p>

<p align="center">
  <a href="https://napplet.soy">Play and create</a> ·
  <a href="https://napplet.soy/docs">soyLI documentation</a> ·
  <a href="https://github.com/soytec/.github/blob/main/GOVERNANCE.md">Project roles</a> ·
  <a href="https://github.com/soytec/.github/blob/main/ARCHITECTURE.md">Architecture</a>
</p>

We build open-source tools for small games, useful apps and digital experiments on Nostr.
Create something, share its source, remix it, or propose an improvement to the original.

| Project | What it does |
| --- | --- |
| [napplet.soy](https://github.com/soytec/napplet-soy) | The web shell and Browser Studio: discover, play, create, publish and collaborate on Nostr (moving to a stateless shell + True Zero-Server Browser Studio). |
| [soyLI](https://github.com/soytec/soyli) | The command-line workshop (`soyli`), target home for Nix packaging and `@soytec/{protocol,runtime,creator}` npm packages. |
| [napplet-services](https://github.com/soytec/napplet-services) | Target home for Hosted Studio, Catalog/Site API/OG/Previews/Indexer, protocol infrastructure packaging, `@soytec/service-contracts` and the Phase 4 `napplet-cvm-v1` builder adapter. |
| [cartridges](https://github.com/soytec/cartridges) | Open specification for portable, sandboxed backend cartridges executed in remote ContextVM slots. |

**Phased extraction is planned; hosted services still run from `napplet-soy`.** Standalone CLI source lives in [soytec/soyli](https://github.com/soytec/soyli), and the finalized 3-repo architecture and phased cutover into [soytec/napplet-services](https://github.com/soytec/napplet-services) are documented in [ARCHITECTURE.md](https://github.com/soytec/.github/blob/main/ARCHITECTURE.md). Keep using the [existing installer and documentation](https://napplet.soy/docs) (`https://napplet.soy/install.sh` and `/cli/download/*` remain preserved through the release-channel transition).
