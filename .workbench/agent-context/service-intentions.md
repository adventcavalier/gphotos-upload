# Workbench Service Intentions

Use this document before changing a service UI, dashboard, route, or agent-facing
surface. It records what each surface is for, so future changes preserve the
operator workflow instead of expanding every page into a diagnostics console.

## Workbench Itself

Workbench is the homelab control plane. It should make the lab feel legible:
which hosts exist, which services matter, where jobs run, and what needs action.

- Prefer clear operational state over exhaustive implementation detail.
- Keep browser surfaces task-oriented and calm.
- Put raw logs, exporter output, and low-level diagnostic links behind runbooks
  or secondary debug affordances.
- Treat docs and agent context as part of the product. If a behavior matters,
  write it down where agents will read it.

## Metrics And Grafana

The Metrics entrypoint opens the Grafana Workbench Overview dashboard. Grafana is
the daily metrics dashboard; Workbench should not maintain a separate custom
metrics dashboard for the same questions.

Primary questions:

- How many machines are up?
- How many machines are down?
- Which devices are awake?
- Which devices are sleeping?
- What is CPU utilization per device?
- What is GPU utilization where a GPU exists?
- What are GPU or relevant thermal temperatures?

Design intent:

- The Grafana Workbench Overview first screen should answer those questions
  directly.
- Lab State is the top-level machine summary. It should show exactly:
  Machines Up, Machines Down, Machines Awake, and Machines Sleeping.
- Up/down means Prometheus can or cannot scrape the machine-level node exporter.
- Awake/sleeping means Workbench power state from the on-demand host controller.
- Organize the overview by operator questions in this order:
  - Lab State
  - Device Load
  - GPU And Thermal
  - Storage
  - Spark Lifecycle
  - Diagnostics
- Keep DSW and Jetson GPU panels paired left/right in the GPU section.
- Keep Spark stop, restart, demand, and awake history together in the Spark
  Lifecycle section.
- The Workbench Web UI Metrics card should open Grafana directly.
- `/hub/`, if present for compatibility, should redirect to Grafana rather than
  serving a parallel dashboard.
- Raw node-exporter output and Prometheus graph links are debug tools, not main
  navigation.
- Empty GPU fields should distinguish "no metric is present" from "the device is
  asleep" when possible. DSW NVIDIA panels can be empty if the host reports no
  visible NVIDIA devices.

Do not turn Metrics into:

- A catalog of every exporter endpoint.
- A wall of PromQL names.
- A general monitoring link farm.
- A replacement or duplicate of Grafana.

## Uptime Kuma

Uptime Kuma is the service-health board.

Primary questions:

- Is the browser-facing service reachable?
- Are push-monitored background jobs still reporting?
- Are storage mounts and OAuth-backed sync jobs healthy?

Design intent:

- Use Kuma for red/green service and job health.
- Keep detailed remediation in runbooks.
- Mount health failures should point operators toward rclone/OAuth recovery, not
  raw filesystem trivia on the status page.

## Grafana

Grafana is the metrics workspace.

Primary questions:

- What changed over time?
- Which host or service is causing a trend?
- Are power, GPU, sync, storage, and node metrics behaving as expected?

Design intent:

- Panels should group around operator questions, not exporter origin.
- PromQL details are acceptable in panel definitions, but not as user-facing copy
  unless the dashboard is explicitly diagnostic.

## Prometheus

Prometheus is an internal scrape and query backend.

Primary questions:

- Is a target up?
- Does a specific metric exist?
- What labels does a metric expose?

Design intent:

- Prometheus should be reachable for debugging.
- It should not be promoted as the normal operator UI.
- Agent changes should validate PromQL here before changing dashboards.

## Pi-hole

Pi-hole is the lab DNS and optional DHCP control point.

Primary questions:

- Are lab clients using the expected DNS server?
- Are local Workbench names resolving correctly?
- Are clients visible after network or NIC changes?

Design intent:

- Client visibility matters; if the Clients tab is empty, check whether DNS
  traffic reaches Pi-hole and whether FTL is answering queries.
- The lab DNS path is tied to the network-services lab NIC at `192.168.50.1`.
- Container capability and listen-mode problems should be fixed in Workbench
  role configuration, not by ad hoc container edits.

## LiteLLM

LiteLLM is the internal OpenAI-compatible gateway for lab jobs and UIs.

Primary questions:

- Can runtime jobs call `http://network-services:4000/v1`?
- Is the injected proxy token accepted?
- Are providers/models routed through the shared gateway?

Design intent:

- Project repos consume runtime-provided `OPENAI_API_KEY`.
- Repos do not carry fallback LiteLLM secrets or placeholder API keys.
- Authentication failures should fix Workbench secret injection or LiteLLM
  configuration, not repo-local patches.
- The public LiteLLM host serves the native LiteLLM Admin UI behind Workbench
  OAuth. Browser chat belongs in Open WebUI; runtime clients use the internal
  API.

## Open WebUI

Open WebUI is the human chat interface backed by Workbench model providers.

Primary questions:

