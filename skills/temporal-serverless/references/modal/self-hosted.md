# Modal — self-hosted Temporal Service

**No Temporal Service release includes the Modal compute provider yet.** The provider lives in `temporal-auto-scaled-workers`, and the version the Temporal Service pins predates it. Running it today means building the server from source against an unreleased dependency, which this skill does not support.

For a self-hosted Temporal Service, tell the user that Modal is available only on Temporal Cloud during pre-release, and stop. Do not adapt the Temporal Cloud steps, or another provider's self-hosted guide, to it. Offer AWS Lambda or GCP Cloud Run instead when the user can use one of them.
