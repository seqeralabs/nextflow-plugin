<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Audit Report Shape

Use references taken from the user's material, never invented locations or a
prescribed directory layout.

## Verdict

`READY` (no observed blockers), `READY WITH GAPS` (conversion can start; named
items needed before end-to-end execution) or `BLOCKED` (proceeding would mean
guessing important dependencies). Include blocker count and nature, the source
examined, and the execution access available.

## Blockers

Each with its user-provided reference, filename and line or cell, and one
concrete clearing action, e.g.: confirm the genome build and index-producing tool
version; supply missing helper code or approve a defined replacement; explain how
a license or restricted download is provided; confirm the intended input or
execution environment. Never substitute a plausible reference or drop a missing
scientific step.

## Inventory

Table columns: user's reference, role, provenance, status, intended conversion
treatment. Sort blockers, then `unknown`, then resolved. Use the statuses
`reachable`, `missing`, `unreachable-from-here`, `needs-credentials`, `unknown`,
and keep probe results separate from assumptions. Add the dependency table from
the tool-availability guidance when tools or helpers are involved.

## Consolidated questions

One numbered list, asking for the minimum evidence to clear each item: data
access, reference provenance, missing code, validated versions, license
availability, or permission to replace a specific tool.

Report status without blame and summarize irrelevant generated artifacts. A clean
audit concludes briefly and hands off to conversion.
