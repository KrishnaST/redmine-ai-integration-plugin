# Verification — 19 November 2026

Tested locally with portable Ruby 4.0.9, Rails ActiveRecord/ActiveJob/ActionPack 8.1.4 and in-memory SQLite. Standalone test command: `bundle exec ruby test/test_controllers.rb`.

Latest passing run: **65 Ruby tests, 332 assertions, zero failures/errors/skips**, plus **13 JavaScript form assertions** and **four Python deployment-helper tests**. Controller tests inherit model/job cases and also run the independent base test class; the count includes those repeated model cases. Tests exercise migration and foreign keys, encrypted payload/API-key roundtrip, automatic apply, interactive draft-only behaviour, repeated-job guards, permission revocation, concurrent-edit rejection, output schema/field/citation validation, file retrieval and project scoping, blocked credential filenames, inline citation validation, HTTP response-body handling, incomplete model output, owner-only sessions, routes, settings forms and rendered interactive ERB.

New coverage includes encrypted source-password retention/clearing and changed-target handling, discrete engine controls, model-list refresh, project-scoped folders and limits, binary-only/invisible-source checks, source-job authorization and stale-result protection, all four mocked native adapters, metadata and sample identifier validation, SELECT-only SQL Server execution, read-only transaction controls for other engines, and opt-in samples with bounded columns/rows/value lengths. JavaScript tests exercise dynamic nested field names, add/remove index safety, conditional controls and default ports. Ruby/JavaScript syntax and production archive paths/assets were checked.

OpenAI HTTP calls and adapter unit-test calls are simulated. No real API key or paid request is used. Redmine-specific permission/custom-field APIs use small interface doubles. Native production rendering and driver loading were verified separately below. Table-content access is disabled by default; explicitly configured samples use fixed SELECTs rather than generated SQL. Actual configured-source permissions, TLS policies, sample conversions and paid model responses still require operator acceptance.

Reasoning-effort coverage verifies default omission, exact API values for all five levels in both modes, invalid saved values rejected before network access, administrator persistence/selection, clearing back to model default, and invalid settings rejected without mutation. API requests are simulated; no paid reasoning test has been performed.

## Staging acceptance

1. Verify Redmine/Ruby/Rails versions and install the plugin under the exact registered folder name. Apply only its session-table migration to the staging Redmine database.
2. Enable the module on a test project, give one role edit/enhance access, and verify other users/projects cannot access the actions or another user's session.
3. Configure a funded API key and an available model. Confirm a valid response using a non-sensitive example ticket.
4. Add one reviewed document/code file and verify the generated citations identify the correct revision and lines. Verify a project without the mapping cannot retrieve it.
5. Configure the required PostgreSQL, Oracle, SQL Server or MySQL source. Verify schema scoping, timeouts, credentials and connection cleanup. PostgreSQL/Oracle/MySQL use read-only controls; SQL Server uses fixed SELECTs without role/replica restrictions. Keep table samples disabled unless explicitly approved; if enabled, verify the selected tables/columns/limits and disclosure to the mapped projects.
6. Click automatic enhancement and verify all permitted text fields update and the issue journal records the change. Check read-only workflow/custom fields retain their values.
7. Click interactive enhancement, answer questions through two revisions, and apply. Test CSRF rejection, invalid API key, source outage, an intervening issue edit and lost permission.
8. Confirm the real job worker, error handling and maintenance tasks. Test both the configured root and any reverse-proxy sub-URI. Verify backup/restore includes the Rails secret for encrypted drafts.

## Production deployment verification

Plugin 1.0.0 from implementation commit ca01107 was deployed on an independently managed Redmine installation on 19 November 2026, with database/config/plugin/attachment rollback backups. The session-table migration succeeded and the service restarted successfully. Public login returned HTTP 200; unauthenticated access to the AI administrator route returned HTTP 302. Live read-only inspection confirmed the session table and both foreign keys, controller loading, encryption roundtrip, default job queue and zero enhancement sessions. A harmless in-memory default-queue job ran successfully in the production Rails runner process; this does not establish durable execution across restarts or exercise a browser-triggered enhancement.

Version 1.1.0 was subsequently deployed at 2026-11-19T13:44:01+05:30. Native settings rendering verified all controls, absence of removed instruction/raw JSON inputs, and the public fingerprinted JavaScript returned HTTP 200. All four drivers loaded: pg 1.6.3, ruby-oci8 2.2.14, tiny_tds 3.4.1 and mysql2 0.5.7. Dependency installation added only these three gems; existing locked gems were unchanged. A read-only PostgreSQL metadata probe retrieved 61 tables / 462 columns with zero sample rows. An administrator-triggered empty-source Test/reload job completed and persisted its status.

The 1.1.1 reasoning-dropdown upgrade also passed native settings rendering and service health checks. By that upgrade the operator had enabled the integration and saved an API key; zero sources remained configured. Deployment preserved these settings and selected Model default without making an OpenAI request or modifying a ticket. The existing AsyncAdapter remains unchanged. Oracle/SQL Server/MySQL source connections, actual table samples, paid API use and end-to-end issue editing remain outside this verification. See [deployment evidence](DEPLOYMENT-2026-11-19.md).

Deployment environment parsing also passes four Python standard-library tests. The helper never evaluates environment assignments as shell commands, and rejects unsupported syntax without echoing values. Python is optional deployment tooling, not a plugin runtime dependency.
