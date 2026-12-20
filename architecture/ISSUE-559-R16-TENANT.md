# Issue 559 R16 — contacts.tenant_id

Issue https://github.com/hongta0506/omni-core/issues/559 board InProgress `PVTI_lAHOD3RGJc4Bkgl_zhA-UYA`.
Worktree `fix-559-contacts-tenant-id`. Did not modify 554–558.

RED: init.sql contacts had no tenant_id. Upgrade 29 aborts NULL rows (no invented UUID).
GREEN: init.sql CREATE includes tenant_id UUID NOT NULL + index; 29_contacts_tenant_id.sql idempotent on empty table. Isolated PG tests all PASS.

No commit/push/PR. Production omni-core healthy. Existing prod rows with NULL tenant_id still need an operator-approved backfill — not invented here.
