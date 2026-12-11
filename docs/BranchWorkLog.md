# Branch Work Log

This journal records which assignment was implemented on each branch and its actual
merge/deployment state. Add the newest assignment first.

## `feature/oversea-import-licence-method-filter`

- Implemented on 2026-12-11 from `main` at `4ba4a21`. The implementation commit
  is `54329ed`. The feature branch was published and fast-forward merged into
  `main`. Both remote branches were verified at release commit `78daf50`.
- Added the Method of Import dropdown to the Oversea Import Licence New,
  Pending, and Voucher reports. The dropdown uses the existing Oversea import
  methods lookup. All keeps the full result set. A selected method filters the
  grid, row count, existing totals, and Excel rows by the same ID.
- The frontend build, 1,909 frontend tests, and 150 backend tests passed. Three
  local browser checks with sample API responses verified the dropdown and
  the method ID in the grid and Excel requests. LocalDB verified filtered
  counts, totals, and streamed rows.
- Installed the updated `sp_NewReport_pagination`, `sp_PendingReport_pagination`,
  `sp_VoucherReport_pagination`, `sp_ImportLicenceListingCurrencyTotals`, and
  `sp_ImportLicenceVoucherCurrencyTotals` procedures in one transaction before
  deploying the app on 2026-12-11. All five unfiltered results matched the
  previous procedures for the rehearsal sample. Installed checks verified the
  selected method, exact counts, existing currency totals, and report scope.
- A Voucher rehearsal took 12.6 seconds once. Four filtered retries with and
  without exact counts took 886–1,027 ms. The installed filtered check took
  811 ms. These are SQL client timings on the sampled date range.
- Verified live backend `1.0.0+78daf50` and frontend
  `/assets/index-DkovbwHK.js` against the build. API health and the report site
  returned HTTP 200. Three browser checks against the published UI used
  sample API responses and verified the grid and Excel request filters.
- Release logs and SQL rollback copies are in
  `.deploy/oversea-import-method-release/`. Site backups are in
  `.deploy/pre-oversea-import-method-deploy-20261211-160437/`.

## `fix/border-import-licence-cancellation-numbers`

- Implemented on 2026-12-03 from `main` at `20fe330`. The fix is `6c19d26`.
  Published the fix branch and fast-forward merged it into `main`. Both remote
  branches were verified at release commit `49cb58d`.
- The grid and Excel use `oldLicenceNo` for Licence No and `licenceNo` for
  Cancellation No. The legacy RDLC and a read-only execution of the live
  stored procedure confirmed the field mapping for three February 2024 rows.
  The app uses the existing stored procedure.
- The frontend build, 1,896 Excel presentation tests, and 1,609 backend Excel
  contract tests passed. The backend run excluded the existing fixture coverage
  failure for the two missing Turndown report fixtures.
- Published the frontend on 2026-12-03. The live route and API health returned
  HTTP 200. The public bundle `/assets/index-DTIRI6Rw.js` matched the build.
  A browser check using a February sample row verified the numbers in the grid
  and the Excel request. Release logs and the previous index are in
  `.deploy/border-import-cancellation-release/`.

## `feature/licence-method-report-columns`

- Implemented on 2026-11-28 from `main` at `be410f3`. The implementation commit
  is `d9f345f`. Published the feature branch and fast-forward merged it to
  `main`. Both remote branches were verified at release commit `253cedc`.
- Added Method of Import or Method of Export after Licence Date on ten existing
  reports. The scope covers the four Licence New reports, the two Import Licence
  Pending reports, and the four standard Licence Voucher reports. The grid and
  Excel layouts share the column, and a missing lookup keeps the licence row.
- The frontend build and 24 focused frontend tests passed. The 1,705 selected
  backend tests passed, including SQL Server LocalDB checks for method values,
  missing lookups, border Individual Trading rows, and Excel column bindings.
  Broader checks still report existing legacy config assertions and missing
  Turndown Excel fixtures.
- Released on 2026-11-29. Installed `sp_NewReport_pagination.sql`,
  `sp_PendingReport_pagination.sql`, and `sp_VoucherReport_pagination.sql` in one
  transaction before publishing the app. Eighteen production-data samples
  matched the previous fields and row order during rehearsal. The installed
  procedures returned the new column through the application database account
  in all 18 checks, with values on licence samples and blanks on permit samples.
- Live backend `1.0.0+253cedc` and frontend `/assets/index-CwdHeSbG.js` matched
  the build and returned HTTP 200. Three browser checks used sample API
  responses and verified the method value and Excel request on Oversea Import
  New, Border Import Pending, and Border Export Voucher.
- The deployment wrapper stopped at an npm engine warning after the backend
  copy. The frontend was built and published separately using the installed
  dependencies. Procedure backups and release checks are in
  `.deploy/licence-method-release/`. Site backups are in
  `.deploy/pre-licence-method-deploy-20261129-004758/`.

## `fix/mpu-report-v4-performance`

- Base: `main` at `559db48`. Implementation commit: `db8aa97`. Verified locally
  and on production data through a connection-scoped temporary procedure. The fix
  branch was published and fast-forward merged into `main`. Both remote heads were
  verified at `f177244` before the authorized SQL deployment on 2026-11-25.
- The old first page paired full transaction histories and enriched up to 119,986
  matched rows for the 30-day sample. The new fast path pairs only the first sorted
  payment candidates. It still numbers the full history for each selected transaction
  and retries over the full range if the candidates cannot fill the page. Exact
  counts, exports, deeper pages and sorts that depend on voucher or derived fields
  use the full range. The change is limited to the V4 SP and its regression test.
- First-page SQL medians in production-data trials through 2026-11-24 were 455 to
  187 ms for a day, 5,479 to 160 ms for a week, 8,820 to 228 ms for 30 days, and
  24,635 to 258 ms for a year. A separate paired year comparison was 17,526 to
  254 ms. Timings include SQL client overhead, without the web/API response path.
  The full monthly count query still took 6.0–7.4 seconds on the candidate.
- An earlier attempt to narrow and rejoin payment history made the full monthly
  count run slower, so the final implementation keeps the original bulk joins.
  All 12 before/after production comparisons matched all 23 fields and ordering,
  including exact counts, complete samples of 494 and 1,582 rows, different sorts,
  MPU/Citizen Pay filters and deep offsets. All 13 focused LocalDB and access tests
  passed, including a sparse-prefix fallback with 100 unpaired payments.
- Operational logs: `.deploy/mpu-v4-performance/`. Backend test log:
  `artifacts/mpu-v4-performance-final-tests.log`.
- Production received a SQL-only update to `dbo.sp_MPUReport_V4_pagination`.
  The deployed definition matches tracked source. Application EXECUTE access
  and site/API health passed. The four checked related procedure hashes matched
  the preflight snapshot. The application did not need a restart or rebuild.
- All 12 live comparisons against the saved procedure matched all 23 fields and
  order. First-page SQL times were 176/340/510/576 ms for day/week/month/year.
  These are single paired SQL trials rather than authenticated browser timings.
  Rollback: `.deploy/pre-mpu-v4-performance-20261125-133957/rollback.sql`.
  Final logs: `release-deployment.log`, `release-verification.log`, and
  `release-parity.log` in the operational log directory above.

## `feature/mpu-report-v4`

- Assignment date: 2026-11-20. Base: `main` at `8a3bbb6`. Implementation commit:
  `108e41b`. Branch published first and fast-forward merged into `main`. Both
  remote heads were verified at `1c02b3c` before deployment. The user authorized
  publication, completed on 2026-11-25.
- Payment → **MPU Report V4** keeps the V3 filters, payment and voucher matching,
  amounts and totals. The grid and Excel add **Licence Application No** immediately
  after **Application No**. The new field resolves the matching Oversea or Border
  Import Licence by transaction ID and is blank when the lookup does not apply.
  The existing payment application number is returned independently.
