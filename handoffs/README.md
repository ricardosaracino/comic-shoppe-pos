# Comic Shoppe POS handoffs

[Lifecycle and status definitions](../AGENTS.md#handoff-lifecycle) · [CI checks](../AGENTS.md#continuous-integration)

This is a planning repository. Only the proposal is complete. Status describes the linked scope on `main`. Confirm deployment or store availability separately.

| Topic | Status | Where to resume |
| --- | --- | --- |
| [Technical proposal](../Windows_POS_Intranet_Proposal.pdf) | Implemented | The design document is available. Verify scope against the [architecture](../README.md#architecture) before starting implementation. |
| [Checkout](../README.md#checkout) | Planned | Start with two registers competing for the last copy. Test a lost reply with the original sale ID. |
| [Access migration](../README.md#access-migration) | Planned | Confirm the schema on an authorized copy before defining mappings. Keep real store data out of Git. |
| [Offline rollout](../README.md#offline-rollout) | Planned | Verify local installation, restore and checkout on isolated store hardware before cutover. |
