# Safe Output details

Safe Output details for the RO-Crate.

## Usage

``` r
safe_output(x, ...)

# S3 method for class 'ArmadilloCredentials'
safe_output(x, ...)

# S3 method for class 'character'
safe_output(
  x,
  ...,
  logs_to = Sys.time(),
  logs_from = logs_to - 24 * 60^2,
  connection = NULL,
  path = NULL,
  profile = "default",
  project = NULL,
  resources = NULL,
  tables = NULL,
  user = NULL
)

# S3 method for class 'opal'
safe_output(
  x,
  ...,
  rocrate = rocrateR::rocrate_5s(),
  path = NULL,
  user = NULL,
  logs_to = Sys.time(),
  logs_from = logs_to - 24 * 60^2,
  profile = "default",
  project = NULL,
  resources = NULL,
  tables = NULL
)

# S3 method for class 'rocrate'
safe_output(
  x,
  ...,
  logs_to = Sys.time(),
  logs_from = logs_to - 24 * 60^2,
  connection = get_crate_context(x, "connection"),
  path = get_crate_context(x, "path"),
  profile = get_crate_context(x, "profile"),
  project = get_crate_context(x, "project"),
  resources = get_crate_context(x, "resources"),
  tables = get_crate_context(x, "tables"),
  user = get_crate_context(x, "user")
)
```

## Source

- Research Data Scotland, 2025. "What is the Five Safes framework?".
  <https://www.researchdata.scot/engage-and-learn/data-explainers/>

## Arguments

- x:

  This can be a connection to a 'DataSHIELD' server (e.g., object with
  the `opal` or `ArmadilloCredentials` classes), an RO-Crate
  ([rocrate](https://rdrr.io/pkg/rocrateR/man/rocrate.html) class) or a
  string with the path to an RO-Crate.

- ...:

  Further arguments passed on to the methods, which are documented as
  separate arguments below.

- logs_to:

  Upper limit timestamp to filter out the outputs generated (default:
  [`Sys.time()`](https://rdrr.io/r/base/Sys.time.html), current system
  time).

- logs_from:

  Lower limit timestamp to filter out the outputs generated (default:
  `Sys.time() - 24 * 60 ^ 2`, last 24 hours).

- connection:

  Connection object for the 'DataSHIELD' server where the values will be
  extracted from (e.g., OBiBa's Opal). Optional, if `x` is set to a
  connection object. If so, then `rocrate` is required.

- path:

  String with path pointing to the root of the RO-Crate. This will be
  used to store log files. If not provided, logs will be stored within
  the RO-Crate returned by this function.

- profile:

  String with profile name.

- project:

  String with the name of the [Safe
  Project](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md).

- resources:

  Vector of strings with the names of the resources, part of `project`.
  Optional, if not provided, all the resources associated to `project`
  will be included in the RO-Crate.

- tables:

  Vector of strings with the names of the tables/datasets, part of
  `project`. Optional, if not provided, all the tables/datasets
  associated to `project` will be included in the RO-Crate.

- user:

  List (or [entity](https://rdrr.io/pkg/rocrateR/man/entity.html)
  object) with details for the Safe People, it must include `@id` and
  `name` entries. Alternatively, this can be a string with the `name` of
  the current user.

- rocrate:

  RO-Crate object. Optional, if `x` is either an RO-Crate object or a
  path to a valid RO-Crate. If so, then `connection` is required
  (default:
  [`rocrateR::rocrate_5s()`](https://rdrr.io/pkg/rocrateR/man/rocrate_5s.html)).

## Value

Updated RO-Crate object with Safe Outputs information.

## Details

All research outputs are checked to ensure individuals cannot be
identified even in the public domain.

This means the other four Safes no longer apply.

Before outputs are released from the TRE, they are checked to make sure
it is reasonably unlikely that any individuals can be identified on
publication. Compliance with the Digital Economy Act also requires that
the TRE applies methods and standards for output checking that are
accredited by the UK Statistics Authority.
