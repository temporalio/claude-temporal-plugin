# Modal — Setup (happy path)

End-to-end: write the Worker Function, create the Worker's secret, deploy the App, connect the Modal workspace to Temporal Cloud, register a Worker Deployment Version, set it current, verify. For the workspace connection and permissions, see `iam.md`. For what the execution model bounds, see `constraints.md`. For new builds and rollback, see `versioning.md`. If it doesn't work, see `diagnostics.md`.

## Prerequisites

- **Modal — Pre-release.** On Temporal Cloud, Temporal enables it for an account and its Namespaces on request: the user opens a [support ticket](https://docs.temporal.io/evaluate/cloud/support#support-ticket) or contacts their account team. Whenever you tell the user to check or request access, print the full ticket URL, `https://docs.temporal.io/evaluate/cloud/support#support-ticket`, so they can open it. Without it, the Cloud UI offers no Modal option and registration fails with `worker controller is disabled in namespace`. Confirm access before creating anything.
- **Temporal Cloud only.** No self-hosted Temporal Service release supports Modal yet. → `self-hosted.md`.
- A Temporal Cloud Namespace. **Modal is not tied to the Namespace's cloud:** an AWS-hosted or a GCP-hosted Namespace can use it, with API-key or mTLS authentication.
- A Modal workspace connected to the Temporal Cloud account, or someone who can connect one. → `iam.md`.
- A Modal account with permission to deploy Apps and create Secrets in an existing environment. → `iam.md`.
- Python 3.10 or later and [`uv`](https://docs.astral.sh/uv/). The Modal CLI runs from the project's environment as `uv --directory <APP_DIR> run modal`, so scaffold `<APP_DIR>` before the first `modal` command, in [Scope and approval](#scope-and-approval).
- Temporal CLI v1.10.0 or later, which adds `temporal worker deployment version compute-config modal-function`. Check `temporal --version`, and read `--help` for each command before using its flags.
- Two Temporal Cloud API keys that can access the target Namespace, one for each consumer. The **Worker's key** lives only in the Modal Secret. The **operator's key** lives only in the operator's Temporal CLI profile. Both need the Namespace's Write permission, because polling Task Queues and changing Worker Deployment routing are both Write operations; separate keys let each be rotated or revoked without breaking the other. **The user creates both keys**, in the Cloud UI under **Settings → API Keys** or by running `tcld apikey create --name <NAME> --duration <DURATION>` in their own terminal. Never run `tcld apikey create` from the agent's shell: it prints the new key. For a shared or long-lived Worker, give the Worker's key to a service account scoped to this Namespace; an account administrator creates one with `tcld service-account create-scoped --name <NAME> --namespace-permission "<NAMESPACE>=Write"`. For a personal test, the user may enter one short-lived user key in both [hand-offs](#hand-off-the-credentials-and-the-connection); say that rotating or revoking it then breaks both.
- **Or, for a Namespace that uses mTLS,** a client certificate and private key for each consumer, issued by a CA the Namespace trusts. The user holds the files; the agent never reads them. The Worker's pair lives only in the Modal Secret; the operator's CLI profile points at the operator's files by path. When the Namespace accepts both API keys and mTLS, use the method the user chose in [Scope and approval](#scope-and-approval).

The `temporal` CLI commands below authenticate through a named CLI profile that holds the operator's key or certificate paths, written by the operator hand-off or reused from an earlier deployment. An exported variable in the user's terminal does not reach the agent's shell, so do not rely on `TEMPORAL_API_KEY` there. Never append `--api-key <value>` or put the key in an inline assignment.

**Use the endpoint Temporal Cloud shows for the Namespace.** Copy the gRPC endpoint from the Namespace page in the Cloud UI, or from `tcld namespace get --namespace <NAMESPACE>` when `tcld` is signed in: `.uri.grpc` is the Namespace endpoint. Do not construct it from the Namespace name or region. Use the same value, written `<ENDPOINT>` below, for the CLI profile and for the secret's `TEMPORAL_ADDRESS`.

**Name everything after the agreed prefix and build ID**, because one Modal environment and one Temporal account are often shared: `<APP_NAME>` such as `<PREFIX>-worker-build-1`, `<SECRET_NAME>` such as `<PREFIX>-temporal-worker`, and the deployment name and Task Queue with the same prefix.

## Scope and approval

These are the Modal parts of SKILL.md steps 1 and 2.

**Scope (step 1).**

- Confirm pre-release access before going further, as in [Prerequisites](#prerequisites). For a self-hosted Temporal Service, follow `self-hosted.md`: no release supports Modal yet, so say so and stop.
- Check only that the `temporal` CLI meets the version in [Prerequisites](#prerequisites). Its authenticated profile comes from the operator hand-off, unless the operator reuses a working one.
- Scaffold the project now, before the first `modal` command: run the `uv init` and pinned `uv add` from `sdk-python.md` (Install and scaffold). They create only local files, and every `modal` command in this guide, including the preflight and the Worker hand-off, runs as `uv --directory <APP_DIR> run modal` from that project.
- When listing Namespaces, offer every Namespace in the account, and record each one's authentication method from `.spec.authMethod`. The Worker and the operator authenticate with whatever the Namespace accepts: an API key, or an mTLS client certificate and key. When it accepts both, ask which one the user wants; the hand-offs differ.
- Ask the Modal workspace and environment as their own structured questions. Run `modal profile current` and `modal environment list` first. Offer the signed-in workspace as the first option, labelled by its source, plus "Other", and list every environment. The Temporal Cloud account's connection must cover both the workspace and the environment, or be made or extended to cover them in the hand-off (`iam.md`). Never treat "go ahead" as confirming either one.
- Then ask for the workspace ID, which the user copies from Modal. → `iam.md` (Workspace ID). Do not write the hand-offs until you have it.

**Approval list (step 2).** List:

- the Modal workspace and environment;
- the App, named with the prefix and build ID, and its Worker Function;
- the Modal Secret for the Worker's credentials, and whether they are an API key or an mTLS certificate and key;
- whether the connection already covers the Modal workspace and environment, or must be made or extended (`iam.md`);
- the operator's CLI profile, new or reused;
- the deployment name, build ID, and Task Queue.

Say that the user creates the credentials, one set for the Worker and one for the operator unless the operator reuses a working profile, and enters each in its own hand-off; and that connecting the workspace is a browser step only they can do. Say that Modal must be enabled first, with the support ticket URL. A deployed App costs nothing while no Function call runs, but each Worker start is a billable call.

## Hand off the credentials and the connection

There are three hand-offs, and the agent can complete none of them:

- **Worker hand-off** — creates the Modal Secret with the Worker's API key, or its mTLS certificate and key.
- **Operator hand-off** — writes the operator's API key, or certificate and key paths, to a CLI profile. Skip it when the operator already has a profile that authenticates to this Namespace; see [Reuse what already works](#reuse-what-already-works).
- **Connection hand-off** — an Account Owner or Global Admin connects the Modal workspace and environment in the Cloud UI. Skip it when the connection already covers both. → `iam.md`.

Each hand-off has an API-key form and an mTLS form; write the one that matches the Namespace. The user runs each script after the resource list is approved, **in their own interactive terminal**. Do not run either through the agent's shell or a `!`-prefixed command: the scripts read from a terminal, and the key would pass through the agent's session. Step 3 needs no credentials and can continue meanwhile. **Step 4 waits for the Worker hand-off**, because the deploy needs the secret. **Step 6 waits for the operator's profile and the connection.**

Worker hand-off, API key:

```bash
(
  if [ ! -t 0 ]; then
    printf 'Run this in an interactive terminal; nothing was changed\n' >&2; exit 1
  fi
  printf 'Worker API key: ' >&2
  IFS= read -r -s key
  printf '\nlen=%s\n' "${#key}" >&2
  dots=${key//[^.]/}
  if [ "${#dots}" -ne 2 ]; then
    printf 'Expected a JWT-shaped key with two dots; nothing was changed\n' >&2; exit 1
  fi
  uv --directory <APP_DIR> run modal secret create <SECRET_NAME> \
    TEMPORAL_ADDRESS="<ENDPOINT>" \
    TEMPORAL_NAMESPACE="<NAMESPACE>" \
    TEMPORAL_API_KEY="$key" \
    --env <MODAL_ENVIRONMENT>
)
```

`modal secret create` takes values as arguments, so the Worker's key is briefly visible in the process list while it runs; on a shared machine, say so before the user runs it, or have them create the same secret in the Modal dashboard instead (**Secrets → Create new secret**, in the target environment, with the three keys above).

Worker hand-off, mTLS. `envconfig` reads the certificate and key from these variables' values, so the secret holds the PEM contents, not file paths:

```bash
(
  if [ ! -t 0 ]; then
    printf 'Run this in an interactive terminal; nothing was changed\n' >&2; exit 1
  fi
  printf 'Path to the Worker client certificate (PEM): ' >&2
  IFS= read -r cert
  printf 'Path to the Worker client key (PEM): ' >&2
  IFS= read -r key
  cert=${cert/#\~/$HOME}; key=${key/#\~/$HOME}
  if ! grep -q 'BEGIN CERTIFICATE' "$cert" 2>/dev/null || ! grep -q 'PRIVATE KEY' "$key" 2>/dev/null; then
    printf 'Expected a PEM certificate and a PEM private key; nothing was changed\n' >&2; exit 1
  fi
  uv --directory <APP_DIR> run modal secret create <SECRET_NAME> \
    TEMPORAL_ADDRESS="<ENDPOINT>" \
    TEMPORAL_NAMESPACE="<NAMESPACE>" \
    TEMPORAL_TLS_CLIENT_CERT_DATA="$(cat "$cert")" \
    TEMPORAL_TLS_CLIENT_KEY_DATA="$(cat "$key")" \
    --env <MODAL_ENVIRONMENT>
)
```

The private key is briefly visible in the process list in the same way; the dashboard alternative works here too, pasting each file's contents as the value.

Operator hand-off, API key:

Before preparing either form of the script, run `temporal config list` and record whether `<PROFILE>` already exists. For a new setup, choose an unused name. Update an existing profile only when the user is intentionally rotating that profile's key; record it as modified so teardown preserves it.

```bash
(
  if [ ! -t 0 ]; then
    printf 'Run this in an interactive terminal; nothing was changed\n' >&2; exit 1
  fi
  printf 'Operator API key: ' >&2
  IFS= read -r -s key
  printf '\nlen=%s\n' "${#key}" >&2
  dots=${key//[^.]/}
  if [ "${#dots}" -ne 2 ]; then
    printf 'Expected a JWT-shaped key with two dots; nothing was changed\n' >&2; exit 1
  fi
  temporal --profile <PROFILE> config set --prop address --value "<ENDPOINT>" &&
  temporal --profile <PROFILE> config set --prop namespace --value "<NAMESPACE>" &&
  temporal --profile <PROFILE> config set --prop api_key --value "$key"
)
```

The parentheses run each script in a subshell, so the key does not stay in the user's shell afterwards. `temporal config set` has no standard-input option, so the operator's key is also briefly visible in the process list.

Operator hand-off, mTLS. The profile stores only the paths, so the key never appears in the process list:

```bash
(
  if [ ! -t 0 ]; then
    printf 'Run this in an interactive terminal; nothing was changed\n' >&2; exit 1
  fi
  printf 'Path to the operator client certificate (PEM): ' >&2
  IFS= read -r cert
  printf 'Path to the operator client key (PEM): ' >&2
  IFS= read -r key
  cert=${cert/#\~/$HOME}; key=${key/#\~/$HOME}
  if [ ! -r "$cert" ] || [ ! -r "$key" ]; then
    printf 'Both files must exist and be readable; nothing was changed\n' >&2; exit 1
  fi
  temporal --profile <PROFILE> config set --prop address --value "<ENDPOINT>" &&
  temporal --profile <PROFILE> config set --prop namespace --value "<NAMESPACE>" &&
  temporal --profile <PROFILE> config set --prop tls.client_cert_path --value "$cert" &&
  temporal --profile <PROFILE> config set --prop tls.client_key_path --value "$key"
)
```

The files must stay at those paths for as long as the profile is used.

Connection hand-off: a browser step, not a terminal script, so do not write a file for it. The workspace ID was collected in [Scope and approval](#scope-and-approval); the hand-offs are not written until you have it. Give the user these numbered steps:

1. In the Temporal Cloud UI, open **Settings → Connections**.
2. Under **Modal**, select **Connect Modal**, or **Connect Workspace** if the account already has one.
3. Sign in to Modal if prompted, select workspace `<WORKSPACE_NAME>` (`<WORKSPACE_ID>`) and environment `<MODAL_ENVIRONMENT>`, and select **Allow access**. When the workspace is already connected for other environments, select those too: the new grant replaces the old one.

Skip it when the connection already covers both the workspace and the environment. → `iam.md`.

**Make the hand-offs impossible to miss.** Write each script to its own file outside the app directory and outside any repository, with every placeholder filled in, such as `<WORK_DIR>/<PREFIX>-worker-key.sh` and `<WORK_DIR>/<PREFIX>-operator-profile.sh`. Neither contains a key. Then end your turn with the user's actions first:

1. One line saying the run is waiting on them.
2. Each file's absolute path as plain text, Worker hand-off first, with the one command to run it in their own terminal: `bash <ABSOLUTE_PATH>`. Say which credential each one asks for. Then the connection hand-off's numbered steps, if it is needed.
3. The exact reply to send when they finish, as a line they can copy, such as `done: worker secret, operator profile, Modal connected`.

Put status, checklists, and notes after that. Whenever the run is still blocked on a hand-off, repeat these steps in full. When the user replies, verify rather than trusting the reply, without reading either key back:

```bash
temporal --profile <PROFILE> config get --prop address
temporal --profile <PROFILE> config get --prop namespace
temporal --profile <PROFILE> worker deployment list --namespace <NAMESPACE>
uv --directory <APP_DIR> run modal secret list --env <MODAL_ENVIRONMENT>
```

Never read back `api_key` with `temporal config get`, never read the certificate or key files, and never print a secret's values. The `worker deployment list` call proves the profile authenticates to the Namespace; `modal secret list` shows names only. The workspace connection is verified at registration, in Step 6.

**Check the Temporal-side names now.** If the profile is new, this is the first chance to check the deployment name:

```bash
temporal --profile <PROFILE> worker deployment describe --namespace <NAMESPACE> --name <DEPLOYMENT_NAME>
```

It should report that the deployment does not exist. If it exists, stop and agree a new name with the user before Step 6.

### Reuse what already works

**An existing CLI profile.** If the operator already has a profile for this Namespace, skip the operator hand-off, but only after the user confirms that the profile's key is not also stored in a Modal Secret. If the user cannot confirm, run the operator hand-off with a new key. Confirm the profile with the read-back commands above, always passing `--namespace`: a profile's stored Namespace can differ from the target.

**An existing secret.** Reuse a secret only when the user confirms it holds a key meant for Workers, for this Namespace, in the target environment; never read it to check. Record it as shared, so teardown keeps it.

**An existing connection.** Reuse it, and record that this run did not create it.

## Step 3: Write the Worker

→ `sdk-python.md`. The deployment name, build ID, Task Queue, App name, Function name, and secret name in the code must match what Step 6 registers.

## Step 4: Deploy the App

```bash
uv --directory <APP_DIR> run modal deploy --env <MODAL_ENVIRONMENT> -m <PACKAGE>.worker
```

Confirm the App is deployed and lists the Worker Function:

```bash
uv --directory <APP_DIR> run modal app list --env <MODAL_ENVIRONMENT>
```

Deploy each build ID as its own App. → `versioning.md`.

## Step 5: Connect the Modal workspace

Complete the [connection hand-off](#hand-off-the-credentials-and-the-connection) if the connection does not already cover the workspace and environment. Use the workspace ID the user copied from Modal.

## Step 6: Register the Worker Deployment Version and set it current

**Through the Cloud UI:** **Workers → Create Worker Deployment**. Enter the deployment name and build ID; choose **Modal** under **Compute**; enter the App name, Function name, and environment; select the connected workspace under **Access → Modal Workspace**; and save. Saving validates the configuration and sets the first version current. Then run **Actions → Validate Connection** on the version. → `diagnostics.md`.

**Through the CLI:**

```bash
temporal --profile <PROFILE> worker deployment create --namespace <NS> --name <DEPLOYMENT_NAME>

temporal --profile <PROFILE> worker deployment version compute-config modal-function create \
  --namespace <NS> \
  --deployment-name <DEPLOYMENT_NAME> \
  --build-id <BUILD_ID> \
  --app-name <APP_NAME> \
  --function-name <FUNCTION_NAME> \
  --environment <MODAL_ENVIRONMENT> \
  --workspace-id <WORKSPACE_ID>
```

| Flag | Description |
|---|---|
| `--deployment-name` / `--build-id` | Must match the Worker code exactly. |
| `--app-name` | The deployed Modal App. |
| `--function-name` | The Worker Function in that App. |
| `--environment` | The Modal environment the App is deployed in. |
| `--workspace-id` | The connected workspace, `ac-…` (`iam.md`). Required on Temporal Cloud. |
| `--app-version` | Optional. Pins a deployed App version. → `versioning.md` |

The scaler flags (`--scale-up-*`, `--suppress-*`, `--max-worker-lifetime-ms`, `--metrics-poll-interval-ms`) are optional; each one left unset keeps the server default. Do not pass them unless the user asks to tune Worker starts. → `constraints.md`.

### Confirm the version was created

Do not truncate the create's output; its error is the only record of a rejected create. Read the version back:

```bash
temporal --profile <PROFILE> worker deployment describe-version \
  --namespace <NS> --deployment-name <DEPLOYMENT_NAME> --build-id <BUILD_ID>
```

If it reports the version as not found, **the create was rejected**, even if the command appeared to succeed. Registration validates the configuration by looking the Function up in Modal with the account's stored grant, so a missing connection, a wrong workspace ID, or a wrong App, Function, or environment name rejects it. Read the `ValidateSpec` result in the WCI history (`../wci.md`) and → `diagnostics.md`.

### Checkpoint: verify registration

Creating the version starts its WCI, which spawns one Function call so the Worker can bind its Task Queues. Before setting the version current, run the binding check. Do not bypass it with `--ignore-missing-task-queues` or `--allow-no-pollers` on `set-current-version`:

```bash
temporal --profile <PROFILE> worker deployment describe-version \
  --namespace <NS> --deployment-name <DEPLOYMENT_NAME> --build-id <BUILD_ID> \
  --report-task-queue-stats -o json \
  | jq -e --arg tq '<TASK_QUEUE>' '
      [.taskQueuesInfos[]? | select(.name == $tq) | .type] as $types
      | (($types | index("workflow")) != null and
         ($types | index("activity")) != null)'
```

A bound Task Queue proves the connection, the App, the secret, and the Worker code all work. If it is not bound, stop here and → `diagnostics.md`; setting the version current will not fix it. The Modal dashboard shows the registration call under the App's Function, with its logs.

### Set the version current

Through the UI, saving already set the first version current; read the state back with the last command below.

```bash
temporal --profile <PROFILE> worker deployment set-current-version \
  --namespace <NS> --deployment-name <DEPLOYMENT_NAME> --build-id <BUILD_ID> --yes
```

The command prompts for confirmation; **run non-interactively without `--yes`, it exits having changed nothing**. Read the state back:

```bash
temporal --profile <PROFILE> worker deployment describe \
  --namespace <NS> --name <DEPLOYMENT_NAME> -o json \
  | jq -e '.routingConfig.currentVersionDeploymentName == "<DEPLOYMENT_NAME>"
           and .routingConfig.currentVersionBuildID == "<BUILD_ID>"'
```

## Step 7: Verify

```bash
temporal --profile <PROFILE> workflow execute \
  --namespace <NS> --task-queue <TASK_QUEUE> \
  --workflow-id <PREFIX>-verify-1 \
  --type GreetingWorkflow --input '"Temporal"'
```

`sdk-python.md`'s sample returns `"Hello, Temporal!"`. For the user's own Worker, read its registration for the Workflow type, input, and expected result. `workflow execute` waits for the result; if it has not returned within a few minutes, stop waiting and follow `diagnostics.md`.

Confirm from two independent signals:

- **Temporal** — Task completions in the Workflow's event history. The Worker identity in that history is `<Modal Function Call ID>@<Modal container ID>`.
- **Modal** — the matching Function call in the dashboard, or `uv --directory <APP_DIR> run modal app logs <APP_NAME> --env <MODAL_ENVIRONMENT>`, showing the Worker start, Task processing, and shutdown.

## Step 8: Hand back the inventory, then offer teardown

Record what you create as you go, and hand the inventory back before offering teardown: the Modal workspace and environment; the App name and any App versions pinned; the secret, and whether this run created it; whether this run created the workspace connection; the deployment name, build ID, and Task Queue; the local CLI profile name, and whether this run created it or modified an existing one; and, for each Temporal API key or mTLS certificate, who created it, which user or service account owns it, and whether it is the Worker's, the operator's, or both.

1. Unset the current version — a Current version cannot be deleted:
   ```bash
   temporal --profile <PROFILE> worker deployment set-current-version \
     --namespace <NS> --deployment-name <DEPLOYMENT_NAME> --unversioned --yes
   ```
2. Delete the version once it is not draining, then the deployment. `delete-version` refuses a draining version with `cannot be deleted since it is draining`; read its drainage status and retry rather than adding `--skip-drainage`:
   ```bash
   temporal --profile <PROFILE> worker deployment describe-version \
     --namespace <NS> --deployment-name <DEPLOYMENT_NAME> --build-id <BUILD_ID> -o json \
     | jq -r '.drainageInfo.drainageStatus // empty'
   temporal --profile <PROFILE> worker deployment delete-version \
     --namespace <NS> --deployment-name <DEPLOYMENT_NAME> --build-id <BUILD_ID>
   temporal --profile <PROFILE> worker deployment delete --namespace <NS> --name <DEPLOYMENT_NAME>
   ```
3. Stop the App once no version points at it:
   ```bash
   uv --directory <APP_DIR> run modal app stop <APP_NAME> --env <MODAL_ENVIRONMENT>
   ```
4. Delete the secret only if this run created it and no other App uses it, in the Modal dashboard or with `modal secret delete`; keep a reused one.
5. Disconnect the workspace only as `iam.md` (Disconnecting is account-wide) allows; otherwise leave it.
6. Ask before revoking either Temporal Cloud API key, or retiring either certificate: credentials are account- or CA-scoped, not deployment-scoped. Remove the local CLI profile with `temporal config delete-profile --profile <PROFILE>` only if this run created it and nothing else uses it; keep a profile this run only modified.

## Rotate the Worker's and the operator's credentials

Rotate each key or certificate on its own schedule, by overlap: the user creates the new key, its consumer switches to it, you confirm the consumer works, and only then is the old key revoked, with the user's approval. Never revoke the old key first.

- **The operator's key.** Run the operator hand-off with the new key, then confirm with `temporal --profile <PROFILE> worker deployment list --namespace <NAMESPACE>`.
- **The Worker's key.** Have the user update the secret's `TEMPORAL_API_KEY` in their own terminal or the Modal dashboard. Modal reads a secret when a container starts, so containers already running, including warm ones reused for later calls, keep the old key. Before the old key is revoked, confirm in the Modal dashboard that every container started before the update has stopped, then start a Workflow and confirm it completes on a new call. If either cannot be confirmed, keep the old key and report the rotation as incomplete.
- **mTLS certificates.** Rotate the same way. The operator's profile picks up new files at their paths, or the operator hand-off writes new paths. For the Worker, the user updates the secret's `TEMPORAL_TLS_CLIENT_CERT_DATA` and `TEMPORAL_TLS_CLIENT_KEY_DATA`, and the same warm-container rule applies before the old certificate stops being trusted.
