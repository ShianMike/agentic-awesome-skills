---
name: rust-syn-derive-generics
description: Repair Rust derive macros that emit invalid trait implementations for generic inputs. Preserve lifetimes, type and const arguments, and where predicates with syn's split_for_impl.
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-02"
author: ShianMike
tags: [rust, syn, procedural-macros, generics, compile-tests]
---

# Rust Syn Derive Generics

## When to Use

- A derive macro works on a plain struct and fails when a downstream type has generics.
- A generated trait implementation loses a lifetime, const parameter, or `where` predicate.
- Expansion applies declarations or default values where Rust expects type arguments.

## Prerequisites

- The procedural macro crate and a separate consumer package that invokes the derive.
- The resolved `syn` and `quote` versions and the trait interface the macro needs to implement.
- Consumer cases for a plain type and a type with lifetimes, type parameters, const parameters, and a `where` clause.

## 1. Inspect the emitted implementation

- Reproduce against a real consumer. Parsing the input or formatting the output only checks part of the derive.
- In the generated header, find declarations after `impl`, arguments after the type name, and predicates before the body.
- Preserve the declared bounds. Add a new predicate only when the generated method needs it and verify which field or type parameter requires it.
- Use compiler diagnostic codes and spans to find missing arguments or unsatisfied bounds.

## 2. Generate all three parts with syn

- Parse the input as `syn::DeriveInput` and keep both `ident` and `generics`.
- Use `generics.split_for_impl()` after any required predicate edits. Interpolate the three parts into `impl #impl_generics Trait for #ident #type_generics #where_clause`.
- Keep defaults in the source type declaration. The impl declaration and the type-use arguments have different Rust grammar.
- Update predicates before borrowing the split parts. When adding a required bound, use the existing `where` clause via `make_where_clause()` so existing constraints remain in effect.
- Use the trait path expected by downstream consumers. Verify renamed dependencies and re-exports if the macro supports them.

## 3. Compile through the consumer entry point

- Compile a plain target and a constrained generic target. Include a non-default type or const argument so a fixture checks the forwarded argument position.
- Compile deliberate broken expansions when diagnosing. A missing lifetime or type argument and a missing `where` predicate should fail in the consumer.
- Call the trait method on concrete instantiations and verify its result using the normal derive entry point.
- Cover named, tuple, and unit shapes or enums and unions according to the macro's advertised support. Add a compile-fail example when the macro should reject a shape.

## Example

Follow [Compile a derive for generic types](references/compile-generic-derive.md). It checks two faulty expansions and runs the corrected macro from a separate consumer package.

## Limitations

- The fixture emits one trait implementation with a simple method. Derived implementations that access fields need additional bound and data-shape checks.
- The fixture resolves a local trait in the consumer's scope. Published macro crates need their own path and dependency-renaming verification.

## Safety and Side Effects

- Build in a scratch project. Cargo executes procedural macro code during compilation and writes local build artifacts.
- Review macros and their dependencies before compiling a checkout. Keep assertions on representative consumer types when changing generated code.

## Related Skills and Documentation

- [Rust Pro](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/rust-pro/SKILL.md)
- [Rust coding guidelines](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/super-code/rust/SKILL.md)
- [syn Generics::split_for_impl](https://docs.rs/syn/2.0.119/syn/struct.Generics.html#method.split_for_impl)
- [Rust procedural derive macros](https://doc.rust-lang.org/reference/procedural-macros.html#derive-macros)
- [quote interpolation](https://docs.rs/quote/1.0.47/quote/macro.quote.html)
