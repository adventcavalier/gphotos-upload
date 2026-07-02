# Workbench Runtime Contract For Agents

Use this contract when working inside repos under
`/home/remoteuser/workspace/projects`.

## Source Of Truth

- Workbench repo: `/home/remoteuser/workspace/projects/workbench`
- Project repos: `/home/remoteuser/workspace/projects/<repo>`
- Durable project storage: `/home/remoteuser/workspace/projects/<repo>/storage`
- Project scratch storage: `/home/remoteuser/workspace/projects/<repo>/scratch`
- Shared service/runtime data: `/home/remoteuser/workspace/data`
- Containers commonly see projects as `/workspace/projects` or `/projects` and
  service data as `/workspace/data` or `/data`, depending on the service.
- Project repos are mirrored with rclone; local repos remain canonical for code.
- Workbench project storage uses two repo-visible links: `storage/` for durable
  NAS-backed project storage and `scratch/` for fast temporary local work.

## Service Topology

- `data-science-workstation` owns interactive development, Airflow, notebooks,
  Spark client helpers, MLflow, Feast, Neo4j, Datasette, Great Expectations, and
  project repo mounts.
- `network-services` owns nginx ingress, oauth2-proxy, Open WebUI, LiteLLM,
  Grafana, Prometheus, Uptime Kuma, and the Workbench Context MCP.
- `spark-master` owns the Spark master and Kafka broker.
- `spark-worker-1` and `spark-worker-2` run Spark workers and data services.
- `jetson-orion-nano` is the edge inference host.
- Service and dashboard intentions are documented in
  `docs/architecture/service-intentions.md`. Read that before changing service
  UIs, dashboard hubs, or browser-facing navigation.

## LiteLLM And OpenAI-Compatible Clients

- The canonical internal OpenAI-compatible base URL is
  `http://network-services:4000/v1`.
- `OPENAI_API_KEY` is the LiteLLM proxy token for lab jobs. It is supplied by
  the Workbench runtime and must be accepted by LiteLLM.
- Airflow and Spark runtime containers source `OPENAI_API_KEY` from
  `LITELLM_MASTER_KEY` through the Workbench environment.
- Project repos must consume `OPENAI_API_KEY` from the runtime environment.
- Do not create repo-managed fallback proxy tokens.
- Do not substitute a placeholder token if `OPENAI_API_KEY` is missing.
- If `OPENAI_API_KEY` is absent, fail before calling LiteLLM.
- A `401 Invalid proxy server token passed` error means the injected runtime
  token is wrong for LiteLLM. Fix the Workbench runtime secret injection; do not
  patch the project repo with its own token.
- The public LiteLLM host serves the native LiteLLM Admin UI behind Workbench
  OAuth. Jobs should still call the internal base URL above, not the public
  browser URL.

## Hugging Face Token And Cache

- `HF_TOKEN` is the canonical Hugging Face access token for private/gated model
  downloads. It is supplied by the Workbench runtime environment.
- Project repos must read `HF_TOKEN` from the runtime environment. Do not commit
  Hugging Face tokens, create repo-local fallback tokens, or write placeholder
  token values into project `.env` files.
- Managed DSW Airflow/Spark jobs receive the Hugging Face cache variables from
  the role environment:
  - `HF_HOME=/home/remoteuser/workspace/data/huggingface`
  - `HF_HUB_CACHE=/home/remoteuser/workspace/data/huggingface/hub`
  - `HUGGINGFACE_HUB_CACHE=/home/remoteuser/workspace/data/huggingface/hub`
  - `TRANSFORMERS_CACHE=/home/remoteuser/workspace/data/huggingface/hub`
  - `SENTENCE_TRANSFORMERS_HOME=/home/remoteuser/workspace/data/huggingface/sentence_transformers`
- DSW containers that mount service data commonly see the same cache as
  `/data/huggingface` or `/workspace/data/huggingface`; prefer the explicit
  environment variables over hard-coded paths.
- Jetson-local model jobs use the Jetson cache roots:
  - `HF_HOME=/mnt/nvme/huggingface`
  - `HF_HUB_CACHE=/mnt/nvme/huggingface/hub`
  - `HUGGINGFACE_HUB_CACHE=/mnt/nvme/huggingface/hub`
  - `TRANSFORMERS_CACHE=/mnt/nvme/huggingface/hub`
  - `SENTENCE_TRANSFORMERS_HOME=/mnt/nvme/huggingface/sentence_transformers`
