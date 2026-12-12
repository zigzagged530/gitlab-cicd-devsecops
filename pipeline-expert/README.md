# Module `pipeline-expert` — GitLab CI/CD expert (v1.1)

AI agent skill to **create, debug and harden** GitLab CI/CD pipelines on shell-executor runners (Windows PowerShell or Linux bash). The skill itself is written in French; GitLab keywords stay in English.

| File | Purpose |
|------|---------|
| `SKILL.md` | The skill: 6 `/gitlab` commands, procedures, output formats, safety checklists |
| `ETAT-gitlab-ci.txt` | **Fictitious** example of the state file the skill maintains (runners, conventions, variable settings, resolved errors). Contains no real data. |
| `REF-gitlab-ci.md` | Links to the official GitLab documentation (rules, workflow, masked and protected variables, cache, artifacts, needs, resource_group) |

Usage: paste `SKILL.md` as the first message of a chat, then paste `ETAT-gitlab-ci.txt` and `REF-gitlab-ci.md` (replace the fictitious state file with your own). The skill confirms what it loaded and waits for a command.

Licence: [MIT](../LICENSE) © 2026 zigzagged530
