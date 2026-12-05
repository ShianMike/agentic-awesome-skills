---
name: pydantic-strict-json-boundaries
description: Validate Pydantic v2 inputs in their intended strict JSON or Python mode. Diagnose valid UUID strings rejected after early decoding and verify numeric field types.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-04"
author: ShianMike
tags: [python, pydantic, json, strict-validation, api-contract]
---

# Pydantic strict JSON and Python input boundaries

Pydantic strict validation checks JSON representations and typed Python objects under different rules. A UUID can be represented as a JSON string. After generic decoding, that same value is a Python `str`, which strict Python-mode validation can reject where it expects a `UUID` instance.

## When to Use

- A request body is valid against a documented strict schema and fails after `json.loads()` or framework decoding.
- Strict validation changes after an adapter switches between raw JSON and a decoded mapping.
- A schema must accept a UUID string from JSON while still rejecting a quoted integer or an unknown field.

## Prerequisites

Identify the Pydantic v2 release, the validator entry point, the framework or adapter returning the input, and the actual caller contract. Inspect model and field strict options, version-specific conversion rules, and alias or extra-field policy using synthetic input.

## 1. Determine where decoding happens

- Trace the HTTP body, queue message, configuration text, or internal model through every parsing step. Record whether the boundary receives raw JSON or native Python types.
- Compare `model_validate_json()` and `model_validate()` under the actual strictness settings. Use the official conversion table for each field type. Similar-looking data can exercise different validation rules.
- Test existing normalized Python callers separately. Inspect the actual runtime type, including values created by earlier adapters.

## 2. Apply the intended contract at its boundary

- Use `model_validate_json()` with strict controls for a raw JSON interface. Use `model_validate()` for Python objects with already typed values, or explicitly parse designated transport fields in a documented adapter when the transport has decoded the body.
- Preserve field validators, excess-field handling, aliases, and framework error mapping. Avoid widening coercion globally to fix a single representation mismatch.
- When inspecting errors, record locations and categories. Retain redaction behavior for request contents and log only what diagnosis needs.

## 3. Verify accepted and rejected representations

- Assert that a valid JSON body yields the intended typed model and that the equivalent typed Python object passes its own route.
- Test quoted numeric input, deliberately invalid IDs, missing or unexpected fields, and aliases as the model contract requires. Check the specific error locations and types.
- Keep framework and message decoder integration covered separately when their configuration controls which validator runs.

## Example

Run the [strict UUID boundary comparison](references/validate-the-raw-json-boundary.md). It reproduces an early-decoding failure and verifies both typed Python input and strict JSON rejection cases.

## Limitations

- The fixture uses Pydantic 2.14.4, a UUID, and an integer. Other field types, custom validators, alternate parsers, and framework-specific wire formats require individual checks.
- Strict validation defines the accepted representations. Domain rules still need explicit model constraints and tests.

## Safety and Side Effects

Use synthetic requests for regression tests. The example validates in-memory values and prints only test data and error categories. Review compatibility before tightening a public API contract.

## Related Skills and Documentation

- [Pydantic strict mode](https://pydantic.dev/docs/validation/latest/concepts/strict_mode/)
- [Pydantic JSON parsing](https://pydantic.dev/docs/validation/latest/concepts/json/)
- [Pydantic conversion table](https://pydantic.dev/docs/validation/latest/concepts/conversion_table/)
- [Pydantic Models](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/pydantic-models-py/SKILL.md)