- Installed `StoredProcedureMigrations/sp_MPUReport_V4_pagination.sql` and verified
  application EXECUTE access before publishing the app. V4 normally looks up licence
  numbers after selecting the page. Sorting by the new column needs the lookup before
  paging. Existing V3 and Application Number Report procedures are independent.
- LocalDB verified field-by-field V3 parity, repeat-voucher pairing, new-column sorting,
  counts, footer totals and streamed Excel. Twelve backend feature/access and 18
  frontend Payment/menu tests passed. The frontend build and a mocked Chrome grid and
  Excel request passed. Excel contracts had 1,609 passes and one existing failure for
  the two missing Turndown fixture index entries. Logs: `artifacts/mpu-v4-*.log`.
- Before and after installation, all 494 rows for 2025-11-15 23:00 through
  2025-11-16 23:00 matched V3 fields and order. Independent source lookups verified
  161 Oversea and 248 Border Import Licence numbers, including 343 recovered with
  blank payment numbers. Three production first-page parity checks took 47-63 ms
  for V4. The full V4 query took 200 ms. Sorting by the new field and look-ahead
  passed. The installed SP matches source and all 16 existing procedure hashes
  match preflight. Source records were untouched.
- Deployed backend `1.0.0+1c02b3c` and frontend `/assets/index-DnspAsrk.js`.
  Website and API health returned HTTP 200. Live release file hashes matched and
  both V4 report/Excel endpoints required login. A browser test used the published
  frontend with simulated Payment access and API responses and verified menu
  visibility, the grid and the Excel request. No production Excel job was queued.
- Rollback files are in `.deploy/pre-mpu-v4-deploy-20261125-091610/`. Release logs
  are in `.deploy/mpu-v4-release/`. Build passed with existing compiler and Node
  warnings. npm reported the same 44 dependency findings against the unchanged
  lockfile. Local README edits and project graph artifacts remain excluded.

## `feature/permit-pending-reports`

- Assignment date: 2026-11-17. Base: `main` at `b41d1a7`. Implementation commit:
  `7b6952e`; export-worker integration fix: `9377f5f`. Branch published first,
  fast-forward merged into `main`, and both remote heads verified at `9377f5f`.
  Production SP and site deployment completed on 2026-11-17 with the user's
  explicit authorization to implement and publish, including the SP.
- Added Import Permit, Export Permit, Border Import Permit and Border Export Permit
  Pending Reports under their existing family menus and access categories. Each
  copies the Import Licence Pending table columns/formatting, with date and the
  correct family-specific Import/Export Section lookup. Existing licence reports
  and their procedures are unchanged. No legacy Tradenet API/admin changes.
- Match existing Pending/Reject status rules and inclusive ApplicationDate bounds.
  One row per application, deterministic first-item HS Code/description/currency,
  and all-item Amount including repeated Id/different UniqueId records. Empty items
  remain visible with zero amount. Grid and streamed Excel use the same new SP.
- New additive `dbo.sp_PermitPendingReport_pagination` strictly maps four form types
  to known tables, parameterizes values and allowlists sorting. Ordinary searches
  page applications before item lookups/aggregation; exact counts run only when
  requested. Sorting item-derived columns calculates those values before paging.
  Dates/section predicates are sargable; existing indexes suffice. No new indexes
  or source data updates are required.
- Four config/menu checks and all four isolated Chrome browser flows passed;
  browser requests were mocked. TypeScript check passed. Backend focused SQL,
  controller, Excel streaming, access and performance checks passed (14 cases).
  A 20,000-unrelated-item plan check reads fewer than 100 item rows for a first page.
  Final worker integration checks reproduced null-context failures in four probes,
  then passed after removing the web-context dependency from Post. All 14 focused
  tests were rerun successfully, including exact-count probes without HttpContext.
- Combined backend/Excel/access run: 1,623 passed, one pre-existing failure for the
  two missing Turndown fixture-index entries. Full frontend run: 2,236 passed and
  ten failures; the same ten failing tests were reproduced using the original main
  config (old report expectations, Application Number numeric/payment lists, and
  existing fixture drift). Only four new Excel fixtures/index entries were kept.
  Local Node 18.17 cannot load Playwright's ESM config; the same checked-in tests
  ran through an ignored CommonJS transpilation/config with installed Chrome.
- Production-data rehearsal using connection-scoped temporary procedures matched
  every field, count, full-export row and fast first page for all four families
  over November, year and 2000-present ranges. November 1-17 source counts at
  preflight: 34/15/0/0; year: 154/26/6/0; historical: 186/44/14/1, in family order
  above. Border empty recent results are source data, not missing implementations.
- Day/week/month/year first-page trials (two per range/family) took 37-517 ms,
  with second trials 37-62 ms. Timings include SQL client overhead and compilation,
  not authenticated production browser timing. Wider first pages may be equally
  fast; counts, deep pages, item-derived sorting and full exports depend on volume.
- Installed only the new SP and verified application EXECUTE access. All 15 existing
  report procedure hashes remain unchanged, including licence pending and the
  optimized Application Number SP. The installed body matches tested source. All
  production field/count/export/fast-page comparisons passed again; live status
  changes reduced Export Permit counts to 14/25/43 in November/year/historical
  ranges, matching independent source queries at verification time. No source
  records were updated by this deployment. Post-install first-page trials across
  all four families and day/week/month/year ranges took 33-70 ms (32 executions).
- Published backend `1.0.0+9377f5f` and frontend `/assets/index-DPqy6MoO.js`.
  Binary and downloaded public bundle hashes match the build; website and API
  health return HTTP 200. All eight new report/Excel routes require login (HTTP 401),
  as do the checked existing licence pending and Application Number routes.
  Production appsettings and frontend web.config match backups. Authenticated
  production browser/queued Excel jobs were not executed; isolated browser,
  LocalDB worker/streaming and real production SQL checks cover those paths.
- Initial app publication was interrupted before frontend copy to fix the worker
  integration issue; corrected publication completed successfully. Final build
  passed with existing nullable, Node engine and frontend chunk warnings. npm
  reported the unchanged 44 dependency findings (six critical, 21 high, 13 moderate,
  four low, including development tools); no packages or lockfile changes were made.
- Backup: `.deploy/pre-permit-pending-deploy-20261117-171812/`. Operational checks:
  `.deploy/permit-pending-release/`; test logs: `artifacts/permit-pending-*.log`.
  Final logs: `deployment-final.log`, `site-verification.log`, `sql-verification.log`
  and `live-perf-*.log`. Rollback SQL drops only the new SP after reverting the app.
  Temporary Vite stopped. Deferred ICT work remains excluded.
  Unrelated README edits and graph artifacts remain excluded.

## `fix/application-number-report-performance`

- Assignment date: 2026-11-16. Base: `main` at `4921c92`. Implementation commit:
  `d74fa7f`. Branch published first, fast-forward merged into `main`, and both
  remote heads verified at `0513279`. Production procedure updated with explicit
  user approval on 2026-11-16; no site rebuild or application restart was needed.
- Root cause: date pages materialized all matching wide payment rows before paging.
  A November 1-16 trial built 54,386 rows and scanned both licence tables to return
  11 rows (10 visible plus look-ahead). Year searches took approximately 6.25 seconds.
- Normal date-sorted fast pages now bound each family with TOP/WITH TIES, preserve
  the original timestamp/Id/FormType ordering, page narrow keys, and retrieve full
  payment fields only for the selected rows. Existing indexes suffice. Exact-count,
  unpaged Excel and other-sort paths retain their existing implementation and cost.
  No frontend, backend API, index or source table changes are required.
- Repeated read-only first-page trials against the same November 16 end date:

  | Range | Original median | Candidate median |
  | --- | ---: | ---: |
  | Day | 147 ms | 78 ms |
  | Week | 904 ms | 78 ms |
  | Month (31 days) | 1,661 ms | 130 ms |
  | Year | 6,251 ms | 68 ms |

  Original medians use two trials, candidates three. These are SQL client timings,
  not authenticated browser/API timings or latency guarantees. Wider first pages
  can be equally fast because execution stops when enough matches are found;
  full counts, deep paging and exports still depend on matching data volume.
