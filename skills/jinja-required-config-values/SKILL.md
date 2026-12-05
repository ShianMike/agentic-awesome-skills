---
name: jinja-required-config-values
description: Fix Jinja configuration templates that hide missing required values or override explicit false and zero. Verify the resulting typed configuration.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [jinja, python, templates, configuration, validation]
---

# Jinja required configuration values

Distinguish an omitted field from an intentional value before rendering a configuration template. Default Jinja undefined values can render as empty strings, and truthiness-based defaults can replace explicit settings.

## When to Use

- A missing or misspelled template variable produces a valid-looking config with a blank required field.
- An explicit `false`, `0` or empty string changes to a default during rendering.
- A renderer needs to enforce required fields while keeping documented fallback values for optional fields.

## Prerequisites

- The current Jinja environment, the template entry point and its expected context.
- The required fields, optional fields, data types and policy for null or empty values.
- Python 3.11 and Jinja 3.1 for the worked example, plus the real output parser for the configuration format.

## 1. Reproduce the value loss at the renderer

1. Render a small synthetic configuration from the same environment and template path as production.
2. Supply independent contexts with a missing required key, missing optional keys, explicit false or zero, and a value requiring output escaping.
3. Compare the parsed artifact to the expected typed values. A successful render can still produce the wrong application settings.

## 2. Enforce the presence policy

- For required template values, configure `Environment(undefined=StrictUndefined)` before loading the template. Handle an undefined error at the render boundary and include enough field context to correct the input.
- Use `default(value)` or an explicit `is defined` branch when a value may be omitted. Passing a true second argument to `default` also replaces falsey values.
- Define how `None` and intentional blanks are handled in the application schema. Validate required value types and constraints before rendering when they matter downstream.
- With a shared environment or included templates, exercise the documented optional paths before changing the undefined strategy broadly.

## 3. Verify the configuration that consumers read

- Assert an error for a missing required key and the exact fallback for an omitted optional key.
- Include zero, false and a serializer-sensitive value. Parse the result and assert the expected types as well as values.
- Run the production format's validation and the consumer's dry run when available before replacing a generated configuration.

## Example

[Keep intentional values while rejecting missing inputs](references/check-rendered-config-values.md) shows an undefined key becoming an empty string and a boolean default overriding explicitly supplied settings.

## Limitations

- The fixture uses an in-memory JSON template and synthetic values. Application loaders, includes, nested structures and other output formats need checks through their own entry points.
- An undefined policy controls missing values. Validate field content and relationships with the actual configuration contract.

## Safety and Side Effects

The example stays in memory. Applying the workflow may change generated configuration. Test with synthetic values and protect real context data in logs and error reports.

## Related Skills and Documentation

- [Python patterns](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/python-patterns/SKILL.md) for general Python implementation and validation practices.
- [Jinja StrictUndefined](https://jinja.palletsprojects.com/en/stable/api/#jinja2.StrictUndefined) for how missing values behave.
- [Jinja default filter](https://jinja.palletsprojects.com/en/stable/templates/#jinja-filters.default) for optional fallbacks and truthiness handling.
