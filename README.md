# StockReorder

A UiPath robot for Delta Trading's warehouse. It goes through the stock list one product at a time, works out what needs reordering, and flags the big orders that need the manager's approval.

Built for the Week 5 weekly task (Automation & Agentic AI, Sprint 3).

## The rule

| Item | Rule |
|---|---|
| Low product | Qty is at or below ReorderLevel |
| Order Qty | ReorderLevel × 2 − Qty |
| Cost | Order Qty × UnitCost |
| Needs approval | Cost is more than 10,000 |
| Ordered | Any other low product |

An order of exactly 10,000 is still **Ordered**. Only more than 10,000 needs approval.

## How it works

`Main.xaml` is a State Machine with four states:

1. **Init**: reads `Data\Stock.xlsx` and keeps the low products with a LINQ filter. If the file can't be read, it logs one error and goes straight to the final state.
2. **Get Next Product**: picks the next low product, or finishes if there are none left.
3. **Process Product**: calls `DecideOrder.xaml` for that product and adds the result to the output table.
4. **Final State**: sorts the results by cost (most expensive first), writes the workbook, and logs one summary line.

## Files

| File | What it does |
|---|---|
| `Main.xaml` | The State Machine |
| `DecideOrder.xaml` | The reorder rule: order quantity, cost and status |
| `WriteReorderList.xaml` | Writes `Data\Output\ReorderList.xlsx` |
| `TC_DecideOrder.xaml` | Data-driven test case for the rule |
| `Data\Stock.xlsx` | Input: 15 products |
| `Data\ReorderTestData_Asmaa_Elbanna.xlsx` | Test data: 6 rows, including the edge cases |
| `Data\Output\ReorderList.xlsx` | Output from the final run |

## How to run

1. Open the project in UiPath Studio (2025.10 or later). It needs the `UiPath.Excel.Activities` and `UiPath.Testing.Activities` packages.
2. Run `Main.xaml`.

Expected log:

```
Read 15 products, 8 are low
8 low products · Ordered total 14,575.00 EGP · 5 need approval
```

Result: 8 products in `ReorderList.xlsx`, 3 Ordered and 5 Needs approval.

## Tests

`TC_DecideOrder` runs the rule against 6 rows of test data and checks the order quantity, the cost and the status. The rows cover:

- a product exactly at its reorder level
- an order costing exactly 10,000 (Ordered)
- an order just over 10,000 (Needs approval)
- a normal Ordered case and a normal Needs approval case
- the P-01 example from the task (order 32, cost 8,000, Ordered)

Run them from **Test Explorer**. Changing the 10,000 limit in `DecideOrder.xaml` makes at least one row fail.
