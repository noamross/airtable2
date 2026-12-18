# Seed the \_description table from the output of air_describe

Takes a descriptive metadata table and upserts it into a designated
table within the same base. Run this **once** to initialise the
descriptive metadata store, then edit the table in Airtable.

## Usage

``` r
air_describe_init(
  desc_dataframe,
  base_id = NULL,
  desc_table = "_description",
  .token = NULL
)
```

## Arguments

- desc_dataframe:

  Data.frame with descriptive metadata for the base, as returned by
  [`air_describe()`](https://noamross.github.io/airtable2/reference/air_describe.md).

- base_id:

  Base ID (e.g., `"appXXXXXX"`). If `NULL`, uses the session default set
  by
  [`air_set_base()`](https://noamross.github.io/airtable2/reference/air_set_base.md)
  or the `AIRTABLE_BASE_ID` environment variable.

- desc_table:

  Name of the table to store metadata in. Default `"_description"`.

- .token:

  Personal access token (resolved via
  [`air_token()`](https://noamross.github.io/airtable2/reference/air_token.md)
  if `NULL`).

## Value

Invisible upsert result.

## Examples

``` r
if (FALSE) { # \dontrun{
# Initialise the _description table
air_describe_init(air_describe(title = "My Base"), "appXXXXXX")
# Or, with a session default base: air_set_base("appXXXXXX")

# Use a custom table name
air_describe_init(
  air_describe(title = "My Base"),
  "appXXXXXX",
  desc_table = "descriptive_metadata"
)
} # }
```
