# Modal — versioning, updates, and rollback

## One App per Build ID

**The compute configuration names an App, Function, and environment.** Without `--app-version`, Temporal spawns whichever deployment of that App is current when a Worker starts. A Worker Deployment Version therefore runs the same code for its whole life only if nothing redeploys its App. Give each build its own App, and carry the Build ID in the App name (`<PREFIX>-worker-build-1`) to keep that mapping visible. The Function name can stay the same across builds.

## The hazard: redeploying a live App

`modal deploy` replaces the App's current deployment. Every Worker Deployment Version that names that App without `--app-version` starts running the new code on its next Worker start, while Temporal still routes to the same version. Replay-unsafe changes can cause non-determinism errors for in-flight Workflows, including Pinned ones, because pinning selects a Temporal version, not a Modal deployment.

## Pinning an App version

`--app-version <N>` pins one deployed version of the App, so a later `modal deploy` does not change what that Worker Deployment Version runs. Modal numbers an App's deployments; read the one you deployed from the Modal dashboard. Pinning is a guardrail for an App that must be redeployed; one App per Build ID remains the simpler rule, because the mapping is visible in names on both sides. Omitting `--app-version`, or passing `0`, follows the App's current deployment.

## Rolling out a new build

1. Choose the new build ID first, set it in `WorkerDeploymentVersion` in the Worker code, and name the new App after it.
2. Deploy the new App. → `setup.md` Step 4.
3. Register a new Worker Deployment Version pointing at the new App, with a build ID matching the new Worker code.
4. Confirm registration bound the expected Task Queue types. → `setup.md` Step 6.
5. Set the new version current, or ramp to it.
6. **Leave the old App deployed** while Pinned Workflows still run on it. A deployed App costs nothing while no Function call runs, unless it keeps warm containers with `min_containers` or `buffer_containers`.

A new App reuses the same secret and workspace connection; Modal Secrets are per environment, so deploy the new App into the environment that holds the secret.

## Rollback

Before rolling back, confirm the previous version still exists in the deployment:

```bash
temporal --profile <PROFILE> worker deployment describe \
  --namespace <NS> --name <DEPLOYMENT_NAME> -o json \
  | jq -e --arg b '<PREVIOUS_BUILD_ID>' '[.versionSummaries[]?.BuildID] | index($b) != null'
```

Then confirm it can take traffic: its App is still deployed in the recorded environment (`modal app list --env <MODAL_ENVIRONMENT>`), and the [Task Queue binding check](setup.md#checkpoint-verify-registration) passes for it. If the record is missing, the App was stopped, or a check fails or cannot be confirmed, stop before changing routing and tell the user.

Set the previous version current again and read the routing back as in `setup.md` Step 6. Its existing App serves the next Worker start without a redeploy. If both versions named the same App without `--app-version`, setting the previous version current is not enough: redeploy the known-good code deliberately, or pin its App version.

## Cost of the discipline

An App per build means Apps accumulate in the environment. Stop an App once its version is deleted and no Pinned Workflow can route to it; that ordering is in `setup.md` Step 8.