- Seven focused backend tests passed. Two new LocalDB plan checks first failed
  with 50,018 payment rows read, then passed with fewer than 1,000 on a 25,000-row
  fixture, for both date directions. They also verify timestamp ties across family
  boundaries, the look-ahead row and adjacent pages without skipped/duplicated rows.
- All 21 old/new production-data comparisons matched every one of the 23 result
  fields: both directions, all three family filters, historical exports/counts
  (343/131/212), day/week/month/year pages, page 50 and empty results. Temporary
  procedures exist only for the verification connection and are not deployed.
- Rejected experiments: removing materialization alone (~1.2 s), narrow keys alone
  (~0.94 s), suppressing columnstore (~4.0 s), and forcing an existing seek (~1.6 s).
  Only bounding candidates with timestamp ties achieved the retained improvement;
  no index hints or new indexes were kept.
- Post-deployment application-account first-page trials passed for day/week/month/year
  ranges (three trials each; medians 145/76/65/73 ms, individual trials 58-165 ms).
  All 21 comparisons against the saved previous procedure passed again. Historical
  counts remain 343/131/212; application EXECUTE access and paging passed. All 13
  other report procedure definition hashes remain unchanged. Deployed procedure
  body matches the tested Git source after normalizing SQL Server's CREATE header;
  installed definition SHA256: `FB466EC1A3641AC903A9C5C6B3BB46217C61597075B34670C434CACFDC237750`.
  Website and API health return HTTP 200; a transient DNS lookup failure cleared
  on retry. Authenticated production browser timing was not measured.
- Rollback and pre-update hashes are preserved under
  `.deploy/pre-application-number-performance-20261116-212617/`. Operational checks are in
  `.deploy/application-release/performance-*.log`; tests in
  `artifacts/application-number-performance-{red,green}.log`. No indexes, source
  records or application binaries changed. Unrelated README edits and graph artifacts
  remain excluded.

## `feature/application-number-report`

- Assignment date: 2026-11-16. Base: `main` at `811fe7c`. Implementation commit:
  `a9aa10e`. Feature branch published first, fast-forward merged into `main`,
  and both remote heads verified at release `666b4b8`. Production SQL and site
  deployment completed with user approval on 2026-11-16.
- New Payment menu entry: **Application Number Report**. Includes successful MPU
  payments (`ResponseCode='00'`, `Status='AP'`) whose stored ApplicationNo is
  empty or NULL, joined by TransactionId to ImportLicence or BorderImportLicence.
  Application No comes from the licence; MPU Application No remains a separate
  column. Filters select exact inclusive From/To Date & Time and All/Oversea/Border.
  Table and queued Excel share the same rows and sorting. No source data updates.
- Uses existing Payment category access, including Account User permissions;
  an Import Licence-only report user does not gain access. Existing MPU reports
  and their procedures are unchanged. Monetary strings remain as stored, matching
  the reference spreadsheet; the payment authentication hash is not exposed.
- New additive SP: `StoredProcedureMigrations/sp_ApplicationNumberReport_pagination.sql`.
  Sorting is allowlisted, values parameterized, paging stable, and fast pages
  fetch one look-ahead row. Installed and verified application EXECUTE access
  before deploying the new frontend/backend.
- Verified the complete user-provided `updated.xlsx`: Border has 212 source rows
  (205 empty cells, seven literal `NULL` markers), Oversea 131 (119 empty cells,
  twelve literal `NULL` markers). The initial rehearsal mistakenly treated these
  19 SQL-export markers as populated numbers and returned 324. Publishing preflight
  identified the mistake: all 343 records have missing numbers when SQL NULLs
  are included, as required. Corrected the private rehearsal's NULL-marker mapping;
  the existing application SQL already handled SQL NULL correctly and was unchanged.
  LocalDB replay now returns All 343, Oversea 131, Border 212, matching independent
  production source queries. Numeric spreadsheet response codes were restored to
  the mail's '00' for replay. Private workbook/replay data are not committed;
  the original workbook was not modified and temporary databases were dropped.
- Five backend feature checks passed: missing/NULL and filled numbers, failed
  payments, repeated payments, exact timestamp boundaries, family filtering,
  pagination, streamed export, invalid requests, access and unchanged source data.
  All 1,864 frontend checks and the mocked Chrome account-user report/Excel case
  passed. Frontend build passed with the existing chunk-size warning; Vite stopped.
  Backend Excel/access contracts: 1,585 passed, one existing coverage failure for
  missing Import/Border Import Turndown fixture-index entries. Only the new report
  fixture and its index entry were added. Logs: `artifacts/application-number-*.log`.
- Installed only `dbo.sp_ApplicationNumberReport_pagination`; hashes of 13 existing
  report procedures are unchanged. Production execution through the application
  account returned All 343 (19 SQL NULLs), Oversea 131 (12 SQL NULLs) and Border
  212 (seven SQL NULLs) for 2025-11-15 23:00:00 through 2025-11-16 23:00:00.
  Recovered numbers, missing MPU numbers, successful payment conditions, source
  joins and paging matched independent source queries. Query times: 78-256 ms.
  No source table data was changed.
- Rollback backup: `.deploy/pre-application-number-deploy-20261116-204544/`,
  including the new-procedure rollback SQL. Deployed backend `1.0.0+666b4b8`,
  public frontend bundle `/assets/index-BeZ_RybF.js`. Binary and public bundle
  hashes match the build; website and API health return HTTP 200. New report and
  Excel routes require login (HTTP 401), as do the checked existing MPU and voucher
  detail routes. Production appsettings and frontend web.config match backups.
  Authenticated production browser/Excel jobs were not executed; mocked Chrome
  coverage and real production SQL checks verify those separate paths.
- Deployment builds passed with existing backend nullable, Node engine and large
  frontend chunk warnings. Dependency audit for the unchanged lockfile completed:
  44 existing findings (six critical, 21 high, 13 moderate, four low), including
  development tools; runtime relevance remains to be assessed separately. No
  dependencies were added or changed. Log: `artifacts/application-release-audit.json`.
- Operational logs: `.deploy/application-release/{preflight,backup,sql-install,
  sql-verification,deployment,site-verification}.log`. No legacy Tradenet API/admin
  changes. Deferred ICT work remains excluded. Unrelated README edits and graph
  artifacts remain uncommitted.

## `feature/all-voucher-detail-reports`

- Assignment date: 2026-11-11. Base: `main` at `856694c`. Implementation commit:
  `1798e53`. Branch published first, fast-forward merged into `main`, and both
  remote heads verified at release `af94a1f`. Production SQL and application
  deployment completed with user approval on 2026-11-11.
- Scope: add Voucher Detail companions for Import Permit, Export Licence,
  Export Permit, Border Import Licence, Border Import Permit, Border Export
  Licence and Border Export Permit. Together with the already-live Oversea
  Import Licence companion, all eight licence/permit families have a detail page.
- Each new page inherits its own voucher report's filters, complete columns,
  formatting, Apply Type headers, sorting, row numbering and footer placement.
  Add Account Title Description and replace voucher totals with one fee row per
  AccountTransactionDetail. Account transaction IDs keep each fee attached to
  its own voucher; full filtered fee totals and stable paging include duplicate
  fee amounts without multiplying fees by the number of goods items.
- One new additive procedure: `StoredProcedureMigrations/sp_VoucherDetailReport_pagination.sql`.
  It allowlists the seven report identities and sorting columns, parameterizes
  search values, and preserves each original branch's date bounds, Apply Type
  defaults, company/section/payment/Sakhan filters, goods values and currency
  selection. Border Import/Export Licence retain Individual Trading support.
  Existing voucher procedures and the live Import Licence detail implementation
  were not modified. No Tradenet legacy API/admin changes were required.
