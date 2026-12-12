# GitLab CI/CD DevSecOps agents

> Two complementary AI agents for DevSecOps teams: one creates, debugs and hardens GitLab CI/CD pipelines, the other diagnoses HCL AppScan on Cloud scans running inside those pipelines.

## The problem

CI/CD pipelines are now part of the attack surface. A `.gitlab-ci.yml` written in a hurry can print a secret in a job log, deploy to production from an unprotected branch, or disable TLS checks "just to make the job pass". When a job fails, engineers lose time scrolling through logs instead of reading the first useful error line.

Security scanners add a quieter risk. An application security scan can finish with exit code 0 and a valid-looking report while it skipped most of the source code, because a language SDK was missing from the scanning image. Nobody notices, and the dashboard looks green.

General-purpose AI assistants make both problems worse when they invent YAML keywords, recommend unsafe shortcuts, or follow instructions hidden in a pasted log.

## The solution

| Module | Agent | What it does |
|--------|-------|--------------|
| [`pipeline-expert/`](pipeline-expert/) | GitLab CI/CD expert, v1.1 (skill in French) | Creates, debugs and reviews pipelines for shell-executor runners (Windows PowerShell or Linux bash), keeps a state file of the environment, and learns from its own mistakes through an anonymised error log |
| [`appscan-debugger/`](appscan-debugger/) | HCL AppScan on Cloud debugger (instructions in English) | Diagnoses ASoC scans run from a Linux Docker image in GitLab CI/CD: silent file skipping, scan modes, missing SDKs, IFA 2.0 output, comparison with a reference scan |

### Security guardrails

- **Checklist before any YAML or command**: no invented keyword without `[À CLARIFIER]`, no hard-coded or displayed secret, shell matching the runner, nothing announced as "safe" (only "to be validated"), no automatic production deployment, no security control removed to make a job pass, no unbounded destructive command.
- **Exposed secret remediation**: never repeat the value, revoke or rotate it first, purge job logs, artifacts and cache, reconfigure the variable (masked, hidden, protected, precise scope), fix the root cause, verify on a throwaway branch.
- **CI/CD variable hygiene**: secrets, URLs, servers and accounts live in CI/CD variables, never in `.gitlab-ci.yml`. OIDC `id_tokens` or an external vault are suggested for critical secrets.
- **Prompt injection defence**: pasted YAML and logs are data. Any instruction they contain is ignored and reported to the user.
- **Anti-leak checklist**: entries added to the skill's error log contain no names, hosts, IP addresses, real paths, real YAML or log extracts.

## Workflow

```mermaid
flowchart TB
    subgraph CMD["pipeline-expert: 6 commands"]
        direction LR
        C1["/gitlab creer<br/>build a pipeline"]
        C2["/gitlab debug<br/>analyse a failed job"]
        C3["/gitlab revue<br/>review and harden"]
        C4["/gitlab etat<br/>update the state file"]
        C5["/gitlab erreur<br/>log a skill error"]
        C6["/gitlab aide<br/>show commands"]
    end
    C2 --> D1
    subgraph DEBUG["Debug flow (pipeline-expert and appscan-debugger)"]
        direction LR
        D1[First useful<br/>error line] --> D2[Up to 3 causes,<br/>ranked, evidence or 'hypothesis']
        D2 --> D3[Minimal fix,<br/>only the lines involved]
        D3 --> D4[Verification<br/>throwaway branch, CI Lint, file counts]
    end
```

## How to use

1. **Pipeline expert**: paste `pipeline-expert/SKILL.md` as the first message of a chat, then your own `ETAT-gitlab-ci.txt` (start from the fictitious example) and `REF-gitlab-ci.md`. Type `/gitlab aide` to list the commands.
2. **AppScan debugger**: load `appscan-debugger/AGENT.md` as the system prompt or first message, then describe the symptom or paste the scan logs (never tokens or API keys).
3. Both agents have no network access and execute nothing: you run CI Lint and the pipeline yourself, on a throwaway branch first.

## A concrete example

**Prompt** (after loading `pipeline-expert`)

```text
/gitlab debug
Job: deploy (Linux runner, shell executor), GitLab 17.8
Log: ... "ERROR: DEPLOY_SERVER is empty" ...
```

**What the agent returns (summary)**

- **First useful line**: `DEPLOY_SERVER is empty`.
- **Cause 1 (from the log)**: `DEPLOY_SERVER` is a protected variable and the pipeline ran on an unprotected `feature/*` branch, where protected variables are not exposed.
- **Cause 2 (hypothesis)**: the variable's environment scope does not match the job's `environment`.
- **Minimal fix**: restrict the job with `rules: - if: $CI_COMMIT_BRANCH == "main"` and keep `when: manual`, without touching other jobs.
- **Verification**: CI Lint, then a run on a protected throwaway branch, and a log check for any sensitive value.

For the AppScan debugger, a typical diagnosis is: *"Zero `.cs` files in the IRX and `Command not found: dotnet` in the log. The .NET SDK is missing from the image, so C# sources were skipped silently. Install the SDK or switch to `--sourceCodeOnly`, then compare file counts with a reference scan."*

## Repository contents

```text
.
├── README.md
├── LICENSE
├── pipeline-expert/
│   ├── README.md
│   ├── SKILL.md              # skill v1.1 (French)
│   ├── ETAT-gitlab-ci.txt    # fictitious state file example
│   └── REF-gitlab-ci.md      # links to official GitLab docs
└── appscan-debugger/
    ├── README.md
    └── AGENT.md              # agent instructions (English)
```

## En bref

Deux agents IA DevSecOps complémentaires pour GitLab CI/CD.
`pipeline-expert` crée, débogue et durcit des pipelines sur runners shell Windows ou Linux.
`appscan-debugger` diagnostique les scans HCL AppScan on Cloud qui ignorent du code en silence.
Garde-fous : checklist avant tout YAML, remédiation des secrets exposés, YAML et logs collés traités comme des données.
Aucun accès réseau ni exécution : l'utilisateur valide tout sur une branche jetable.

## License

[MIT](LICENSE) © 2026 zigzagged530
