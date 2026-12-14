---
description: Schema specification for Nextflow pipeline configuration parameter validation
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

# Nextflow schema specification

`nextflow_schema.json` (in the workflow root) describes pipeline parameters. It is JSON Schema 2020-12 with some non-standard keys. Full upstream spec: <https://nextflow-io.github.io/nf-schema/latest/nextflow_schema/nextflow_schema_specification/>; JSON Schema background: <https://json-schema.org/understanding-json-schema>.

nf-schema validates with a stock JSON Schema library, so any valid JSON Schema should validate, but docs and launch UIs are hand-written: stick to the keys described here.

## Definitions and grouping

Parameters are a flat list (`params.foo`), but are grouped for docs and help output under `$defs`. Validation ignores `$defs`, so each group is brought back to the top level with an `allOf` `$ref`:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "$defs": {
    "my_group_of_params": {
      "title": "A virtual grouping used for docs and pretty-printing",
      "type": "object",
      "required": ["foo", "bar"],
      "properties": {
        "foo": { "type": "string" },
        "bar": { "type": "string" }
      }
    }
  },
  "allOf": [
    { "$ref": "#/$defs/my_group_of_params" }
  ]
}
```

- Every group needs its own `allOf` `$ref` entry.
- `required` is listed inside the group (or top-level object) that holds the properties, not as a per-parameter key.
- Parameters in top-level `properties` (outside `$defs`) are valid but shown as ungrouped.
- The `properties` key must equal the config parameter name (`params.foo` → `"foo"`).

## Nested parameters (v2.1.0+)

Config params can be nested (`params { foo { bar = "baz" } }`, CLI `--foo.bar baz`). Give the parent `"type": "object"` and its own `properties`:

```json
"foo": {
  "type": "object",
  "properties": { "bar": { "type": "string" } }
}
```

Avoid going deeper than two levels; help output gets unreadable.

## Required parameters

Name required parameters in the `required` array, and set their config default to `null`; otherwise they always have a value and `required` has no effect.

## Keys for all parameters

- `type`: `string`, `number` (float), `integer`, `boolean`, `object`, `array`. `null` is not supported. Supplied values that do not match fail validation.
- `default`: must match `type` and other constraints, and be kept in sync with the config default. If there is no default, omit the key (not `""` or `null`) and set the param to `null` in config. If the config default is a dynamic Groovy expression, use the most sensible static value.
- `description`: markdown, at most one short sentence; shown in docs and terminal help.
- `help_text` (non-standard): longer markdown help, usually hidden until requested.
- `errorMessage` (non-standard): printed after the stock validation error, e.g. `"File name must end in '.csv' and cannot contain spaces"`.
- `deprecated` (extended): in nf-schema, using a deprecated parameter is a validation error. Pair it with `errorMessage` naming the replacement.
- `enum`: list of allowed exact values (strings, numbers, integers).
- `fa_icon` (non-standard): Font Awesome class, e.g. `"fas fa-file-csv"`.
- `hidden` (non-standard): `true` hides rarely used params (e.g. `--monochrome_logs`) from docs and UIs.

## String keys

- `pattern`: regex the value must match, e.g. `".*.f(ast)?q(.gz)?$"`.
- `minLength`, `maxLength`.
- `format` (nf-schema values):
  - `file-path`: a file; existence not checked, but must not be a directory.
  - `directory-path`: a directory; existence not checked, but if it exists it must not be a file.
  - `path`: file or directory; existence not checked.
  - `file-path-pattern`: a glob; must be valid and match at least one file.
- `exists`: with a path `format` only. `true` requires the path to exist, `false` requires it not to. Ignored for S3, Azure and Google Cloud URIs. On a plain string it assumes a file and will likely fail.
- `mimetype`: expected file kind, e.g. `"text/csv"`; only with `format: file-path`.
- `schema`: path to a JSON schema (usually in `assets/`) used to validate the supplied file's contents; only with `format: file-path`. This drives sample sheet validation and `samplesheetToList`. Skipped when the param is `null`, `false` or `""`.

```json
{ "type": "string", "format": "file-path", "exists": true, "mimetype": "text/csv", "schema": "assets/schema_input.json" }
```

## Numeric keys

`minimum` and `maximum` (inclusive). `exclusiveMinimum`, `exclusiveMaximum` and `multipleOf` validate but are not officially supported by Nextflow schema interfaces.

## Array keys

- `uniqueItems: true`: all array items must be unique.
- `uniqueEntries` (non-standard): the combination of the listed keys must be unique across the array's objects; items must be `object`s containing those keys.

```json
{
  "type": "array",
  "uniqueEntries": ["foo", "bar"],
  "items": {
    "type": "object",
    "properties": { "foo": { "type": "string" }, "bar": { "type": "string" } }
  }
}
```
