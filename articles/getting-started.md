# Getting Started

This tutorial gets you from a DataSHIELD server to an audit report in
four steps: **connect**, **check permissions**, **audit** and
**report**.

It uses OBiBa’s public Opal demo server (<https://opal-demo.obiba.org>),
so you need an internet connection. To try a local server instead, see
[`vignette("deploy-local-datashield-server-with-opal", package = "dsROCrate")`](https://federatedmethods.github.io/dsROCrate/articles/deploy-local-datashield-server-with-opal.md).

``` r

library(dsROCrate)
```

**Where to go next**

- [`vignette("building-crates", package = "dsROCrate")`](https://federatedmethods.github.io/dsROCrate/articles/building-crates.md):
  build the RO-Crate one Safe at a time.
- [`vignette("auditing-studies", package = "dsROCrate")`](https://federatedmethods.github.io/dsROCrate/articles/auditing-studies.md):
  audit several servers as one study.
- [`vignette("audit-permissions", package = "dsROCrate")`](https://federatedmethods.github.io/dsROCrate/articles/audit-permissions.md):
  set up an auditor account.

## 1. Connect to the server

``` r

USERNAME <- "administrator"
USERPASS <- "password"

con <- opalr::opal.login(
  username = USERNAME,
  password = USERPASS,
  url = SERVER
)

print(con)
#> url: https://opal-demo.obiba.org 
#> name: opal-demo.obiba.org 
#> version: 6.3.2 
#> username: administrator
```

**Note:** auditing reads server-wide information (users, permissions,
DataSHIELD settings and logs), so it needs an administrator or a user
with the `Audit system` permission. The demo server only provides the
administrator account, so we use it here. For real servers, create a
dedicated auditor account, see
[`vignette("audit-permissions", package = "dsROCrate")`](https://federatedmethods.github.io/dsROCrate/articles/audit-permissions.md).

## 2. Check permissions

``` r

check_permissions(con, verbose = TRUE)
#> You are ready to audit this system!
```

If the account is not suitable, the function stops with instructions on
how to fix it.

## 3. Audit a project

[`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)
collects all the Five Safes (people, project, data, setting and output)
for a project in a single call. Here we audit the `CNSIM` project, for
the user `dsuser` and the table `CNSIM1`:

``` r

PROJECT <- "CNSIM"
TABLES <- "CNSIM1"
USER <- "dsuser"

crate <- audit(con, project = PROJECT, tables = TABLES, user = USER)
#>  Found 500 records... Found 1000 records... Found 1500 records... Found 2000 records... Found 2045 records... Imported 2045 records. Simplifying...

print(crate)
#> {
#>   "@context": "https://w3id.org/ro/crate/1.2/context",
#>   "@graph": [
#>     {
#>       "@id": "ro-crate-metadata.json",
#>       "@type": "CreativeWork",
#>       "about": {
#>         "@id": "./"
#>       },
#>       "conformsTo": {
#>         "@id": "https://w3id.org/ro/crate/1.2"
#>       }
#>     },
#>     {
#>       "@id": "./",
#>       "@type": "Dataset",
#>       "name": "",
#>       "description": "",
#>       "datePublished": "2026-12-16",
#>       "license": {
#>         "@id": "http://spdx.org/licenses/CC-BY-4.0"
#>       },
#>       "conformsTo": {
#>         "@id": "https://w3id.org/5s-crate/0.4"
#>       },
#>       "hasPart": [
#>         {
#>           "@id": "20261216T143838-dslogs-dsuser.log"
#>         },
#>         {
#>           "@id": "20261216T143842-dslogs-dsuser_mappings.csv"
#>         }
#>       ]
#>     },
#>     {
#>       "@id": "https://w3id.org/5s-crate/0.4",
#>       "@type": ["CreativeWork", "Profile"],
#>       "name": "Five Safes RO-Crate profile"
#>     },
#>     {
#>       "@id": "#person:a0af2a94926db1b49ad7a812eef509d2",
#>       "@type": "Person",
#>       "name": "dsuser",
#>       "memberOf": [
#>         {
#>           "@id": "#project:7ba189863f9f641196596cb28e04aa14"
#>         }
#>       ]
#>     },
#>     {
#>       "@id": "#project:7ba189863f9f641196596cb28e04aa14",
#>       "@type": "Project",
#>       "name": "CNSIM",
#>       "dateCreated": "2026-12-16T04:32:20.728Z",
#>       "dateModified": "2026-12-16T04:32:25.715Z",
#>       "hasPart": [
#>         {
#>           "@id": "#asset:fad6faf661584d53e58f9730b14c5aae"
#>         }
#>       ]
#>     },
#>     {
#>       "@id": "#perm:9bf7f75b6c5b07d02830b95652cd39a0-dict-summary-read",
#>       "@type": "ReadAction",
#>       "agent": {
#>         "@id": "#person:a0af2a94926db1b49ad7a812eef509d2"
#>       },
#>       "object": {
#>         "@id": "#asset:fad6faf661584d53e58f9730b14c5aae"
#>       },
#>       "actionStatus": "PotentialActionStatus",
#>       "description": "User may view table dictionary and summary statistics only; access to individual values is restricted."
#>     },
#>     {
#>       "@id": "#asset:fad6faf661584d53e58f9730b14c5aae",
#>       "@type": "Dataset",
#>       "name": "CNSIM1",
#>       "description": "table CNSIM1",
#>       "url": "/datasource/CNSIM/table/CNSIM1",
#>       "dateCreated": "2026-12-16T04:32:22Z",
#>       "dateModified": "2026-12-16T04:32:23Z",
#>       "isPartOf": {
#>         "@id": "#project:7ba189863f9f641196596cb28e04aa14"
#>       }
#>     },
#>     {
#>       "@id": "#disc:27d8c1d2233ecb654a24b635fd4dbd78",
#>       "@type": "PropertyValue",
#>       "name": "datashield.privacyLevel",
#>       "value": "5"
#>     },
#>     {
#>       "@id": "#disc:46b65707a6b998f3b1364bc10e6d9b4b",
#>       "@type": "PropertyValue",
#>       "name": "default.datashield.privacyControlLevel",
#>       "value": "banana"
#>     },
#>     {
#>   ❗ <file truncated, set `options(max_lines = Inf)` to display all>
#>   ]
#> }
```

Useful arguments:

- `user`: leave it out to include every non-administrator, non-auditor
  account.
- `tables` and `resources`: restrict the assets included; by default,
  all the assets in the project are used.
- `logs_from` and `logs_to`: restrict the period covered by the outputs
  (default: all the activity available).
- `path`: a directory where the log files are stored; otherwise they are
  included in the crate itself.

## 4. Create a report

[`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
summarises the crate. First, we generate only the contents of the report
and display the overview:

``` r

report_file <- tempfile(fileext = ".Rmd")

report_parts <- crate |>
  report(filepath = report_file, render = FALSE)
#> 1 'Author' entity was found!
#> 1 asset entity was found!
#> 1 'Project' entity was found!
#> 22 'CreativeWork', 'PropertyValue' OR 'SoftwareApplication' entities were found!
#> 2 'File' entities were found!

# overview diagram
report_parts$overview_diagram
```

``` r


# overview table (Safe People, Safe Project and Safe Data)
knitr::kable(report_parts$overview_data)
```

| Project | Data | Access Level | People | Function | Timestamp |
|:---|:---|:---|:---|:---|:---|
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T05:12:04Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T05:12:06Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T05:12:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T05:12:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T05:12:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T05:12:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T05:12:08Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T10:51:33Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T10:51:34Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T10:51:35Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T10:51:35Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T10:51:35Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T10:51:35Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T10:51:35Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T10:53:08Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T10:53:08Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T10:53:22Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T10:53:22Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T10:53:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T10:53:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T10:53:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T10:53:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T10:53:24Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T11:25:30Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T11:25:30Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T11:25:31Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T11:25:32Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T11:25:32Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T11:25:32Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T11:25:32Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:49:13Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:49:14Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:49:15Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:49:15Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:49:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:49:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:49:16Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:50:24Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:50:25Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:50:39Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:50:40Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:50:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:50:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:50:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:50:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:50:41Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:50:53Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:50:53Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:50:54Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:50:55Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:50:55Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:50:55Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:50:55Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:54:49Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:54:50Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:54:51Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:54:52Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:54:52Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:54:52Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:54:52Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:06:22Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:06:23Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:06:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:06:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:06:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:06:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:06:24Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:10:40Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:10:40Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:10:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:10:42Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:10:42Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:10:42Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:10:42Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:11:32Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:11:33Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:11:35Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:11:35Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:11:35Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:11:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:11:37Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:11:41Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:11:41Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:11:43Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:11:43Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:11:43Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:11:44Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:11:44Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:11:55Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:11:56Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:11:57Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:11:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:11:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:11:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:11:59Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:04Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:05Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:12:06Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:12:07Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:07Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:12:07Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:12:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:12:08Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:23Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:23Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:12:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:12:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:12:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:12:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:12:25Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:39Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:39Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:12:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:12:42Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:12:42Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:12:43Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:12:44Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:47Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:48Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:52Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:52Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:07Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:08Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:18Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:19Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:20Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:20Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:21Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:21Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:21Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:22Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:24Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:33Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:34Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:36Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:37Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:37Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:37Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:40Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:14:13Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:14:14Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:14:55Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:14:55Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:15:02Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:15:02Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:15:04Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:15:05Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:15:05Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:15:06Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:15:06Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:15:24Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:15:25Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:15:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:15:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:15:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:15:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:15:28Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:19:27Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:19:27Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:19:28Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:19:29Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:19:29Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:19:29Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:19:29Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:22:07Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:22:07Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:22:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:22:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:22:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:22:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:22:09Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:23:24Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:23:24Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:23:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:23:29Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:23:29Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:23:30Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:23:31Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:27:45Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:27:45Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:27:46Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:27:46Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:27:46Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:27:46Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:27:47Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:34:38Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:34:39Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:34:40Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:34:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:34:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:34:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:34:42Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:06Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:06Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:07Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:10Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:17Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:18Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:19Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:20Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:20Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:21Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:22Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:22Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:25Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:25Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:26Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:27Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:27Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:28Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:28Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:28Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:29Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:30Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:30Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:31Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:31Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:09Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:09Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:11Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:12Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:12Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:14Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:14Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:14Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:15Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:15Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:17Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:17Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:22Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:23Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:25Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:33Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:34Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:35Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:35Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:37Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:40Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:40Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:42Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:42Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:42Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:43Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:43Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:43Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:43Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:44Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:51Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:51Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:52Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:53Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:54Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:54Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:55Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:55Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:55Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:55Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:56Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:56Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:57Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:57Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:57Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:58Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:01Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:02Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:08Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:09Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:11Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:11Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:12Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:12Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:13Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:13Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:14Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:17Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:17Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:17Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:18Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:21Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:22Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:23Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:23Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:24Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:25Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:25Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:27Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:28Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:28Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:28Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:29Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:41Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:41Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:46Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:46Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:48Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:48Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:48Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:49Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:49Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:13Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:14Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:38:15Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:38:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:38:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:38:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:38:17Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:36Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:36Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:38:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:38:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:38:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:38:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:38:39Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:47Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:48Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:55Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:56Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:38:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:38:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:38:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:38:59Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:00Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:20Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:21Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:23Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:24Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:24Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:25Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:26Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:28Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:28Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:28Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:29Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:29Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:29Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:35Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:36Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:40Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:48Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:49Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:50Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:51Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:51Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:51Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:51Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:52Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:52Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:53Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:53Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:53Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:54Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:54Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:16Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:16Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:21Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:22Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:22Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:23Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:40:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:40:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:40:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:40:24Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:40:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:40:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:40:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:40:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:40:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:40:26Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:52Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:53Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:00Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:00Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:02Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:03Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:04Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:04Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:05Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:05Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:05Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:05Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:06Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:10Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:10Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:12Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:13Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:13Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:13Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:14Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:14Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:15Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:33Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:34Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:35Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:35Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:36Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:36Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:37Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:37Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:37Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:37Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:37Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:39Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:39Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:40Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:40Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:40Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:40Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:41Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:41Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:45Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:46Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:46Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:47Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:48Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:49Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:49Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:49Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:49Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:52Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:53Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:55Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:56Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:56Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:56Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:57Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:42:10Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:42:11Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:42:13Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:42:13Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:42:13Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:42:14Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:42:14Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:42:20Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:42:21Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:42:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:42:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:42:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:42:23Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:42:24Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:42:36Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:42:37Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:42:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:42:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:42:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:42:40Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:42:40Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:43:12Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:43:13Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:43:51Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:43:51Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:43:53Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:43:54Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:43:54Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:43:55Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:43:55Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:44:35Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:44:35Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:44:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:44:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:44:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:44:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:44:40Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:47:11Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:47:11Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:48:36Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:48:37Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:48:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:48:40Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:48:40Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:48:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:48:42Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:57:24Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:57:24Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:57:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:57:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:57:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:57:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:57:27Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:57:51Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:57:51Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:57:53Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:57:54Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:57:54Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:57:55Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:57:55Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:58:41Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:58:42Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:59:13Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:59:14Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:59:15Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:59:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:59:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:59:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:59:17Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:59:28Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:59:29Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:00:07Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:00:08Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:00:10Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:00:11Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:00:11Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:00:12Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:00:13Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:01:24Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:01:25Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:01:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:01:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:01:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:01:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:01:28Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:02:44Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:02:44Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:03:16Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:03:16Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:03:18Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:03:19Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:03:19Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:03:19Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:03:20Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:04:05Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:04:05Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:04:07Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:04:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:04:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:04:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:04:09Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:05:44Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:05:45Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:06:24Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:06:25Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:06:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:06:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:06:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:06:28Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:06:29Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:06:58Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:06:58Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:07:00Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:07:01Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:07:01Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:07:02Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:07:02Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:08:26Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:08:27Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:09:01Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:09:01Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:09:03Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:09:04Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:09:04Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:09:04Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:09:05Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:24:45Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:24:45Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:24:47Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:24:48Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:24:48Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:24:48Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:24:49Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:24:49Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:24:49Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:24:51Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:24:51Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:24:51Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:24:52Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:24:52Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:24:55Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:24:55Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:24:57Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:24:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:24:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:24:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:24:59Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:25:17Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:25:17Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:25:51Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:25:52Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:25:53Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:25:54Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:25:54Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:25:54Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:25:55Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:25:57Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:25:57Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:25:59Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:25:59Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:26:00Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:26:00Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:26:00Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:09Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:09Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:17Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:18Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:26:19Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:26:19Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:26:19Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:26:19Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:26:19Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:30Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:30Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:43Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:43Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:26:45Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:26:45Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:26:46Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:26:46Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:26:47Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:47Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:47Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:14Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:15Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:19Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:19Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:27:21Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:27:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:27:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:27:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:27:23Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:35Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:36Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:27:38Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:27:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:27:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:27:39Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:27:40Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:49Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:49Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:27:51Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:27:51Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:27:51Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:27:52Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:27:52Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:31:07Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:31:07Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:31:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:31:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:31:10Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:31:10Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:31:11Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:33:38Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:33:39Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:33:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:33:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:33:41Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:33:42Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:33:42Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:33:55Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:33:56Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:33:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:33:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:33:58Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:33:59Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:33:59Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:34:03Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:34:04Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:34:06Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:34:06Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:34:06Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:34:07Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:34:07Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:34:08Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:34:12Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:34:12Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:34:13Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:34:13Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:34:15Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:34:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:34:16Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:34:17Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:34:17Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:14Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:14Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:28Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:29Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:43Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:44Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:46Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:46Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:00Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:00Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:02Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:03Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:03Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:03Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:04Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:04Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:05Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:06Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:06Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:08Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:09Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:10Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:12Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:12Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:14Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:14Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:14Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:15Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:15Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:18Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:18Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:20Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:21Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:21Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:21Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:22Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:22Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:23Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:23Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:23Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:24Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:24Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:25Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:26Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:28Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:28Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:29Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:31Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:31Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:31Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:32Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:33Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:34Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:34Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:44Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:44Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:46Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:47Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:47Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:47Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:47Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:47Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:48Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:49Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:49Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:49Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:50Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:50Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:37:23Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:37:23Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:37:25Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:37:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:37:26Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:37:27Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:37:27Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:37:29Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:37:30Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:37:58Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:37:59Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:38:02Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:38:02Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:38:04Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:38:04Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:38:05Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:38:05Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:38:05Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:38:07Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:38:08Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:38:12Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:38:12Z |
| CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:38:14Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:38:14Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:38:14Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:38:15Z |
| CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:38:15Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:38:18Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:38:18Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:38:26Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:38:27Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:38:28Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:38:28Z |
| CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:38:29Z |
| CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:38:30Z |

To render the full report as an HTML document, run:

``` r

crate |>
  report(
    filepath = report_file,
    title = "DataSHIELD Five Safes report",
    render = TRUE,
    overwrite = TRUE
  )
```

## 5. Close the connection

``` r

opalr::opal.logout(con)
```
