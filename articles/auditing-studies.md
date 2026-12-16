# Auditing Studies Across Several Servers

A federated study usually spans several DataSHIELD servers (sites). Both
[`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)
and
[`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
accept a **named list** of connections, one per site, and return one
audit per element plus a combined report.

If you have not used
[`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)
and
[`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md)
before, start with
[`vignette("getting-started", package = "dsROCrate")`](https://federatedmethods.github.io/dsROCrate/articles/getting-started.md).

``` r

library(dsROCrate)
```

## 1. Connect to each site

In a real study, each connection points to a different server. To keep
this example self-contained, we open two connections to the same demo
server and name them as if they were two sites. Use an administrator or
`Audit system` account at every site.

``` r

USERNAME <- "administrator"
USERPASS <- "password"

cons <- list(
  site_a = opalr::opal.login(USERNAME, USERPASS, url = SERVER),
  site_b = opalr::opal.login(USERNAME, USERPASS, url = SERVER)
)
```

## 2. Audit the study

The arguments of
[`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)
are applied to every site, so the project (and, if given, the user and
tables) must exist in each of them.

``` r

study_audit <- cons |>
  audit(project = "CNSIM", tables = "CNSIM1", user = "dsuser")
#>  Found 500 records... Found 1000 records... Found 1500 records... Found 1983 records... Imported 1983 records. Simplifying...
#>  Found 500 records... Found 1000 records... Found 1500 records... Found 1991 records... Imported 1991 records. Simplifying...

# one RO-Crate per site
names(study_audit)
#> [1] "site_a" "site_b"

print(study_audit$site_a)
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
#>           "@id": "20261216T143757-dslogs-dsuser.log"
#>         },
#>         {
#>           "@id": "20261216T143801-dslogs-dsuser_mappings.csv"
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

## 3. Create a study report

As for a single crate, we can first generate only the contents of the
report:

``` r

report_file <- tempfile(fileext = ".Rmd")

study_parts <- study_audit |>
  report(filepath = report_file, render = FALSE)
#> 1 'Author' entity was found!
#> 1 asset entity was found!
#> 1 'Project' entity was found!
#> 22 'CreativeWork', 'PropertyValue' OR 'SoftwareApplication' entities were found!
#> 2 'File' entities were found!
#> 1 'Author' entity was found!
#> 1 asset entity was found!
#> 1 'Project' entity was found!
#> 22 'CreativeWork', 'PropertyValue' OR 'SoftwareApplication' entities were found!
#> 2 'File' entities were found!

# overview diagram
study_parts$overview_diagram
```

``` r


# overview table (Safe People, Safe Project and Safe Data)
knitr::kable(study_parts$overview_data)
```

| Server | Project | Data | Access Level | People | Function | Timestamp |
|:---|:---|:---|:---|:---|:---|:---|
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T05:12:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T05:12:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T05:12:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T05:12:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T05:12:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T05:12:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T05:12:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T10:51:33Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T10:51:34Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T10:51:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T10:51:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T10:51:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T10:51:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T10:51:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T10:53:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T10:53:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T10:53:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T10:53:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T10:53:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T10:53:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T10:53:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T10:53:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T10:53:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T11:25:30Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T11:25:30Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T11:25:31Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T11:25:32Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T11:25:32Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T11:25:32Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T11:25:32Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:49:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:49:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:49:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:49:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:49:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:49:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:49:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:50:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:50:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:50:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:50:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:50:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:50:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:50:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:50:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:50:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:50:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:50:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:50:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:50:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:50:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:50:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:50:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:54:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:54:50Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:54:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:54:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:54:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:54:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:54:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:06:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:06:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:06:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:06:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:06:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:06:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:06:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:10:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:10:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:10:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:10:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:10:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:10:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:10:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:11:32Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:11:33Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:11:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:11:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:11:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:11:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:11:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:11:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:11:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:11:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:11:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:11:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:11:44Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:11:44Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:11:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:11:56Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:11:57Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:11:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:11:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:11:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:11:59Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:12:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:12:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:12:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:12:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:12:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:12:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:12:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:12:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:12:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:12:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:12:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:12:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:12:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:12:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:12:44Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:18Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:20Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:20Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:33Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:34Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:14:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:14:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:14:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:14:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:15:02Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:15:02Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:15:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:15:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:15:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:15:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:15:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:15:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:15:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:15:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:15:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:15:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:15:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:15:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:19:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:19:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:19:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:19:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:19:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:19:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:19:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:22:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:22:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:22:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:22:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:22:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:22:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:22:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:23:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:23:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:23:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:23:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:23:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:23:30Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:23:31Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:27:45Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:27:45Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:27:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:27:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:27:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:27:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:27:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:34:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:34:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:34:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:34:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:34:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:34:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:34:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:10Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:18Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:20Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:20Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:30Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:30Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:31Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:31Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:11Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:33Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:34Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:44Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:56Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:56Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:57Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:57Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:57Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:01Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:02Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:11Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:11Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:18Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:38:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:38:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:38:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:38:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:38:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:38:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:38:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:38:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:38:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:38:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:56Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:38:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:38:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:38:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:38:59Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:00Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:20Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:50Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:40:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:40:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:40:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:40:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:40:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:40:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:40:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:40:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:40:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:40:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:00Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:00Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:02Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:03Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:10Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:10Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:33Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:34Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:45Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:56Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:56Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:56Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:57Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:42:10Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:42:11Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:42:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:42:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:42:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:42:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:42:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:42:20Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:42:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:42:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:42:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:42:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:42:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:42:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:42:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:42:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:42:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:42:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:42:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:42:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:42:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:43:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:43:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:43:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:43:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:43:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:43:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:43:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:43:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:43:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:44:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:44:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:44:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:44:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:44:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:44:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:44:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:47:11Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:47:11Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:48:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:48:37Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:48:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:48:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:48:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:48:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:48:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:57:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:57:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:57:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:57:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:57:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:57:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:57:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:57:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:57:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:57:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:57:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:57:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:57:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:57:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:58:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:58:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:59:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:59:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:59:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:59:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:59:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:59:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:59:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:59:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:59:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:00:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:00:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:00:10Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:00:11Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:00:11Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:00:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:00:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:01:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:01:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:01:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:01:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:01:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:01:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:01:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:02:44Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:02:44Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:03:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:03:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:03:18Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:03:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:03:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:03:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:03:20Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:04:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:04:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:04:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:04:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:04:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:04:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:04:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:05:44Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:05:45Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:06:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:06:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:06:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:06:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:06:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:06:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:06:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:06:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:06:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:07:00Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:07:01Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:07:01Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:07:02Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:07:02Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:08:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:08:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:09:01Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:09:01Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:09:03Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:09:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:09:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:09:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:09:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:24:45Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:24:45Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:24:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:24:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:24:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:24:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:24:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:24:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:24:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:24:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:24:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:24:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:24:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:24:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:24:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:24:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:24:57Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:24:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:24:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:24:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:24:59Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:25:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:25:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:25:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:25:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:25:53Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:25:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:25:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:25:54Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:25:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:25:57Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:25:57Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:25:59Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:25:59Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:26:00Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:26:00Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:26:00Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:18Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:26:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:26:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:26:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:26:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:26:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:30Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:30Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:26:45Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:26:45Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:26:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:26:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:26:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:19Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:27:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:27:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:27:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:27:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:27:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:35Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:36Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:27:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:27:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:27:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:27:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:27:40Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:27:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:27:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:27:51Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:27:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:27:52Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:31:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:31:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:31:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:31:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:31:10Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:31:10Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:31:11Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:33:38Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:33:39Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:33:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:33:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:33:41Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:33:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:33:42Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:33:55Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:33:56Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:33:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:33:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:33:58Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:33:59Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:33:59Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:34:03Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:34:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:34:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:34:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:34:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:34:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:34:07Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:34:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:34:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:34:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:34:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:34:13Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:34:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:34:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:34:16Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:34:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:34:17Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:43Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:44Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:00Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:00Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:02Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:03Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:03Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:03Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:04Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:05Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:06Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:08Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:09Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:10Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:12Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:14Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:15Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:18Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:18Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:20Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:21Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:22Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:24Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:28Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:31Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:31Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:31Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:32Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:33Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:34Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:34Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:44Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:44Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:46Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:47Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:48Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:49Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:50Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:50Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:37:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:37:23Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:37:25Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:37:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:37:26Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:37:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:37:27Z |
| site_a | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:37:29Z |
| site_a | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:37:30Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T05:12:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T05:12:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T05:12:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T05:12:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T05:12:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T05:12:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T05:12:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T10:51:33Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T10:51:34Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T10:51:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T10:51:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T10:51:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T10:51:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T10:51:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T10:53:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T10:53:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T10:53:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T10:53:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T10:53:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T10:53:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T10:53:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T10:53:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T10:53:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T11:25:30Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T11:25:30Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T11:25:31Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T11:25:32Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T11:25:32Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T11:25:32Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T11:25:32Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:49:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:49:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:49:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:49:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:49:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:49:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:49:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:50:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:50:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:50:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:50:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:50:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:50:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:50:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:50:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:50:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:50:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:50:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:50:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:50:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:50:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:50:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:50:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T12:54:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T12:54:50Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T12:54:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T12:54:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T12:54:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T12:54:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T12:54:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:06:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:06:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:06:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:06:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:06:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:06:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:06:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:10:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:10:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:10:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:10:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:10:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:10:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:10:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:11:32Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:11:33Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:11:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:11:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:11:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:11:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:11:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:11:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:11:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:11:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:11:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:11:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:11:44Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:11:44Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:11:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:11:56Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:11:57Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:11:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:11:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:11:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:11:59Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:12:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:12:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:12:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:12:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:12:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:12:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:12:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:12:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:12:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:12:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:12:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:12:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:12:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:12:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:12:44Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:12:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:12:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:18Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:20Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:20Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:33Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:34Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:13:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:13:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:13:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:13:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:13:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:13:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:13:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:14:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:14:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:14:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:14:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:15:02Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:15:02Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:15:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:15:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:15:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:15:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:15:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:15:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:15:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:15:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:15:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:15:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:15:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:15:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:19:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:19:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:19:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:19:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:19:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:19:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:19:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:22:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:22:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:22:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:22:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:22:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:22:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:22:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:23:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:23:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:23:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:23:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:23:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:23:30Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:23:31Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:27:45Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:27:45Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:27:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:27:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:27:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:27:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:27:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:34:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:34:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:34:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:34:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:34:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:34:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:34:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:10Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:18Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:20Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:20Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:35:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:35:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:35:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:35:30Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:35:30Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:35:31Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:35:31Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:11Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:33Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:34Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:44Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:36:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:36:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:56Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:36:56Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:36:57Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:36:57Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:36:57Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:36:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:01Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:02Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:11Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:11Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:18Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:37:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:37:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:37:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:37:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:37:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:37:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:37:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:38:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:38:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:38:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:38:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:38:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:38:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:38:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:38:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:38:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:38:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:38:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:38:56Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:38:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:38:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:38:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:38:59Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:00Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:20Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:50Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:39:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:39:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:39:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:39:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:39:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:39:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:39:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:40:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:40:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:40:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:40:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:40:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:40:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:40:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:40:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:40:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:40:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:40:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:40:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:00Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:00Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:02Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:03Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:10Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:10Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:33Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:34Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:45Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:41:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:41:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:41:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:41:56Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:41:56Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:41:56Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:41:57Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:42:10Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:42:11Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:42:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:42:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:42:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:42:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:42:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:42:20Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:42:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:42:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:42:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:42:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:42:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:42:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:42:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:42:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:42:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:42:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:42:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:42:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:42:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:43:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:43:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:43:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:43:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:43:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:43:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:43:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:43:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:43:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:44:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:44:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:44:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:44:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:44:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:44:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:44:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:47:11Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:47:11Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:48:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:48:37Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:48:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:48:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:48:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:48:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:48:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:57:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:57:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:57:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:57:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:57:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:57:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:57:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:57:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:57:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:57:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:57:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:57:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:57:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:57:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:58:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:58:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:59:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:59:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T13:59:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T13:59:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T13:59:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T13:59:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T13:59:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T13:59:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T13:59:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:00:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:00:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:00:10Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:00:11Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:00:11Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:00:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:00:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:01:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:01:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:01:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:01:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:01:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:01:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:01:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:02:44Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:02:44Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:03:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:03:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:03:18Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:03:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:03:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:03:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:03:20Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:04:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:04:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:04:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:04:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:04:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:04:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:04:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:05:44Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:05:45Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:06:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:06:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:06:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:06:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:06:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:06:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:06:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:06:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:06:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:07:00Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:07:01Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:07:01Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:07:02Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:07:02Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:08:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:08:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:09:01Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:09:01Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:09:03Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:09:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:09:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:09:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:09:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:24:45Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:24:45Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:24:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:24:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:24:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:24:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:24:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:24:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:24:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:24:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:24:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:24:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:24:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:24:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:24:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:24:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:24:57Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:24:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:24:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:24:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:24:59Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:25:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:25:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:25:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:25:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:25:53Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:25:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:25:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:25:54Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:25:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:25:57Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:25:57Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:25:59Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:25:59Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:26:00Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:26:00Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:26:00Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:18Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:26:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:26:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:26:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:26:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:26:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:30Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:30Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:26:45Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:26:45Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:26:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:26:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:26:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:26:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:26:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:19Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:27:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:27:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:27:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:27:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:27:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:35Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:36Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:27:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:27:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:27:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:27:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:27:40Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:27:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:27:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:27:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:27:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:27:51Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:27:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:27:52Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:31:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:31:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:31:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:31:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:31:10Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:31:10Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:31:11Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:33:38Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:33:39Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:33:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:33:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:33:41Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:33:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:33:42Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:33:55Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:33:56Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:33:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:33:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:33:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:33:59Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:33:59Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:34:03Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:34:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:34:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:34:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:34:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:34:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:34:07Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:34:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:34:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:34:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:34:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:34:13Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:34:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:34:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:34:16Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:34:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:34:17Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:43Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:44Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:35:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:35:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:00Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:00Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:02Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:03Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:03Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:03Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:04Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:05Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:06Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:08Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:09Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:10Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:12Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:14Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:15Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:18Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:18Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:20Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:21Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:22Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:24Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:28Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:31Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:31Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:31Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:32Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:33Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:34Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:34Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:44Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:44Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:46Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:36:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:36:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:47Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:48Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:36:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:36:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:36:49Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:36:50Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:36:50Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:37:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:37:23Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | base::exists | 2026-12-16T14:37:25Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::classDS | 2026-12-16T14:37:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::isValidDS | 2026-12-16T14:37:26Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::dimDS | 2026-12-16T14:37:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | dsBase::colnamesDS | 2026-12-16T14:37:27Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:37:29Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:37:30Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:37:58Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:37:59Z |
| site_b | CNSIM | CNSIM1 | read | dsuser |  | 2026-12-16T14:38:02Z |
| site_b | CNSIM | CNSIM1 | read | dsuser | DSI::datashield.assign.table | 2026-12-16T14:38:02Z |

and render the full report (HTML) with:

``` r

study_audit |>
  report(
    filepath = report_file,
    title = "DataSHIELD study audit",
    render = TRUE,
    overwrite = TRUE
  )
```

## 4. Close the connections

``` r

invisible(lapply(cons, opalr::opal.logout))
```
