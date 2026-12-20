---
name: kryd
description: "Deploy and run apps on Kryd, the European cloud platform: deploys by git push, managed Postgres with pgvector, S3-compatible storage, an EU-hosted AI gateway and workflows. Use when the user wants an app live on Kryd, works in a project that deploys to Kryd, or has the Kryd tools (MCP) connected."
---

<!-- Generated from the Kryd CLI's agent rules; changes made here are overwritten on the next release. -->

# Kryd

## Using the Kryd tools

When the Kryd tools (the Kryd MCP server) are connected, use them for everything Kryd. The terminal commands further down do the same from a shell.

- **Start with `whoami`.** It says who you act for, in which account, and what that account's plan allows. Connecting the tools is the sign-in: the person approved it in their browser, for one account.
- **Read or write.** The person grants either read access (look at projects, deploys and logs) or write access (also create projects, deploy and change settings). A tool that changes something answers 403 on a read-only grant: ask the person to reconnect with write access instead of working around it.
- **Projects:** `list_projects` and `get_project`; `create_project` makes a project with its own git repository.
- **Deploying from this machine:** if you have the `push` tool (the local server, `kryd mcp`), use it. It pushes the committed work without the credential ever reaching you.
- **Deploying from elsewhere:** `prepare_push` gives one credential for one push, valid 15 minutes. Call it once, right before `git push`, and push the way its `howToPush` says: the credential goes through environment variables, never on the command line, into a git remote or into `.git/config`. Nothing refuses a new call and you never wait for one: a call only makes another credential, so lost it, or a push refused with 401? Call it again. A 403 means this grant or role may not push: a new credential will not help, so tell the person.
- **Following a deploy:** a push to the production branch deploys to production; any other branch gets a preview. After the push call `wait_for_deploy` with the project, the commit you pushed (`commitSha`) and its `branch`: it waits for that commit's deploy until it is `live` (with its `url`) or `failed`. A client with MCP Tasks gets a task it polls; otherwise the call answers within 45 seconds with the status so far, and you call it again. It follows ONE deploy: a project with several apps gets one per app, so take their ids from `list_deployments` and wait for each (`deploymentId`) before you call the push done. On `failed`, read `get_logs` for that deploy, fix the cause, and push again. Still not live after 15 minutes: read `get_logs` and tell the person instead of waiting on. `rollback` returns to an earlier deploy; `redeploy` builds the same commit again.
- **What is live:** `live_deployments` shows, per branch and app, the deploy that serves now (its id, full commit sha, since when, URL) and a newer one that is still building or failed — production and every preview. Use it to prove a push is live, or to find a preview's deploy id.
- **Resources:** `add_resource` adds a database, storage, the AI gateway or workflows; `ai_models` lists the models; `workflow_scaffold` sets up a worker; `add_domain` connects your own domain.
- **Env vars:** `env_set` sets one; `env_list` returns names only, never values.
- **Plan and payment:** `get_plan` shows the plan, the trial, what is used and the prices. Money always goes through the person, never through you: `save_billing_details` asks them to fill in a form, `start_payment` returns a Mollie link they open and pay themselves, and `payment_status` checks the outcome afterwards. `switch_tier` and `buy_ai_bundle` show the person the price and act only on their yes. A client that cannot ask the person gets the dashboard link instead, and a read-only grant cannot pay.

### Git, branches and previews

- Pushing deploys. A push to the project's production branch (`get_project` names it; usually main) goes to production. Any other branch gets its own preview URL and never touches production: a test branch is just a pushed branch. A worker-only project gets no preview (and no URL).
- The project's repository is the git remote kryd (`git remote add kryd <cloneUrl>`). A GitHub origin may stay beside it; push to kryd to deploy.
- A Kryd repository that has commits is built on, never replaced: fetch it first (from elsewhere with the `prepare_push` credential, as its howToFetch says), then branch from or merge its production branch. Never `git init` a second history for it and never force-push.
- Only a repository `create_project` has just made is known to be empty (repo.empty true). An adopted one (repo.empty false), or one `get_project` shows, may hold commits: fetch first.
- A preview is a branch of the same project and runs on that project's resources: its production database and bucket, unless the project has a preview database. Another app gets its own project (`create_project`), never a preview inside one. No room for another project on the plan: call `get_plan` and follow the error's Next (the upgrade through `switch_tier` or the dashboard), or ask the person which project may go.
- `prepare_push` gives one short-lived credential for a fetch and the push that follows; call it right before, and use it as its howToFetch and howToPush say. `prepare_push` takes the branch to push to (default: production). Where the server offers a push tool (the local one), use that instead.

