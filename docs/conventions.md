# Conventions

The defaults every `~/dev` project follows. Each rule has a **why**, so you can tell when a
project really needs to differ. Deviations go in that project's `CLAUDE.md`, along with the reason.

## Identity: one slug per project

Every project has a **slug**: 2–16 characters, lowercase letters and digits, no dashes
(`gtb`, `bondhype`, `ags`). The same slug is used for:

| Where | Form |
|---|---|
| AWS resource names | `<slug>-<env>-<name>` (e.g. `gtb-demo-morning`) |
| `project` tag (cost allocation) | `<slug>` |
| Terraform state key | `<slug>/<env>.tfstate` |
| SSM secrets | `/<slug>/<env>/<kebab-name>` |
| ECR repository | `<slug>` |
| GitHub deploy role | `gh-deploy-<slug>` |
| llmkit `LLMKIT_PROJECT` | `<slug>` |

**Why:** one key joins AWS cost, LLM cost, logs and permissions. The deploy role is limited to
`<slug>-*` resources, so the naming *is* the security boundary. No dashes, because a dash already
separates the slug from the env and the name.

## Environments

- `demo` (paper/demo account) and `live` (real money), or just `live` for forward tests that
  need no staging. `local` is your laptop and only appears in llmkit records.
- Each env has its own Terraform state, SSM path, functions and buckets. demo and live run **the
  same image digest**.
- `live` is a GitHub Environment with a required reviewer. Nothing reaches live without your click.

## Region: `AWS_REGION`, default `eu-west-1`

The region is set in exactly one place, the **`AWS_REGION` env var**. When it isn't set, every
consumer falls back to **`eu-west-1`**. Never hard-code a region anywhere else.

| Consumer | How it gets the region |
|---|---|
| Python (boto3, scripts) | `config.load_env()` does `os.environ.setdefault("AWS_REGION", "eu-west-1")` and mirrors it to `AWS_DEFAULT_REGION`. Clients are created after that, so they need no `region_name` |
| Lambda | the runtime sets `AWS_REGION` itself (it's reserved; never set it in Terraform) |
| Shell scripts | `AWS_REGION="${AWS_REGION:-eu-west-1}"` at the top |
| Terraform roots | `variable "region" { default = "eu-west-1" }` → `provider "aws" { region = var.region }`. Terraform can't read arbitrary env vars, so CI passes `-var region=$AWS_REGION`, and locally `TF_VAR_region` mirrors it (shell profile below) |
| Terraform modules | inherit the provider's region (`data "aws_region"`), so they have no region variable |
| GitHub Actions | repo variable `AWS_REGION` (optional), passed as `aws-region: ${{ vars.AWS_REGION \|\| 'eu-west-1' }}`. The reusable workflow falls back to eu-west-1 too |
| `.env` / `.env.example` | always contains `AWS_REGION=eu-west-1` |

Shell profile (`~/.zshrc`), so local tools and Terraform agree:
```bash
export AWS_REGION="${AWS_REGION:-eu-west-1}"
export TF_VAR_region="$AWS_REGION"
```

The region is also part of the state bucket name (`tfstate-<account>-<region>`). A project in
another region therefore needs bootstrap applied in that region too.

## AWS / Terraform

- Terraform `>= 1.10`, AWS provider `~> 6.0`.
- State lives in S3 in the account's bucket `tfstate-<account>-<region>`, using native S3 locking
  (`use_lockfile = true`). Backend config is partial and passed at `init`. **Never use local state.**
- Default tags on every provider: `project`, `env`, `managed_by = "terraform"`, `repo`.
- Scheduled work uses **container Lambdas**:
  - one image per project, with one function per handler (`image_config.command`)
  - arm64, with the image pinned **by digest**
  - built from `uv.lock` in a multi-stage Dockerfile
  - use the `lambda-app` module rather than hand-writing these resources
- Schedules use **EventBridge Scheduler**, not EventBridge rules. **Why:** it supports time zones
  and one-off `at()` schedules.
- Reserved concurrency only once the account's Lambda concurrency quota is above 10 (new
  accounts start at 10, and AWS keeps 10 unreserved). Bootstrap § 1 requests the raise.
- Async retries default to **0**. **Why:** a retried trading job can act twice. Raise retries only
  for idempotent handlers.
- Data buckets use the `data-bucket` module: versioned, encrypted, private, `prevent_destroy`.
  Function roles get no `DeleteObject`, so stored data is append-only.
- Alarms go to the shared `platform-alarms` SNS topic, which forwards to Telegram. Don't build a
  separate alarm forwarder in each project.
- The notifier puts the cause into each ALARM message: for a Lambda `Errors` alarm, the latest
  `[ERROR]` / timeout / crash lines the function logged in the alarm's window (first line plus the
  last 3 traceback frames); for a Step Functions alarm, the failed execution's error and cause.
  To make that line say *which* job failed, log one `logger.error("<slug>-error key=value ...")`
  with the job's identifiers before re-raising. Don't catch and send alerts from `except` blocks
  instead: timeouts, out-of-memory and init failures never reach them.
