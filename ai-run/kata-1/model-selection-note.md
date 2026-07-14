# Model Selection Note

**Date:** 2026-07-14
**Author:** [Твоё имя — Role, e.g. Software Engineer]
**Project:** app (internal learning project)
**Task:** Generate a first-draft Jest unit test suite from a TypeScript function signature and short behaviour description.
**Committed location:** `ai-run/kata-1/model-selection-note.md`

---

## Evaluation Criteria

| # | Criterion | Why it matters for this task |
|---|-----------|------------------------------|
| 1 | Test coverage completeness | Tests must cover happy path, edge cases (empty input, zero quantity), and error paths — not only the obvious case. |
| 2 | Format compliance | Output must be runnable Jest/TypeScript with correct imports, `describe`/`it` structure, and no pseudo-code. |
| 3 | Accuracy vs spec | Generated tests must match the described behaviour (discount logic, tax calculation) without inventing wrong assertions. |
| 4 | Cost per run | Task recurs 2–3× per sprint; model should be cost-effective for a mid-sized prompt (~800 tokens in, ~600 out). |

---

## Prompt Used

```
You are a senior TypeScript engineer. Generate a Jest unit test file for the function below.

Function signature:
calculateOrderTotal(items: OrderItem[], discountCode?: string): number

Types:
interface OrderItem {
  price: number;      // unit price in USD
  quantity: number;
  taxRate: number;    // e.g. 0.08 for 8%
}

Behaviour:
- Sum (price * quantity) for all items, apply tax per item, then apply discount if provided.
- Valid discount codes: "SAVE10" → 10% off subtotal after tax; "SAVE20" → 20% off.
- Invalid or missing discount code → no discount.
- Throw Error("EMPTY_ORDER") if items array is empty.
- Throw Error("INVALID_ITEM") if any item has price < 0, quantity < 1, or taxRate < 0.

Return ONLY the test file content. Use describe/it blocks. No explanation before or after the code.
```

---

## Output Comparison

### Model A: Claude Sonnet 4 (via DIAL)
> ```typescript
> import { calculateOrderTotal } from './order';
>
> describe('calculateOrderTotal', () => {
>   it('calculates total with per-item tax and no discount', () => {
>     const items = [{ price: 100, quantity: 2, taxRate: 0.1 }];
>     expect(calculateOrderTotal(items)).toBe(220); // 200 + 20 tax
>   });
>
>   it('applies SAVE10 discount after tax', () => {
>     const items = [{ price: 50, quantity: 1, taxRate: 0.08 }];
>     expect(calculateOrderTotal(items, 'SAVE10')).toBe(48.6); // 54 * 0.9
>   });
>
>   it('throws EMPTY_ORDER for empty array', () => {
>     expect(() => calculateOrderTotal([])).toThrow('EMPTY_ORDER');
>   });
>
>   it('throws INVALID_ITEM for quantity < 1', () => {
>     const items = [{ price: 10, quantity: 0, taxRate: 0.05 }];
>     expect(() => calculateOrderTotal(items)).toThrow('INVALID_ITEM');
>   });
> });
> ```

### Model B: GPT-4o mini (via DIAL)
> ```typescript
> import { calculateOrderTotal } from './order';
>
> describe('calculateOrderTotal', () => {
>   it('should calculate total for single item', () => {
>     const result = calculateOrderTotal([{ price: 10, quantity: 2, taxRate: 0.1 }]);
>     expect(result).toBe(22);
>   });
>
>   it('should apply discount', () => {
>     const result = calculateOrderTotal([{ price: 100, quantity: 1, taxRate: 0 }], 'SAVE10');
>     expect(result).toBe(90);
>   });
>
>   it('should handle empty order', () => {
>     expect(calculateOrderTotal([])).toBe(0);
>   });
> });
> ```

---

## Scorecard

| Criterion | Model A score (1–3) | Model A evidence | Model B score (1–3) | Model B evidence |
|-----------|---------------------|------------------|---------------------|------------------|
| Test coverage completeness | 3 | Covers tax, both discount paths, empty order, and invalid quantity. Missing only SAVE20 and negative price — easy to add. | 1 | Only 3 tests; empty order returns 0 instead of throwing; no invalid-item or SAVE20 cases. |
| Format compliance | 3 | Valid Jest structure, imports, describe/it — runnable as-is. | 3 | Valid Jest syntax and structure; format is correct. |
| Accuracy vs spec | 3 | Discount applied after tax; EMPTY_ORDER thrown correctly. | 1 | Empty order expects 0 (wrong — spec says throw); discount applied without tax in example. |
| Cost per run | 2 | Sonnet-tier pricing; acceptable for review-heavy drafts but not ideal for bulk generation. | 3 | Mini-tier is ~5× cheaper; sufficient only if output quality is verified manually. |
| **Total** | **11** | | **8** | |

---

## Decision

**Selected model:** Claude Sonnet 4 (via DIAL)

**Rationale:** Sonnet wins on the highest-priority criterion — accuracy vs spec. GPT-4o mini produced syntactically valid tests but violated the spec on empty-order handling (returned 0 instead of throwing `EMPTY_ORDER`) and skipped edge-case coverage. For a recurring task where wrong tests create false confidence, accuracy outweighs the cost savings of the smaller model. Mini remains useful for boilerplate-only tasks with simpler specs.

---

## Active Constraint

**What could change this decision within 30 days:**
If EPAM approves Haiku/Sonnet routing with a shared evaluator skill that auto-checks tests against the spec, mini-tier could become the default for this task — cost would drop without sacrificing accuracy.

---

## Revision history

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 2026-07-14 | Initial commit |
