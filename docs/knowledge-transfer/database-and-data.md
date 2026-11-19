# Database And Data

Last verified from the repository: 2026-11-19.

The backend uses PostgreSQL with separate schemas for each domain. Drizzle schema definitions live in `hrms_backend/src/db/schema.ts`; SQL migrations live in `hrms_backend/src/db/migrations/`.

## Domain Schemas

| Schema | Main Tables |
| --- | --- |
| `core` | departments, designations, users, roles, role_permissions, user_roles |
| `platform` | sessions, credentials, auth tokens, idempotency keys, outbox events, notifications, email deliveries/events, company profile, admin config tables, processed events |
| `attendance` | punch events, daily records, regularization requests |
| `leave_wfh` | leave requests, WFH requests, holidays |
| `expenses` | expense tickets, line items, approvals, manager backups, documents, payments, audit logs, policy rules |
| `documents` | document metadata, versions, permissions, access logs |
| `assets` | assets, assignments, recovery tickets, requests, acknowledgements, maintenance records, vendors, licenses, compromised keys |
| `timesheets` | work segments, workflow definitions, submissions, approval actions |
| `projects` | projects, members, allocations, milestones |
| `helpdesk` | categories, tickets, comments, attachments, events |
| `ems` | employee profiles, profile change requests, service requests, letters, policies, acknowledgements, admin checklists, probation reviews |

## Migration Order

Current migration files:

```text
0001_initial.sql
0002_auth_onboarding.sql
0003_attendance.sql
0004_leave_wfh.sql
0005_ems.sql
0006_projects.sql
0007_helpdesk.sql
0008_notifications.sql
0009_asset_workflows.sql
0010_admin_company_profile.sql
0011_admin_master_data.sql
0012_admin_rbac.sql
0013_admin_workflows.sql
0014_admin_policies.sql
0015_admin_email_templates.sql
0016_admin_notification_channels.sql
0017_admin_security_settings.sql
0018_ems_admin_workflows.sql
0019_asset_vendor_recovery_workflows.sql
0020_resend_email_delivery.sql
0021_core_profile_photos.sql
0022_company_profile_logo.sql
0023_admin_extended_master_data.sql
0024_department_cost_center.sql
0025_company_scoped_master_policy.sql
0026_attendance_company_scope.sql
0027_company_scoped_holiday_uniqueness.sql
0028_finalize_attendance_company_scope.sql
0029_attendance_command_transactions.sql
0030_platform_attendance_idempotency_guard.sql
0031_attendance_command_platform_idempotency_reference.sql
0032_attendance_legacy_idempotency_unique_index.sql
0033_attendance_evidence_ledger.sql
0034_attendance_break_segments_and_completed_state.sql
0035_attendance_command_provenance.sql
0036_attendance_shift_templates.sql
0037_attendance_policy_versions.sql
0038_attendance_daily_summary_dimensions.sql
0039_attendance_command_decision_completed_state.sql
0040_regularization_normalized_items_actions.sql
0041_enable_postgis_btree_gist.sql
0042_work_sites_geofences.sql
0043_geofence_publish_validate.sql
0044_attendance_location_evidence_runtime.sql
0045_attendance_geo_policy_modes.sql
0046_attendance_web_geo_source.sql
0047_location_access_audit_retention.sql
0048_attendance_command_client_event_id.sql
0049_registered_devices.sql
0050_attendance_mobile_source_channels.sql
0051_attendance_attestation_evidence.sql
0052_attendance_projection_rebuild_runs.sql
0053_attendance_daily_dimension_checks.sql
0054_attendance_offline_event_inbox.sql
0055_attendance_offline_sequence_security.sql
0056_registered_device_key_versions.sql
0057_attendance_location_retention_actions.sql
0058_registered_devices_rls.sql
0059_attendance_payroll_period_locks.sql
0060_attendance_geo_fallback_reviews.sql
0061_attendance_geo_fallback_returned_status.sql
0062_attendance_mobile_evidence_warnings.sql
0063_cross_schema_reference_integrity.sql
0064_attendance_open_session_sweep_index.sql
0065_holiday_company_unique_constraint.sql
0066_attendance_policy_version_replay_guard.sql
0067_signup_employee_code_sequence.sql
```

