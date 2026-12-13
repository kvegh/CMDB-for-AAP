# Design decisions history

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
