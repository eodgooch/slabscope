# AGENTS.md

SlabScope: a mobile-first research page for graded trading cards. The build spec is `slabscope-SPEC.md`.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues on `eodgooch/slabscope`, through the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), each label string matching its role. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Commits

Every commit is GPG-signed (key `ABEC574D0BAE9E68`, `eodgooch@gmail.com`) so GitHub shows it as Verified. Never pass `--no-gpg-sign`.