`scripts/db-migrate.ts` reads SQL files in sorted order, acquires a PostgreSQL
advisory lock, verifies the applied filename/checksum ledger, and applies each
pending migration in its own transaction. Never edit an applied migration;
append a new numbered migration instead.

## Migration Commands

Local:

```bash
cd hrms_backend
pnpm db:migrate
```

Production build/runtime:

```bash
pnpm build
pnpm db:migrate:prod
```

Cross-schema FK guard:

```bash
pnpm db:verify:no-cross-schema-fks
```

Migration history and schema drift checks:

```bash
pnpm db:verify:migrations
```

## Data Store Modes

| Mode | Purpose |
| --- | --- |
| Memory | Tests, local API doc generation, limited dev paths. |
| PostgreSQL | Normal runtime persistence with database, Valkey session/outbox support, and object storage. |

The app creates the runtime store in `buildApp()` through `createRuntimeStore()` and decorates Fastify with `app.store`.

## Persistence Flush Behavior

After successful mutations, `src/app.ts` chooses a persistence flush target by method/path/status:

- Auth-only mutations flush auth data.
- Company bootstrap/logo routes flush the matching company bootstrap/logo domain.
- Domain mutation prefixes flush the relevant persistence domain, such as `core`, `expenses`, `assets`, `projects`, `documents`, or `platform`.
- Unknown successful mutations fall back to full persistence flush and log a warning.

This matters for performance and correctness when adding new mutation routes.

## No Cross-Schema Foreign Keys

The backend intentionally avoids cross-schema SQL foreign keys. Reasons:

- Keeps domain schemas independently evolvable.
- Prevents migrations in one domain from taking hard dependencies on another.
- Keeps seeded/test data and future extraction easier.

Application services and repositories must enforce cross-domain relationships. Run `pnpm db:verify:no-cross-schema-fks` after schema/migration changes.

## Seed Data

Important commands:

```bash
pnpm seed:dev
HRMS_QA_SEED_ALLOW=true HRMS_QA_SEED_CONFIRM_DATABASE=<local-database-name> pnpm release:seed
HRMS_QA_SEED_ALLOW=true HRMS_QA_SEED_CONFIRM_DATABASE=<qa-database-name> pnpm qa:seed
pnpm qa:seed:extras
```

Seed personas and release data are under:

- `hrms_backend/src/platform/seed-dev.ts`
- `hrms_backend/src/platform/seed-personas.ts`
- `hrms_backend/scripts/seed-release-data.ts`
- `hrms_backend/scripts/seed-qa-data.ts`

`release:seed` and the composite `qa:seed` are synthetic, guarded mutation
commands. They accept local/development environments only on loopback or
Compose PostgreSQL, or a marked QA environment, and require an explicit opt-in
plus an exact database-name confirmation. Remote QA additionally
requires the independently provisioned `hawkaii-qa:<fingerprint>` database
marker to match `HRMS_QA_SEED_DATABASE_FINGERPRINT`. Production seeding is
rejected. Do not enable production auto-seeding; `HRMS_SEED_IF_EMPTY` must stay
controlled and environment-specific.

## Object Storage Data

Document/media metadata lives in PostgreSQL. Binary file content is stored through the backend object storage adapter.

Main paths:

- `hrms_backend/src/platform/object-storage.ts`
- `hrms_backend/src/modules/documents/`
- `hrms_backend/src/shared/uploads/` on the frontend

Production and hosted environments must use real Cloudinary values and `CLOUDINARY_MOCK_UPLOADS=false`. Local development may use mock uploads when not testing persistence.

## Sessions And Tokens

| Data | Storage |
| --- | --- |
| Access JWT | Returned to client and used as bearer token. |
| Session cookie | Browser cookie using `SESSION_COOKIE_NAME`. |
| Session record | Memory or Valkey-backed session store. |
| Auth tokens | `platform.auth_tokens`, including email verification, password setup/reset, and company bootstrap. |
| User credentials | `platform.user_credentials`. |

Email verification and password reset tokens are application-owned. Resend delivery status does not decide token validity.

## Backup And Restore

Backend scripts exist for database backup and restore:

```bash
cd hrms_backend
pnpm backup:db
pnpm restore:db
```

Use hosted platform backup tools for production-grade recovery. See `../deployment/rollback-runbook.md` and the hosted provider dashboards for approved production operations.