- Verification: all 72 focused backend behavior checks passed, including direct
  comparisons to the original voucher SP for every other field, fee paging and
  totals, streamed exports, Individual Trading, missing goods, date boundaries,
  request defaults and injection checks, using disposable LocalDB databases.
  Combined backend/Excel checks: 1,645 passed and one pre-existing failure for
  the two missing Turndown fixture-index entries. Forty new Excel fixtures cover
  all seven pages and their Apply Type variants; unrelated fixtures were restored.
- All 1,864 frontend checks and seven mocked Chrome browser cases passed.
  Production frontend build passed with the existing chunk-size warning.
  Temporary Vite server stopped. Logs: `artifacts/all-voucher-details-{ui,
  final-ui,verified-backend,browser,build}.log`.
- Installed only the new shared SP; application EXECUTE access verified. Hashes
  of ten original report procedures, including the live Import Licence detail
  SP, are unchanged. Production samples for all seven families match the original
  voucher fields and source fee descriptions/amounts, complete totals and paging.
  Border Import Permit used a historical source sample because none existed in
  November. No source table data was changed.
- All-company November 1-11 New queries passed: Import Permit 14 fees, Export
  Licence 3,515, Export Permit 26, Border Import Licence 421, Border Import Permit
  0, Border Export Licence 85 and Border Export Permit 0. Empty results reflect
  the corresponding source population. First-page timings ranged from 66 ms to
  6.6 seconds, within the normal command timeout.
- Rollback backup: `.deploy/pre-all-voucher-details-deploy-20261111-191022/`.
  Deployed backend `1.0.0+af94a1f`, public bundle `/assets/index-BCx0Ysn4.js`.
  Binary and public bundle hashes match the build; website and API health return
  HTTP 200. All seven new report/Excel routes require login (HTTP 401), and the
  existing Import Licence detail and voucher routes remain protected. Production
  appsettings and frontend web.config hashes match backups. Production browser
  authentication/Excel execution was not performed; mocked browser tests and real
  SQL checks through the application account cover those separate paths.
- Dependency audit completed for the unchanged lockfile: 44 findings (6 critical,
  21 high, 13 moderate, 4 low), including development tools. No dependencies were
  added or updated. The separate production-only audit request was refused by
  the registry (`ECONNREFUSED`); runtime relevance of the findings remains to be
  assessed separately. Logs: `artifacts/all-voucher-release-audit*` and
  `artifacts/all-voucher-release-production-audit*`.
- Operational logs: `.deploy/all-voucher-release/{preflight,backup,sql-install,
  sql-verification,defaults-verification,deployment,site-verification}.log`.
  Deferred ICT work stays excluded. Unrelated README edits and graph artifacts
  remain uncommitted.

## `feature/import-licence-voucher-details`

- Assignment date: 2026-11-10. Base: `main` at `4ed1f4c`. Implementation commit:
  `a299647`; exact-parity follow-up: `1fc779a`. Branch published first, then
  fast-forward merged into `main`; both remote heads verified at `1f8b4ad`.
  SQL and application release deployed with user approval on 2026-11-10.
- Request: add a separate Import Licence Voucher Detail Report using
  `AccountTitle.Description` and one row per `AccountTransactionDetail.Amount`,
  joined through the detail's own account transaction. Preserve the existing
  voucher report, its filters, Apply Type headers, and other columns.
- New menu/page and API: `ImportLicenceVoucherDetailReport`, under Import Licence.
  Existing Import Licence category permissions apply. Amount totals sum fee rows
  over the complete filtered set; licence value/currency footers retain the
  original voucher-level calculation without multiplying by fee count.
- New additive procedure: `sp_ImportLicenceVoucherDetailReport_pagination` in
  `StoredProcedureMigrations/sp_ImportLicenceVoucherDetailReport_pagination.sql`.
  Paid/approved Import Licence eligibility remains. Payment date bounds match the
  original voucher procedure. Sorting is allowlisted and paging uses stable detail
  keys. Existing voucher/account-summary procedures and table data are unchanged.
- Verification: 32 focused backend checks passed, including real SQL execution
  against disposable LocalDB databases, pagination, equal fee amounts, filters,
  account-summary fee reconciliation, controller totals, streamed Excel rows,
  and access rules. All 1,574 frontend presentation checks and one Chrome browser
  case passed (mocked API, separate fee rows and Excel request). Frontend production
  build passed with the existing chunk-size warning. Temporary Vite server stopped.
- Excel contracts: 1,333 passed; the existing fixture-coverage check still fails
  because Import/Border Import Turndown fixtures are absent from the baseline
  index. Six new detail-report presentation fixtures cover the default and all
  five Apply Types. No unrelated fixtures were changed.
- Exact-parity follow-up: retained the original Amount number format and precise
  PaymentDate <= ToDate rule, including the original currency-footer date bounds.
  Strengthened assertions to compare every original column configuration, filter,
  heading, sorting default, row-number setting, and currency-footer placement.
  The only column changes are Account Title Description and the Amount heading;
  fee values and row counts come from transaction details. All 12 detail/backend
  tests, 1,574 frontend checks, TypeScript checking, and the mocked Chrome test
  passed after this adjustment. Logs: `artifacts/voucher-details-parity-*.log`.
- Production SQL: installed only `sp_ImportLicenceVoucherDetailReport_pagination`;
  application EXECUTE access verified. Hashes of nine original voucher, account
  summary, Turndown, currency-footer and export-report procedures are unchanged.
  No source table data was changed. A November sample voucher returns two fees
  totalling 125,000, matching its source details and voucher total. The all-company
  November 1-10 New report returns 2,450 fee rows totalling 125,390,000, independently
  reconciled to source; its first-page query took approximately 2.5 seconds.
- Site backups and rollback SQL: `.deploy/pre-voucher-details-deploy-20261110-174745/`.
  Deployed backend version `1.0.0+1f8b4ad`; public frontend bundle
  `/assets/index-BJICfGSu.js`. Binary and public asset hashes match the build,
  API health and website return HTTP 200, and the new report/Excel routes return
  HTTP 401 without login. Production appsettings and frontend web.config hashes
  match the backups. Authenticated production browser/Excel execution was not
  performed; browser behavior was tested with mocked responses and real SQL was
  verified using the application account. Deferred ICT work remains excluded.
- Release dependency audit was attempted but the npm registry audit endpoint
  refused the connection (`ECONNREFUSED`); no dependency changes were introduced.
  Build retained the existing nullable/Node engine/chunk-size warnings.
  Operational logs: `.deploy/voucher-release/{preflight,backup,sql-install,
  sql-verification,unfiltered-verification,deployment,site-verification}.log`.
- Logs: `artifacts/voucher-details-{final-backend,frontend,browser,build,
  excel-contracts,coverage}.log`. Unrelated README edits and graph artifacts remain
  outside the commits.

## `feature/export-licence-item-columns`

- Assignment date: 2026-11-09. Base: `main` at `d6963fc`. Implementation:
  `0f97ffd`. Branch published, fast-forward merged into `main`, and both remote
  heads verified at release `e3fe76b`. Deployed to production with user approval
  on 2026-11-09. Deferred ICT work remains on its own branch and is excluded.
- Request: the November 6 forwarded email and `Export Reports.pdf` add HS Code,
  Description, and QTY after Company Address, before Currency, to Export Licence
  Cancellation, Amendment, and Actual Amendment reports. Table and Excel column
  order match. Existing right-hand HS Code columns were retained as in the sample.
- Reused the existing item HS Code and added item Description / decimal Quantity
  to the SQL/API/export pipeline. Existing first-item selection and one row per
  licence remain; missing items yield NULL details. Filters, counts, currency
  values, and totals were preserved. Shared procedure branches for other families
  return NULL details, omitted from their JSON, without adding UI columns.
- Both table and Excel use the same projection. The three controllers now use
  Excel format version 3 to prevent reuse of old cached workbooks.
