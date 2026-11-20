# Development Priorities

**Drone Pilot Upload | Proposed working order | Updated November 20, 2026**

This page is a practical, **proposed sequence of work**, not a commitment to particular release dates. It is intended for Amanda Hulse-Kemp, Mikah Pinegar, Chris Reberg-Horton, SCINet partners, and the developer to discuss priorities. Amanda's product guidance and SCINet requirements may change the order.

**How to use this page:** Each checkbox represents a GitHub issue or a meaningful milestone, **not** an automatically synchronized issue status. A checked box here must be updated manually. Click an issue number for the technical details and live issue status. Development, tests, and documentation are performed by the project's developer; production decisions and access expansion involve the relevant stakeholders.

For the stakeholder-facing grouping by release, see the [Production Release Roadmap](Production-Release-Roadmap). For live issue statuses, see [GitHub Issues](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues).

## Immediate work — validate the current system and begin restricted production

These activities can overlap where appropriate. **Production pilot preparation does not require every planned feature to be implemented first.**

| Order | Work item | Outcome we need | Status / next decision |
| --- | --- | --- | --- |
| **Now** | [#28 — Workload-aware ODM resources and safe recovery](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/28) | Finish the current 48-image sandbox regression on **both Atlas and Ceres**, confirming processing, products, previews, Slurm accounting, and MongoDB reconciliation | PR #29 merged; submission-stage checks passed on both clusters. Full end-to-end regression was **still in progress at last observation**. Retry-result publication is separately tracked in #36. |
| **In parallel** | [#30 — SCINet production environment and restricted access](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/30) | Agree on production accounts, Atlas/Ceres deployment locations, access limited to approved SCINet usernames, storage, protected secrets, operations, and rollback | Begin coordination with Amanda and SCINet; no broad user access yet. |
| **Then** | [#31 — Controlled production end-to-end validation](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/31) | Run one authorized upload-to-results smoke test in the approved, restricted production environment | Requires #30 environment readiness. This is not general availability. |

### Immediate checklist

- [ ] Complete and document the current Atlas and Ceres sandbox regression under **#28**; preserve original flights and receipts.
- [ ] Confirm the production approach, named pilot testers, and SCINet administrative contacts under **#30**.
- [ ] Verify production isolation, storage and metadata recovery, permitted scheduling, and restricted application/data access under **#30**.
- [ ] Conduct the controlled production smoke test under **#31** before offering the pilot to the approved users.

## Proposed feature implementation order — after the initial restricted pilot

**This sequence is a proposal for Amanda to review.** Several items can be researched or designed in parallel, but we should avoid building overlapping flight-state models in separate pull requests.

| Priority | GitHub issue | User-facing value | Suggested sequencing |
| --- | --- | --- | --- |
| **1** | [#32 — Multiple image-upload batches per flight](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/32) | Add more images to the **same flight** over multiple uploads, then explicitly mark the flight complete | First major workflow refinement. |
| **2** | [#33 — Flight metadata without an edge manifest](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/33) | Supply reliable flight details in the web application when field devices cannot produce manifests | May be designed alongside #32; required/optional fields should be agreed with Amanda and the science stakeholders. |
| **3** | [#34 — Upload-only and process-on-demand](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/34) | Upload and preserve imagery without immediately using HPC resources; process when requested | Build on the flight finalization/status design in #32. |
| **4** | [#35 — Process existing local flights](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/35) | Process previously uploaded imagery on Atlas or Ceres without uploading it again | Uses #34's explicit process request and #28's resource sizing. |
| **5** | [#36 — Reprocess flights and publish successful retry results](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/36) | Re-run processing safely while preserving original imagery and earlier successful results | Requires reliable processing-attempt and publication boundaries. |
| **6** | [#37 — Transfer imagery between Atlas and Ceres](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/37) | Move original flight imagery in **either direction** and process on the destination cluster | Requires approved SCINet/Globus access and the ability to process existing flights. May run in parallel with #36 after #35. |
| **7** | [#38 — Improve resource choice using performance and availability](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/38) | Compare suitable GPUs and queue delays to improve time to usable results | Begin **collecting measurements now**; implement advisory selection after representative measurements exist. Automated cross-cluster choice is later and optional. |

### Feature checklist

- [ ] **#32:** A flight can receive multiple batches and is not processed until its upload is finalized.
- [ ] **#33:** Appropriate flight metadata can be provided or derived without an edge-generated manifest.
- [ ] **#34:** A completed upload may remain stored without initiating ODM.
- [ ] **#35:** Previously uploaded imagery can be processed on either cluster without reuploading.
- [ ] **#36:** Reprocessing and successful retry-result publication preserve prior successful products.
- [ ] **#37:** Verified bidirectional transfers can be imported and processed on the destination cluster.
- [ ] **#38:** Performance/queue observations support a reliable advisory choice among compatible resources.

## Background tracking, not independent scheduled features

- [#23 — Processing and reprocessing across Atlas and Ceres](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/23) is the **parent architecture issue** for #35–#37. It is not an extra feature to implement after those issues.
- [#28 — Workload-aware resource sizing](https://github.com/precision-sustainable-ag/drone-pilot-upload/issues/28) has already had its main code merged in PR #29. Closeout and lessons from the present regression test should be recorded without confusing that with #36's result-publication work or #38's future optimization.

## Decisions for Amanda and the project stakeholders

- Which features are **essential before allowing more than the initial small production-pilot audience**?
- Should **metadata improvements (#33)** precede or accompany multi-batch uploads (#32)?
- Is **upload-only (#34)** needed before transfer capability (#37), or will manual operations suffice temporarily?
- Is **reprocessing (#36)** more urgent than cross-cluster transfers (#37)?
- What amount of added scheduling complexity is justified by measurements under **#38**?

**Maintenance rule:** Update this page when a priority decision changes, an issue is completed, or a feature moves to a different release. Keep it short and link to GitHub Issues for engineering details.
