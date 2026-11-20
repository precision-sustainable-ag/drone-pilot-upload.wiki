**For Amanda Hulse-Kemp and the PSA project team**  
**Planning draft — November 20, 2026**

## Purpose

This page is a **product-planning checklist**, not a software specification. It outlines a proposed sequence of releases for Drone Pilot Upload on USDA SCINet **Atlas and Ceres**. Amanda's input will determine which capabilities are essential before inviting a broader audience.

**The immediate goal is a restricted production pilot**, initially for a small group of approved SCINet users (potentially Amanda, Mikah, and Steve). We can make several improvements in production while access remains restricted. Broader availability will be a separate, deliberate decision.

The current application supports uploading a complete flight and processing its imagery to produce mapping products. The enhancements below are **proposed**, not promises or announced release dates.

## Downstream integration — Drone Data Viewer ("App 2")

**Status: Requirements discovery — architecture and release scope not yet determined.**

Drone Pilot Upload generates mapping products from uploaded imagery. Researchers also need a way to discover, inspect, and use those products.

The existing [[Drone Data Viewer](https://servood.hpc.ncsu.edu/pun/sys/drone-data-viewer)](https://servood.hpc.ncsu.edu/pun/sys/drone-data-viewer) operates through NC State's Hazel environment, which is separate from USDA SCINet's Atlas and Ceres clusters.

Before committing to a production integration, the project team must determine how the viewer consumes processing results and whether its existing deployment can support the proposed production workflow.

**Open requirements and decisions:**

- [ ] Identify the viewer's technical owner, source repository, deployment configuration, and support responsibilities.
- [ ] Document how the viewer locates and consumes generated files, metadata, flight identifiers, and processing results.
- [ ] Evaluate retaining the existing Hazel-hosted viewer versus deploying independent instances on Atlas and Ceres.
- [ ] Confirm permitted data movement, identity and access controls, storage policies, and institutional governance across the NC State and USDA SCINet environments.
- [ ] Define what a restricted-production pilot must demonstrate for researchers to successfully access and use processed results.
- [ ] Establish the approved integration approach, development responsibilities, and release acceptance criteria.

**Release planning:** Amanda, Chris, Mikah, and the appropriate infrastructure stakeholders should agree whether the first restricted pilot requires fully integrated viewer functionality or may use an explicitly approved interim results-access workflow.

The initial deployment must not imply that cross-cluster integration or broader data sharing has already been approved.

## Proposed release sequence

### Release 0 — Restricted production pilot | Highest priority

**Benefit:** Establish a real production environment and learn how the existing workflow behaves there, without opening it to general users.

- [ ] Work with USDA/SCINet to prepare production deployments on Atlas and Ceres, including application access, storage, job scheduling, configuration, and support responsibilities.
- [ ] Restrict application access to a short list of approved SCINet usernames, using SCINet-approved user-group or equivalent controls.
- [ ] Keep production credentials, data, and configuration separate from sandbox environments.
- [ ] Confirm backups or recovery responsibilities for original imagery and flight records, plus logging, monitoring, and rollback procedures.
- [ ] Test **one complete flight** end to end in the production environment: upload, registration, processing, and results.
- [ ] Agree who can authorize subsequent limited-audience releases and when more users may be invited.

**Acceptable initial limitation:** A flight is uploaded in one complete submission. Multiple folders can be selected together, but adding further batches to *the same flight on a later occasion* is not yet supported. Advanced reprocessing and transfers need not be available.

**Tracking:** [Production preparation #30](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/30) · [Controlled validation #31](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/31) · [Workload-aware processing #28](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/28)

### Release 1 — Complete flight collection and useful metadata | Proposed next priority

**Benefit:** Users can assemble a flight reliably, even when imagery arrives in several batches or no machine-generated flight manifest exists.

- [ ] **Multiple upload batches:** Create a flight, upload some images, return later, and add more images to that *same* flight.
- [ ] **Explicit completion:** Show a clear action such as **Finish uploading** so processing cannot begin while images are still arriving.
- [ ] **Upload visibility:** Show the total images received, completed batches, and any failed or incomplete transfers.
- [ ] **Better flight details:** Identify a short set of scientifically useful fields that users can supply on the web page when edge equipment cannot provide a manifest (for example, acquisition date/time, location, sensor, or operator information).
- [ ] Use camera/image metadata automatically where reliable, while distinguishing it from details entered by a person.

**Tracking:** [Multiple-batch uploads #32](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/32) · [Flight metadata #33](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/33)

### Release 2 — Upload now, process when ready | Proposed next priority

**Benefit:** Uploading images no longer automatically means beginning a processing job. Users can retain a completed flight and decide when to process it.

- [ ] Provide an **Upload only** choice that stores a completed flight without starting image processing.
- [ ] Allow an authorized user to request processing later using images already stored on Atlas or Ceres, without uploading them again.
- [ ] Show whether a flight is collecting images, ready for processing, processing, completed, or failed.
- [ ] Prevent duplicate processing requests and protect original imagery.

**Tracking:** [Upload-only / process-on-demand #34](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/34) · [Process existing flights #35](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/35)

### Release 3 — Repeat processing safely | Proposed later priority

**Benefit:** Improved software or processing settings can be applied to an existing flight without risking the earlier successful products.

- [ ] Allow deliberate reprocessing of flights using the original images.
- [ ] Keep a history of processing attempts, including software/container versions and results.
- [ ] Make successful results from an authorized retry available only after they have been checked.
- [ ] Preserve earlier successful mapping products if a new attempt fails.

**Tracking:** [Reprocessing and retry-result publication #36](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/36) · [Parent processing feature #23](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/23)

### Release 4 — Move flights between Atlas and Ceres | Proposed later priority

**Benefit:** Images uploaded to one SCINet cluster can be processed on the other, without requiring the pilot to upload them again through a browser.

- [ ] Support **Atlas to Ceres** and **Ceres to Atlas** transfers, initially through an operator-managed, SCINet-approved Globus workflow.
- [ ] Check that all expected images arrived intact before making a transferred flight available.
- [ ] Preserve flight identity and original imagery; do not copy old job-status records into the destination as if they were active jobs.
- [ ] Allow processing on the destination cluster after verification.

**Tracking:** [Cross-cluster transfers #37](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/37) · [Parent processing feature #23](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/23)

## Questions for Amanda: what is essential before wider availability?

Please use these as conversation starters; the proposed release order can change.

- [ ] Which enhancements above must work **before** we invite our first group of regular users?
- [ ] Which user workflows matter most: gradual upload, upload-only storage, delayed processing, reprocessing, or cross-cluster processing?
- [ ] What minimum flight information do researchers need when no edge-generated manifest is available?
- [ ] Should any capability be restricted initially to designated operators rather than all users?
- [ ] What results, reliability, documentation, and support would make Amanda comfortable approving each audience expansion?
- [ ] Which people or research groups should participate in the next limited-audience release?

## Roles and decisions

**Amanda (product priorities):** Help determine user needs, feature order, acceptance expectations, and readiness for broader availability.  
**Steve (development):** Implement, test, and document the application and proposed enhancements.  
**Mikah and other stakeholders:** Provide technical, operational, and project guidance as appropriate.  
**USDA/SCINet:** Confirm and support approved production deployment, security, storage, scheduling, and access controls.

**Important:** These are proposed planning responsibilities, not a substitute for SCINet's production approval and operational requirements. Deployment availability depends on SCINet coordination; there are no committed release dates yet.

For implementation detail, see the [GitHub Issues list](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues) and the existing [processing/reprocessing parent issue #23](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/23).
