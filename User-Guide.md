# User Guide

**Audience:** Approved pilot testers and, later, researchers using Drone Pilot Upload  
**Status:** Explains the current one-shot upload workflow; not yet a general-availability manual.  
**Last reviewed:** November 20, 2026

## What can I do today?

The current application allows you to select drone-image folders, enter a small amount of flight information, and submit a complete flight for HPC processing. The intended output is an orthophoto and associated vegetation-index products.

The **Atlas sandbox** has a validated unattended upload-to-results path. **Ceres** has validated processing and a one-shot coordination path, but its unattended schedule is not yet approved and deployed. Production access and instructions will be confirmed during the restricted pilot.

## Before uploading

- Confirm you are using the **approved** Atlas or Ceres Open OnDemand application for your environment. Do not assume a sandbox URL points to production.
- Gather all image folders belonging to this one flight **before** starting the upload.
- Supported image extensions are **JPG, JPEG, TIF, and TIFF**. Files unrelated to image processing may also be included, but they are not counted as processing images.
- Be prepared to enter the **research station**, **pilot name**, **cloudiness**, and any helpful **comments**. These are the fields in the current browser upload page.
- Only upload imagery for which you have permission to use the destination storage and processing resources.

## Uploading a flight

1. Sign into the SCINet Open OnDemand environment and launch the approved Drone Pilot Upload application.
2. Choose **Add or update folder(s)**. Select the image folders for the flight. The page shows the number of selected folders and files, and allows a folder to be removed before submission.
3. Enter the research station, pilot name, cloudiness, and any optional comments.
4. Select **Upload Folder(s)** and leave the upload interaction open until it reports success or failure.
5. Preserve the confirmation and any available flight identifier or diagnostic details. If the upload is reported as failed, contact the pilot operator before attempting another large submission.

**Important limitation:** Several folders can be selected *together* in one upload, but the application does **not yet** support returning later and adding a second upload batch to that same flight. A new submission currently creates a new flight identifier. Do not treat repeated uploads as a safe way to resume an incomplete flight.

## What happens after the upload?

The application stores images and metadata on project storage. Processing then takes place through a separate cluster workflow, rather than within the browser itself. Depending on the environment and its approved coordination schedule, processing may begin asynchronously and may require time in the Slurm queue.

On the validated **Atlas sandbox** workflow, a scheduled coordinator handles flight registration, ODM job submission, status updates, and creation of preview images. The Open OnDemand session can end after the upload; the coordinator does not require the browser to remain open. Do not assume identical unattended behavior is active on Ceres or in production until the operators confirm it.

A successful pipeline may produce:

- An **orthophoto**: a georeferenced mosaic assembled from the original flight images.
- **VARI and GLI** vegetation-index images when supported by the cluster processing/postprocessing path.
- Smaller **PNG previews** suitable for quickly inspecting the outputs.

The presence of a file or a successful Slurm job does **not**, by itself, demonstrate scientific validity or accuracy. Review output quality before using results for research conclusions.

## Known limitations and planned improvements

- **Multiple upload batches to one flight:** Planned; see [#32](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/32).
- **Additional flight metadata without an edge-device manifest:** Under product review; see [#33](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/33).
- **Upload only, with processing requested later:** Planned; see [#34](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/34).
- **Process or reprocess existing imagery:** Planned; see [#35](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/35) and [#36](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/36).
- **Move a flight between Atlas and Ceres:** Planned; see [#37](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/37).

Amanda and project stakeholders will help decide which of these must be available before the pilot audience grows. See the [[Production Release Roadmap]].

## If something goes wrong

Do not manually delete uploaded files, queue-state markers, or derived-product directories to force another processing attempt. That can make it difficult to determine whether Slurm submitted a job or whether an upload was already registered.

Instead, record the environment (Atlas/Ceres), approximate time, the action you attempted, the reported message, and the flight identifier if one is available. Provide those details to the designated pilot operator. A separate recovery procedure is documented for operators, not routine users.

## Related pages

[[Home]] · [[Production Release Roadmap]] · [[Deployment and Operations]]