- Verification: six backend and three frontend regressions reproduced before
  implementation. All 32 focused backend tests passed, including multi-item,
  missing-item, streamed-export, shared Import Permit compatibility, date-window,
  and cache checks, using disposable LocalDB databases. All three Playwright
  browser cases passed with mocked responses; production frontend build passed
  with the existing chunk-size warning. Temporary Vite server was stopped.
- The broader frontend run passed 24 checks and retained three failures also
  reproduced against original `main`: old subtitle wording, voucher payment
  lookup, and New report Licence Date expectations. The Excel contract run passed
  1,313 checks; its one existing coverage failure is missing Import/Border Import
  Turndown fixture-index entries, also absent on `main`. Only the three requested
  Excel fixtures and their index entries were changed.
- Logs: `artifacts/export-item-columns-{red,green,ui-red,ui-green,baseline,build,
  browser,excel-contracts,fixture-coverage}.log`.
- Rollout: apply `StoredProcedureMigrations/sp_AmendReport_pagination.sql`,
  `sp_ActualAmendReport_pagination.sql`, and `sp_CancelReport_pagination.sql`
  before deploying the backend/frontend. Original non-pagination procedures and
  source data are unchanged. All three pagination procedures were updated in one
  transaction on shared `TradeNetDB` on 2026-11-09 before the app deployment;
  application EXECUTE permissions were verified. Their pre-change definitions
  are in the site backup's `rollback-procedures.sql`.
  The existing deployed Turndown correction was preserved by merging
  `fix/import-turndown-valid-remarks` in `a788554`; the ICT feature is excluded.
- Release preparation on 2026-11-09: all 56 combined backend regression checks
  and six focused frontend checks passed after that preservation merge. Preflight
  confirmed the three live procedure definitions match pre-feature `main`.
  Site rollback backup: `.deploy/pre-export-items-deploy-20261109-171234/`.
- Deployment used `deploy.ps1 -NoGit` from the reviewed merged main revision.
  Live API.dll reports `1.0.0+e3fe76b` and matches the built binary. Health and
  public frontend return HTTP 200; `/assets/index-D2vqxCXD.js` matches the build
  and contains all three item-column blocks and the preserved Turndown rule.
  Backend appsettings.json and frontend web.config hashes match the backups.
- Live application-login SQL checks preserved every existing field/count in
  25 sampled October rows (5 Amendment, 10 Actual Amendment, 10 Cancellation).
  New Description/QTY pairs matched source items. Shared Import Permit result
  compatibility and procedure EXECUTE permissions were checked. All three export
  report routes return HTTP 401 without login. No authenticated production
  browser session was used; UI verification was local with mocked responses.
- Turndown preservation checks returned 2,602 oversea and 831 border October rows
  with no missing remarks; Pending/Reject samples matched their history counts,
  latest dates and remarks. Existing dependency engine/audit and bundle-size
  warnings remain; dependency files were unchanged by deployment.
- Operational logs: `.deploy/export-items-release/deployment-20261109.log`,
  `sql-verification.log`, `site-verification.log`, and `turndown-preservation.log`.
- The pre-existing Frontend README changes and generated graph were preserved.

## `fix/import-turndown-valid-remarks`

- Assignment date: 2026-10-31.
- Base branch: `main`; base commit: `d6963fc`.
- Fix commit: `708887f`.
- Status: Scope correction deployed to production with user approval on
  2026-11-01 from `173a727` (backend version `1.0.0+173a727`), replacing the
  restrictive `70dae93` deployment of 2026-10-31. The deployed correction was
  subsequently integrated into `main` with the export-item release `e3fe76b` on
  2026-11-09; its original branch reference is retained locally.

### Scope and verification

- Scope correction requested on 2026-10-31 after the deployed current-status
  restriction reduced the October border report to three rows: removed the
  `Status = 'Reject'` restriction from date qualification, main rows, and history.
  Retained NULL/blank/whitespace and `Re Open` remark exclusion consistently.
  Recorded history remains eligible after the application's status changes.
  Both Excel format versions are now 3 to prevent reuse of restrictive exports.
  Correction committed as `173a727` and deployed on 2026-11-01. Updated only the
  two procedures and backend cache versions; frontend unchanged.
- Correction verification: six regression failures reproduced before changing
  SQL/cache versions; all 24 focused backend tests passed afterward. A read-only
  execution of the corrected SQL body against October 1-31 production border
  data returned 906 rows with zero missing remarks, without altering procedures.
  Logs: `artifacts/turndown-status-scope-red.log` and
  `artifacts/turndown-status-scope-green.log`. No frontend changes were needed.
- Correction rollout: both SQL definitions updated in one transaction before
  running `deploy.ps1 -NoGit -NoFrontend`. Source data, Apply Types, and SQL
  permissions were unchanged. Backup:
  `.deploy/pre-turndown-scope-deploy-20261101-112737/`, including site files and
  `rollback-procedures.sql` (uploaded images excluded).
- Live correction verification passed with the application SQL login: October
  reports returned 2,949 oversea and 906 border rows with zero missing remarks.
  Pending and Reject samples in both families matched history counts and latest
  dates/remarks. Both procedure EXECUTE permissions remain present.
- API health and public site returned HTTP 200; API.dll matches the release;
  backend settings and frontend web.config match the backup. The unchanged public
  bundle matches the existing built asset. Both report routes return HTTP 401
  without login; authenticated production browser testing was not performed.
  Logs: `.deploy/turndown-scope-deployment-20261101.log` and
  `.deploy/turndown-scope-live-{sql,site}-verification.log`.
- The following notes describe the earlier deployed revision, before that
  local scope correction.

- Corrected both Import Licence Turndown reports to include only applications
  currently at `Status = 'Reject'`. NULL, empty, whitespace-only, and identifiable
  `Re Open` remarks are excluded before date qualification, latest-event
  selection, counts, history details, and Excel generation. Whitespace checks
  cover spaces, tabs, line breaks, and non-breaking spaces.
- The custom Turndown reports have no matching legacy RDLC/view. Report columns,
  filter controls, and Apply Type lookup values were preserved. Legacy API code
  confirms rejection sets `Reject` and writes a history remark; later checking
  can clear history remarks.
- Replaced the stale missing-remark explanation with the valid-event counting
  rule. Existing wrapping, Show more/Show less, and inline expansion remain.
- Bumped both report controllers' Excel format versions to 2 so cached exports
  generated under the old eligibility rules cannot be reused after rollout.
- Regression run reproduced 11 failures before the fix. All 24 focused backend
  SQL, validation, cache-version, and export-contract tests passed afterward.
  Tests use disposable LocalDB databases. Both updated browser tests and the
  frontend production build passed (existing bundle-size warning only).
- Read-only production-data inspection for 2026-10-01 through 2026-10-02 found
  historical events on 311 now-approved oversea applications and 40 now-approved
  border applications, confirming the senior's concern. Running the corrected
  procedure body without installing it returned 12 oversea applications and
  zero border applications for that range, with no missing remarks or
  non-rejected rows (~1.8s / ~0.6s). These counts reflect current statuses at the
  time of inspection, not historical status snapshots.

### Rollout notes

- Update `dbo.sp_ImportLicenceTurndownReport_pagination` and
  `dbo.sp_ImportLicenceTurndownHistory` from
  `StoredProcedureMigrations/sp_ImportLicenceTurndownReport.sql` before deploying
  the backend/frontend. The Apply Type procedure is unchanged. Running
  `deploy.bat` alone does not install these SQL changes.
- Updated both procedures in one transaction on production `TradeNetDB` using
  Windows authentication, then deployed the exact reviewed branch with
  `deploy.ps1 -NoGit`. The Apply Type procedure, source records, and permissions
  were not changed. Application-login EXECUTE permissions were verified.
- Rollback backup: `.deploy/pre-valid-remarks-deploy-20261031-115039/` contains
  the previous backend/frontend and `rollback-procedures.sql`. Uploaded images
  were excluded from the site backup. Live backend settings and frontend
  `web.config` hashes match their pre-deployment backups.
