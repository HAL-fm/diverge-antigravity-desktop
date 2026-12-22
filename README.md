# diverge-antigravity-desktop

Containerized Google Antigravity desktop App adapter (`antigravity-tool` +
`antigravity`) for [Diverge](https://github.com/divergenetwork/Diverge), built
for Diverge `1.0.8` (`diverge-sdk = "1.0.8"`).

> Looking for the lightweight headless `agy` CLI harness or the Antigravity +
> `Citizen` plugin instead? See the companion repo
> [`HAL-fm/diverge-antigravity`](https://github.com/HAL-fm/diverge-antigravity).

| image | folder | what it is |
|---|---|---|
| `registry.diverge.network/joeberg/antigravity-tool` | [`antigravity-tool`](antigravity-tool) | Template-scoped desktop tool hosting Antigravity App (`2.42.0`) + `agy` (`1.6.0`), Xvnc/Openbox + noVNC (`/frontend`), and exposed per-agent MCP proxy (`/api/mcp`) |
| `registry.diverge.network/joeberg/antigravity` | [`antigravity`](antigravity) | Eager connector agent that attaches to `antigravity-tool`, gates runs on Google sign-in, relays turns, and forwards GUI approval prompts as non-respondable Diverge requests |

## Image Specifications

- **[antigravity-tool/.diverge/DIVERGE.md](antigravity-tool/.diverge/DIVERGE.md)** — eager `template`-scoped `tool` image exposing `/frontend` (noVNC) and `/api` (`/api/mcp`, `/api/ping`, `/api/watch`, `/api/enqueue`).
- **[antigravity/.diverge/DIVERGE.md](antigravity/.diverge/DIVERGE.md)** — eager `agent` image declaring `antigravity-tool` as a template dependency.

## Folder Map

| Folder | Contents |
|---|---|
| `antigravity-tool/` | `diverge-tool-antigravity` Rust crate, X11/Openbox configs, `Containerfile`, `.diverge/DIVERGE.md` |
| `antigravity/` | `diverge-agent-antigravity` Rust crate, `Containerfile`, `.diverge/DIVERGE.md` |
| `.github/` | OIDC publisher action (`sign-in`), `diverge_version.py`, `release-image.yml`, `release-antigravity-tool.yml`, `release-antigravity.yml`, and `ci.yml` |

## Releasing (Two-Step Order)

Both images are built for `linux/amd64` and `linux/arm64` and published to
`registry.diverge.network/joeberg/` via GitHub OIDC trusted publishing
(`.github/actions/sign-in`, no static secrets). Before the first release, create
`joeberg/antigravity-tool` and `joeberg/antigravity` at `registry.diverge.network`
and add `HAL-fm/diverge-antigravity-desktop` as a Publisher on each.

1. Run Actions -> **release antigravity-tool** (`release-antigravity-tool.yml`) first and copy the emitted multi-platform manifest digest (`sha256:...`).
2. Record that digest in `antigravity/src/register.rs` (`DEFAULT_TOOL_DIGEST`) and document it in `antigravity/.diverge/DIVERGE.md`, commit, and push to `main`.
3. Run Actions -> **release antigravity** (`release-antigravity.yml`). (Until `DEFAULT_TOOL_DIGEST` is set, `antigravity` requires either `tool_image` in agent arguments or `TOOL_IMAGE_DIGEST` at build time.)

## Local Verification

```bash
cargo fmt --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
```

## License

[Apache-2.0](LICENSE)
