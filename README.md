# CMDB for AAP

An authoritative record of what exists in the demo estate — VM identities,
hostnames, roles, lifecycle, networks, interfaces, MAC addresses, address
assignments and AAP connection settings — and the ways Ansible Automation
Platform can consume it.

The point is not to build a CMDB product. It is to have one place that answers
"what is this host, what is it for, and how does AAP reach it", and to compare
how that question is best answered in a customer environment.

## AAP project label

The user-selected Controller project label is **`cmdb`** (decision recorded on
2026-12-13 CET). Use it on this project's owned job templates, workflow job
templates, inventories and schedules when those objects exist. SCM Project objects
themselves do not support these labels.

The project remains at the first encrypted Git record and early design stage. The
ServiceNow and generated-facts variants, programmatic consumption and deployed
verification remain unimplemented or unverified.

This documentation selects the name only: it creates no AAP objects, does not
deploy this project and does not claim that a live label has been applied. See
[the decision history](design_decisions_history.md) for the scope and retained
limitations.

## Flavours

| Directory | Flavour | Idea |
|---|---|---|
| `git-cmdb/` | Git as the CMDB | Plain YAML records in version control. Review via pull request, history for free, no service to run. The simplest thing that works. |
| `servicenow-cmdb/` | ServiceNow CMDB | The enterprise answer. Reconcile records against the real CMDB and drive AAP inventory from it. Overlaps with the [ServiceNow-ITSM-Integration](https://github.com/kvegh/ServiceNow-ITSM-Integration) project, which owns the ITSM side. |
| `ansible-cmdb/` | Generated from facts | Render a browsable inventory from gathered facts. Discovery rather than declaration — useful to find drift against the other two. |

Each flavour answers the same questions with a different source of truth, so
they can be demonstrated side by side.

## Status

Early. `git-cmdb/` holds the first real record, carried over from the
`AAP-advanced-features` umbrella where it had no proper home. The other two
flavours are directories and intent so far. See [TODO.md](TODO.md).

The existing encrypted Git record is interim. The user's request for a proper
CMDB replacement remains future planning work: product/source selection, data
model, integration and migration need consultation before implementation. The
three flavours illustrate alternatives; none is silently selected as the
permanent source of truth. Preserve current identities, reservations, routing
and actual consumers while planning that transition. AutoDeploy's separately
approved operational lifecycle/VM-consumer state is outside this proposal.

## Secrets

Environment-specific values stay ansible-vault encrypted. No plaintext
hostnames, addresses, MACs or credentials in this repository.
