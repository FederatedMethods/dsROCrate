# Safe People details

Safe People details for the RO-Crate.

## Usage

``` r
safe_people(x, ...)

# S3 method for class 'ArmadilloCredentials'
safe_people(x, ...)

# S3 method for class 'character'
safe_people(
  x,
  ...,
  set_author = TRUE,
  set_project = TRUE,
  user_id_suffix = "#person:",
  connection = NULL,
  path = NULL,
  profile = "default",
  project = NULL,
  resources = NULL,
  tables = NULL,
  user = NULL
)

# S3 method for class 'opal'
safe_people(
  x,
  ...,
  rocrate = rocrateR::rocrate_5s(),
  user = NULL,
  user_id_suffix = "#person:",
  set_author = TRUE,
  set_project = TRUE,
  path = NULL,
  profile = "default",
  project = NULL,
  resources = NULL,
  tables = NULL
)

# S3 method for class 'rocrate'
safe_people(
  x,
  ...,
  set_author = TRUE,
  set_project = TRUE,
  user_id_suffix = "#person:",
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

- set_author:

  Boolean flag to indicate if the current user should be set as the
  author of the RO-Crate.

- set_project:

  Boolean flag to indicate if any `Project` entities found in `x` should
  be linked to the Safe People entity, when the user is a member of the
  project (see the details in
  [`safe_project()`](https://federatedmethods.github.io/dsROCrate/reference/safe_project.md)).

- user_id_suffix:

  String with ID suffix for the people/user entities in the RO-Crate
  (default: `"#person:"`).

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

Updated RO-Crate object with Safe People information.

## Details

Researchers must be accredited and trained before accessing the data
that has been prepared for them.

The access service provider may require the researcher to sign a
statement that they know and understand the regulations of the TRE.
