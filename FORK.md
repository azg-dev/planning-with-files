# Fork notes (azjhf-dev)

This is a personal fork of [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files). It is **pinned**, not tracking upstream.

| | |
|---|---|
| Upstream | https://github.com/OthmanAdi/planning-with-files |
| Pinned version | `v3.31.0` |
| Pinned commit | `e400c9c974a2c955d3b50ec00e3b5025ecd670ec` |
| Upstream default branch | `master` (not followed) |
| License | MIT (unchanged) |
| Fork branch | `dsh-fork` (this branch): the pinned commit plus this file and a README banner. No code changes. |

No pull requests are sent upstream. To update, review the upstream diff first, then move the pin on purpose.

## Vetting notes (checked 2026-12-10 against the pinned tag)

- Scope: a skill plus hooks that keep planning notes in files. It ships config for many agents (including a `.dsh` folder).
- No network calls found in hooks or scripts (grep for curl, wget, fetch, urllib, requests, sockets: none). URLs appear only in `secure-planning/audit_archive.py` and a README build script.
- The one child-process use is in the Pi extension runtime (`.pi/...`), not the DSH path.
- Not a DSH npm plugin: no `engines.dsh` range, so no version gate to check.
- Upstream: 28.5k stars, MIT. Clears the 1k bar.
- Not a security review of every line.

## Compatibility with the azjhf-dev/deepseek-harness fork

It is a skill and hook pack with a `.dsh` folder, not a Cordis plugin, so it should not interact with the browser-handoff or sidebar changes. Not installed or exercised against the dsh fork.
