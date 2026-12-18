# quake-mods-server (folder: quake-mods-site). FROZEN

As of 2026-12-18 this repo is **frozen and kept for reference only**. It was a Flask + SQLite admin app that
published an Ironwail `content.json` single-PAK catalogue. That model is no longer used.

Quake mods now live in the other two repos:

| Repo | Path on srubuntu | Role |
| --- | --- | --- |
| doom-wad-manager | `~/Projects/doom-wad-manager` | Server for Doom **and Quake**: Doom/Quake switch, Quaddicted import, original ZIPs plus a gamedir layout (`internal/quakelayout`, `internal/quaddicted`) |
| doom-bridge | `~/Projects/doom-bridge` | Client on the Deck: unpacks Quake mods into `<base folder>/<gamedir>`, runs ports and couch-quake, syncs saves |
| **quake-mods-server** (this) | `~/Projects/quake-mods-site` | Retired. Its PAK checks, layout rules and Quaddicted notes (`docs/quaddicted.md`) were ported to Go in doom-wad-manager |

## Working in this repo

- Do not add features here. A Quake feature request belongs in doom-wad-manager (server) and/or doom-bridge (client); say so and point there.
- Acceptable work: finishing the freeze notice, fixing the README, or reading this code to port or compare logic.
- When porting, the Go versions in doom-wad-manager are authoritative; note any behaviour difference rather than silently copying it.
- Tests (only if you touch code): `python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt && python -m pytest tests`.
- Large binary test assets (`*.zip`, `pak0.pak`, screenshots) sit in the working tree; do not commit new ones.
