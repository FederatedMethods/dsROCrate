# Safe Project details

Safe Project details for the RO-Crate.

## Usage

``` r
safe_project(x, ...)

# S3 method for class 'ArmadilloCredentials'
safe_project(
  x,
  ...,
  profile = "default",
  project = NULL,
  rocrate = rocrateR::rocrate_5s(),
  asset_id_suffix = "#asset:",
  project_id_suffix = "#project:",
  path = NULL,
  resources = NULL,
  tables = NULL,
  user = NULL
)

# S3 method for class 'character'
safe_project(
  x,
  ...,
  asset_id_suffix = "#asset:",
  project_id_suffix = "#project:",
  connection = NULL,
  path = NULL,
  profile = "default",
  project = NULL,
  resources = NULL,
  tables = NULL,
  user = NULL
)

# S3 method for class 'opal'
safe_project(
  x,
  ...,
  profile = "default",
  project = NULL,
  rocrate = rocrateR::rocrate_5s(),
  asset_id_suffix = "#asset:",
  project_id_suffix = "#project:",
  path = NULL,
  resources = NULL,
  tables = NULL,
  user = NULL
)

# S3 method for class 'rocrate'
safe_project(
  x,
  ...,
  asset_id_suffix = "#asset:",
  project_id_suffix = "#project:",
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

- profile:

  String with profile name.

- project:

  String with the name of the Safe Project.

- rocrate:

  RO-Crate object. Optional, if `x` is either an RO-Crate object or a
  path to a valid RO-Crate. If so, then `connection` is required
  (default:
  [`rocrateR::rocrate_5s()`](https://rdrr.io/pkg/rocrateR/man/rocrate_5s.html)).

- asset_id_suffix:

  String with ID suffix for the tables/datasets entities in the RO-Crate
  (default: `"#asset:"`).

- project_id_suffix:

  String with ID suffix for the project entities in the RO-Crate
  (default: `"#project:"`).

- path:

  String with path pointing to the root of the RO-Crate. This will be
  used to store log files. If not provided, logs will be stored within
  the RO-Crate returned by this function.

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

- connection:

  Connection object for the 'DataSHIELD' server where the values will be
  extracted from (e.g., OBiBa's Opal). Optional, if `x` is set to a
  connection object. If so, then `rocrate` is required.

## Value

Updated RO-Crate object with Safe Project information.

## Details

Data must be used ethically, for research that delivers clear public
benefit.

As part of their application, researchers are asked to provide an
overview of their project, including how the data will be used and what
outputs will be achieved. This allows data providers to make an informed
decision about whether they are comfortable preparing data for the
researcher to use for ethical purposes serving a public good.

A user is a member of the project when they hold a direct user
permission on the project, or on any of the audited tables or resources
(all of them, if `tables` and `resources` are not given). Permissions
granted through groups are not expanded. This definition is also used by
[`safe_people()`](https://federatedmethods.github.io/dsROCrate/reference/safe_people.md),
so the order in which both functions are called does not change who is
linked to the project.
