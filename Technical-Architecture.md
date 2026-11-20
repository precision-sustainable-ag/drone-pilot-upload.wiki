# Technical Architecture

**Audience:** Product stakeholders seeking context, developers, reviewers, and SCINet technical staff  
**Status:** Describes the current sandbox architecture and identifies future design directions.  
**Last reviewed:** November 20, 2026

## At a glance

Drone Pilot Upload is a browser-based **React/Material UI** and **Flask/Gunicorn** application packaged for SCINet with **Apptainer**. It writes flight imagery and durable workflow records to project storage. **Slurm** schedules image processing through **OpenDroneMap (ODM)**. **MongoDB Atlas** stores flight metadata and processing status.

The key architectural separation is that an image upload does **not** itself perform photogrammetry in the web process. Uploading produces persistent data and queue records; an independent coordinator progresses work through registration, job submission, and result reconciliation.

## Current workflow

```text
Researcher in browser
         |
         v
SCINet Open OnDemand (Atlas or Ceres)
         |
         v
React upload page + Flask API (Apptainer)
         |
         v
Shared project storage
  - original image files
  - flight metadata and queue-state records
  - derived products and previews
         |
         v
Authorized, separate coordinator
  - register flight in MongoDB
  - submit one ODM Slurm job
  - inspect Slurm accounting
  - reconcile processing status
  - generate/postprocess needed products
         |
         +------------> MongoDB Atlas (metadata/status)
         |
         v
Slurm processing allocation
  Atlas: A100 GPU ODM
  Ceres: CPU ODM
         |
         v
Orthophoto, vegetation-index outputs, previews
```

**Atlas nuance:** The validated unattended sandbox coordinator runs via `scrontab` on development allocations, separate from GPU processing. The A100 GPU compute job does not need direct MongoDB connectivity.

**Ceres nuance:** A one-shot coordinator and CPU processing/postprocessing path have been validated; scheduled recurring coordination still requires SCINet approval and operational validation.

## Data and flight identity

Current storage uses an organization GUID and a flight GUID. Conceptually:

```text
<approved-data-root>/site-id/<organization-guid>/flights/<flight-guid>/
  images/                         original uploaded imagery
  mongo-registration.*.json       durable registration state
  odm-submission.*.json           durable ODM submission state
  odm-slurm-accounting.json       Slurm status/accounting snapshot
  odm/                            ODM-derived products
  previews/                       PNG previews
```

The actual directory and files depend on the flight's state. A pending marker, a submitting marker, and a submitted receipt are **not all expected simultaneously**. Slurm job IDs and execution paths are cluster-specific.

The first browser submission currently creates a new flight identifier. **Appending another batch later to that same flight is not implemented**. The planned lifecycle will distinguish a flight, its image-upload batches, and its individual processing attempts.

## Why durable queue records matter

Processing can outlast the web session and can be interrupted by scheduler delays, node restarts, or operational changes. Durable files allow a coordinator to resume inspection without inventing new submissions.

- A queue record persists the intended action independently of the browser session.
- A shared submission lock and `.submitting` state protect against duplicate jobs when Slurm's response is ambiguous.
- MongoDB registration is designed to avoid duplicate flight records.
- Existing result directories are not silently overwritten by normal ODM submission.
- Original imagery is preserved while derived outputs are processed.

These measures reduce duplication and data loss, but they are not a substitute for backup, operator monitoring, or scientific validation of generated imagery.

## Processing outputs and cluster differences

Both clusters generate an ODM orthophoto. Atlas's GPU job normally generates the orthophoto and VARI/GLI GeoTIFFs in that job. On Ceres, the ODM CPU job produces the orthophoto; VARI/GLI and PNG previews are handled in a separate coordination/postprocessing step.

A record marked as processed indicates the required Slurm status and expected **nonempty** result files were observed. It does not automatically establish the geospatial accuracy or scientific suitability of the products.

## Processing provenance

The workload-aware draft [PR #29](https://github.com/precision-sustainable-ag/drone-pilot-upload/pull/29) records, at submission time, the Git revision and working-tree status, fingerprints of small scripts, image inventory, requested resources, and selected ODM image metadata. A SIF filename is a version **hint**, not cryptographic proof of the executed container bytes. Pinning build-time image digests and execution-time provenance are production/processing-attempt concerns.

### Future architectural evolution

The product roadmap moves toward a more flexible model:

1. **Flight:** Stable identity, research context, and original imagery.
2. **Upload batch:** One completed transfer of images into a flight; several batches may precede finalization.
3. **Ready/unprocessed flight:** A complete dataset that may wait before processing or transfer.
4. **Processing attempt:** One versioned execution, with its own code/container settings, Slurm resources, status, and result location.
5. **Published result:** A validated attempt designated as the currently presented product without destroying prior successful outputs.

This is a **design direction, not the current data model**. It supports upload-only storage, reprocessing, and safe Atlas-to-Ceres or Ceres-to-Atlas transfers without conflating source image identity with cluster-specific job identity.

## Reference documentation and tracking

- [Repository README](https://github.com/precision-sustainable-ag/drone-pilot-upload)
- [Atlas sandbox operations](https://github.com/precision-sustainable-ag/drone-pilot-upload/blob/feature/apptainer-refactor/docs/atlas-sandbox-runbook.md)
- [Ceres sandbox operations](https://github.com/precision-sustainable-ag/drone-pilot-upload/blob/feature/apptainer-refactor/docs/ceres-sandbox-runbook.md)
- [Workload-aware ODM sizing and recovery](https://github.com/precision-sustainable-ag/drone-pilot-upload/blob/feature/workload-aware-odm-issue-28/docs/odm-workload-recovery.md) — **draft feature branch**
- [Processing/reprocessing parent issue #23](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/23)
- [Product roadmap](Production-Release-Roadmap)

## Related pages

[[Home]] · [[User Guide]] · [[Deployment and Operations]] · [[Production Release Roadmap]]