- Live checks passed: API health and public frontend HTTP 200; deployed API.dll,
  public frontend bundle `/assets/index-DUtLZXjn.js`, and share files match the
  built outputs. Both report routes return HTTP 401 without authentication.
  Authenticated production browser testing was not performed.
- Installed procedures executed successfully with the application SQL login.
  October 1-2 returned 12 oversea and zero border rows, all currently rejected
  with valid remarks. Positive samples from both families matched their history
  counts, latest dates, and remarks; approved-application histories were excluded.
- Deployment log: `.deploy/valid-remarks-deployment-20261031.log`; live SQL and
  site verification logs use the `valid-remarks-live-*-verification.log` names.
  Build completed with existing Node engine, dependency audit, and bundle-size
  warnings. No dependency changes were made.
- Historical cleared remarks cannot be recovered; counts now represent the
  remaining valid, recorded turndown events.
- The temporary browser-test server was stopped after verification. Existing
  unrelated README changes and generated graph artifacts remain uncommitted.

## `feature/import-licence-turndown-reports`

- Assignment date: 2026-10-29
- Base branch: `main`; base commit: `af518fa`.
- Backend/SQL commit: `eaa34ad`; frontend commit: `6096006`.
- Inline-history follow-up commit: `2969341`.
- Three-line remark preview follow-up commit: `b254124`.
- Main-table Turn Down Remark preview follow-up commit: `9628c62`.
- Status: Implemented and committed locally. The three new procedures were deployed
  to the configured `TradeNetDB` on 2026-10-29 with user approval. Local backend
  and frontend were stopped at the user's request; ports 8001 and 5173 were
  verified closed. Feature branch pushed and fast-forward merged into `main` at
  `b2ef610` on 2026-10-29. Both remote branch heads were verified at that commit
  after pushing `main`. Site commit `32d52c2` was subsequently deployed and
  verified on 2026-10-30 using `deploy.ps1 -NoGit`, with explicit user approval.
- Publication note: GitHub redirected the existing `origin` URL from
  `SakBran/tradenet-admin-report` to `Shwe-Digits/tradenet-admin-report` and accepted
  both pushes. The configured remote URL was preserved.

### Scope and verification

- Added Import Licence and Border Import Licence Turndown reports, with turndown
  date range, Import Section, Company Registration No, Company Name, and database
  Apply Type filters. Existing family access permissions cover both routes.
- Applications qualify when a history event falls within the selected dates.
  The displayed latest event and clickable count use complete history, including
  events outside that range. Clicking the count expands dated remarks beneath
  the selected row; clicking again collapses them. Retry and loading states are
  shown inline. Identifiable `Re Open` events are excluded throughout.
- Added three procedures in
  `StoredProcedureMigrations/sp_ImportLicenceTurndownReport.sql`: paginated report,
  application history, and Apply Type options. Grid and queued Excel use the same
  procedure and filters, with database sorting, searching, and paging.
- Focused backend checks passed: 7 new SQL/validation tests and 18 existing Excel
  registration, row-type, layout, and access tests. SQL tests used disposable
  LocalDB databases, without altering the configured application database.
- Focused frontend checks passed: 1,547 tests covering menu access and Excel
  presentation. Frontend production build passed with the existing bundle-size
  warning.
- Both Playwright browser tests passed against mocked API responses, covering
  database-provided Apply Types, history errors/retry, full history, missing
  remarks, and Excel submission. Used temporary Node 22.17.0 and installed Chrome
  (`E2E_BROWSER_CHANNEL=chrome`); system Node 18.17.1 cannot load Playwright's ESM
  configuration.
- Inline-history follow-up: replaced the modal with an expanded table row on
  both reports. The two updated browser tests passed, checking row adjacency,
  absence of a dialog, loading failure/retry, history contents, collapse, and
  Excel submission. Eight focused shared-table/presentation tests, TypeScript
  checking, and the frontend production build also passed. No backend or
  database change was needed for this follow-up.
- Long-remark follow-up: history remarks wrap and show at most three lines, with
  inline `Show more` / `Show less` controls only when text overflows. The original
  API and Excel text is unchanged. Both updated browser tests passed, measuring
  the collapsed height and checking expansion, full text, collapse, and missing
  remarks on both report families. The frontend production build also passed
  with the existing bundle-size warning.
- Main-table remark follow-up: applied the same three-line preview to the
  `Turn Down Remark` column, using one shared renderer for main and history
  remarks. Both browser tests passed with long main-row messages, verifying
  preview height, full-text expansion, collapse, and the existing history flow.
  API, stored procedures, and Excel text were unchanged. The frontend production
  build passed with the existing bundle-size warning.
- Executed the report procedure body read-only against the configured database
  for 2026-10-28: 402 oversea applications (~1.9 seconds) and 10 border applications
  (~0.5 seconds). Each first-page result had the expected 19 API fields. This
  check used temporary tables and did not deploy procedures or change source data.

### Deployment and data notes

- Site deployment on 2026-10-30: stopped local servers and verified ports 5173
  and 8001 closed, confirmed `main` matched `origin/main`, then deployed commit
  `32d52c2` to `M:\T20-ADMIN-REPORT-BACKEND` and
  `M:\T20-ADMIN-REPORT-FRONTEND` using `deploy.ps1 -NoGit`.
- Rollback backup: `.deploy/pre-turndown-deploy-20261030-101023`, with separate
  backend and frontend folders. Backend backup excludes user-uploaded images.
  Deployment transcript: `.deploy/turndown-deployment-20261030.log`.
- Backend Release build and publish passed (existing compiler warnings, zero
  errors). Backend and frontend copy operations returned Robocopy code 3
  (success). The script restored the backend online and reported
  `DEPLOY OK - health check returned 200.` No app-pool fallback was required.
- Verified live backend `API.dll` SHA-256 matches the publish output and reports
  product version `1.0.0+32d52c2`. Existing `appsettings.json` SHA-256 remained
  unchanged; `app_offline.htm` was absent after deployment. All three procedures
  remained installed and executable by the live application database login.
- Verified `https://reportapi.myanmartradenet.com/health` and
  `https://report.myanmartradenet.com/` returned HTTP 200. Both new report POST
  endpoints returned HTTP 401 without credentials, confirming protected routes.
  No authenticated production session was used for these endpoint checks.
- Public frontend index references `/assets/index-BI4BVRGT.js`. Both deployed
  frontend files and the publicly downloaded bundle match the local production
  build by SHA-256. Bundle contains both report routes, remark previews, and the
  production API URL. Local servers remain stopped.
- Frontend dependency installation left the package lock unchanged. It reported
  existing Node engine warnings and 44 dependency audit findings (4 low,
  13 moderate, 21 high, 6 critical). These findings were not triaged or fixed in
  this deployment. Frontend production build passed with its existing large
  bundle warning; no dependencies were changed as part of the assignment.
- The three new procedures from the SQL file were deployed on 2026-10-29 using
  Windows Authentication after explicit user approval. The application SQL login
  lacked `CREATE PROCEDURE`, and that initial transaction rolled back without
  changes. Windows Authentication had the required permissions. Deployment used
  `CREATE PROCEDURE` after verifying all three names were absent, preventing
  replacement of existing procedures. No existing tables, data, or procedures
  were changed, and no extra permissions needed to be granted.
- Executed all three installed procedures through the application's SQL login.
  For 2026-10-28, oversea returned 402 applications (~633 ms) and border returned
  10 (~304 ms). Sample report counts matched the full-history results: 2 oversea
  events and 4 border events. Both Apply Type lookups returned all five stored
  types. The application login has EXECUTE permission on all three procedures.
- Local frontend: `http://localhost:5173`; local API:
  `http://localhost:8001` (health checks returned HTTP 200). Runtime-only settings
  use the separate LocalDB database `TradeNet_Report_LocalTest_20261029_Turndown`
  for login tokens, test exports, and activity logs; report queries use the
  configured shared `TradeNetDB`. No site deployment was performed during that
  local-testing setup; the later site deployment is recorded above.
