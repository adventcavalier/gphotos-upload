<!-- BEGIN WORKBENCH MANAGED AGENT CONTEXT -->
# gphotos-upload Agent Context

This repo is part of the Workbench homelab. Before changing runtime behavior,
read the local snapshot at:

`.workbench/agent-context/workbench-runtime-contract.md`

The canonical source lives in Workbench at:

`/home/remoteuser/workspace/projects/workbench/docs/agents/workbench-runtime-contract.md`

The local service and dashboard intention snapshot is:

`.workbench/agent-context/service-intentions.md`

The canonical source lives in Workbench at:

`/home/remoteuser/workspace/projects/workbench/docs/architecture/service-intentions.md`

For live repo and service facts, use the Workbench Context MCP. Codex should use
the configured stdio server command, not the Docker-network URL:

```bash
ssh network-services docker exec -i -e WORKBENCH_CONTEXT_MCP_TRANSPORT=stdio workbench-context-mcp python /app/server.py
```

The internal URL `http://workbench-context-mcp:9000/mcp` only resolves for
clients attached to the `network-services` Docker network.

Core rules:

- Use `/home/remoteuser/workspace/projects/<repo>` as the local source of truth
  for code, configs, docs, tests, and small fixtures.
- Durable project storage is exposed as `storage/`, which points to Workbench
  managed storage for this project. Put durable datasets, run outputs, and
  archive material under `storage/data`, `storage/outputs`, and
  `storage/archive`.
- Temporary active work is exposed as `scratch/`, which points to fast local
  Workbench scratch for this project. Put run temp, partial outputs, and
  rebuildable caches under `scratch/runs`, `scratch/tmp`, and `scratch/cache`.
- Do not recursively read, index, grep, list, or summarize `storage/` or
  `scratch/` during normal repo exploration. These may point to very large NAS
  or NVME scratch trees.
- Read files under `storage/` only when the user asks for a specific dataset,
  artifact, run, or output path, or when a config points to one specific file
  required for the task.
- Clean only scratch directories you created, and only after successful task
  completion. Never broadly clean shared project scratch without explicit user
  approval.
- Use Workbench runtime environment variables for LiteLLM; do not add repo-owned
  fallback OpenAI proxy tokens.
- Use `OPENAI_BASE_URL=http://network-services:4000/v1` and consume
  `OPENAI_API_KEY` from the runtime environment.
- Use `HF_TOKEN` from the Workbench runtime environment for gated Hugging Face
  downloads; do not add repo-owned Hugging Face tokens or placeholder values.
- Use the runtime Hugging Face cache env vars (`HF_HOME`, `HF_HUB_CACHE`,
  `HUGGINGFACE_HUB_CACHE`, `TRANSFORMERS_CACHE`,
  `SENTENCE_TRANSFORMERS_HOME`) instead of downloading model artifacts into
  project storage by default.
- Airflow Spark tasks must use `airflow-spark-submit`; do not run Spark drivers
  directly inside Airflow scheduler processes.
- Before changing service UIs, dashboards, or navigation, read the Workbench
  service intentions and preserve the stated operator workflow.
- Do not assume Airflow, Spark, or arbitrary project containers can resolve
  `workbench-context-mcp`; use the repo snapshot when MCP is unreachable.
- Keep generated storage and agent context files managed by Workbench unless this
  repo intentionally opts out.
<!-- END WORKBENCH MANAGED AGENT CONTEXT -->

Do not create or rely on `.workbench-storage.yml`; if present, it is legacy and not the source of truth.

Do not recursively inspect `*.local-pre-storage-migration-*` backup directories. They are retained migration safety backups and may be very large; delete them only after explicit user approval.

## Workbench storage/scratch policy

Do not recursively read, index, grep, list, or summarize storage/ or scratch/
during normal repo exploration. These may point to large NAS or NVME scratch
storage.

Use storage/ for durable project data, outputs, and archive material.

Use scratch/ for temporary active work. Clean only scratch directories you
created, and only after successful task completion.

If the Workbench Context MCP is unavailable, use this local AGENTS.md policy
and the standard storage/scratch symlink contract.

Do not recursively inspect `*.local-pre-storage-migration-*` backup directories.
They are retained migration safety backups and may be very large; delete them
only after explicit user approval.
