# Changelog

## dsROCrate 0.3.0

### Breaking changes

- [`safe_project()`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md)
  and
  [`safe_people()`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md)
  now link a user to the project if they have permissions on the project
  or on any of the audited tables and resources, so audits of the same
  server can produce different RO-Crates than in 0.2.4 (see Changes).
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  no longer has the unused `diag_width` and `diag_height` arguments.
- `DSMolgenisArmadillo` moved from `Imports` to `Suggests`: install it
  separately to use the Armadillo backend (see Changes).
- Safe Output: the `table` of each function call has a new shape (see
  Changes).
- The `safe_*()` methods for a path to an RO-Crate have new defaults
  (see Changes).

### Security

- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  could read files outside the RO-Crate. The files referenced by the
  RO-Crate were read without checking where they were, so a crafted
  RO-Crate (e.g., with `../` in the `@id` of a `File` entity) could make
  [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  load other files on the machine and include their content in the
  report. Only files inside the RO-Crate are read now: absolute paths,
  paths with `..` and symbolic links pointing outside the RO-Crate are
  skipped with a warning. Files larger than 10 MB are also skipped (see
  the `dsROCrate.max_file_size` option), and files are read as they are,
  without transparent decompression. If you used earlier versions to
  report on RO-Crates from sources you do not trust, check that the
  reports do not contain unexpected content.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  no longer deletes a directory given as `filepath` when
  `overwrite = TRUE`; it now fails. An existing report is only replaced
  once the new one has been written.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  now escapes the values taken from an RO-Crate in tables and server
  headings, so they cannot add HTML, LaTeX or Markdown (e.g., images
  embedding local files) to the report.

### Bug fixes

- Restored the internal `%||%` helper, removed in 0.2.4. Base R only
  provides `%||%` from 4.4.0, so the Opal workflow failed on R 4.1 to
  4.3. Tables and resources without a description get the fallback
  description again (it had become an empty string).
- Fixed `dateCreated`/`dateModified` of tables and resources being
  shifted by the local UTC offset.
- `dateModified` of the
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  entities is now a UTC string, and the time stamps in the log file
  names use UTC.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  for a list of RO-Crates failed when none of them had permissions on
  the tables, and left the servers without permissions out of the
  overview when others had some. These servers are now included, with an
  empty access level.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  for a path to an RO-Crate (its directory or its
  `ro-crate-metadata.json` file) now loads the files it references
  (e.g., the logs and mappings), so the Safe Output details are included
  in the report.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  for a list of RO-Crates now checks the file path like it does for a
  single RO-Crate: it no longer overwrites an existing file unless
  `overwrite = TRUE`.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  for a list of RO-Crates now names each server without a name
  `server_X`, where `X` is the position of the server in the list.
  Before, this only happened if none of the servers had a name.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  now escapes the special characters of the `title` in the YAML header
  of the report.
- The error shown when the directory of the report does not exist now
  has the missing spaces in the suggested command.
- The `as_tibble()` method for `safe_symbol` objects is now registered
  as an S3 method (it was defined but not exported, so it was not
  dispatched).

### Changes

- Errors for unsupported classes and not yet implemented backends are
  now consistent across
  [`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md),
  [`check_permissions()`](https://federatedmethods.github.io/dsROCrate/reference/check_permissions.md),
  [`init()`](https://federatedmethods.github.io/dsROCrate/reference/init.md),
  [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  and the `safe_*()` functions.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md):
  the date in the report header is now in UTC.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  returns the same list of data frames (Safe People, Project, Data,
  etc.) whether or not the report is rendered.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  for a list of RO-Crates returns the Safe Project table as
  `safe_project`, like it does for a single RO-Crate (`safe_project_tbl`
  is kept for now).
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  for a list of RO-Crates now validates all the RO-Crates before
  stopping, so the error covers every invalid input instead of the first
  one.
- [`safe_project()`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md)
  links a user to the project if they have permissions on the project or
  on any of the audited tables and resources. Before, only the
  permissions on the project were considered, so users with access to
  the tables only (the usual setup for DataSHIELD users) were not linked
  to the project.
- [`safe_people()`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md)
  uses the same definition of project member as
  [`safe_project()`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md)
  when it finds a Project in the RO-Crate (`set_project = TRUE`).
  Before, it linked the user to the project without checking their
  permissions, so who was linked to the project depended on which of the
  two functions was called first.
- [`safe_project()`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md)
  and
  [`safe_data()`](https://federatedmethods.github.io/dsROCrate/reference/safe_data.md)
  share the requests about the project (if it exists, its tables and
  resources, and their permissions) through the RO-Crate. The shared
  requests last as long as the RO-Crate: run
  [`init()`](https://federatedmethods.github.io/dsROCrate/reference/init.md)
  again to refresh them.
- `DSMolgenisArmadillo` moved from `Imports` to `Suggests`, so it is no
  longer installed with the package.
  [`armadillo_login()`](https://federatedmethods.github.io/dsROCrate/reference/armadillo_login.md)
  and
  [`safe_project()`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md)
  for the Armadillo backend now stop with a clear message if
  `DSMolgenisArmadillo` or `MolgenisArmadillo` are not installed.
- [`safe_data()`](https://federatedmethods.github.io/dsROCrate/reference/safe_data.md),
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md),
  [`safe_people()`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md),
  [`safe_project()`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md)
  and
  [`safe_setting()`](https://federatedmethods.github.io/dsROCrate/reference/safe_setting.md)
  for a path to an RO-Crate no longer read their defaults from the
  attributes of the path: `profile` defaults to `"default"` and
  `connection`, `path`, `project`, `resources`, `tables` and `user` to
  `NULL`.
- Safe Output: the `table` of each function call now lists only the
  tables referenced by the arguments of the call (one vector per call),
  instead of one value per argument with `NA` for the arguments that are
  not tables.
- Set the minimum versions of [dplyr](https://dplyr.tidyverse.org)
  (1.1.0) and [purrr](https://purrr.tidyverse.org/) (1.0.0), so the
  functions used across the package are available (e.g.,
  [`dplyr::pick()`](https://dplyr.tidyverse.org/reference/pick.html)).

### Documentation

- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  now describes what the report contains, the files it generates or
  renders and the list it returns invisibly, and links to the Five Safes
  framework.
- The links to the Five Safes framework and data de-identification
  explainers in the `safe_*()` functions now point to the Research Data
  Scotland data explainers page.
- [`?safe_people`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md)
  refers to
  [`?safe_project`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md)
  for the definition of project member.
- The “Building crates” vignette describes how project members are
  defined.

### Internal changes

- The requests about a project (if it exists, and its tables and
  resources) are made once and shared by
  [`safe_project()`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md)
  and
  [`safe_data()`](https://federatedmethods.github.io/dsROCrate/reference/safe_data.md)
  through the RO-Crate, instead of once per function. For
  `init() |> safe_project() |> safe_data()` this means 1 request to
  check the project (was 5) and 1 to list its tables and resources (was
  2 each). The permissions on the project, tables and resources are
  requested once too, and used by
  [`safe_project()`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md),
  to get the project members, and
  [`safe_data()`](https://federatedmethods.github.io/dsROCrate/reference/safe_data.md),
  to create the permission entities (the permissions of the audited
  tables used to be requested by both).
- Added `backend_can_audit()`, replacing `is_admin_con()` and
  `is_audit_con()`: checking that a connection can audit now takes 1
  request instead of 4.
- `validate_backend()` skips the checks when the RO-Crate was already
  validated for the same connection, so
  [`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)
  and `init() |> safe_*()` validate once.
- Added `backend_name()`, `backend_validated()`,
  `backend_project_members()`, `get_crate_context()`,
  `set_crate_context()` and shared error helpers. The connection and the
  Five Safes details are read and written through the crate context
  helpers instead of directly through the RO-Crate attributes.
- Removed the `extract_safe_data()`, `extract_safe_output()`,
  `extract_safe_people()`, `extract_safe_project()` and
  `extract_safe_setting()` methods for Opal connections (the methods for
  RO-Crates are kept).
- Code style clean-up (e.g., unnecessary
  [`return()`](https://rdrr.io/r/base/function.html) calls, quotes, long
  lines) and shorter names for some internal helpers.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  for a list of RO-Crates reuses the code of the report for a single
  RO-Crate: the tables of each RO-Crate are extracted once (they used to
  be extracted by a full report of each RO-Crate, which also built a
  diagram and wrote a file each time), and the overview of the servers
  is the combination of the overview of each RO-Crate. For a list of 2
  RO-Crates, 1 diagram is built (was 3) and 2 RO-Crates are written in
  the report (was 4).

## dsROCrate 0.2.4

CRAN release: 2026-10-16

### Bug fixes

- Fixed
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  reading Opal log timestamps in the local time zone instead of UTC.
  Opal returns UTC timestamps in ISO 8601 format (e.g.,
  `2026-10-13T04:26:14.076Z`); they are now parsed as UTC, including
  fractional seconds and `Z`/`+hh:mm` offsets. Previously, on machines
  whose time zone was not UTC, the `logs_from`/`logs_to` window could
  drop recent log entries (or include old ones).
- Fixed
  [`safe_project()`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md)
  overwriting the `user` attribute stored in the returned RO-Crate: a
  loop variable shadowed the `user` argument.
- Fixed table lineage links (`isBasedOn`) between tables and resources
  being written to `rocrate$graph` instead of `` rocrate$`@graph` ``, so
  they are now recorded in the RO-Crate graph.
- Fixed the symbol registry lookup so it always returns a single row
  when several symbols share the same `created_at` timestamp
  ([`dplyr::slice_max()`](https://dplyr.tidyverse.org/reference/slice.html)
  now uses `with_ties = FALSE`).
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  (path method) now forwards `max_line_length` and `...` to the RO-Crate
  method; previously `max_line_length` was silently ignored.
- The error shown when the report directory does not exist now suggests
  `mkdir -p` (was `mkdir -r`).
- [`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)
  and `extract_safe_project()` (opal method) now read project names with
  `$name`, so they work whether `backend_projects()` returns a data
  frame or a tibble.
- Update the handling of server names that are missing, automatically
  assign `'server_X`’, where `X` is the position number of the server.
  Previously, only if all the names were missing this will be handled.

### Changes

- Timestamps written by
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  (the audit log tibble, the `_mappings.csv` file, and
  [`as.data.frame()`](https://rdrr.io/r/base/as.data.frame.html) of
  `safe_call` objects) are now ISO 8601 in UTC with a trailing `Z`
  (e.g., `2026-07-01T10:00:00Z`). Code that compares these values as
  strings will need to be updated.
- [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md):
  `logs_from` and `logs_to` accept `POSIXct` values or date-time
  strings, with or without a `Z`/UTC offset. Strings without an offset
  are interpreted as UTC, and `Inf`/`-Inf` still mean “no limit”.
- [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  for a list of RO-Crates no longer has the unused `study_name`
  argument.

### Documentation

- Split the `getting-started` vignette into three. `getting-started` now
  covers connecting,
  [`check_permissions()`](https://federatedmethods.github.io/dsROCrate/reference/check_permissions.md),
  [`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)
  and
  [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md);
  the new `building-crates` vignette shows the step-by-step workflow
  with
  [`init()`](https://federatedmethods.github.io/dsROCrate/reference/init.md)
  and the `safe_*()` functions (including saving the RO-Crate); and the
  new `auditing-studies` vignette shows how to audit several servers as
  one study.
- `audit-permissions` vignette: explains how the permission check works,
  lists the common error messages with their likely causes, and gives
  the minimum Opal version (5.7.2).
- `deploy-local-datashield-server-with-opal` vignette: corrected the
  clone directory, added the demo accounts, the Opal version
  requirement, an audit example and instructions to stop the server, and
  removed unused code.
- Vignettes now only run their examples when the public Opal demo server
  can be reached; otherwise the code is shown but not evaluated.
- README: added the supported-backend and requirements table, a guide on
  which function to use,
  [`check_permissions()`](https://federatedmethods.github.io/dsROCrate/reference/check_permissions.md)
  in the quick start, and a list of all vignettes.
- Reference documentation: the description of `...` is now defined once
  (`shared_params`) and inherited by the functions, the documented
  default of `user_id_suffix` was corrected (`"#person:"`), the
  Opal-specific wording was removed from the `profile` argument, and
  stray formatting in the
  [`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)
  documentation was fixed.
- Updated spell-check `WORDLIST`.
- Update the description for report, now including the files
  generated/rendered and description of the list returned invisibly.

### Internal Changes

- Added `parse_utc()`, `parse_utc_limit()`, `format_utc()` and
  `fmt_limit()` (`utils-date.R`) so that all timestamps are parsed and
  formatted the same way. They replace `is_valid_posixct()`.
- `backend_logs()` (opal method) now returns `@timestamp` as `POSIXct`
  (UTC) and suppresses the progress messages printed by `opalr`. Other
  backends are expected to return `POSIXct` timestamps.
- Added tests for `parse_utc()`, run under a non-UTC time zone.
- [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  tests covering `RESOLVE`/`ASSIGN` operations now set `logs_from` and
  `logs_to` explicitly, so they no longer depend on the time they are
  run.
- Test mocks now use `type = "group"` for group permissions, matching
  the values returned by Opal, and the
  [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  tests no longer pass `study_name`.
- Rebuilt the vignettes against the current Opal demo server (6.0.1).

## dsROCrate 0.2.3

CRAN release: 2026-09-24

### New Features

- [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  now preserves Opal 6.0 `RESOLVE` operations independently of `ASSIGN`
  operations, including the resolved symbol and source table/resource
  for provenance. `RESOLVE` entries are retained even when no matching
  `ASSIGN` follows (e.g., a failed resolution). This is only enabled
  when the server reports Opal \>= 6.0.
- Every entry in the audit log tibble returned via
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  (and written to the `_mappings.csv` file) now has a unique `id`
  (UUID), and the tibble gains a `column` field recording the column
  referenced by a function call argument (e.g. `D$LAB_TSC`), where
  applicable.

### Improvements

- Function-call arguments supplied as R expressions (e.g. `D$LAB_TSC`)
  are now resolved back to the single registered symbol they reference,
  along with the referenced column. Expressions that reference several
  symbols, or none that are registered, are returned unchanged.
- Audit log entries are now ordered by their original log-entry order
  and then timestamp, and operation IDs are regenerated as UUIDs.
- Symbol IDs generated by `safe_symbol()` are now plain UUIDs, without
  the previous `"symbol-"` prefix.

### Bug fixes

- Fixed
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  failing when an audit session contains no `ASSIGN` operations: an
  empty, correctly typed symbols table is now used.
- Fixed
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  failing when no function calls could be reconstructed from the logs:
  an empty, correctly typed calls table is now used.
- [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  no longer injects a placeholder row (`ds_profile = "-999999"`) into
  the parsed logs; a zero-row typed tibble is used to guarantee the
  `ds_profile` column exists instead.
- Fixed `resolve_dependencies()` failing on an empty symbol registry,
  and `resolve_provenance()` failing when given an `NA` symbol ID. Both
  now return an empty tibble.
- `validate_backend_version()` (opal method) no longer emits warnings
  from
  [`utils::compareVersion()`](https://rdrr.io/r/utils/compareVersion.html).

### Internal Changes

- Added tests covering
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  with `RESOLVE` and `ASSIGN` operations, and `RESOLVE` operations
  without `ASSIGN`; updated `as.data.frame.safe_call()` test for the new
  `id` column.
- Declared additional local bindings in
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  to silence `R CMD check` notes about undefined global variables.
- Updated roxygen2 documentation for `enrich_argument()` and
  `safe_call()`; regenerated with roxygen2 8.1.0.

## dsROCrate 0.2.2

CRAN release: 2026-08-21

### Bug fixes

- Fixed an issue in
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  where Opal audit logs containing no `AGGREGATE` events could cause the
  audit pipeline to fail when constructing the calls table.
- [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  now handles audit sessions with logs but no `AGGREGATE` calls
  gracefully, returning an empty calls table rather than attempting to
  operate on `NULL`.
- Fixed an issue where an RO-Crate without an explicit Opal profile
  attribute could cause safe_output() to fail when filtering audit logs.
  The default “default” Opal profile is now used when no profile is
  supplied.
- Improved robustness of provenance extraction for audit sessions with
  incomplete or limited audit activity.

## dsROCrate 0.2.1

CRAN release: 2026-07-30

### Bug Fixes

- Removed a duplicate, conflicting definition of
  `as.data.frame.safe_call()` (two files each defined this S3 method
  with different output columns; only one could ever take effect,
  silently). The `safe-call.R` version — timestamp, user, r_cmd, fx,
  args, session, profile — is now the sole implementation.
- Fixed `print.safe_symbol()` referencing stale `column`/`parent` fields
  left over from before the 0.2.0 symbol-model refactor; it now
  correctly displays the symbol’s `asset`, `expr`, and `session`
  (guarding on both `NULL` and `NA`, since these fields default to
  `NA_character_`).
- Fixed `as.data.frame.symbol_registry()`, which previously iterated
  over the columns of the underlying tibble instead of its rows (via
  [`lapply()`](https://rdrr.io/r/base/lapply.html) on a data frame),
  causing it to error whenever called on a non-empty registry. It also
  referenced non-existent `parent`/`column` fields. The method now
  simply returns `x$symbols` coerced to a data frame, which already
  carries the correct columns.
- Fixed `register_symbol()` erroring on a brand-new, empty registry (the
  very first symbol registered in any session): the emptiness check
  compared [`nrow()`](https://rdrr.io/r/base/nrow.html) of a plain,
  pre-tibble [`list()`](https://rdrr.io/r/base/list.html) before
  checking [`length()`](https://rdrr.io/r/base/length.html), producing a
  zero-length logical passed to `||`. The
  [`length()`](https://rdrr.io/r/base/length.html) check is now
  evaluated first, so it short-circuits correctly.
- Fixed `as.data.frame.safe_call()`’s `args` column having an unstable
  name and shape depending on how many arguments the underlying call had
  (a single-argument call collapsed the column into one named after that
  argument, e.g. `x`; multiple arguments spread into several columns
  instead of one). The argument list is now wrapped with `I(list(...))`
  so it always appears as a single, reliably-named `args` list-column.
- Added regression tests for `safe_call()`/`as.data.frame.safe_call()`,
  `print.safe_symbol()`, and
  `register_symbol()`/`as.data.frame.symbol_registry()`, none of which
  previously had any test coverage.

### Internal Changes

- Removed unused internal helpers:
  `has_symbol()`/`has_symbol.symbol_registry()` (and its S3 export) and
  `safe_symbol_reference()`/`new_safe_symbol_reference()`, none of which
  were called anywhere in the package.
- Removed leftover commented-out code from `safe_symbol()` and
  `print.safe_call()`.
- Added roxygen2 documentation (`@param`, `@returns`,
  `@keywords internal`, `@noRd`) and explanatory comments to the
  internal symbol-tracking functions introduced in 0.2.0 (`safe_call()`,
  `safe_symbol()`, `safe_reference()`, `symbol_registry()`, and their
  supporting utilities), with no change in behaviour.
- Updated spell-check `WORDLIST`.
- Re-rendered vignettes to refresh example output.

## dsROCrate 0.2.0

CRAN release: 2026-07-26

### Breaking Changes

- The audit log tibble returned via
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  no longer includes a `table` column. It has been replaced by three
  more granular columns: `kind` (whether the tracked object is a
  `table`, `resource` or `expression`), `asset` (the resolved
  table/resource name) and `expr` (the associated R expression, when
  applicable). Code that reads the `table` column directly will need to
  be updated.

### New Features

- Added a symbol registry and call-tracking system (`safe_symbol()`,
  `safe_call()`, `safe_reference()`, `symbol_registry()`) that replaces
  regex-based parsing of Opal logs, modelling assignments and aggregate
  function calls as objects and resolving arguments back to the
  symbols/tables they reference.
- Added a generic backend abstraction layer (`backend_logs()`,
  `backend_options()`, `backend_users()`, `backend_projects()`,
  `backend_sys_perms()`, and others) so internal code no longer calls
  `opalr::` directly, paving the way for additional backends.
- Added early Armadillo backend scaffolding:
  [`check_permissions()`](https://federatedmethods.github.io/dsROCrate/reference/check_permissions.md),
  [`init()`](https://federatedmethods.github.io/dsROCrate/reference/init.md),
  [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md),
  [`safe_data()`](https://federatedmethods.github.io/dsROCrate/reference/safe_data.md),
  [`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md),
  [`safe_people()`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md)
  and
  [`safe_setting()`](https://federatedmethods.github.io/dsROCrate/reference/safe_setting.md)
  now all have `ArmadilloCredentials` methods, returning clear “not yet
  implemented” errors ahead of full support.
- Added `default` S3 methods for
  [`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md),
  `audit_engine()` and
  [`check_permissions()`](https://federatedmethods.github.io/dsROCrate/reference/check_permissions.md),
  giving clearer errors when an unsupported connection object is
  supplied.
- Added a `verbose` argument to
  [`check_permissions()`](https://federatedmethods.github.io/dsROCrate/reference/check_permissions.md)
  (opal method) to optionally print a success message when permissions
  are sufficient.
- Added `print.safe_call()` and `print.safe_symbol()` methods, plus
  [`as.data.frame()`](https://rdrr.io/r/base/as.data.frame.html) methods
  for `safe_call` and `symbol_registry` objects, for readable inspection
  of the new internal tracking objects.

### Improvements

- [`safe_people()`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md)
  now determines admin/auditor status from actual system permissions and
  group membership, rather than a hardcoded name check against
  `"admin"`/`"administrator"`, improving compatibility with deployments
  that use differently named privileged accounts.
- Permission lookup failures during
  [`safe_people()`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md)
  now fall back gracefully to an empty result instead of aborting the
  whole audit.
- Consolidated backend-version and connection-validation logic into the
  new generic backend framework, reducing duplication between
  Opal-specific code paths.

### Documentation

- Removed a vignette section demonstrating direct calls to internal
  helper functions, which have since been renamed as part of the backend
  abstraction work.
- Updated documentation to reflect that
  [`init()`](https://federatedmethods.github.io/dsROCrate/reference/init.md),
  [`safe_data()`](https://federatedmethods.github.io/dsROCrate/reference/safe_data.md),
  [`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
  and related functions now accept either `opal` or
  `ArmadilloCredentials` connections.

### Internal Changes

- Added test coverage for
  [`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md),
  `audit_engine()` and
  [`check_permissions()`](https://federatedmethods.github.io/dsROCrate/reference/check_permissions.md),
  along with a mock-connection test helper, reducing reliance on a live
  demo Opal server.
- Added `uuid` to `Imports`, used to generate unique IDs for tracked
  symbols.
- Bumped the `testthat` version requirement in `Suggests` from
  `>= 3.0.0` to `>= 3.1.4`.

## dsROCrate 0.1.0

CRAN release: 2026-06-01

### New Features

- Added
  [`check_permissions()`](https://federatedmethods.github.io/dsROCrate/reference/check_permissions.md)
  support for backend connections, allowing users to verify whether a
  connection has sufficient privileges to run `safe_*` auditing
  functions before execution
  ([\#15](https://github.com/FederatedMethods/dsROCrate/issues/15)).
- Permission validation now provides actionable feedback, including
  guidance on how to configure Opal users and roles when required
  permissions are missing
  ([\#15](https://github.com/FederatedMethods/dsROCrate/issues/15)).
- Added Opal version validation during backend checks to ensure
  compatibility with APIs required for auditing and permission
  verification workflows
  ([\#22](https://github.com/FederatedMethods/dsROCrate/issues/22)).

### Improvements

- Refactored backend validation into an extensible S3 framework,
  providing a cleaner architecture for supporting additional backends in
  future releases
  ([\#23](https://github.com/FederatedMethods/dsROCrate/issues/23)).
- Introduced a unified backend validation workflow that standardises
  connection, version and permission checks across auditing functions
  ([\#23](https://github.com/FederatedMethods/dsROCrate/issues/23)).
- Replaced use of
  [`opalr::opal.datasources()`](https://www.obiba.org/opalr/reference/opal.datasources.html)
  with
  [`opalr::opal.projects()`](https://www.obiba.org/opalr/reference/opal.projects.html),
  reducing the permissions required for metadata extraction and
  improving compatibility with auditor accounts
  ([\#21](https://github.com/FederatedMethods/dsROCrate/issues/21)).
- Updated auditing workflows to support Opal’s **Audit System** role,
  reducing the need for administrator-level accounts when generating
  RO-Crates and audit reports
  ([\#20](https://github.com/FederatedMethods/dsROCrate/issues/20)).

### Bug Fixes

- Fixed generation of orphaned permission entities in RO-Crates by
  excluding administrator and auditor permissions from dataset
  permission records where corresponding user entities are not included
  ([\#19](https://github.com/FederatedMethods/dsROCrate/issues/19)).
- Improved consistency between
  [`safe_data()`](https://federatedmethods.github.io/dsROCrate/reference/safe_data.md)
  and
  [`safe_people()`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md)
  permission handling
  ([\#19](https://github.com/FederatedMethods/dsROCrate/issues/19)).

### Documentation

- Updated deployment vignette to reference the
  FederatedMethods-maintained DataSHIELD Docker deployment resources and
  repository structure
  ([\#16](https://github.com/FederatedMethods/dsROCrate/issues/16)).
- Updated user documentation to reflect support for Opal’s **Audit
  System** role and revised permission requirements
  ([\#20](https://github.com/FederatedMethods/dsROCrate/issues/20)).
- Reviewed documentation for internal helper functions and adjusted
  visibility of internal APIs where appropriate
  ([\#17](https://github.com/FederatedMethods/dsROCrate/issues/17)).
- Added documentation and examples for backend permission validation
  workflows
  ([\#15](https://github.com/FederatedMethods/dsROCrate/issues/15)).

### Internal Changes

- Improved separation of concerns between connection validation, backend
  capability checks and permission validation
  ([\#22](https://github.com/FederatedMethods/dsROCrate/issues/22),
  [\#23](https://github.com/FederatedMethods/dsROCrate/issues/23)).
- Refined internal validation infrastructure to simplify future backend
  integrations.
- General maintenance, testing and documentation updates.

## dsROCrate 0.0.2

CRAN release: 2026-04-27

- This patch addresses an issue with the vignettes. The
  [`safe_output.opal()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
  S3 generic now uses `overwrite = TRUE` to update the root (`./`)
  entity.

## dsROCrate 0.0.1

CRAN release: 2026-04-21

- Initial CRAN submission.
- This version contains standard functions for auditing
  ([`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)),
  reporting
  ([`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md))
  and extracting five safe principle components (`safe_*()`).
- This version currently only supports OBiBa’s Opal as the backend.