- Legacy code clears history remarks after checking. Missing remarks display as
  `Remark unavailable`; original text cannot be recovered from these rows.
  Cleared reopen remarks also prevent exact historical event classification, so
  old counts can include reopen events that are no longer identifiable.
- Existing unrelated `Frontend/README.md` changes were preserved and excluded
  from assignment commits. Local `.project-graph` artifacts remain untracked.

## `feature/report-user-oga-recommendation`

- Assignment date: 2026-10-19
- Base branch: `main`; base commit: `0036894`
- Feature commit: `32ab430` (`feat: allow report users to open OGA recommendation reports`)
- Status: Fast-forward merged into `main` without conflicts on 2026-10-19.
  `main` was pushed to `origin/main`, and site commit `5269bd5` was deployed
  via `deploy.ps1 -NoGit` on 2026-10-19.

### Scope and verification

- Active users with the `Report` user type now receive the existing
  `report-oga-recommendation` category without a `UserDetail` assignment.
  This opens both OGA Recommendation report pages, their APIs, and their Excel
  exports. Other user types keep their existing access rules.
- Limited the backend category mapping to `OGARecommendationReport` and
  `OGARecommendationHistoryReport`, so future similarly named controllers do
  not receive this grant automatically.
- This grants access to OGA report data, not only the menu. The list defaults
  to all OGA departments; the history report accepts a reference number.
  No database migration, stored procedure, user record, or production config
  was changed.
- The new backend access tests failed before the change and passed afterward.
  Focused backend tests: 9 passed. Frontend menu tests: 15 passed. Backend
  Release and frontend production builds passed; the frontend build retained
  its existing large-chunk warning. No authenticated login was tested.
- Deployed backend DLL, frontend index, and active bundle hashes match the
  build. Backend version is `1.0.0+5269bd5`. Public API health and frontend
  returned HTTP 200; unauthenticated permissions returned HTTP 401. The old
  all-report grant setting is absent and `app_offline.htm` is absent.
- Previous site files are backed up under
  `.deploy/pre-deploy-20261019-report-user-oga`, excluding environment config.
  The dependency audit reported 67 pre-existing advisories (5 critical,
  44 high); no dependencies changed. Node engine warnings remain.
- A signed-in Report-user menu/API/Excel walkthrough remains outstanding.

## `revert/report-user-all-reports-grant`

- Assignment date: 2026-10-13
- Base branch: `main`; base commit: `a365c7d`
- Revert commit: `ff8b7dd` (`revert: remove report-wide user grant`)
- Status: Fast-forward merged into `main` without conflicts, pushed to
  `origin/main`, and deployed from commit `ff8b7dd` on 2026-10-13.

### Scope and verification

- Reverted the report-wide permission for configured Report users. The report
  policy, API permissions response, sidebar menu, and related tests now match
  their pre-grant code. Other role-scoped report access remains in place.
- Removed `ReportAccess.ViewAllReportUserIds` from the production backend config;
  the only configured value had been database user ID `1503`. No database role,
  migration, stored procedure, or user record was changed.
- Focused backend tests: 7 passed. Frontend menu tests: 14 passed. Backend and
  frontend production builds passed. The frontend install reported Node engine
  compatibility warnings; dependencies were not changed by this revert.
- Deployed backend DLL, frontend index, and active bundle hashes match the
  build. The active bundle has no `canViewAllReports` flag, the server config
  has no grant setting, and `app_offline.htm` is absent. Public API health and
  frontend returned HTTP 200; unauthenticated permissions returned HTTP 401.
  No authenticated production-account menu walkthrough was performed.
- Previous site code is backed up in
  `.deploy/pre-deploy-20261013-report-grant-revert` (environment config excluded).
  Previous production config is backed up outside the repository under the
  operator's local profile.

## `feature/report-user-all-reports-grant`

- Assignment date: 2026-10-09
- Base branch: `main`
- Base commit: `fcfcc83`
- Feature commit: `c4bd9bf` (`feat: grant configured report users view-all report access`)
- Status: Fast-forward merged into local `main` on 2026-10-09 with no conflicts.
  Pushed to `origin/main` and deployed site commit `3e968f5` on 2026-10-09.
  Subsequently reverted, removed from production config, and redeployed on
  2026-10-13 by `revert/report-user-all-reports-grant` (`ff8b7dd`).

### Scope and verification

- Verified `knyeinthu_Rpt` has TradeNet `dbo.Users.Id = 1503` (the Users-list
  row number 433 is not the database ID). Kept the user type as `Report`.
- Added an opt-in, report-only view-all permission for configured, active
  `Report` users. Other roles and unconfigured users keep their existing
  assigned-family limits. Data Import, Activity Log, and other users' exports
  remain restricted. No database migration or stored procedure change.
- Focused backend tests: 18 passed. Frontend report-menu tests: 15 passed.
  Frontend production build passed with its existing large-chunk warning.
  `git diff --cached --check` passed. Three unrelated deployment-folder tests
  still fail because they expect dated folders directly below `Deployments`.
- Deployment completed via `deploy.ps1 -NoGit`. Published backend DLL and
  frontend index/bundle hashes matched the deployed files. API health and
  frontend returned HTTP 200; unauthenticated permissions returned HTTP 401.
  The config grant was present and `app_offline.htm` absent after deployment.
  No authenticated production-account/browser verification was performed.
- `npm install` reported 67 dependency advisories (5 critical, 44 high).
  No dependency changes were made for this assignment.
- The original activation and rollback guide was removed by the revert.
  The deployment script preserves server `appsettings*.json`; the setting was
  originally added separately. Pre-deploy code is in
  `.deploy/pre-deploy-20261009-report-grant`; the previous config is backed up
  outside the repository under the operator's local profile.

## `feature/role-scoped-report-menus`

- Assignment date: 2026-10-05
- Base branch: `feature/all-pending-reports-licence-date`
- Base commit: `9de75d7`
- Feature commit: `67401fe` (`feat: scope report menus and APIs by user assignment`)
- Status: Completed and fast-forward merged into local `main` on 2026-10-08
  through branch tip `f12101e` (no conflicts). The feature branch is present
  on `origin` at that tip; `main` was pushed to `origin/main` on 2026-10-08
  and site commit `5ef1de9` was deployed on 2026-10-08. No database object
  or data was changed for this assignment.

### Scope completed

- Resolve the current login user's active TradeNet account and `UserDetail`
  `Type`/`SubType` assignments. Super Administrator sees all reports; Report,
  Check User, and Approve User see only assigned report families. Account User
  retains Payment reports; other roles receive no general report access.
- Apply the same family policy to the sidebar, direct report routes, and all
  report controller APIs (including Excel requests). Advance Search follows
  the assigned application families. Data Import and Activity Log are admin-only.
- Keep Home and Logout available to signed-in users. Non-admin Home no longer
  renders the unrestricted eight-family report summary.
- Show non-admin users only their own saved exports for currently permitted
  reports; prevent cross-user reuse of queued/completed export jobs. Admins can
  see every export.
- Authorization uses current database assignments on each request. It does
  not filter report rows by `UserDetail.Section`; that was outside this
  menu-family assignment and needs a separate data-scope decision if required.

### Verification completed

- Focused backend policy/export tests: 7 passed. An ownership-check mutation
  caused the expected test failure, then was restored and the suite passed.
- Frontend report-menu tests: 14 passed.
- Frontend production build passed with the pre-existing large-chunk warning.
- Backend build passed through the focused test run. `git diff --check` passed.
- Before the 2026-10-08 merge, focused backend checks passed 14/14 and
  frontend menu/New/Pending report checks passed 36/36.
- No live login-role or browser walkthrough was performed; verify with one
  Super Administrator and assigned/unassigned Report, Check, and Approve users
  after deployment.
