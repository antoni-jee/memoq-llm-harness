# memoQ LLM Harness

[Русская версия](README_RUS.md)

A tool for working with memoQ bilingual XLIFF (`*.mqxliff`) files: it prepares
model proposals for each segment, lets the operator edit them by hand, and
exports a valid MQXLIFF back for re-import into memoQ. The central idea is the
**feedback loop** — every correction you make by hand becomes an in-context
example for the next batch, to help the model avoid repeating phrasing you
have already rejected.

Two modes share the same front end (`app.py`, Streamlit):

| | **Local** | **Remote (MVP)** |
|---|---|---|
| UI | Streamlit, single process | Streamlit, same `app.py` |
| Workflow | in-process (`memoq_harness`) | three backend services + PostgreSQL |
| Where work is stored | `state.json` (file) | PostgreSQL (workspace-service) |
| Original files | on local disk, not in state | document-service (file storage + DB) |
| Model calls | direct from the app | processing-service (stub or real engine) |
| What you need to start | Python + `requirements.txt` | the same, plus three services and PostgreSQL |
| Readiness | baseline (self-authored workflow tool) | MVP with stub; see [Status](#status) |

Both modes are in this repository. The remote services exist and are tested
offline, but a clean-clone launch of the full remote stack is **not yet
reproducible** — see [Remote setup overview](#remote-setup-overview) below.

---

## Deployment case study

This repository also documents deploying one release of the Harness to two
independent Kubernetes clusters: a local `kubeadm` cluster on ARM64 (Mac,
Ubuntu VMs in Parallels) and a single-node K3s cluster on an AMD64 VPS. Node
provisioning is automated with Ansible; GitOps delivery with FluxCD is the
next stage. This is a portability demonstration, not HA and not production.

- Report with commands, outputs and screenshots:
  [docs/deployment_case_study.md](docs/deployment_case_study.md)
- Plan with per-step status checkboxes:
  [docs/deployment_plan.md](docs/deployment_plan.md)
- Dockerfiles for the four images are in `deploy/docker/`. Build from the
  repository root, for example
  `docker build -f deploy/docker/Dockerfile.ui -t harness-ui .`

State as of 2026-12-28:

- **Done:** four versioned multi-platform images (`linux/arm64` and
  `linux/amd64`) for release `v0.1.0` are published to Docker Hub
  (`neelytal/memoq-llm-harness`); their digests are recorded in the report.
- **Done:** a two-node `kubeadm` cluster on the Mac (one control plane, one
  worker) is created by Ansible playbooks in `deploy/ansible/` with Calico
  networking and local-path storage. Checks cover DNS, API access, a
  PVC write test and RBAC; repeated runs of the playbooks make no unexpected
  changes.
- **Not done yet:** the Helm chart and Flux deployment of the Harness, the
  K3s cluster on the VPS, ingress, secrets management and monitoring. They
  are described in the plan and are not claimed as working.

---

## Status

**Local mode** is the baseline. It is a self-authored post-editing tool
developed around the author's technical-localization workflow. Offline tests
cover parsing, tags, state, the feedback loop, and the Streamlit UI via
`AppTest`.

**Remote mode** is an MVP with a stub engine. At the current checkpoint
(`780e795`):

- **295 tests OK at checkpoint `780e795`** across six offline modules
  (`test_processing_service`, `test_workspace_service`, `test_remote_app`,
  `test_remote_edit`, `test_remote_view`, `test_remote_client`), using fake
  model clients and in-memory fakes. No network, no real model call. The
  295-test offline run at `780e795` did not include the PostgreSQL
  integration tests.
- An operator ran the remote stack in a lab environment (Streamlit + three
  services + PostgreSQL) and confirmed two results by hand:
  - **Stub export re-imported into memoQ:** the MQXLIFF produced by the stub
    processing pipeline was loaded back into a live memoQ instance without
    error.
  - **Saved work survived a restart:** after stopping and restarting the lab,
    the saved translations and comments were still present on re-open.
- **Not yet confirmed, separately:**
  - **Inline-tag fidelity after import** — whether memoQ preserves inline tags
    (`<bpt>`, `<ept>`, `<ph>`, etc.) through a round-trip.
  - **Bounded live-model smoke on synthetic or approved test data** — a small
    run against a real model endpoint. A previous attempt returned HTTP 502 and
    has not been retried. This project is **not production-ready** and no
    production deployment is promised.

---

## Quick start

### Local mode (default)

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
```

No environment variables are needed to start the UI. Processing, however,
requires a configured model endpoint (pick a preset in the sidebar or type a
URL). In the browser:

1. **Engine** — pick a preset in the sidebar. `Local Engine (Ollama)` is the
   default. **Test** sends one small capped request to the chosen endpoint;
   **List models** pulls the model names that endpoint serves. The preset
   configures the in-process `memoq_harness.llm.LLMClient` directly.
2. **Document** — upload your `.mqxliff`, or paste a path and click **Load**.
   Confirmed and locked rows are filtered out automatically. Work is saved per
   document; reloading the same file restores it.
3. **Left panel** — **Hard Rules** (editorial rulebook, free prose), **Vibe**
   (stylistic direction), and **Termbase** (memoQ glossary CSV). The first two
   ship with defaults and are editable; **Restore** resets a block to its
   default.
4. **Process Current Batch** — sends the batch to the model; suggestions land
   in the editable column.
5. Edit anything that is wrong, and add a short note saying *why* where it
   helps.
6. **Apply Changes & Calculate Diffs** (or **Next**) — your edits become
   correction records injected into the next batch's prompt.
7. **Export Valid MQXLIFF** — writes to `exports/` and re-parses the result to
   prove it is well-formed before telling you it succeeded.

> **Tunnelled Ollama:** the preset reads `OLLAMA_HOST` rather than assuming
> localhost. Set `OLLAMA_HOST` to your Ollama endpoint and restart, or type the
> URL into the sidebar.

### Remote setup overview

Remote mode uses the same `app.py` with one environment variable and three
service URLs:

```
HARNESS_BACKEND=remote
HARNESS_DOCUMENT_URL=http://<document-service-host>:8101
HARNESS_WORKSPACE_URL=http://<workspace-service-host>:8102
HARNESS_PROCESSING_URL=http://<processing-service-host>:8103
```

**Roles by the code:**

- **document-service** (`services/document_service/`) — **storage**: stores
  the original MQXLIFF file (file storage + DB metadata), parses segments, and
  produces validated exports. Needs PostgreSQL (`DOCUMENT_DATABASE_URL`).
- **workspace-service** (`services/workspace_service/`) — **storage**: saves
  per-segment work (translations, comments, human-edit flags) as a JSONB
  snapshot in PostgreSQL. Needs PostgreSQL (`WORKSPACE_DATABASE_URL`).
- **processing-service** (`services/processing_service/`) — **processing**:
  builds the system prompt and calls the model (stub by default, or a real
  engine). It has **no database** and no document files.

Each service has its own `README.md`, `requirements.txt`, and a
`.env.example` file. document-service and workspace-service each have a
`migrate.py` (run `python -m services.document_service.migrate` /
`python -m services.workspace_service.migrate`); processing-service has no
migration step.

**What is in the repository:** the service source, tests, and configuration
templates. **What is not in the repository:** the operator's lab scripts, the
SSH-tunnel setup, the PostgreSQL instance, and the running service processes.
These are part of the operator's environment and are not reproduced by a clean
clone. Do not expect `streamlit run app.py` with the remote variables above to
work until the three services are running and, for document- and
workspace-service, PostgreSQL is reachable.

**This is a setup overview, not a verified runbook.** The procedure below
was used in the operator's lab but has **not been reproduced from a clean
clone**. A full clean-clone launch runbook is a roadmap item (see below).

```powershell
# 1. Create a PostgreSQL database.
# 2. Run migrations for document- and workspace-service:
#    python -m services.document_service.migrate
#    python -m services.workspace_service.migrate
# 3. Start each service with its .env.example populated:
#    services/document_service   (port 8101, needs PostgreSQL)
#    services/workspace_service  (port 8102, needs PostgreSQL)
#    services/processing_service (port 8103, no database, stub by default)
# 4. Start the Streamlit app with HARNESS_BACKEND=remote and the three URLs.
```

In remote mode, the UI can send model settings and credentials to the
processing service as part of a request. The readiness check is separate.

The exact steps, PostgreSQL configuration, and tunnel details are in the
operator's local scripts (not in this repository).

---

## Architecture

### Local mode

One Streamlit process. `app.py` holds the UI and orchestration; `memoq_harness/`
holds the domain logic. State is a local `state.json` file.

```
app.py                      Streamlit UI and orchestration (local path)
memoq_harness/
    xmlcompat.py            XML backend shim: lxml preferred, ElementTree fallback
    tags.py                 inline memoQ tag isolation / restoration
    mqxliff.py              document parsing, segment filtering, re-export
    state.py                state.json (per-document snapshots, atomic save),
                            batching, the correction feedback loop
    prompts.py              system / user prompt assembly, stage selection
    llm.py                  endpoint presets; OpenAI and Anthropic SDKs
    diffing.py              word-level MT vs. suggestion diff
    rtf.py                  RTF -> text reader for the operator's sources
    defaults.py             GENERATED: Hard Rules and Vibe text blocks
    prompt_templates.py     GENERATED: Init / MT1 / MT2 / MT3 templates
tools/build_defaults.py     regenerates the two GENERATED modules from config/prompts/*.rtf
config/prompts/             operator's RTF sources: rules, vibe, four MT templates
config/termbase.csv         sample memoQ termbase, auto-loaded at first start
```

### Remote mode

The same `app.py` detects `HARNESS_BACKEND=remote` and routes through the
`harness_remote` HTTP clients instead of the local `memoq_harness` domain
logic. The three backend services share the same `memoq_harness` domain code
(prompt assembly, tag handling, segment parsing) but run as separate processes
with PostgreSQL for persistence.

```
Streamlit (app.py, remote path)
  |
  harness_remote/            HTTP clients (config, transport, view adapter)
  |   client.py              DocumentClient, WorkspaceClient, ProcessingClient
  |   config.py              HARNESS_BACKEND, three service URLs, timeouts
  |   view.py                RemoteWorkspaceView, RemoteViewRecord
  |
  remote_ui.py               sidebar, grid, row (remote rendering)
  remote_workflow.py         Open / Reload / Save / Process / Rerun / Export
  |
  +---> document-service     stores original MQXLIFF, parses segments,
  |       (services/document_service/)   produces validated exports
  |       PostgreSQL + file storage
  |
  +---> workspace-service    saved per-segment work (translations, comments,
  |       (services/workspace_service/)  human-edit flags) in PostgreSQL
  |       (JSONB snapshot, reuses ProjectState logic in memory)
  |
  +---> processing-service   stateless prompt building + model calls
        (services/processing_service/)   stub engine (default) or real engine
        (no database, no document files)
```

Roles by the code:

- **document-service** (`services/document_service/`): stores original MQXLIFF
  files, parses segments, and produces validated exports from explicit
  translations. It owns the `document_id` (source fingerprint) and
  `original_id` (SHA-256 of the file). API: `POST /documents`, `GET
  /originals/{id}/segments`, `POST /originals/{id}/exports`.
- **workspace-service** (`services/workspace_service/`): owns saved document
  work — per-segment manual translations, comments, human-edit flags — one
  workspace per document, in PostgreSQL. It reuses `memoq_harness.state`
  logic in memory and stores the snapshot as JSONB. API: `POST
  /workspaces/{document_id}/bind`, `PATCH
  /workspaces/{document_id}/segments`, `POST
  /workspaces/{document_id}/suggestions`.
- **processing-service** (`services/processing_service/`): stateless prompt
  building and model calls. It builds the system prompt with
  `memoq_harness.prompts.build_batch_prompt` (the same assembly the local app
  uses) and runs either the deterministic offline **stub** engine (default) or
  a real engine. It has no database and no document files. API: `POST
  /process`.
- **`harness_remote/`**: the HTTP client layer. It provides `DocumentClient`,
  `WorkspaceClient`, `ProcessingClient`, and the `RemoteWorkspaceView` /
  `RemoteViewRecord` view adapter. It is Streamlit-free.
- **`remote_ui.py`**: the remote-mode UI (sidebar, grid, row). It renders
  through `ui_common` helpers and calls `remote_workflow` for orchestration.
- **`remote_workflow.py`**: the remote-mode orchestration (Open, Reload, Save,
  Discard, Process, Rerun, Export, Analyze, conflict resolution). It is
  presentation-free.

### Shared code

Both modes share `memoq_harness/` (parsing, tags, state logic, prompts, LLM
clients, diffing) and `ui_common.py` (UI helpers). The local path uses them
directly; the remote services and `harness_remote` use them through the HTTP
boundary.

---

## How the pieces work

### Segment filtering

The harness loads a row only when it is **neither confirmed nor locked**.

memoQ is not consistent about how it records this — depending on version you may
get `mq:confirmed="true"`, `mq:locked="true"`, `mq:status="Confirmed"`, or the
XLIFF-standard `<target state="final">`. All four are consulted, and each signal
can be switched off independently under **Segment filter** in the sidebar if
your export disagrees. The sidebar always reports how many rows were skipped
and why.

### Documents and saved work

`state.json` (local mode, schema v5) keeps one snapshot per document:
translations, comments, corrections and batch position. Global settings (rules,
vibe, templates, termbase) are shared. Saves go through a sibling `.tmp` file
and `os.replace`; a file that fails to load as JSON is kept as a `.corrupt`
copy.

In remote mode, the equivalent state lives in PostgreSQL through
workspace-service (JSONB snapshot). The original file is stored by
document-service (file storage + DB metadata).

A document is identified by a **source-XML fingerprint**: a SHA-256 over the
language pairs and, per trans-unit, its id, position and canonicalised
`<source>` / `<seg-source>`. File name, path, targets, statuses and filter
settings are not part of it. Consequences:

- loading document B and then A again restores A's own work;
- two files with **identical source XML** share one state, even if their
  translations differ;
- changes to fingerprinted source content or structure create a new document
  identity.

### Model Test

**Test** sends a real request: a fixed two-line probe ("Reply with the single
word: ok"), never document text, rules or corrections. It is one attempt with
no retries, a timeout of at most 30 seconds and at most 16 output tokens.

- **ok** (green): the reply contained visible text.
- **inconclusive** (yellow): a well-formed reply with no visible text. This
  does **not** mean the model is unavailable.
- **error** (red): connection, timeout, authentication, not-found, rate-limit,
  server, or malformed-response failures.

### Endpoints

Five presets. Four speak the OpenAI chat-completions protocol (OpenAI,
OpenRouter, DeepSeek, Ollama); **Anthropic API** uses the native `anthropic`
SDK instead. The Anthropic preset handles two quirks automatically: no
`temperature` parameter in the installed SDK, and a prefill bypass for newer
Claude builds that reject a prefilled assistant turn.

In remote mode, the UI can send model settings and credentials to the
processing service as part of a request. The readiness check is separate.

### Inline tags

memoQ inline tags (`<bpt>`, `<ept>`, `<ph>`, `<it>`, `<x/>`, `<g>`, `<mrk>`)
are replaced with numbered placeholders — `{1}`, `{2}` — before the text
reaches the model, and restored to the exact original XML afterwards. The
target owns the tags, not the source. Every distinct tag has exactly one global
number. Tag damage is reported, not propagated.

### Hard Rules vs. Termbase

**Hard Rules** is the editorial rulebook — free prose, injected into the system
prompt verbatim and in full. **Termbase** is the memoQ glossary CSV — a table
of term pairs, filtered per batch so only the terms that actually occur are
spent on tokens. Prompt authority runs: vibe → hard rules → termbase → human
corrections.

### The feedback loop

In **Local mode**, when you leave a batch (click **Next**), every row whose
final text differs from what the model proposed becomes a `Correction`,
rendered into the next batch's system prompt as a before/after pair with an
optional note. In **Remote mode**, the same correction logic runs when you
click **Apply Changes & Calculate Diffs**; the corrections are written to
the workspace before the next batch is processed. Corrections are capped at
the 40 most recent.

### Prompt templates (the RTF prompt engine)

The operator's four `config/prompts/MT *.rtf` files are imported into named stages:
`Init → MT1 → MT2 (repeated) → MT3`. A template replaces the built-in role
description entirely. Tokens like `{{HARD_RULES}}`, `{{VIBE}}`,
`{{TERMBASE}}`, `{{CORRECTIONS}}` are substituted at send time.

### Per-row Rerun

Each grid row has a **Rerun** button. It isolates that one segment, rebuilds
the prompt, runs a single-row inference pass, and patches only that row's model
suggestion. In local mode the pre-editing diff is also updated (see above); in
remote mode the new suggestion is stored and the diff is not recomputed.

### Global batch directive

An optional instruction that applies to the whole batch, injected into the
prompt as a distinct layer ranked above the style notes and below the
per-segment corrections.

### Raw response inspector *(local only)*

**Raw LLM Response Stream Inspector** at the bottom of the workspace shows the
complete un-parsed text the model returned for the current batch, with a
download button. Not yet available in remote mode.

### Model-proposed rules *(local only)*

The output contract invites the model to add optional `proposed_rules` and
`proposed_vibe` keys. With **Auto-merge** enabled (default), these are appended
to the live blocks. Changes are recorded in an audit log; **Revert automatic
rules** removes the whole machine-authored block in one click. Not yet
available in remote mode.

### Text normalization: none

There is deliberately **no Python-side normalization** of quotes, dashes or
`ё`. The model handles all punctuation and styling through the rules in the
prompt.

### Pre-editing diff *(local only)*

A word-level diff shows what the model changed relative to memoQ's MT, before
you start editing. Word granularity, not character. Deletions are struck
through and insertions underlined. Not yet available in remote mode.

### Batches vs. pages

The **batch** (default 100) is the unit of processing and of the feedback
cycle. **Rows shown at once** (default 25) is display paging only.

---

## Testing

### Offline tests (no network, no real model)

Six remote-mode modules and two local-mode modules:

```powershell
# Local mode
.\.venv\Scripts\python.exe -m unittest tests.test_core
.\.venv\Scripts\python.exe -m unittest tests.test_app

# Remote mode — 295 tests OK at checkpoint 780e795 (no network, no real model)
.\.venv\Scripts\python.exe -m unittest tests.test_processing_service tests.test_workspace_service tests.test_remote_app tests.test_remote_edit tests.test_remote_view tests.test_remote_client
```

UI tests use `Streamlit.AppTest` (in-process, not a real browser). The stub
engine returns the stored machine translation; no model is called. These six
modules are the offline remote suite; they do **not** include the
PostgreSQL-backed `*_pg` tests (`test_document_service_pg`,
`test_workspace_service_pg`), which need a live database. The 295-test
offline run at `780e795` did not include these tests.

### Live tests (opt-in, may be billable)

`tests/test_live.py` calls a real endpoint. Set `HARNESS_LIVE_URL`,
`HARNESS_LIVE_MODEL`, `HARNESS_LIVE_KEY` to run it. `run_tests.py` imports it
too, so it is **not** a guaranteed offline entry point.

### Service tests

Each service has its own test module in `tests/`:
- `test_document_service.py` (offline), `test_document_service_pg.py`
  (PostgreSQL, manual)
- `test_processing_service.py` (offline)
- `test_workspace_service.py` (offline), `test_workspace_service_pg.py`
  (PostgreSQL, manual)

---

## Notes and limits

- **Local mode:** the API key is sent directly to the model endpoint by
  `LLMClient` and is not written to `state.json`. **Remote mode:** the UI can
  send model settings and credentials to the processing service as part of a
  request. The readiness check is separate.
- **Export is non-destructive.** Only `<target>` elements for rows the harness
  produced text for are rewritten. Skeleton, comments, memoQ metadata, and
  every confirmed or locked row pass through untouched.
- **Exports are re-parsed.** After writing, the file is re-parsed; if it is not
  well-formed you get an error instead of a false success. Re-parsing does not
  prove that memoQ will import it.
- **`lxml` is optional.** The app falls back to `xml.etree.ElementTree` if no
  wheel is available.
- **Original files are not stored in state.** In local mode, reload them after
  a restart. In remote mode, document-service stores them.
- **Concurrency:** local mode has no safety for several sessions writing one
  `state.json`. Remote mode (workspace-service) checks `expected_revision` on
  every save and suggestion (409 `stale_revision` on conflict), which
  serialises writes to one workspace but is **not** a multi-user mode.
- **Remote mode has no automatic fallback to local.** A misconfigured remote
  setup is a hard stop, not a silent local-mode session.

---

## Roadmap

**Immediate (remaining remote acceptance):**

1. Finish the remote acceptance checks: per-row Process/Rerun with the
   language-pair guard. Verify that the Segments per request setting reaches
   the processing request, and that drafts survive navigating from page 1 to
   page 2 and back.
2. Reproduce a clean-clone launch of the full remote stack (services +
   PostgreSQL + Streamlit) and document it as a runbook.
3. Separately, confirm **inline-tag fidelity** after a memoQ round-trip (tags
   survive import).
4. Separately, run a **bounded live-model smoke** on synthetic or approved
   test data (separate authorization; a previous attempt returned HTTP 502 and
   has not been retried).

**Deployment track (in progress; details and status in
[docs/deployment_plan.md](docs/deployment_plan.md)):**

5. Containerization: Dockerfiles for the UI and the three services and
   versioned multi-platform images (`v0.1.0`) are done. A reproducible
   multi-service deployment on Kubernetes (Helm chart + FluxCD) is next.
6. CI/CD, infrastructure-as-code and deployment targets: GitHub Actions
   currently run offline tests and publish images; moving the primary
   repository and CI to GitLab (with GitHub as a mirror) is planned. Ansible
   already provisions the Mac `kubeadm` cluster; the VPS K3s target is planned.
7. Observability, secrets, ingress and backup/restore: monitoring, per-cluster
   Vault and Gateway API ingress are planned; backup/restore and portfolio
   packaging remain open.

These items follow the deployment plan; none of them implies a production
deployment. No production deployment is promised.

---

## Maintenance

### Regenerating the text constants

`defaults.py` and `prompt_templates.py` are **generated**, not hand-edited:

| Source | Becomes |
| --- | --- |
| `config/prompts/rules.rtf` | `defaults.DEFAULT_HARD_RULES` |
| `config/prompts/vibe.rtf` | `defaults.DEFAULT_VIBE` |
| `config/prompts/MT 0 init.rtf` | `prompt_templates.INIT_TEMPLATE` |
| `config/prompts/MT 1 start.rtf` | `prompt_templates.MT1_TEMPLATE` |
| `config/prompts/MT 2 intermediate.rtf` | `prompt_templates.MT2_TEMPLATE` |
| `config/prompts/MT 3 final.rtf` | `prompt_templates.MT3_TEMPLATE` |

```powershell
python tools\build_defaults.py
```

### Unicode note for contributors

`memoq_harness/defaults.py`, `prompt_templates.py` and `config/termbase.csv`
are deliberately non-ASCII (Cyrillic). **Never bulk-rewrite them with Windows
PowerShell `Get-Content`/`Set-Content`** — those default to the system ANSI
codepage and will double-encode every Cyrillic character. Edit them with a
UTF-8–aware tool.
