# First Bite Labs

Focused open-source infrastructure and developer tools: production FX rate
publishing, local-first AI coding workflows, and deterministic browser audio
testing.

| Repository | What it does | Stack |
| --- | --- | --- |
| [Resplit FX](https://github.com/firstbitelabsllc/resplit-fx) | Reconciles daily FX rates across 166 currencies with a 2-of-N quorum and serves static JSON through a Cloudflare Worker gateway. | Go, Cloudflare Workers, Pages |
| [Skillbox](https://github.com/firstbitelabsllc/skillbox) | Mounts one Git-backed `SKILL.md` repository across Claude Code, Codex, Cursor, and other coding agents with fail-closed symlinks. | Python (stdlib only) |
| [Voice Debug Harness](https://github.com/firstbitelabsllc/voice-debug-harness) | Feeds WAV fixtures into Chromium's `getUserMedia()` microphone path under Playwright and measures signal energy offline. | JavaScript, Playwright |
| [Claudux](https://github.com/firstbitelabsllc/claudux) | Updates VitePress docs from code changes using your local Claude Code or Codex CLI while keeping pinned hand-written sections intact. | Shell, Node.js, VitePress |

Built by [Leo Kwan](https://github.com/leojkwan) for [Resplit](https://www.resplit.app)
and everyday engineering workflows. Start with each repository's README for
installation, verification commands, limitations, and license details.
