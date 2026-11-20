# Deployment and Operations

**Audience:** Project maintainers, authorized operators, and USDA/SCINet administrators  
**Status:** Preparation checklist for a restricted production pilot; **not an authorization to deploy**.  
**Last reviewed:** November 20, 2026

## Operational goal

Establish Drone Pilot Upload in a **production environment on Atlas and Ceres** for a small, named group of approved SCINet users. The first release can use the current one-shot upload workflow. Later features can be delivered through additional, controlled, limited-audience production releases.

The production request is tracked under [#30 — Production readiness](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/30), and the first authorized live end-to-end check under [#31 — Controlled validation](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/31).

## Initial production readiness checklist

### Access and ownership

- [ ] Amanda, Mikah, the developer, and SCINet agree on the initial list of authorized **SCINet usernames** and who may approve changes to that list.
- [ ] SCINet approves a **user-group or equivalent allowlist** for the Open OnDemand production applications on both clusters.
- [ ] Access controls apply to **launching the application and its production storage**, not only to whether a menu link is visible.
- [ ] SCINet identifies technical owners, application contacts, and the route for reporting an operational problem.

### Environment separation

- [ ] Production uses its **own** approved settings, data roots, MongoDB databases/collections, credentials, logs, and deployment artifacts.
- [ ] Sandbox processes cannot accidentally submit or reconcile jobs against production records; production cannot write to sandbox records.
- [ ] Secrets are supplied through an approved protected mechanism, **never** committed to the repository or exposed in logs.
- [ ] The release commit, application image, ODM image, and corresponding build-time container digests are recorded and pinned.

### Storage, compute, and resilience

- [ ] SCINet confirms project-account permissions, relevant Slurm partitions/QoS, scheduling policy, and network/MongoDB connectivity from the approved execution nodes.
- [ ] Capacity, quotas, original-image retention, database backups, and recovery responsibilities are documented.
- [ ] Operators can inspect submission state and job accounting without modifying data.
- [ ] There is an approved way to **pause new processing** without deleting or cancelling existing data by accident.
- [ ] Logging, error notification expectations, and rollback responsibilities are agreed.

### Pilot validation

- [ ] One small, approved flight completes upload, database registration, a single Slurm ODM job, postprocessing, previews, and coherent status updates.
- [ ] Previously uploaded source images remain intact; submission/job evidence is preserved.
- [ ] Repeated coordinator execution does not create a duplicate job.
- [ ] Production processing does not change sandbox records.
- [ ] A named operator authorizes access for the initial testers after the check.

## Current sandbox operating facts

### Atlas

- Validated November 16, 2026: unattended processing from browser upload through database registration, GPU ODM submission, Slurm reconciliation, and PNG preview creation.
- The Open OnDemand web app uses a **development** allocation. A separate Slurm **`scrontab`** coordinator also executes on development nodes; ODM runs in its own **`gpu-a100`** job.
- The recurring coordinator is **not a login-node background task**. A browser session does not need to remain open for it to finish processing.
- The validated runbook describes logs, queue-state markers, scheduling, locking, and recovery: [Atlas sandbox runbook](https://github.com/precision-sustainable-ag/drone-pilot-upload/blob/feature/apptainer-refactor/docs/atlas-sandbox-runbook.md).

### Ceres

- A 48-image reference flight completed CPU ODM processing, and one-shot coordination/postprocessing has been validated in the sandbox.
- Ceres performs ODM on the **`ceres` CPU partition**. Vegetation indices and previews require the Ceres postprocessing step.
- The Ceres coordinator is **not yet a confirmed, approved unattended schedule**. SCINet must approve its recurring execution context and policy before production automation is enabled.
- See the [Ceres sandbox runbook](https://github.com/precision-sustainable-ag/drone-pilot-upload/blob/feature/apptainer-refactor/docs/ceres-sandbox-runbook.md).

## Resource-aware scheduling and recovery

[Issue #28](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/28) / [draft PR #29](https://github.com/precision-sustainable-ag/drone-pilot-upload/pull/29) introduce provisional Atlas/Ceres CPU, GPU, memory, and time profiles selected from the flight image inventory. The largest profiles passed **Slurm `sbatch --test-only` feasibility checks** on both clusters. That is **not** evidence that the new code path has been live-tested end to end or that its performance is calibrated for large flights.

The draft also records submission-time Git/script/ODM-image metadata and allows an **operator-authorized, isolated** retry for a confirmed time or memory failure. Successful retry products are **not automatically promoted** into the main application workflow; this is deferred to [#36](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/36).

**Do not switch an active scheduled coordinator to an unapproved feature checkout, clear ambiguous `.submitting` markers, manually replace completed products, or enable a new recurring schedule as a shortcut.** A pinned, reviewed deployment and separately authorized live validation are required.

## Planned sequence of production changes

1. Establish SCINet-approved environments and allowlisted access (#30).
2. Select the reviewed release revision and perform the bounded, operator-approved smoke test (#31).
3. Keep the user audience restricted while prioritized product enhancements are tested and released.
4. Expand user access **only after** Amanda and other designated project/SCINet stakeholders agree on readiness.

See [[Production Release Roadmap]] for the proposed feature sequence. These milestones do not imply committed dates.

## Operator source of truth

This Wiki page is an overview; it does **not replace** the maintained source-controlled runbooks, cluster security requirements, or SCINet instructions. When commands are needed, use the correct approved runbook and deployed revision. Keep production-specific paths, credentials, and any sensitive user data out of the Wiki.

## Related pages

[[Home]] · [[Technical Architecture]] · [[Production Release Roadmap]]
