# Design decisions history

## Publish concise replacement TODO — 2026-12-13 14:43 CET

Commit `d8152884ef1353a5a6afe9ed58b8f903e8604f91` was independently matched
on remote main after SSH push. Documentation checks passed; the four-line
summary preserves consultation and migration constraints. No runtime change.

## Keep the replacement TODO concise — 2026-12-13 14:41 CET

The user requires high-level TODO summaries. Condense the replacement item to
its goal, consultation/preservation constraints and migration finish check;
existing README/history retain the context. No implementation is selected.

## Publish the retained CMDB planning requirement — 2026-12-13 14:39 CET

Documentation commit `12595c4c16c4737f78c600e0346eca209b58b153` clarifies the
existing TODO and README: the temporary registry is interim, and a proper CMDB
replacement still needs product/source, integration and migration consultation.
After a normal SSH push, an independent remote-main lookup matched that exact
commit. Scoped documentation, relative-link and whitespace checks passed.

This publication implements only the requested project-information transfer.
No product or permanent source is selected, no encrypted record is migrated,
and no live platform or deployed-functional verification is claimed. Existing
identities and consumers remain preserved. Transferred tracker-record closure
is a separate audit step.

## Preserve the pending CMDB replacement request — 2026-12-13 14:33 CET

During the user-requested unfinished-record review, the existing TODO already
covered the authoritative record, CaC boundary and possible consumers. It did not
explicitly preserve the user's request to replace the temporary registry with a
proper CMDB, or the consultation required before choosing a product/source,
integration, data model or migration. Add that context to the existing TODO and
README rather than creating another backlog or selecting an implementation.

The current Git snapshot remains interim. Future migration must preserve actual
identities, reservations, routing, needed history and consumers. AutoDeploy's
separately approved operational lifecycle/VM-consumer state is not replaced by
this proposal. Earlier flavour descriptions remain exploratory alternatives.

Prepared documentation only; publication and transferred tracker closure are
pending. No product, architecture, infrastructure change, credential, AAP object
or new verification result is selected or claimed. The original request's exact
discussion time is unavailable; the heading records documentation time.

## Reconstructed initial project boundary — 2026-11-01 CET

- At 21:43:18 CET, commit
  `47105b0cf0bd281687c8fe38fe4974cabe9ae044` introduced the first encrypted
  Git record and the Git, ServiceNow and generated-facts flavour structure. The
  README describes an authoritative record consumed by AAP, rather than a new
  CMDB product; only the Git flavour has an initial real record.
- At 21:44:46 CET, commit
  `fa905f8ffc6d2fbb2d97e1a44f753398ad401108` recorded the goal and CMDB/CaC
  boundary in the existing project TODO.
- At 21:45:40 CET, commit
  `160bc172602bd7317f9887c8a7943a33e374bc6a` recorded that configuration
  items must eventually cover applications as well as hosts.

These are reconstructed Git/source facts, not evidence that the planned
consumers, reconciliation or application records were implemented or tested.
Original discussion times and approval details are unavailable.

## Select the project label — 2026-12-13 10:38:52 CET

The user explicitly selected **`cmdb`** while standardizing the AAP project
inventory, then requested that each project keep its own documentation. The
approved label-bearing object scope is job templates, workflow job templates,
inventories and schedules; SCM Project objects themselves do not expose Controller
label associations. The name follows the selected lowercase/underscore convention
and replaces the earlier unselected project-label proposal wherever applicable. No
existing project-owned Controller label definition was found in the inspected
source.

The name covers future owned Controller content; it does not change the CMDB/CaC
boundary or migrate encrypted records.

The project remains at the first encrypted Git record and early design stage. The
ServiceNow and generated-facts variants, programmatic consumption and deployed
verification remain unimplemented or unverified.

Outcome: README and this history record the selected name and actual scope. This
is documentation only, with no executable/configuration implementation commit,
version change, live AAP write, deployment or new test claim. The exact
user-message time is unavailable; the heading records documentation time. Existing
holds and pending decisions remain.
