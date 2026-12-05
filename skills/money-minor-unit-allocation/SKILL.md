---
name: money-minor-unit-allocation
description: "Split a single-currency total across weighted rows with exact minor units and deterministic rounding. Use when invoice, discount, or credit allocations must reconcile."
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [money, rounding, testing]
---

# Money Minor-Unit Allocation

## Overview

Allocate an existing integer total to a set of weighted rows and reconcile the output to the exact total. A calculation can use exact decimal or integer arithmetic and still lose a unit if each row is rounded independently. Largest-remainder allocation makes the distribution of the leftover units explicit.

## When to Use

- A prorated discount or credit leaves the sum of the rows one or more minor units away from the header total.
- A weighted split must produce identical results when input rows arrive in a different order.
- The system needs tests for zero-weight rows, large amounts, or reversing an allocation.

Use [billing automation](https://github.com/sickn33/agentic-awesome-skills/blob/41a2e1bf721142ff2d41b8dba8efe48ca7566258/skills/billing-automation/SKILL.md) for the subscription or invoice lifecycle. This skill starts with the total that the existing billing policy has already decided.

## Prerequisites

Collect one currency and its minor-unit or provider representation, the signed integer total, nonnegative exact weights, and stable unique line IDs. Determine which rows can participate and which tie-break and rounding policies the system already promises. The local fixture uses Node.js and its standard library.

## How It Works

### 1. Establish the allocation contract

Keep the amount, currency and representation together. Parse the actual exact input before crossing a floating-point boundary. In JavaScript, parse a validated decimal integer string into `BigInt` when a value can exceed the safe integer range. Carry the currency separately and check the provider's representation for that operation. Convert decimal weights to an exact common integer scale if required. Reject duplicate IDs, negative weights, and sets with zero total weight.

Treat an already-issued allocation as stored data. For a full reversal, negate the stored row amounts and retain their IDs. Recalculating a historical allocation from new weights or a new tie-break can credit different rows.

### 2. Assign the remaining units

If the business policy specifies largest remainder, compute each quota on the magnitude of the total. Multiply by the row weight, record the quotient as the base share, and record the integer remainder over the common denominator. Subtract the sum of base shares from the magnitude. Give one unit each to the rows with the largest positive remainders until the difference is zero. Break ties by the agreed stable ID or recorded priority. Code that runs in several languages needs the same tie-break ordering in each implementation. Apply the original sign after distributing the magnitude.

Use the target contract if it specifies another rule, such as assigning the entire residual to a designated invoice line. Keep that rule and its rounding boundary explicit at the call site.

### 3. Verify the output and its boundaries

Reconcile the signed sum before downstream use. Under largest remainder, each magnitude must equal its quota floor or that floor plus one, and a zero-weight row must receive zero. Test reordered input, a residual in each rounding direction, a zero total, a signed reversal, and values above the safe integer range. Verify the exact numeric encoding at any database, API, or JSON boundary separately.

## Examples

A UI previews a 100-minor-unit discount across three equally weighted lines. Independent rounding produces 33 on every line and leaves one unit missing. Under an ID-ordered largest-remainder policy, the expected shares are 34, 33 and 33 for lines A, B and C.

Run the [worked allocation fixture](references/verify-minor-unit-split.md) to reproduce the mismatch and exercise the corrected split using synthetic rows.

## Limitations

- The workflow assumes one known allocation total and currency. Exchange rates, tax rounding, cash denominations, fee rules, partial refunds, and provider-specific limits require their own verified contract.
- Caps, minimum payouts, and rows that belong to multiple allocation groups need a policy beyond this fixture.
- Changing weights, eligibility or the tie-break changes outcomes. Preserve the allocation inputs, resulting shares, and policy version when future reconciliation depends on them.

## Safety and side effects

The fixture reads synthetic in-memory data and writes diagnostics to standard output. It does not need credentials or a network connection. Run against representative synthetic rows before using the logic in a billing write path. Keep private invoice data out of troubleshooting artifacts.

## Sources and related skills

- [ECMAScript BigInt division](https://tc39.es/ecma262/multipage/ecmascript-data-types-and-values.html#sec-numeric-types-bigint-divide) and [remainder](https://tc39.es/ecma262/multipage/ecmascript-data-types-and-values.html#sec-numeric-types-bigint-remainder) define the operations used by the fixture.
- [Stripe currency representations](https://docs.stripe.com/currencies) illustrate operation-specific minor-unit conventions.
- [Stripe and Supabase billing guard](https://github.com/sickn33/agentic-awesome-skills/blob/41a2e1bf721142ff2d41b8dba8efe48ca7566258/skills/stripe-supabase-billing-guard/SKILL.md) covers the surrounding balance storage and billing integration.
