# Building an RO-Crate Step by Step

[`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)
(see
[`vignette("getting-started", package = "dsROCrate")`](https://federatedmethods.github.io/dsROCrate/articles/getting-started.md))
builds the whole RO-Crate in one call. This tutorial shows what happens
inside: we create the crate with
[`init()`](https://federatedmethods.github.io/dsROCrate/reference/init.md)
and add the Five Safes one at a time, which is useful to inspect each
component, or to include only some of them.

``` r

library(dsROCrate)
```

## 1. Connect and set the study details

``` r

# server access (administrator account on the demo server)
USERNAME <- "administrator"
USERPASS <- "password"
# credentials of `dsuser`, only used to generate activity in section 3
DSUSERPASS <- "P@ssw0rd"

# Five Safes details
PROJECT <- "CNSIM"
TABLES <- "CNSIM1"
USER <- "dsuser"

con <- opalr::opal.login(
  username = USERNAME,
  password = USERPASS,
  url = SERVER
)
```

**Note:**
[`safe_setting()`](https://federatedmethods.github.io/dsROCrate/reference/safe_setting.md)
and
[`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
need an administrator or a user with the `Audit system` permission, so
use such an account for the whole tutorial. See
[`vignette("audit-permissions", package = "dsROCrate")`](https://federatedmethods.github.io/dsROCrate/articles/audit-permissions.md).

## 2. Initialise the RO-Crate

[`init()`](https://federatedmethods.github.io/dsROCrate/reference/init.md)
creates an empty RO-Crate that follows the
[5s-crate](https://trefx.uk/5s-crate/0.4/) profile (via
[`{rocrateR}`](https://github.com/ResearchObject/ro-crate-r)) and
records the connection and the study details. The next functions read
them from the crate, so you only write them once.

``` r

crate <- con |>
  init(project = PROJECT, tables = TABLES, user = USER)

crate_summary(crate)
```

| Type         | Entities |
|:-------------|---------:|
| CreativeWork |        2 |
| Dataset      |        1 |

## 3. Generate some activity (optional)

*Safe Output* is built from the server’s DataSHIELD logs, so there must
be recent activity from the audited user. If you are using your own
server and already have activity, skip this section. Here we log in as
`dsuser`, assign a table and run two functions:

``` r

# registers the OpalDriver class in the current session
DSOpal::Opal()

builder <- DSI::newDSLoginBuilder()
builder$append(
  server = "study1",
  url = SERVER,
  user = USER,
  password = DSUSERPASS,
  driver = "OpalDriver"
)
conns <- DSI::datashield.login(logins = builder$build())
#> 
#> Logging into the collaborating servers

DSI::datashield.assign.table(
  conns["study1"],
  symbol = "dsROCrate_test",
  table = paste0(PROJECT, ".", TABLES[1]),
  errors.print = TRUE
)
dsBaseClient::ds.ls(datasources = conns["study1"])
dsBaseClient::ds.summary("dsROCrate_test", datasources = conns["study1"])

DSI::datashield.logout(conns)
```

The packages [DSI](https://github.com/datashield/DSI/),
[DSOpal](https://github.com/datashield/DSOpal/) and `{dsBaseClient}` are
needed for this section.

## 4. Add the Five Safes

Run
[`safe_people()`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md)
first: the later steps use the people in the crate to leave
administrator and auditor accounts out of the permissions they record.

### Safe People

Adds a `Person` entity for the user and sets them as the author of the
crate.

``` r

crate <- crate |> safe_people()

crate_summary(crate)
```

| Type         | Entities |
|:-------------|---------:|
| CreativeWork |        2 |
| Dataset      |        1 |
| Person       |        1 |

### Safe Project

Adds the `Project` entity and links it to its members. A user is a
member of the project when they hold a direct user permission on the
project, or on any of the audited tables or resources; permissions
granted through groups are not expanded.
[`safe_people()`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md)
uses the same definition, so the result does not depend on which of the
two functions is called first.

``` r

crate <- crate |> safe_project()

crate_summary(crate)
```

| Type         | Entities |
|:-------------|---------:|
| CreativeWork |        2 |
| Dataset      |        1 |
| Person       |        1 |
| Project      |        1 |

### Safe Data

Adds the tables (and resources) of the project, who may access them, and
the lineage between resources and tables, when available.

``` r

crate <- crate |> safe_data()

crate_summary(crate)
```

| Type         | Entities |
|:-------------|---------:|
| CreativeWork |        2 |
| Dataset      |        2 |
| Person       |        1 |
| Project      |        1 |
| ReadAction   |        1 |

### Safe Setting

Adds the disclosure control settings and the software installed on the
server.

``` r

crate <- crate |> safe_setting()

crate_summary(crate)
```

| Type                | Entities |
|:--------------------|---------:|
| CreativeWork        |       11 |
| Dataset             |        2 |
| Person              |        1 |
| Project             |        1 |
| PropertyValue       |       11 |
| ReadAction          |        1 |
| SoftwareApplication |        4 |

### Safe Output

Adds the logs of the user’s DataSHIELD operations in a period of time
(default: the last 24 hours), and a table that maps each operation to
the symbols, tables and columns it used. Set the period with `logs_from`
and `logs_to`.

``` r

crate <- crate |>
  safe_output(
    logs_from = Sys.time() - 24 * 60^2,
    logs_to = Sys.time()
  )
#>  Found 500 records... Found 1000 records... Found 1500 records... Found 2000 records... Found 2026 records... Imported 2026 records. Simplifying...
#> Warning: A `path` wasn't provided! The logs will be included in the RO-Crate
#> object, under the `content` tag!

crate_summary(crate)
```

| Type                | Entities |
|:--------------------|---------:|
| CreativeWork        |       11 |
| Dataset             |        2 |
| File                |        2 |
| Person              |        1 |
| Project             |        1 |
| PropertyValue       |       11 |
| ReadAction          |        1 |
| SoftwareApplication |        4 |

If no `path` was given to
[`init()`](https://federatedmethods.github.io/dsROCrate/reference/init.md),
the logs are stored inside the crate and
[`safe_output()`](https://federatedmethods.github.io/dsROCrate/reference/safe_output.md)
warns you about it. To store them as files instead, call
`init(..., path = "path/to/directory")`.

You can inspect the complete crate with `print(crate)`.

## 5. Save the RO-Crate

The crate can be stored as an RO-Crate bag/archive with
[`rocrateR::bag_rocrate()`](https://rdrr.io/pkg/rocrateR/man/bag_rocrate.html):

``` r

# temporary directory, only for demo purposes
tmp_path_bag <- file.path(tempdir(), "dsROCrate-building-crates")
dir.create(tmp_path_bag, showWarnings = FALSE)

path_to_rocrate_bag <- crate |>
  rocrateR::bag_rocrate(path = tmp_path_bag, overwrite = TRUE)
#> RO-Crate successfully 'bagged'!
#> For details, see: /tmp/RtmpgXMkaM/dsROCrate-building-crates/rocrate-bc41f873d529104cf6b8dedb22b42e89.zip
```

and its contents explored with:

``` r

path_to_rocrate_bag |>
  rocrateR::unbag_rocrate(
    output = file.path(tmp_path_bag, "ROC"),
    quiet = TRUE
  ) |>
  fs::dir_tree()
#> /tmp/RtmpgXMkaM/dsROCrate-building-crates/ROC
#> ├── bag-info.txt
#> ├── bagit.txt
#> ├── data
#> │   ├── 20261216T143818-dslogs-dsuser.log
#> │   ├── 20261216T143822-dslogs-dsuser_mappings.csv
#> │   └── ro-crate-metadata.json
#> ├── manifest-sha512.txt
#> └── tagmanifest-sha512.txt
```

**Note:** the crate also keeps the server connection in its attributes
(so that the `safe_*()` functions need no `connection` argument). It is
not written to the bag, but avoid saving the R object with
[`saveRDS()`](https://rdrr.io/r/base/readRDS.html); save the bag
instead.

## 6. Close the connection and clean up

``` r

opalr::opal.logout(con)
unlink(tmp_path_bag, recursive = TRUE, force = TRUE)
```

Next: turn the crate into a report with
[`report()`](https://federatedmethods.github.io/dsROCrate/reference/report.md),
see
[`vignette("getting-started", package = "dsROCrate")`](https://federatedmethods.github.io/dsROCrate/articles/getting-started.md).
