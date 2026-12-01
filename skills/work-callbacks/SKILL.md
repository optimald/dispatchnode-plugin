---
name: work-callbacks
description: List pending callbacks and mark them completed or cancelled for a tenant.
---

# Work callbacks

1. If the user belongs to more than one organization, `list_orgs` → `set_organization` first. Single-organization users are selected automatically.
2. `list_callbacks` to see job and call callback queues.
3. After human follow-up, `update_callback` with `jobId` and `status` (`completed` | `cancelled` | `pending`). This is destructive — confirm with the user first.
