# Create an RO-Crate report

Create an RO-Crate report that follows the Five Safes framework. This
report includes a graphical overview of an audit crate (run
[`audit()`](https://federatedmethods.github.io/dsROCrate/reference/audit.md)
first).

## Usage

``` r
report(x, ...)

# S3 method for class 'ArmadilloCredentials'
report(x, ...)

# S3 method for class 'character'
report(
  x,
  ...,
  title = "DataSHIELD Report",
  filepath = tempfile(fileext = ".md"),
  render = TRUE,
  doc_format = "html",
  overwrite = FALSE,
  include_user_perm = TRUE,
  diag_title = "DataSHIELD server",
  max_line_length = 200
)

# S3 method for class 'list'
report(
  x,
  ...,
  title = "DataSHIELD Report",
  filepath = tempfile(fileext = ".md"),
  render = TRUE,
  doc_format = "html",
  overwrite = FALSE,
  include_user_perm = TRUE,
  diag_title = "DataSHIELD server",
  max_line_length = 200
)

# S3 method for class 'rocrate'
report(
  x,
  ...,
  title = "DataSHIELD Report",
  filepath = tempfile(fileext = ".md"),
  render = TRUE,
  doc_format = "html",
  overwrite = FALSE,
  include_user_perm = TRUE,
  diag_title = "DataSHIELD server",
  max_line_length = 200
)
```

## Source

- Research Data Scotland, 2025. "What is the Five Safes framework?".
  <https://www.researchdata.scot/engage-and-learn/data-explainers/>

## Arguments

- x:

  This can be an RO-Crate
  ([rocrate](https://rdrr.io/pkg/rocrateR/man/rocrate.html) class) or a
  string with the path to an RO-Crate.

- ...:

  Further arguments passed on to the methods, which are documented as
  separate arguments below.

- title:

  String with title for the report (default: 'DataSHIELD Report').

- filepath:

  String with file path for Markdown report with the summary of the
  given object, `x`.

- render:

  Boolean flag to indicate whether to render the markdown report.

- doc_format:

  String with file format for the markdown report.

- overwrite:

  Boolean flag to indicate whether to overwrite a previous version of
  markdown report.

- include_user_perm:

  Boolean flag to indicate whether to include user permissions in the
  report overview's diagram.

- diag_title:

  String with title for the 'root' of the diagram (default: 'DataSHIELD
  server').

- max_line_length:

  Integer with the maximum number of characters per line in the RO-Crate
  to be printed in the report.

## Value

This function generates/returns few components:

- An RO-Crate report as a markdown (.md) file, stored in `filepath`.

- A rendered report, IF `render = TRUE`, also stored in `filepath`.
  Valid formats are:

  - **HTML:** this is a self-contained webpage with all the report
    details. Set `doc_format` to either `"html"` or `"html_document"`.

  - **PDF:** this is a self-contained file with all the report details.
    Set `doc_format` to either `"pdf"` or `"pdf_document"`.

- A list (return invisibly) containing the following elements:

  - `overview_diagram`: List with overview diagram, see
    [vtree::vtree](https://rdrr.io/pkg/vtree/man/vtree.html) for further
    details.

  - `overview_data`: Data frame with 'tidy' version of the data used to
    create the diagram.

  - `safe_people`: Data frame with safe people details.

  - `safe_project`: Data frame with safe project details.

  - `safe_data`: Data frame with safe data details.

  - `safe_data_permissions`: Data frame with safe data permissions.

  - `safe_setting`: Data frame with safe setting details.

  - `safe_output`: Data frame with safe output details.
