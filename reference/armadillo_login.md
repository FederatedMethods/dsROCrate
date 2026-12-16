# Login to a MOLGENIS' Armadillo server

Login to a MOLGENIS' Armadillo server. Wrapper for the function
[`DSMolgenisArmadillo::armadillo.get_credentials()`](https://molgenis.github.io/molgenis-r-datashield/reference/armadillo.get_credentials.html).

## Usage

``` r
armadillo_login(server)
```

## Arguments

- server:

  the URL of the Armadillo server

## Value

MOLGENIS' Armadillo connection object.

## Examples

``` r
if (FALSE) { # \dontrun{
armadillo_login("https://armadillo-playground.molgenis.net/")
} # }
```
