# Python SDK on Modal

Use this reference for the Modal Worker package, API inspection, the Function definition, timeouts and defaults, connection configuration, and image packaging. For shared Modal execution constraints, deployment lifecycle, access, versioning, observability, and diagnostics, see `constraints.md`, `setup.md`, `iam.md`, `versioning.md`, `observability.md`, and `diagnostics.md`. This guide's sample is one Workflow that takes a string and returns `Hello, <name>!`, which is what `setup.md` Step 7 verifies.

## Install and scaffold

The Worker runs through the separate package [`temporalio-modal-function-worker`](https://pypi.org/project/temporalio-modal-function-worker/), imported as `temporalio.worker_integrations.modal.function`. It requires Python 3.10 or later, `temporalio>=1.34.0,<2`, and `modal>=1.0,<2`, and installs both if they are missing. It is experimental; pin the exact version. Scaffold the project during scoping (`setup.md`, Scope and approval), before the first `modal` command: the Modal CLI, including the preflight and the Worker hand-off, runs from this project as `uv --directory <APP_DIR> run modal`.

```bash
uv init --python 3.12 <APP_DIR>
uv --directory <APP_DIR> add temporalio-modal-function-worker==<VERSION>
```

Read the current version from PyPI rather than assuming one. Install it into the same environment as `temporalio`, not editable and not with `pip install --target` into a separate directory: the package is a namespace under `temporalio`, and Python looks for it only where `temporalio` is installed.

The examples assume this layout and deploy with `modal deploy -m <PACKAGE>.worker`:

```text
<APP_DIR>/
  pyproject.toml
  <PACKAGE>/
    __init__.py
    worker.py       # the Modal App and Worker Function
    workflows.py    # GreetingWorkflow
    activities.py   # greet
```

## Inspect the API before generating code

```bash
uv --directory <APP_DIR> run python -c "import temporalio.worker_integrations.modal.function as m; print(m.__all__)"
uv --directory <APP_DIR> run python -c "from temporalio.worker_integrations.modal.function import ModalWorkerConfig, run_worker; help(ModalWorkerConfig); help(run_worker)"
uv --directory <APP_DIR> run python -c "from temporalio.common import VersioningBehavior; print(list(VersioningBehavior))"
```

The package exports `run_worker` and `ModalWorkerConfig`. Write against what the installed version reports.

## Workflow and Activity

The integration always enables Worker Versioning, so every Workflow must declare a versioning behavior, or define a `@workflow.dynamic_config` function.

```python
# <PACKAGE>/activities.py
from temporalio import activity


@activity.defn
async def greet(name: str) -> str:
    activity.logger.info("Processing greeting")
    return f"Hello, {name}!"
```

```python
# <PACKAGE>/workflows.py
from datetime import timedelta

from temporalio import workflow
from temporalio.common import VersioningBehavior

with workflow.unsafe.imports_passed_through():
    from <PACKAGE>.activities import greet


@workflow.defn(versioning_behavior=VersioningBehavior.PINNED)
class GreetingWorkflow:
    @workflow.run
    async def run(self, name: str) -> str:
        return await workflow.execute_activity(
            greet, name, start_to_close_timeout=timedelta(seconds=30)
        )
```

## The Worker Function

```python
# <PACKAGE>/worker.py
from datetime import timedelta

import modal
from temporalio.common import WorkerDeploymentVersion
from temporalio.worker_integrations.modal.function import ModalWorkerConfig, run_worker

from <PACKAGE>.activities import greet
from <PACKAGE>.workflows import GreetingWorkflow

FUNCTION_TIMEOUT = timedelta(minutes=5)
VERSION = WorkerDeploymentVersion(deployment_name="<DEPLOYMENT_NAME>", build_id="<BUILD_ID>")

image = (
    modal.Image.debian_slim(python_version="3.12")
    .pip_install("temporalio-modal-function-worker==<VERSION>")
    .add_local_python_source("<PACKAGE>")
)
app = modal.App("<APP_NAME>", image=image)


def configure(config: ModalWorkerConfig) -> None:
    config.worker_config["task_queue"] = "<TASK_QUEUE>"
    config.worker_config["workflows"] = [GreetingWorkflow]
    config.worker_config["activities"] = [greet]


@app.function(
    timeout=int(FUNCTION_TIMEOUT.total_seconds()),
    secrets=[modal.Secret.from_name("<SECRET_NAME>")],
)
async def <FUNCTION_NAME>() -> None:
    await run_worker(VERSION, configure, modal_function_timeout=FUNCTION_TIMEOUT)
```

- **`run_worker` is async** because Modal provides the event loop. Call it once, from a top-level async Function that takes no required arguments.
- **The deployment name and build ID** must exactly match the Worker Deployment Version registered in `setup.md`. Put the build ID in `<APP_NAME>` too. → `versioning.md`.
- **Keep `FUNCTION_TIMEOUT` the same in both places.** → `constraints.md`.
- **Do not enable concurrent inputs** on this Function. → `constraints.md`.
- **Create the client and Worker per call**, as `run_worker` does. Do not build them at module level.
- **Container settings** such as `max_containers`, `min_containers`, `buffer_containers`, `scaledown_window`, and `gpu` go on `@app.function`. → `constraints.md`.

Do not set `client_connect_config["tls"]`. `envconfig` already enables TLS when the secret holds an API key, and loads a `TLSConfig` with the client certificate and key for mTLS; setting it to `True` replaces that config and drops the certificate.

`configure` runs once per call. It may be a plain function, an async function, an async generator, or an async context manager, and it may override any client or Worker option.

## Timeouts and defaults

`ModalWorkerConfig` carries:

| Field | Meaning |
|---|---|
| `execution_timeout` | Total budget for this call. Defaults to the Function timeout minus 15 seconds of headroom; may be shortened, never extended into the headroom. |
| `client_connect_config` | Keyword arguments for `Client.connect`, preloaded from Temporal environment configuration. |
| `worker_config` | Keyword arguments for `Worker`; `client` is managed internally. |
| `shutdown_deadline_buffer` | Time reserved at the end for drain and shutdown hooks. Defaults to `graceful_shutdown_timeout` + 2 seconds. |
| `shutdown_hooks` | Functions run in order after the Worker stops, including on failure or cancellation. |

Its conservative Worker defaults:

| Setting | Default |
|---|---|
| `max_concurrent_activities` | 2 |
| `max_concurrent_workflow_tasks` | 10 |
| `max_concurrent_local_activities` | 2 |
| `max_concurrent_nexus_tasks` | 5 |
| `workflow_task_poller_behavior` | `SimpleMaximum(2)` |
| `activity_task_poller_behavior` | `SimpleMaximum(1)` |
| `nexus_task_poller_behavior` | `SimpleMaximum(1)` |
| `graceful_shutdown_timeout` | 5 seconds |
| `max_cached_workflows` | 30 |
| `disable_eager_activity_execution` | Always `True` |

Raise concurrency only for Activities that fit the container's CPU, memory, or GPU; one Function call is one Worker. For long-running Activities, tune `graceful_shutdown_timeout`, `shutdown_deadline_buffer`, and the Function timeout together. → `constraints.md`.

Worker errors and Modal cancellation propagate after the shutdown hooks run, so Modal records or retries the interrupted call.

## Connection configuration

Client settings load through `temporalio.envconfig`. Supply them through a Modal Secret attached to the Function, with these keys:

| Key | Value |
|---|---|
| `TEMPORAL_ADDRESS` | The Namespace's gRPC endpoint. → `setup.md` |
| `TEMPORAL_NAMESPACE` | The Namespace name. |
| `TEMPORAL_API_KEY` | For an API-key Namespace: the Worker's Temporal Cloud API key. |
| `TEMPORAL_TLS_CLIENT_CERT_DATA` | For an mTLS Namespace: the Worker's client certificate, as PEM contents. |
| `TEMPORAL_TLS_CLIENT_KEY_DATA` | For an mTLS Namespace: the Worker's private key, as PEM contents. |

Set either the API key or the certificate and key, not both. Use the `_DATA` forms: a Modal Secret holds values, not files, so the `_PATH` forms that Lambda uses would point at files that do not exist in the container.

`TEMPORAL_TASK_QUEUE`, when set, pre-populates the Task Queue; `configure` can override it. An optional TOML file is read from `TEMPORAL_CONFIG_FILE`, or from `temporal.toml` in the working directory; neither is required. The secret is created in the Worker hand-off. → `setup.md`.

## Deploy

```bash
uv --directory <APP_DIR> run modal deploy --env <MODAL_ENVIRONMENT> -m <PACKAGE>.worker
```

Modal builds the image remotely, so there is no local architecture to match. The environment must already exist, and the secret must exist in the same environment before the first call. Confirm the App lists `<FUNCTION_NAME>` with `uv --directory <APP_DIR> run modal app list --env <MODAL_ENVIRONMENT>` or in the Modal dashboard.

## Logging and diagnostic signatures

The Worker's default identity is `<Modal Function Call ID>@<Modal container ID>`, unless `configure` sets the client `identity`. Use it to match a Worker in Temporal history to its call in the Modal dashboard. Logs written by Activities and the integration appear in that call's logs.

| Signature | Meaning |
|---|---|
| A Workflow fails with an error about a missing versioning behavior | A Workflow lacks `versioning_behavior`. |
| The call times out before the Worker logs shutdown | `modal_function_timeout` does not match `@app.function(timeout=...)`, or shutdown hooks exceed `shutdown_deadline_buffer`. |
| The call fails importing `temporalio.worker_integrations` | The package was installed outside `temporalio`'s environment, or is missing from the image's `pip_install`. |
| The Worker cannot connect, or authentication fails | The secret is missing from the Function's environment, or has a wrong key name or value. |

→ `diagnostics.md` for what to check on the Temporal and Modal sides.
