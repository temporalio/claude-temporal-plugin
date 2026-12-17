# Modal — observability

## Telemetry

There is no Modal-specific OpenTelemetry helper. Configure SDK metrics, tracing, and logging in the `configure` callback through `client_connect_config` and `worker_config`, like any Python Worker; that configuration is covered by [temporal-developer](https://github.com/temporalio/skill-temporal-developer), not this skill.

Each Function call runs a short-lived Worker, so flush exporters before the call ends: register the flush in `config.shutdown_hooks`, which runs after the Worker stops, and keep its duration inside `shutdown_deadline_buffer`. → `constraints.md`, `sdk-python.md`.

## Logs

Modal collects each call's `stdout` and `stderr`. Read them in the Modal dashboard under the App's Function, or with:

```bash
uv --directory <APP_DIR> run modal app logs <APP_NAME> --env <MODAL_ENVIRONMENT>
```

**An App with no recent calls emits no new logs.**

## What to watch that is specific to this provider

Standard Worker metrics tell you about the Worker. Two Modal-side signals tell you about the Worker starts:

- **Function calls per App** in the Modal dashboard — how often Temporal started a Worker, and whether calls are failing, timing out, or queued behind `max_containers`.
- **The Worker identity** in Workflow history — which call executed a Task, for correlating with that call's logs. → `sdk-python.md`.
