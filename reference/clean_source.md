# Clean extracted or disaggregated source records row-for-row.

Clean extracted or disaggregated source records row-for-row.

## Usage

``` r
clean_source(
  config_path,
  extracted_file = NULL,
  cleaned_destination = "{project_root}/cleaned/{state}/{vintage}_{years}",
  force = FALSE,
  schema_path = file.path(project_root(), "datapackage.json"),
  source_table_id = NULL
)
```

## Arguments

- config_path:

  Source YAML path.

- extracted_file:

  Optional upstream RDS path for legacy configs (the disaggregated
  artifact when configured, extraction otherwise). For inline source
  tables, an explicit path is a directory of table-ID RDS files.

- cleaned_destination:

  Directory template for cleaned artifacts.

- force:

  Bypass a valid cache entry, but not safety checks.

- schema_path:

  Path to the release Data Package schema. Defaults to
  `datapackage.json` in project root.

- source_table_id:

  Optional effective source table ID. All sibling configs are validated
  before selection; by default all tables run. A runtime error retains
  successful keyed results in its `results` field.

## Value

A list keyed by source ID, with each entry containing artifact paths,
status, and record count.

## Details

`clean$rules` is a mapping keyed by output field. Fields absent from the
release schema are temporary rule inputs and are omitted from the
artifact. Temporary fields are scalar text; corrections target release
fields only. Each rule has a `type` and rule-specific arguments, but no
repeated `field` declaration. Raw `source`/`sources` inputs use source
column names, cleaned the same way as extracted columns; `@field` refers
to another rule, including one declared later. Dependencies are resolved
before records are evaluated; each field runs once per record. Types
include copy, clean_text, regex, constant, default, map, concat, number,
date, concat_date, date_from_excel, time, date_year, date_month, age,
and race. `clean_text` trims whitespace, removes leading and trailing
punctuation, converts to uppercase, and maps empty text to missing.
`date` uses a lubridate order such as `mdy` or `dmy_hms`; `concat_date`
uses named year, month, and day sources. Excel serial rules obtain their
epoch from the source workbook, never from rule configuration. A `regex`
rule extracts a capture (named group or 1-based group number) from a raw
source or cleaned reference. `allow_empty: true` permits an empty
capture as `""`. Blank input yields missing; a nonmatch still fails.
Rule failures are recorded by locator and field; corrections run after
all rules and resolve only failures for that same locator and field.
Dependent rules are not re-evaluated after corrections. Alternatively
`clean$script` names a trusted repository-local R script defining
`clean_records(records)`, where `records` is the extracted data frame.
Scripts may accept a second `source_config` argument to receive the
effective table config with file metadata. One-argument scripts continue
to work. Scripts should not download data or modify other files; they
are reviewable code, not sandboxed. `clean$corrections` contains
record_locator, field, replacement, and reason mappings.

`source_record` is a one-element list containing
`<source_id>:<record_locator>`. Source IDs cannot contain colons, so the
first colon separates the ID from the complete locator.
