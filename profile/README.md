# Unbatch

**High-performance data engines, graph analytics, and systems software.**

We build lean, predictable, self-contained infrastructure and analytical tools — engineered for low memory overhead, fast cold starts, and clean cross-language interoperability.

- [Website](https://unbatch.dev)
- [Documentation](https://docs.unbatch.dev)
- [Repositories](https://github.com/orgs/unbatch/repositories)
- [Contributing](https://github.com/unbatch/.github/blob/main/CONTRIBUTING.md)
- [Security](https://github.com/unbatch/.github/blob/main/SECURITY.md)

---

## Open Source Projects

| Project | Description | Stack | License |
|---|---|---|---|
| [**rgraph**](https://github.com/unbatch/rgraph) | Zero-bloat memory-mapped CSR graph engine for hop-constrained weighted shortest paths, Yen's *k*-shortest, temporal AML analytics, and multi-dataset GraphRAG serving on 100M+ node graphs. | Rust, CLI, HTTP, MCP, C, Go, Python, WASM | Apache-2.0 |
| [**rmatch**](https://github.com/unbatch/rmatch) | Zero-bloat probabilistic Fellegi-Sunter entity resolution and record linkage engine with billion-row external-memory dedupe, memory-mapped `RMATCH01` index, and native `RGRAPH01` export. | Rust, CLI, HTTP, MCP, C, Go, Python, WASM | Apache-2.0 |
| [**unbatch-auth**](https://github.com/unbatch/unbatch-auth) | Modular, zero-copyleft Rust authentication library: Local Argon2id, OIDC PKCE/JWKS, AD/LDAP(S), TOTP MFA, scoped API tokens, session cache, SIEM CEF/Syslog, Axum router, and optional KZ NCA EDS. | Rust, Axum, PostgreSQL | Apache-2.0 |

---

## Engineering Principles

- **Zero bloat** — minimal dependencies, compact binary layouts, and predictable memory footprints.
- **Self-contained deployment** — single binaries and clean formats that run anywhere, including offline and air-gapped environments.
- **First-class interoperability** — shared core engines exposed cleanly via CLI, HTTP, MCP, C-ABI, Go, Python, and WebAssembly.