- The Hugging Face cache is shared service/runtime state, not project storage.
  Do not download model artifacts into `storage/` unless the model artifact is
  an intentional project dataset/output.
- If `HF_TOKEN` is absent and a private or gated model is required, fail early
  with a clear message. Public model downloads may proceed without a token.

## Airflow And Spark

- DAG authoring path:
  `/home/remoteuser/workspace/projects/<repo>/dags`
- Runtime DAG mirror:
  `/home/remoteuser/workspace/data/airflow/dags/projects/<repo>`
- Container DAG path:
  `/opt/airflow/dags/projects/<repo>`
- Spark cluster endpoint:
  `spark://spark-master:7077`
- Airflow Spark tasks must call `airflow-spark-submit`.
- Host-local Spark work should use `workbench-spark`.
- Do not run long-lived Spark drivers directly inside Airflow scheduler or DAG
  processor processes.
- If a submitted Spark app exits while the Airflow wrapper is still running, the
  Airflow task should fail instead of leaving stale processes behind.
- Do not kill a long-running driver merely because the Spark app is temporarily
  inactive between phases. Inactivity is not failure unless the submit proxy has
  explicit liveness-fail behavior enabled.
- If an agent stops a Spark driver or submitted app, it must make the owning
  Airflow task fail or otherwise leave a clear terminal state. Do not leave
  zombie drivers, orphan Spark apps, or indefinitely running DAG tasks.

## Storage And Sync

- Local project repos under `/home/remoteuser/workspace/projects` are canonical
  for code, configs, docs, tests, and small fixtures.
- Durable project storage is exposed inside each repo as `storage/` and is backed
  by Workbench-managed durable storage. Use `storage/data`, `storage/outputs`,
  and `storage/archive` for medallion data, durable run outputs, and retained
  inactive material.
- Temporary active work is exposed inside each repo as `scratch/` and is backed
  by fast local scratch. Use `scratch/runs`, `scratch/tmp`, and `scratch/cache`
  for run-local temp files, partial outputs, and rebuildable caches.
- Do not create root-level `data/` or `storage/outputs/` compatibility links for new
  repos. Migrate old references to `storage/data/...` and
  `storage/outputs/...`.
- Do not recursively inspect `storage/` or `scratch/` for agent context. Read
  specific files there only when a task or config requires that exact file.
- Agents should clean only scratch directories they created, and only after
  successful task completion.
- Google Drive and other rclone remotes are mirrors, not the write authority.
- `.git` is excluded from rclone sync jobs.
- Gitignored files are excluded by default except `.env`, so secrets policy still
  matters.
- Local paths must stay under `/home/remoteuser/workspace` if they need to be
  visible inside Workbench containers as `/workspace`.

## Agent Context Serving

- Canonical docs live in Workbench under `docs/agents`.
- Bootstrapped repos get a local `AGENTS.md` and a read-only snapshot under
  `.workbench/agent-context`.
- The Workbench Web UI links Agent Context from the documentation/guide surface
  rather than presenting it as a service launcher; the MCP is an agent tool, not
  a browser application.
- Codex should use the Workbench Context MCP through the configured stdio
  command:

  ```bash
  ssh network-services docker exec -i -e WORKBENCH_CONTEXT_MCP_TRANSPORT=stdio workbench-context-mcp python /app/server.py
  ```

- The Docker-network HTTP URL is
  `http://workbench-context-mcp:9000/mcp`, but it only resolves for clients
  attached to the `network-services` Docker network.
- When running on `network-services`, the MCP also exposes read-only local Docker
  diagnostics for container status, recent logs, role service state, and ingress
  troubleshooting.
- Airflow, Spark, and arbitrary project containers should not assume
  `workbench-context-mcp` resolves. If the live MCP is unreachable, use the
  repo-local snapshot under `.workbench/agent-context`.

## Forbidden Patterns

- Repo-managed LiteLLM/OpenAI fallback tokens.
- Repo-managed Hugging Face tokens or placeholder `HF_TOKEN` values.
- Code paths that silently continue with dummy API keys.
- Separate repo `.env` secrets for Workbench LiteLLM proxy authentication.
- `localhost` or `127.0.0.1` service URLs inside containerized jobs unless the
  service is intentionally local to that same container.
- Direct Spark driver execution inside Airflow scheduler processes.
- Stopping Spark apps without failing or clearing the corresponding Airflow task.
- Editing generated Workbench context snapshots by hand.