- The deployed API DLL reports `1.0.0+5ef1de9`; the public frontend index and
  bundle match the built files. The API health endpoint returned 200 on eight
  public probes, and the unauthenticated permissions endpoint returned 401.

### Deployment note

This branch brought both parent feature assignments into local `main` as a
cumulative fast-forward merge. The backend and frontend were deployed through
`deploy.ps1 -NoGit` to `M:\T20-ADMIN-REPORT-BACKEND` and
`M:\T20-ADMIN-REPORT-FRONTEND`; no new stored procedure was needed for this
assignment. The previous site files were backed up under
`.deploy/pre-deploy-20261008-231057`, excluding environment configuration.
Database connections in this environment use Windows Authentication. A live
role-based login/browser walkthrough remains outstanding. Frontend installation
reported 67 dependency advisories (5 critical, 44 high) and Node engine
compatibility warnings; dependency remediation was not part of this deployment.

## `feature/all-pending-reports-licence-date`

- Assignment date: 2026-10-02
- Base branch: `feature/all-new-reports-licence-date`
- Base commit: `423adde`
- Feature commit: `08e681c` (`feat: add licence date to pending reports`)
- Status: Completed and committed locally on the feature branch. Its work was
  included in local `main` through the 2026-10-08 fast-forward of
  `feature/role-scoped-report-menus` at `f12101e`. The stored procedure was
  deployed to `tn2db\\PRODUCTION / TradeNetDB` on 2026-10-02 using Windows
  Authentication. Site commit `5ef1de9` was deployed on 2026-10-08; `main`
  was pushed to `origin/main` on 2026-10-08.

### Scope completed

- Confirmed there are four Pending report menus: Import Licence Pending Report,
  Border Import Licence Pending Report, and their two Detail Report (Pending)
  counterparts.
- Confirmed both Detail Report (Pending) menus already displayed `Licence Date`.
- Added `Licence Date` after `Application Date` to the two plain Pending report
  tables and Excel exports.
- Mapped the value to the nullable `IssuedDate` field for Import Licence, Export
  Licence, and Border Import Licence LINQ branches and for both stored-procedure
  branches.
- Incremented the two changed Excel export format versions to invalidate files
  cached with the old column layout.
- Added a database-first deployment package at
  `StoredProcedureMigrations/Deployments/Done For Fix/2026-10-02_PendingReportsLicenceDate`.

### Verification completed

- Focused Pending config tests: 6 passed.
- Focused backend behavior tests: 7 passed.
- Pending/Excel integration contract tests: 1,321 passed.
- Frontend production build passed (existing large-chunk warning only).
- Backend build passed with 0 errors.
- SQL Server parse-only validation passed against `TradeNetDB` using Windows
  Authentication; no database object or data was changed.
- Post-deployment definition and execution checks passed for both Import Licence
  and Border Import Licence procedure branches. All current Pending/Reject rows
  have a null `IssuedDate`, so their visible `Licence Date` cells are expected to
  be blank until an issued date exists.
- Repository-wide frontend tests: 1,849 passed and 7 unrelated parity tests failed.
- Repository-wide backend tests: 2,550 passed and 350 unrelated baseline tests
  failed, primarily because `TradeNetDBTest` or unrelated stored procedures are
  unavailable and because older config-source extractors do not parse the current
  configuration shape.

### Deployment note

Use Windows Authentication for database work. `dbo.sp_PendingReport_pagination`
has been deployed and verified, and its previous definition is preserved as
`RollbackCaptured.sql`. The site was deployed on 2026-10-08; verify all four
Pending menus in the grid and Excel. This branch is based on and includes the
`feature/all-new-reports-licence-date` work now present in local `main`.

## `feature/all-new-reports-licence-date`

- Assignment date: 2026-10-02
- Base commit: `0a6d8e6`
- Feature commit: `15b1632` (`feat: add licence date to all new reports`)
- Status: Completed and committed locally on the feature branch. Its work was
  included in local `main` through the 2026-10-08 fast-forward of
  `feature/role-scoped-report-menus` at `f12101e`. The database procedure was
  deployed to `tn2db\\PRODUCTION / TradeNetDB` on 2026-10-02 using Windows
  Authentication. Site commit `5ef1de9` was deployed on 2026-10-08; `main`
  was pushed to `origin/main` on 2026-10-08.

### Scope completed

- Defined **all application** as Import/Export/Border Import/Border Export, each
  covering both Licence and Permit (eight report families total).
- Added `Licence Date` immediately after `Licence No` in all eight New Report
  (New Report) tables and Excel exports.
- Mapped the visible value to each application table's `IssuedDate` field.
- Removed `Online No`, `Online Date`, and `Remark` from the visible Import Licence
  New Report table and Excel export, leaving only `Licence Date` from that field set.
- Kept the shared backend result fields for compatibility with the already deployed
  result shape.
- Added a database-first deployment package at
  `StoredProcedureMigrations/Deployments/Done For Fix/2026-10-02_AllNewReportsLicenceDate`.

### Verification completed

- Focused frontend and Excel fixture tests: 25 passed.
- Frontend production build passed (existing large-chunk warning only).
- SQL parse-only validation passed against `TradeNetDB` using Windows
  Authentication; no database object or data was changed.
- Post-deployment execution checks passed for all eight form types over the
  2018-2026 range: every result shape was complete and every sample row had a
  non-null `Licence Date`.
- Read-only schema validation confirmed `IssuedDate` exists on all eight target
  application tables.
- Static backend projection, deployment-bundle parity, and checksum checks passed.
- Installed the complete x64 .NET SDK `8.0.425`, pinned the repository to .NET 8
  with `global.json`, and successfully rebuilt the backend with that SDK.
- Focused backend tests passed: 18 passed, 0 failed.
- Frontend lint could not run because the repository uses ESLint 9 without an
  `eslint.config.js`/`.mjs`/`.cjs` configuration file.

### Deployment note

Use Windows Authentication for database work. `dbo.sp_NewReport_pagination` has
been deployed and verified. The pre-deployment definition is preserved as
`RollbackCaptured.sql` in the deployment package. The matching site deployment
was completed on 2026-10-08; verify the eight New Report menus in the grid
and Excel.

## `feature/import-pending-status-filters`

- Assignment date: 2026-09-30
- Recorded on main: 2026-10-02
- Base commit: `a813696`
- Feature commit: `aa8069a` (`feat: add filters to import pending reports`)
- Status: Completed and committed locally on the feature branch. Not merged into
  `main`, not pushed, and not deployed.

### Scope completed

- Updated both `ImportLicencePendingReport` and
  `BorderImportLicencePendingReport`.
- Added Company Registration No, readonly auto-populated Company Name, and Status
  filters while keeping the existing date and Import Section filters.
- Added these Status choices: All Application, Auto Cancel, Auto Cancel Feedback,
  Pending, Reject, and Payment Ready.
- Defined All Application as the five requested workflow states only; Approved and
  Archive are excluded.
- Applied the same filters to grid and queued Excel data paths.
- Updated the shared LINQ query and `dbo.sp_PendingReport_pagination` for company and
  status filtering.
- Appended the new optional stored-procedure parameters and changed the new backend
  call to named parameters, allowing a database-first rollout without breaking the
  old deployed backend.
- Added the deployment package at
  `StoredProcedureMigrations/Deployments/Done For Fix/2026-09-30_ImportPendingStatusFilters`.

### Verification completed

- Focused frontend tests: 3 passed.
- Focused backend tests: 13 passed.
- Frontend production build passed.
- SQL Server parse-only validation passed against `TradeNetDB` using Windows
  Authentication; no database object or data was changed.
- The repository-wide frontend/backend suites still contain unrelated pre-existing
  failures, including old report-config expectations and test databases missing
  unrelated stored procedures.

### Deployment note

Use Windows Authentication for database work. Deploy the stored procedure first,
verify it, and then deploy the site. The feature branch has not performed either
deployment step.