- Log retention is 90 days unless the project needs an audit trail (gtb keeps 400).

## Secrets

- **SSM Parameter Store SecureString** at `/<slug>/<env>/<kebab-name>`. Secrets shared by every
  project (the Langfuse keys) go in `/platform/shared/*`. **Why not Secrets Manager:** it costs
  $0.40 per secret per month and adds nothing here unless you need managed rotation.
- Values are set by `scripts/put_secrets.py` (from `.env`), **never by Terraform**. Otherwise they
  end up in state.
- At Lambda cold start, `config.load_env()` copies parameters into `os.environ`, mapping kebab-case
  names to UPPER_SNAKE (`deepseek-api-key` → `DEEPSEEK_API_KEY`). The same code then works locally
  with `.env`.
- `.env` is gitignored. `.env.example` is committed and lists every key.

### cTrader tokens: one pair per account, rotated by the platform

A cTrader refresh spends the old refresh token. If two things hold a copy and both refresh, one
of them is left with a dead token. So the account has **one** pair, and **one** writer:

- `/platform/shared/ctrader-{client-id,client-secret,access-token,refresh-token,access-token-expires-at}`
  → `CTRADER_CLIENT_ID`, `CTRADER_ACCESS_TOKEN`, … in every function (`SHARED_SECRETS_PATH`).
  The token covers every demo and live account of that cTrader ID, so only the account to trade
  stays per project (`/<slug>/<env>/ctrader-account-id`).
- `platform-ctrader-token-refresh` (bootstrap, `ctrader_token_refresh = true`) refreshes daily,
  when under 7 days are left, and alarms to `platform-alarms` on failure. Only its role may write
  `/platform/shared/ctrader-*`.
- **Projects never refresh** and never keep their own copy (no `ctrader-*-token` under
  `/<slug>/<env>/`, no `ssm_write` for it). After a refresh the old access token stops working, so
  re-read `CTRADER_ACCESS_TOKEN` from SSM on every invocation (not only at cold start), or re-read
  and retry once on an auth error. Local runs read the same parameters with your AWS credentials
  instead of copying tokens into `.env`.

Seeding (once per account), then cut-over:

```bash
for k in client-id client-secret refresh-token; do
  read -rsp "ctrader-$k: " v && echo
  aws ssm put-parameter --type SecureString --overwrite --name "/platform/shared/ctrader-$k" --value "$v"
done
```

1. Seed with the pair that works now (the most recently refreshed project copy, or a fresh
   authorisation).
2. Deploy every project reading the shared pair, with its own refresher removed. Until then, a
   project refresh spends the shared token.
3. Set `ctrader_token_refresh = true`, apply bootstrap, and mint the access token:
   `aws lambda invoke --function-name platform-ctrader-token-refresh --payload '{"force":true}' --cli-binary-format raw-in-base64-out out.json`.
4. Delete the projects' old token parameters.

## Deployment

- **GitHub Actions only.** On every push, CI runs. A successful CI run on `main` triggers Deploy,
  which goes demo, then live (live after approval). Projects call the platform's reusable
  workflows, pinned to a tag.
- AWS access uses **OIDC** (no stored keys). Each project has its own role, trusted only from
  that repo's GitHub Environments.
- Never run `terraform apply` from a laptop against demo or live. `plan` locally is fine.
- Rollback: re-run the Deploy workflow for the last good commit (Actions → the old run →
  Re-run). The image for that commit still exists, so it redeploys as is.

## Python

- **uv** with a committed `uv.lock`, Python 3.12, `src/` layout, hatchling.
- ruff: line length 100, rules `E F W I B UP SIM`. mypy `strict` on the package.
- pytest. Tests that hit real services are marked `integration` and excluded by default.
- Configuration comes from env vars, loaded once at start-up (`config.load_env()`).

## LLM calls

- **Every call goes through llmkit**, and every call names its `component`. Each project has one
  module (`llm.py`) that owns the client. See `llm-observability.md`.
- Use temperature 0 and structured output (JSON mode or tool calling) for anything a program parses.
- Version prompts as files (`prompts/<name>_v<N>.txt`) and pass the id as `prompt_id`.
  **Why:** when a prompt changes you can see its effect on behaviour and cost.
- Use one DeepSeek API key per project. **Why:** it gives a provider-side cross-check of
  llmkit's numbers.

## Repo hygiene

- Every project has a `CLAUDE.md` holding its commands, layout and domain rules. Shared rules
  live in `docs/project-rules.md`, which the project's `CLAUDE.md` imports
  (`@~/dev/trading/platform/docs/project-rules.md`), so don't copy them into projects.
- Never commit: `.env`, `*.tfstate*`, `tfplan`, `infra/.terraform/`.
