# gq-setup

For agents maintaining this repo. It is not Vicky's setup guide: she never reads this file, and `agent/CLAUDE.md` is
what her machine loads.

Public repo that sets up a GQ staff computer for the CRM. Vicky's Claude fetches `SETUP.md` raw and clones the repo.

## Layout
- `SETUP.md`, `README.md`, `PROBE.md`: the setup steps and what staff see. Change only on request; keep the wording.
- `agent/`: applied to her `~/.claude` by `agent/apply.mjs` (CLAUDE.md, settings, skills, `plain` output style).
- `agent/scripts/`: help-bundle scripts and their tests.
- Root files (this one, `package.json`, `biome.json`, `mise.toml`, `docs/`, `.github/`) are maintainer tooling only.

## Commands
- `pnpm check`: Biome lint and format.
- `pnpm test`: `node --test agent/scripts/`.

## Rules
- `agent/output-styles/plain.md` must stay byte-identical with the copy in the CRM repo; its CI diffs against `main` here.
- `main` is what Vicky's laptop pulls. Push only checked work.
- No LICENSE yet: the owner decides.
