# Rules for projects on the platform

Imported by the `CLAUDE.md` of every project that deploys or uses platform pieces
(`@~/dev/trading/platform/docs/project-rules.md`). New projects get the import from the template.
Research repos (notebooks, one-off backtests) don't import it and don't follow these rules until
they're promoted (generate them from the template, or add the import plus CI).

Paths below are relative to `~/dev/trading/platform/`.

When a task touches one of these areas, read the linked doc **before** designing or writing code,
and follow it rather than inventing a project-local pattern.

| Task | Read first |
|---|---|
| Creating a new project | `docs/new-project.md`. Generate it with the copier template, don't hand-roll it |
| Terraform, AWS resources, Lambda, schedules, alarms, buckets | `docs/conventions.md`, `terraform/modules/*/README.md` |
| Deployment, GitHub Actions, CI | `docs/deployment.md` (§ Troubleshooting for errors already solved once) |
| Any code that calls an LLM | `docs/llm-observability.md`, `llmkit/README.md` |
| Secrets, env vars, `.env` | `docs/conventions.md` § Secrets |
| cTrader credentials / token refresh | `docs/conventions.md` § Secrets (cTrader tokens) |
| Python tooling (uv, ruff, mypy, pytest) | `docs/conventions.md` § Python |
| Changing an existing project's infra or LLM code | `docs/adoption.md`. It has that project's migration plan and status |

## Core defaults (details in docs/conventions.md)

- **Identity:** each project has a short slug (`gtb`, `bondhype`, `ags`). It's used in AWS names
  (`<slug>-<env>-<name>`), the `project` tag, SSM paths `/<slug>/<env>/*`, the state key
  `<slug>/<env>.tfstate` and `LLMKIT_PROJECT`.
- **Region:** always read from the `AWS_REGION` env var, defaulting to **eu-west-1**. Never
  hard-code a region. Python: `os.environ.setdefault("AWS_REGION", "eu-west-1")` (the template's
  `config.load_env()` does it). Shell: `${AWS_REGION:-eu-west-1}`. Terraform: `var.region`
  (default eu-west-1) fed by `TF_VAR_region` / `-var`. Actions: `vars.AWS_REGION || 'eu-west-1'`.
- **Infra:** Terraform with state in S3 (`tfstate-<account>-$AWS_REGION`).
  Container Lambdas (arm64, pinned by digest) come from the platform `lambda-app` module, with
  EventBridge Scheduler and alarms to `platform-alarms`.
- **Deploy:** GitHub Actions only, through the platform's reusable workflows with OIDC. Push to
  main → CI → demo → live (live needs approval).
- **LLM:** every call goes through **llmkit**, with a `component`, from a single `llm.py` per
  project. Never call `openai`/`anthropic` SDKs directly in new code.
- **Secrets:** SSM SecureString, set by `scripts/put_secrets.py`, never by Terraform. `.env`
  locally.
- **cTrader tokens:** one pair per AWS account in `/platform/shared/ctrader-*`, refreshed only by
  the platform's `platform-ctrader-token-refresh`. Projects read it (re-read per invocation) and
  never refresh or keep their own copy; only the account id is per project.
- **Python:** uv + `uv.lock`, 3.12, `src/` layout, ruff (100, `E F W I B UP SIM`), mypy strict,
  pytest with an `integration` marker.

## Precedence

1. The project's own `CLAUDE.md` wins on anything project-specific, including a deliberate
   deviation from the platform (it should say why).
2. Otherwise follow the platform. If an existing project hasn't migrated yet, don't silently
   rewrite it: follow its current pattern for small changes, and use the plan in
   `docs/adoption.md` when the task is about that area.
3. If a project needs something generic the platform lacks (a new module, sink or workflow
   input), propose adding it to the platform rather than solving it only locally. Changes to the
   platform go through a PR there (see the platform's own `CLAUDE.md`), and reach a project only
   through a new tag and a pin bump (`docs/publishing.md`).

`terraform apply`, deploying to live, pushing to GitHub and writing secrets outside `.env` / SSM
need explicit instruction in the current conversation (`~/dev/CLAUDE.md`).