## Deploying on Kryd

This project deploys to Kryd, a European cloud platform. Use what it already provides instead of adding another service:

- **Git is the deploy.** The repository lives on Kryd's own git server in the EU (remote `kryd`). `git push kryd <branch>` or `kryd push` builds and deploys; every other branch gets its own preview URL. Don't add CI deploy pipelines, hosting Dockerfiles or another platform's config.
- **Database:** managed Postgres — `kryd db add`, then use `DATABASE_URL`. Preview deploys can get a database of their own: `kryd db add --preview`. These extensions are already on, so `CREATE EXTENSION IF NOT EXISTS` for them just works: `vector` (pgvector), `pg_trgm`, `unaccent`, `citext`, `pgcrypto`, `uuid-ossp`, `btree_gist`, `btree_gin`; no others can be added. They live in schema `extensions`, which is on the search path: write `vector(1024)`, not `public.vector`. Store embeddings and run vector search in Postgres with pgvector — don't add a vector-database container. Don't add a database container or SQLite for production data.
- **File storage:** S3-compatible object storage — `kryd storage add`.
- **AI:** an EU-hosted, OpenAI-compatible gateway with several models — `kryd ai add`; list the current models with `kryd ai models`. Don't add provider API keys.
- **Long-running or background work** — jobs, retries, schedules — belongs in a workflow (`kryd workflow init`), not in a request handler, a timer loop or a separate queue.
- **Incoming webhooks** (Stripe, GitHub, …) go to a workflow webhook, created in the Kryd dashboard under Workflows, so every delivery is stored and retried instead of handled inside a web request.
- **Your own domain:** `kryd domain add <host>` prints the DNS records to create; the HTTPS certificate is automatic.
- Everything runs in the EU; keep data and model calls there.

### Rules

- **Listen on `$PORT`.** The platform sets it; never hardcode a port. An app that listens anywhere else fails the health check, and its deploy never goes live.
- **Your app can run in several instances.** Under load Kryd starts more of them. Keep sessions and state in the database, not in memory.
- **Check before you push.** Run the project's own typecheck and build before `kryd push`: a failed deploy costs a minute, a local check seconds.
- **The project link** is `.kryd/project.json` (per developer, gitignored). Commands find it by walking up to the git root, so they need no project id inside this repository.
- **Injected env vars — never set these yourself:** `DATABASE_URL`; `AI_GATEWAY_URL` (already ends in `/v1`) and `AI_GATEWAY_TOKEN`; `HATCHET_CLIENT_TOKEN`; and for storage `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_ENDPOINT_URL_S3`, `BUCKET_NAME`. Kryd injects each one once its resource is added (`kryd db add`, `kryd ai add`, `kryd workflow add`, `kryd storage add`).
- **Which commit runs:** every deploy, production and preview, gets `KRYD_COMMIT_SHA` (the full commit sha) and `KRYD_DEPLOYMENT_ID` (`dpl_…`) — show them in a health endpoint if you need proof of what is live. `kryd status` lists what is live per branch, and `kryd logs --runtime <dpl_…>` follows one deploy's output, a preview's too.
- **Call the AI gateway from server code only.** `AI_GATEWAY_TOKEN` must never reach a browser.
- **Workflows:** `kryd workflow init --language typescript|python|go` scaffolds a worker, declared in `kryd.json` (`"web": false` = the project is a worker only). Make every task safe to run twice: a worker stops within seconds on SIGTERM, and the engine re-runs the task.
- **Worker size:** a worker that needs more memory asks for it in `kryd.json` — `"workflows": {"path": "…", "size": "l"}`. `m` is the default; `l` and `xl` up to the account's tier, and a size above it fails the deploy.
- **Login:** without a terminal there is no login — ask the user to run `kryd init` or `kryd login`. A deploy token (`KRYD_TOKEN`) can deploy but cannot create a project.
- **Destructive commands** ask for confirmation; without a terminal they need `--yes`.
- **Read commands take `--json`** for one JSON document on stdout — `kryd project list --json`, `kryd status --json`, `kryd whoami --json`, `kryd db status --json`, `kryd storage status --json`, `kryd ai status --json`, `kryd ai models --json`, `kryd workflow status --json`, `kryd domain status --json`, `kryd env list --json`. "Nothing attached" is an answer (exit 0); an error is text on stderr with exit 1 and an empty stdout.