- Can a user chat with configured lab models?
- Are model/provider options visible and useful?

Design intent:

- Open WebUI is a user surface, not the source of runtime secrets for jobs.
- Keep provider wiring centralized through LiteLLM and Workbench config.

## Airflow

Airflow is orchestration for project workflows.

Primary questions:

- Did the DAG run finish, fail, or remain intentionally active?
- Are task failures reflected in Airflow state?
- Are submitted Spark apps tied to their owning tasks?

Design intent:

- Airflow tasks must not leave stale Spark drivers or orphaned apps.
- If an agent stops a Spark app, it must fail or clear the owning Airflow task.
- Temporary Spark inactivity between phases is not enough reason to kill a
  long-running driver.

## Spark

Spark is the distributed compute runtime.

Primary questions:

- Is the master reachable?
- Are workers awake and registered?
- Are submitted apps progressing or failed?

Design intent:

- Airflow-backed Spark work goes through the submit proxy.
- Host-local Spark work uses the Workbench helper commands.
- Spark liveness checks should distinguish app exit, driver exit, and temporary
  inactivity.

## GPU Jobs

GPU Jobs is the view-only dashboard for ad hoc gflow work on DSW.

Primary questions:

- Is the local gflow scheduler healthy?
- How many ad hoc GPU jobs are running, queued, held, or failed?
- Do queued/running jobs line up with real DSW GPU utilization?

Design intent:

- Keep browser access read-only for v1.
- Submit, attach, cancel, and inspect logs from Conda Terminal or SSH.
- Use Airflow instead when a workflow needs durable scheduling, retries, or DAG
  history.

## Project Sync And Storage

Project Sync keeps local canonical repos mirrored to remote storage.

Primary questions:

- Did the last sync succeed?
- Which repo or mount needs attention?
- Is Google Drive/rclone auth still valid?

Design intent:

- Local repos under `/home/remoteuser/workspace/projects` are canonical.
- Google Drive and rclone remotes are mirrors.
- The Project Sync dashboard is for freshness and failure state.
- The public rclone route is for backup status and OAuth refresh, not ad hoc file
  operations.

## Agent Context MCP

The Workbench Context MCP gives agents live Workbench facts without making every
project repo duplicate homelab knowledge.

Primary questions:

- What runtime contract applies in this repo?
- What service paths, URLs, and policies should the agent honor?
- Does a repo violate common Workbench assumptions?

Design intent:

- The MCP is read-only.
- Repo-local `AGENTS.md` and `.workbench/agent-context` snapshots are fallback
  context when the live MCP is unreachable.
- If an agent changes service behavior, it should update the relevant intention
  here or explicitly preserve the existing one.

## Data Browsing Services

This includes FiftyOne, Datasette, Great Expectations docs, MLflow, Feast, and
Neo4j browser.

Primary questions:

- Can a user inspect datasets, validation results, features, experiments, or
  graph state without leaving the browser?
- Is the UI read-only or mutation-capable, and is that obvious from context?

Design intent:

- Prefer inspectable data surfaces over marketing-style landing pages.
- Keep service-specific diagnosis in runbooks.
- Do not overload these UIs with unrelated Workbench control-plane details.
- Treat complex upstream SPAs such as MLflow as owned UI surfaces. Workbench may
  provide auth, routing, and iframe headers, but should not rewrite their HTML
  unless a service-specific runbook says it is safe.
- For MLflow specifically, keep Workbench browser context injection constrained
  to the HTML shell route. API, ajax, GraphQL, and static asset routes should
  remain vanilla upstream proxy paths.

## Development Surfaces

This includes VS Code, JupyterLab, Conda Store, and the conda terminal.

Primary questions:

- Can a user write code, run notebooks, and select the right environment?
- Are environments reproducible and discoverable?

Design intent:

- Development surfaces are working tools, not landing pages.
- Keep project code in `/home/remoteuser/workspace/projects`.
- Keep shared service state in `/home/remoteuser/workspace/data`.

## Shared Workspace Permissions

Workbench shared project artifacts must be readable across hosts and service
containers. A file written by Airflow, Spark, Jupyter, Jetson, or a host shell may
be consumed later by a different UID on a different machine.

Primary questions:

- Can another Workbench runtime read this artifact?
- Can collaborators in the shared group update project data directories?
- Are private service secrets kept out of the shared-artifact policy?

Design intent:

- Project data under `/home/remoteuser/workspace/projects/<repo>/storage/data` is shared
  workspace output, not private app state.
- Shared directories should be setgid and group-writable.
- Shared files should be group-readable, group-writable where practical, and
  world-readable when they are non-secret artifacts.
- Services that write shared artifacts should use a cooperative umask such as
  `002` or `022`; they should not create `600` data fragments in shared trees.
- Private roots such as `.git`, virtualenvs, `node_modules`, and Airflow SSH keys
  are excluded from shared artifact repair.
- Use `scripts/ops/workspace-permissions.sh check` before cross-host consumers
  read newly generated datasets, and `fix` when a writer left private files.
