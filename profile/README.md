<a href="https://archipelag.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" alt="Archipelag.io banner: compute, closer to you.">
  </picture>
</a>

<p align="center">
  A distributed compute network routing AI workloads to nearby community-operated hardware.<br/>
  OpenAI-compatible. Free to use in Phase 2.
</p>

<p align="center">
  <a href="https://archipelag.io">Website</a> &middot;
  <a href="https://app.archipelag.io">App</a> &middot;
  <a href="https://docs.archipelag.io">Docs</a> &middot;
  <a href="https://api.archipelag.io">API Reference</a> &middot;
  <a href="https://archipelag.io/news/">News</a>
</p>

<table align="center"><tr>
<td><a href="https://github.com/archipelag-io/island"><img src="assets/tile-island.png" alt="Run an Island: lend an idle computer to the network." width="260"></a></td>
<td><a href="https://docs.archipelag.io/sdks/"><img src="assets/tile-sdks.png" alt="Python and TypeScript SDKs." width="260"></a></td>
<td><a href="https://github.com/archipelag-io/island-cli"><img src="assets/tile-cli.png" alt="The island command line." width="260"></a></td>
</tr></table>

<p align="center"><a href="https://archipelag.io/cargo/"><img src="assets/cargo-catalog.png" alt="The Cargo catalog on archipelag.io: models and tools with their format and memory needs." width="720"></a></p>

### What is Archipelag.io?

Archipelag.io connects people who need AI compute with people who have idle GPUs. Consumers submit inference jobs — LLM chat, image generation — and the platform routes them to the nearest available Island (compute contributor), streaming results back in real time. Islands earn virtual credits for every Job they complete.

The API is OpenAI-compatible. Switch one URL and your existing code works.

**Free open beta, now in [Phase 2](https://archipelag.io/status/).** New accounts get virtual credits. Credits have no cash value; real-money billing and Island payouts are not enabled.

### For developers

- **OpenAI-compatible API** — drop-in replacement, one URL change
- **Python SDK** — `pip install archipelag` → [`archipelagio-python`](https://github.com/archipelag-io/archipelagio-python)
- **JavaScript SDK** — `npm install @archipelag/sdk` → [`archipelagio-js`](https://github.com/archipelag-io/archipelagio-js)
- **CLI** — `island chat "Hello"` → [`island-cli`](https://github.com/archipelag-io/island-cli)
- **API reference** — interactive docs at [api.archipelag.io](https://api.archipelag.io)

### For Island owners

Contribute your idle hardware and earn virtual credits. You set an asking price, the platform matches you with nearby demand. Islands run only Cargos the network has approved, inside a sandbox with resource limits. A GPU helps with larger models but is not required.

[Learn more →](https://archipelag.io/earn)

### Open source

| Repo | Description |
|------|-------------|
| [`island`](https://github.com/archipelag-io/island) | Island agent — runs on contributor machines (Rust) |
| [`island-cli`](https://github.com/archipelag-io/island-cli) | CLI for chat, jobs, and account management |
| [`archipelagio-python`](https://github.com/archipelag-io/archipelagio-python) | Official Python SDK |
| [`archipelagio-js`](https://github.com/archipelag-io/archipelagio-js) | JavaScript/TypeScript SDK with React hooks |
| [`api.archipelag.io`](https://github.com/archipelag-io/api.archipelag.io) | Interactive API reference (OpenAPI 3.1 + Scalar) |
| [`archipelag.io`](https://github.com/archipelag-io/archipelag.io) | Marketing website |
| [`wasm-cargos`](https://github.com/archipelag-io/wasm-cargos) | Compiled WASM Cargos, served at bay.archipelag.io |

### Get involved

- **Try it** — [app.archipelag.io](https://app.archipelag.io)
- **Build on the API** — [docs.archipelag.io](https://docs.archipelag.io)
- **Run an Island** — [archipelag.io/earn](https://archipelag.io/earn)
- **Report bugs or ideas** — [open an issue](https://github.com/archipelag-io/archipelag.io/issues) or email [hello@archipelag.io](mailto:hello@archipelag.io)

---

<p align="center">
  <sub>Named after an archipelago — a network of independent islands working together.</sub>
</p>
