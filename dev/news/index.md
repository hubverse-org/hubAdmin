# Changelog

## hubAdmin (development version)

## hubAdmin 2.0.0

This release tightens validation of hubs whose rounds set
`round_id_from_variable` to `true`: every modeling task must now include
the `round_id` variable among its task IDs, and so must a sample output
type’s `compound_taskid_set`. Hub configs that passed validation before
can therefore now fail.

### Breaking changes

- [`validate_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/validate_config.md)
  and
  [`create_round()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_round.md)
  now report an error when a round has `round_id_from_variable` set to
  `true` and a sample output type’s `compound_taskid_set` does not
  include the `round_id` variable. In
  [`validate_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/validate_config.md)
  this includes an empty `compound_taskid_set` (`[]`). Hub configs that
  passed validation before can therefore now fail. Omitting
  `compound_taskid_set` remains valid
  ([\#159](https://github.com/hubverse-org/hubAdmin/issues/159)).
- [`validate_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/validate_config.md)
  now reports an error for each modeling task whose task IDs do not
  include the `round_id` variable, when the round has
  `round_id_from_variable` set to `true`. Such configs previously passed
  validation when every modeling task in the round lacked the variable,
  or when the round had a single modeling task
  ([\#173](https://github.com/hubverse-org/hubAdmin/issues/173)).

### Bug fixes

- Fixed the instance and schema paths reported for invalid sample output
  type settings (`min_samples_per_task` greater than
  `max_samples_per_task`, or `compound_taskid_set` values that are not
  task IDs). The paths now point to the `output_type_id_params` and
  `compound_taskid_set` properties in the config and schema
  ([\#181](https://github.com/hubverse-org/hubAdmin/issues/181)).
- When the modeling tasks of a round list different `required` or
  `optional` values for the `round_id` variable,
  [`validate_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/validate_config.md)
  now reports the error against the modeling tasks whose values differ
  from those most modeling tasks list, rather than against every
  modeling task whose values differ from the first modeling task’s. A
  modeling task that lacks the `round_id` variable no longer also
  produces this error
  ([\#173](https://github.com/hubverse-org/hubAdmin/issues/173)).

## hubAdmin 1.10.0

- [`validate_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/validate_config.md)
  now reports an error when two modeling tasks in a round are not
  distinguishable, that is, when no task ID, output type or output type
  ID separates them, so a row of model output could belong to either.
  The error names the task IDs on which the two modeling tasks differ
  but still have values in common, and the output types in common.
  Derived task IDs do not count towards distinguishing modeling tasks,
  as their values are determined by the task IDs they are derived from
  ([\#157](https://github.com/hubverse-org/hubAdmin/issues/157)).
- Added
  [`tabulate_config_val_errors()`](https://hubverse-org.github.io/hubAdmin/dev/reference/tabulate_config_val_errors.md),
  which returns the validation errors shown by
  [`view_config_val_errors()`](https://hubverse-org.github.io/hubAdmin/dev/reference/view_config_val_errors.md)
  as a data frame
  ([\#170](https://github.com/hubverse-org/hubAdmin/issues/170)).
- Added
  [`render_config_val_errors_html()`](https://hubverse-org.github.io/hubAdmin/dev/reference/render_config_val_errors_html.md),
  which renders those errors as a much simpler HTML table than
  [`view_config_val_errors()`](https://hubverse-org.github.io/hubAdmin/dev/reference/view_config_val_errors.md),
  designed for posting to a pull request from CI. It uses only the
  markup GitHub displays in a pull request comment or job summary, and
  can be capped to a size in bytes, keeping the earliest errors and
  noting how many were left out
  ([\#170](https://github.com/hubverse-org/hubAdmin/issues/170)).
- [`ci_validate_hub_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/ci_validate_hub_config.md)
  now writes the errors table rendered by
  [`render_config_val_errors_html()`](https://hubverse-org.github.io/hubAdmin/dev/reference/render_config_val_errors_html.md)
  to `diff`, instead of the raw `gt` output of
  [`view_config_val_errors()`](https://hubverse-org.github.io/hubAdmin/dev/reference/view_config_val_errors.md),
  which was several times larger than a pull request comment allows. The
  table is capped to fit a pull request comment
  ([\#170](https://github.com/hubverse-org/hubAdmin/issues/170)).
- [`ci_validate_hub_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/ci_validate_hub_config.md)
  is superseded by the hubverse validate-config action, which no longer
  calls it.

## hubAdmin 1.9.0

- Fixed bug that caused unhelpful validation errors when using custom
  task IDs (e.g., `reference_date`) as round ID variables with
  inconsistent values across model tasks in schema versions v4.0.0+.
- Added support for additional properties via `...` argument in
  [`create_round()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_round.md)
  and updated both
  [`create_round()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_round.md)
  and
  [`create_target_metadata_item()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_target_metadata_item.md)
  to support schema v6.0.0 `additional_metadata` field. In v6.0.0+,
  additional properties are wrapped in an `additional_metadata` field.
  For earlier versions:
  [`create_round()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_round.md)
  adds properties directly to the round object (note: while the schema
  has always allowed additional properties in rounds, the programmatic
  functionality was previously missing);
  [`create_target_metadata_item()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_target_metadata_item.md)
  adds properties directly for v5.1.0+ or ignores them with a message
  for earlier versions.
- [`has_target_data_config()`](https://hubverse-org.github.io/hubUtils/reference/target-data-utils.html)
  has been moved to and is now re-exported from `hubUtils` for backward
  compatibility
  ([\#139](https://github.com/hubverse-org/hubAdmin/issues/139)).
- Added dynamic validation check for `target-data.json` that ensures
  when `date_col` references a task ID, that task ID must be a Date type
  task ID (i.e., contains ISO 8601 date values)
  ([\#145](https://github.com/hubverse-org/hubAdmin/issues/145)).

## hubAdmin 1.8.0

- Added basic tests for v6.0.0 schema
  ([\#127](https://github.com/hubverse-org/hubAdmin/issues/127)).
- Added support for `target-data.json` config validations
  ([\#132](https://github.com/hubverse-org/hubAdmin/issues/132)).
- Added
  [`has_target_data_config()`](https://hubverse-org.github.io/hubUtils/reference/target-data-utils.html)
  function to check for presence of `target-data.json` config file
  ([\#132](https://github.com/hubverse-org/hubAdmin/issues/132)).

## hubAdmin 1.7.0

- update
  [`create_target_metadata_item()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_target_metadata_item.md)function
  to add optional additional properties, to match schema version 5.1.0.
  ([\#108](https://github.com/hubverse-org/hubAdmin/issues/108))

## hubAdmin 1.6.0

- [`validate_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/validate_config.md)
  now detects the presence of duplicate property names
  ([\#98](https://github.com/hubverse-org/hubAdmin/issues/98)).
- [`validate_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/validate_config.md)
  now checks that the `target_id` property in each `target_metadata`
  item matches the value specified in `target_keys`
  ([\#102](https://github.com/hubverse-org/hubAdmin/issues/102)). Note
  this check is only performed if `target_keys` is not `NULL` and is
  does not contain more than one element itself.

## hubAdmin 1.5.0

- Use options to set `schema_version` and `branch` arguments in
  [`download_tasks_schema()`](https://hubverse-org.github.io/hubAdmin/dev/reference/download_tasks_schema.md)
  and the `create_*()` family of functions for creating config files
  programmatically. This allows for setting the schema version and
  branch globally for the session
  ([\#85](https://github.com/hubverse-org/hubAdmin/issues/85)).
- Make validation of `round_id` patterns explicit. This ties in with
  schema version v4.0.1 where the pattern the `round_id` property must
  match if `round_id_from_variable` is `false` is now specified as a
  regular expression in the schema. This check is also now implemented
  dynamically on values of the `round_id` variable if
  `round_id_from_variable` is `true` when validating tasks.json config
  files. Checks on `round_id` patterns are also now implemented in
  [`create_round()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_round.md)
  when creating rounds programmatically.
- As of schema version v5.0.0, only a single `target_keys` element is
  allowed when creating target metadata items programmatically
  ([\#89](https://github.com/hubverse-org/hubAdmin/issues/89)).

## hubAdmin 1.4.0

- Support v4.0.0 schema configuration of output types and output type
  IDs when creating config files programmatically. Specifically, whether
  an output type is required or not is specified via the `is_required`
  logical property whereas the `output_type_id` values as provided
  through the `required` property only
  ([\#53](https://github.com/hubverse-org/hubAdmin/issues/53)). In
  addition, `output_type_id` `required` value is now encoded as `NULL`
  instead of `NA`
  ([\#72](https://github.com/hubverse-org/hubAdmin/issues/72)).
- Programmatically created higher level config elements now have a
  `branch` attribute that can be used to create and validate objects
  against a schema which is still in development and has not been
  released to the `main` branch yet.
- Add dynamic checks to ensure `derived_task_ids` match valid task ID
  names to validation of `task.json` config files
  ([\#69](https://github.com/hubverse-org/hubAdmin/issues/69)).

## hubAdmin 1.3.0

- Add `derived_task_ids` property to
  [`create_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_config.md)
  (for specifying hub level derived task IDs) and
  [`create_round()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_round.md)
  (for specifying round level derived task IDs)
  ([\#52](https://github.com/hubverse-org/hubAdmin/issues/52)). This
  adds compatibility for the upcoming schemas v4.0.0 release.

## hubAdmin 1.2.0

- Add
  [`as_config()`](https://hubverse-org.github.io/hubUtils/reference/as_config.html)
  function to convert a list representation of a `tasks.json` config
  file to a `<config>` class object
  ([\#42](https://github.com/hubverse-org/hubAdmin/issues/42)). Useful
  when wanting to programmatically manipulate the contents of a
  `tasks.json` config file.
- Add
  [`append_round()`](https://hubverse-org.github.io/hubAdmin/dev/reference/append_round.md)
  function to append one or more `<round>` class objects to the `rounds`
  property of a `<config>` class object
  ([\#42](https://github.com/hubverse-org/hubAdmin/issues/42)).
- Add
  [`schema_autobox()`](https://hubverse-org.github.io/hubAdmin/dev/reference/schema_autobox.md)
  function that uses the schema to “box” length one vectors in a
  `<config>` class object that should be arrays in JSON format
  ([\#44](https://github.com/hubverse-org/hubAdmin/issues/44)). This
  transformation is now applied by default when writing a `<config>`
  class object to a JSON file using `write_json()` but can be
  deactivated using the `autobox` argument. The transformation is also
  applied to any properties that should be arrays covered by
  `additionalProperties` in the schema (e.g. custom task IDs).
- Add
  [`get_array_schema_paths()`](https://hubverse-org.github.io/hubAdmin/dev/reference/get_array_schema_paths.md)
  utility function for extracting paths to potential array properties in
  a JSON schema and export previously internal
  [`download_tasks_schema()`](https://hubverse-org.github.io/hubAdmin/dev/reference/download_tasks_schema.md).
- Add link to development version documentation to README.

## hubAdmin 1.1.1

- Add `output_type_id_datatype` argument to
  [`create_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_config.md).
  This allows for the specification of the data type of the
  `output_type_id` column of model output data through schema property
  `output_type_id_datatype`, introduced in [v3.0.1 version of the
  hubverse
  schema](https://github.com/hubverse-org/schemas/releases/tag/v3.0.1)
  ([\#41](https://github.com/hubverse-org/hubAdmin/issues/41))

## hubAdmin 1.1.0

- Add
  [`write_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/write_config.md)
  functions to write objects of class `<config>` to JSON files
  ([\#3](https://github.com/hubverse-org/hubAdmin/issues/3))

## hubAdmin 1.0.2

- New feature: Add
  [`ci_validate_hub_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/ci_validate_hub_config.md)
  as a non-interactive function that works with GitHub to produce a
  validation report on Continous Integration
  ([\#37](https://github.com/hubverse-org/hubAdmin/issues/37))

## hubAdmin 1.0.1

- Update
  [`create_output_type_cdf()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_output_type_quantile.md)
  to accommodate less restrictive `output_type_id` checks introduced in
  schema version
  [`v3.0.1`](https://github.com/hubverse-org/schemas/releases/tag/v3.0.1)
  ([\#29](https://github.com/hubverse-org/hubAdmin/issues/29)).
- URL for hubdocs updated
  ([\#27](https://github.com/hubverse-org/hubAdmin/issues/27))
- Output of
  [`validate_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/validate_config.md)
  and
  [`validate_hub_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/validate_hub_config.md)
  are now classed so the summary of their contents is printed nicely to
  the screen, reducing the amount of screen space needed to report
  success or failure
  ([\#35](https://github.com/hubverse-org/hubAdmin/issues/35))

## hubAdmin 1.0.0

- Breaking changes: Support schema v3.0.0 specification of sample output
  type IDs which are now specified through a `output_type_id_params`
  object instead of `output_type_id`. The main breaking change is in
  [`create_output_type_sample()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_output_type_quantile.md)
  which now takes arguments incompatible with previous schema versions
  and returns an object with an `output_type_id_params` object instead
  of `output_type_id`. Additional but back-compatible dynamic validation
  checks on sample output types have been added to
  [`validate_config()`](https://hubverse-org.github.io/hubAdmin/dev/reference/validate_config.md).

## hubAdmin 0.2.0

- Introduce validation check that ensures no all null task IDs exist in
  `tasks.json`.

## hubAdmin 0.1.0

- Allow task ID
  [`create_task_id()`](https://hubverse-org.github.io/hubAdmin/dev/reference/create_task_id.md)
  arguments `required` and `optional` to both be set to `NULL`,
  facilitating the encoding of `NA` task IDs in modeling tasks where no
  value is expected for a given task ID.

## hubAdmin 0.0.1

- Initial package release resulting from split of `hubUtils` package.
  See [`hubUtils`
  NEWS.md](https://github.com/hubverse-org/hubUtils/blob/main/NEWS.md)
  for details including previous release notes.
