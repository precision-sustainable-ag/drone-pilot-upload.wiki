# Drone Pilot Upload

**Project Wiki | NC State Precision Sustainable Agriculture | USDA SCINet Atlas and Ceres**

Drone Pilot Upload helps researchers move drone imagery from field collection to useful mapping products. The application provides a browser-based way to upload flight images and supporting information, then uses high-performance computing (HPC) resources to generate an orthophoto and vegetation-index products.

This Wiki serves **researchers, product stakeholders, and SCINet operations staff**. It explains what Drone Pilot Upload does, what is currently available, and what is being considered for future releases. Technical development tasks are tracked separately in GitHub Issues.

> **Current stage (November 20, 2026):** The application is being prepared for a **restricted production pilot**, initially for a small set of approved SCINet users. This is not an announcement of general availability. Existing sandbox capabilities and proposed future features must not be confused with deployed production functionality.

## Start here

| If you want to... | Go to... |
| --- | --- |
| **See the proposed order of upcoming development work** | [Development Priorities](Development-Priorities) |
| **Help decide which features matter before a broader release** | [[Production Release Roadmap]] |
| **Prepare for a controlled deployment or support the pilot** | [[Deployment and Operations]] |
| Understand the current image-upload workflow and its limitations | [[User Guide]] |
| Understand how the application uses Atlas, Ceres, storage, and job scheduling | [[Technical Architecture]] |
| Review proposed features, report problems, or follow development progress | [GitHub Issues](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues) |
| Access the source code and development history | [Source Repository](https://github.com/precision-sustainable-ag/drone-pilot-upload) |

## What the application does

1. A researcher selects one or more folders of supported drone images and supplies basic flight details.
2. The upload is written to project storage and recorded using a stable flight identifier.
3. A separate coordinator arranges registration and processing through SCINet's Slurm scheduler.
4. OpenDroneMap (ODM) generates an orthophoto, with vegetation-index products and previews handled by the cluster workflow.

The currently supported browser workflow creates **one flight from one completed upload submission**. Selecting several folders at once is supported; returning later to append another batch to the same flight is a **planned enhancement**.

## Current status

- **Atlas sandbox:** Unattended upload-to-results processing was validated on November 16, 2026. The coordinator runs independently of the browser session.
- **Ceres sandbox:** A representative flight and one-shot coordination/postprocessing have been validated. Unattended recurring coordination still requires appropriate SCINet approval and validation.
- **Production:** Preparation and access restrictions are tracked in [Issue #30](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/30); a separate, authorized end-to-end pilot check is [Issue #31](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/31).
- **Proposed features:** Multiple upload batches, richer metadata, upload-only staging, reprocessing, and cluster-to-cluster transfers are described in the [[Production Release Roadmap]]. Their order is open for product discussion.

## Project roles and decisions

Amanda Hulse-Kemp provides product-priority guidance, including which capabilities should precede broader access. Steve develops, tests, and documents the application. Mikah Pinegar and other stakeholders provide project and technical guidance. USDA/SCINet determines the approved operational environment and access controls.

The proposed feature order and release boundaries are decisions to discuss together; they are **not committed release dates**.

## Related links

- [Drone Pilot Upload source repository](https://github.com/precision-sustainable-ag/drone-pilot-upload)
- [GitHub Issues — development details](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues)
- [Restricted production preparation — #30](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/30)

_For questions about pilot access or operating procedures, contact the designated project/SCINet support team once those responsibilities have been confirmed._
