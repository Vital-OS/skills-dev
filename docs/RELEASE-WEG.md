# Release-Weg (seit 2026-11-30)

Entscheid: `nimmsel23/vos` `org/DECISIONS/2026-11-30-trunk-based-dev-repos.md` (vos#187).

- `master` ist der einzige Hauptbranch. Agenten arbeiten auf `codex/`, `vibe/`, `claude/`, `research/` oder `orch/` und öffnen PRs direkt gegen `master`.
- `Check (Skills)` läuft auf jedem PR gegen `master` und auf jedem Push auf `master`.
- Preview: 24h-Kanal je PR. Ein fester Kanal `dev` gibt es nicht.
- Nach grünem Check mergt der Org-Bot. Live-Deploy startet auf dem Push nach `master` (`Live Deploy (Skills master)`).
- Shell-Pin: `vos-release` / `vos-ship` pinnt `origin/master`.
- Der vorhandene Branch `dev` bleibt liegen und wird nicht als Arbeitsbranch benutzt.
