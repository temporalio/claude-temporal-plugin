# Modal — access & permissions

Modal has no IAM role or service account for Temporal to assume. **Temporal Cloud reaches Modal through an OAuth connection between the Temporal Cloud account and a Modal workspace.** The Worker reaches Temporal with its own credentials, an API key or an mTLS certificate and key, stored in a Modal Secret. These are separate: the connection lets Temporal look up and spawn the Function; the Worker's credentials let it poll.

## The Modal workspace connection

A connection authorizes Temporal Cloud to call Modal's API on one workspace, for the environments selected when it was made. It belongs to the **Temporal Cloud account**, not to a Namespace: every Namespace in the account can use every workspace the account has connected. A Worker Deployment Version selects one with its `workspace_id`.

- **Who can connect or disconnect.** An Account Owner or Global Admin, signed in as a user; a service account cannot start a connection. Custom roles cannot grant it during pre-release. Every account role except Metrics Read can view connections.
- **One person completes it.** The user who starts the connection in the Cloud UI must approve it in Modal and finish it in the same browser. A connection started by one user cannot be completed by another, and an approval link expires if left too long; start again in either case.
- **How to make it.** The user follows the connection hand-off in `setup.md`, a browser step the agent cannot complete.
- **Workspace ID.** The workspace's ID starts with `ac-`. The user reads it in Modal, under **Settings → Manage workspaces** (https://modal.com/settings/workspaces), next to the workspace name; not from the Temporal Cloud Connections page. It is not a secret, so the user can paste it into the conversation. It is `--workspace-id` when registering with the CLI; the UI's workspace picker sets it.
- **Expiry.** Modal grants expire. The Connections page shows each connection's state; reconnect the same workspace before it lapses.

### A grant is per Modal user, not per Temporal account

Modal issues one grant per Modal user and workspace. **If the same Modal user connects the same workspace to two Temporal Cloud accounts, both accounts hold the same grant, and disconnecting either one revokes it for both.** When a workspace must be connected to more than one Temporal account, authorize each with a different Modal user.

### Disconnecting is account-wide

Disconnecting revokes the grant at Modal and deletes Temporal's stored copy. Every Worker Deployment Version in the account that names that workspace stops being able to start Workers. Disconnect only after the user confirms nothing else in the account uses the workspace. During teardown, leave a connection this run did not create.

### Check for an existing connection

Before asking the user to connect, have them check **Settings → Connections** that the target workspace is connected **and** that its connection includes the target environment. Reuse a connection that covers both. If the workspace is connected but not for that environment, connect it again and select every environment still in use plus the new one: connecting the same workspace again, as the same Modal user, replaces the grant rather than adding a second one, so an environment left out loses access.

## Operator Modal permissions

The operator needs, in the target Modal workspace and environment:

- permission to deploy Apps;
- permission to create Secrets;
- an existing environment to deploy into; Modal workspaces start with one named `main`.

### Preflight

```bash
uv --directory <APP_DIR> run modal profile current
uv --directory <APP_DIR> run modal environment list
uv --directory <APP_DIR> run modal app list --env <MODAL_ENVIRONMENT>
```

The first names the workspace the Modal CLI is signed in to. Confirm it is the one the user intends, and that the Temporal Cloud account's connection covers it and the target environment. If the CLI is not signed in, `uv --directory <APP_DIR> run modal setup` starts a browser sign-in; tell the user before running it, and never ask them to paste a Modal token into the conversation.

## Temporal permissions

- **Registering versions and changing routing** needs the Namespace's Write permission, through the operator's CLI profile or the Cloud UI.
- **Connecting a workspace** needs the roles above. Registering a version that uses an existing connection does not.
- **The Worker's API key or certificate** needs Write on the Namespace to poll. → `setup.md`.
