# Invoice Checker Bot

**Sprint 1 Project: Invoice Process Map and First Bot**

Automation & Agentic AI track · Sprints × Raya Information Technology · Team 1

A first UiPath robot for **Delta Trading**'s accounts payable. It reads the day's supplier invoice list, applies the company's business rules, and marks each invoice **READY** for posting or **HOLD** with a reason, so the accountant only needs to look at the exceptions.

## The problem

Ahmed in accounts payable types every supplier invoice into the ERP and checks it against the purchase order (PO) by eye. This is slow and easy to get wrong. The robot automates the **checking** part only. Posting READY invoices in the ERP stays with Ahmed in this first version.

## Business rules

The rules are checked **in this order**. The robot stops at the first rule that fails.

| Rule | Condition | Result |
|---|---|---|
| **BR-01** | `PONumber` is empty | `HOLD`, reason **"Missing PO"** |
| **BR-02** | `Vendor` is not in the approved list (Nile Paper, Cairo Office Supplies, Delta Packaging) | `HOLD`, reason **"Unknown vendor"** |
| **BR-03** | The difference between `InvoiceTotal` and `POTotal` is **more than 2%** of `POTotal` | `HOLD`, reason **"Amount differs from PO by more than 2%"** |
| – | None of the above | `READY` |

BR-03 uses a strict greater-than (`>`), not `>=`. A difference of exactly 2% is not more than 2%, so that invoice is READY.

## How it works

1. **Load configuration:** reads `Config.xlsx` (file paths, approved vendors, tolerance %).
2. **Read invoices:** reads `invoices.xlsx` into a DataTable and adds `Status` and `Reason` columns.
3. **For Each invoice:** reads the row, applies BR-01, BR-02, BR-03 in order, writes the result to the row, counts it, and logs one line.
4. **Write results:** writes the table to `output.xlsx`.
5. **Final count:** logs one summary line.

All file paths, the approved vendor list and the 2% limit come from `Config.xlsx`, so they can be changed without editing the workflow.

## Repository contents

| File | Purpose |
|---|---|
| [`Main.xaml`](Main.xaml) | The robot workflow |
| [`project.json`](project.json) | UiPath project file |
| [`Config.xlsx`](Config.xlsx) | Settings sheet: `InputFile`, `OutputFile`, `ApprovedVendors`, `TolerancePercent` |
| [`invoices.xlsx`](invoices.xlsx) | Starter data (8 invoices) |
| [`output.xlsx`](output.xlsx) | Result of the run on the starter file |
| [`docs/PDD_v1.pdf`](docs/PDD_v1.pdf) | Process Definition Document v1: scope, as-is steps, business rules, exceptions, ROI |
| [`docs/BPMN_As-is.png`](docs/BPMN_As-is.png) | As-is process map (editable file: `docs/BPMN_As-is.drawio`) |
| [`docs/BPMN_To-be.png`](docs/BPMN_To-be.png) | To-be process map with the robot lane (editable file: `docs/BPMN_To-be.drawio`) |
| [`README.md`](README.md) | This file |

## Expected result on the starter file

| Invoice | Vendor | Status | Reason |
|---|---|---|---|
| INV-101 | Nile Paper | READY | |
| INV-102 | Cairo Office Supplies | HOLD | Amount differs from PO by more than 2% |
| INV-103 | Delta Packaging | HOLD | Missing PO |
| INV-104 | Giza Prints | HOLD | Unknown vendor |
| INV-105 | Nile Paper | READY | |
| INV-106 | Delta Packaging | HOLD | Amount differs from PO by more than 2% |
| INV-107 | Cairo Office Supplies | READY | |
| INV-108 | Nile Paper | READY | |

**Totals: READY 4, HOLD 4.**

Expected log, one line per invoice and then a final count:

```
INV-101 | READY
INV-102 | HOLD | Amount differs from PO by more than 2%
INV-103 | HOLD | Missing PO
INV-104 | HOLD | Unknown vendor
INV-105 | READY
INV-106 | HOLD | Amount differs from PO by more than 2%
INV-107 | READY
INV-108 | READY
READY 4 | HOLD 4
```

## How to run

**Requirements**

- [UiPath Studio](https://cloud.uipath.com) (Community edition is free)
- Microsoft Excel installed on the machine

**Steps**

1. Clone or download this repository.
2. Open `project.json` in UiPath Studio.
3. If Studio asks, update or restore the packages from **Manage Packages**.
4. Make sure `Config.xlsx`, `invoices.xlsx` and `output.xlsx` are not open in Excel.
5. Open `Main.xaml` and click **Run File**.
6. Check the **Output** panel against the expected log, and open `output.xlsx`.

**To debug:** set a breakpoint on the `BR-01: PONumber empty?` activity, click **Debug File**, and watch the variables in the **Locals** panel.

## Configuration

Edit `Config.xlsx` (sheet **Settings**) to change behavior without touching the workflow:

| Name | Value | Meaning |
|---|---|---|
| `InputFile` | `invoices.xlsx` | Invoice list to check |
| `OutputFile` | `output.xlsx` | Result file |
| `ApprovedVendors` | `Nile Paper;Cairo Office Supplies;Delta Packaging` | BR-02 list, separated by semicolons |
| `TolerancePercent` | `2` | BR-03: hold only if the difference is *more than* this % of `POTotal` |

## Exceptions

**Business exceptions** (the robot marks the invoice HOLD and continues with the next one):

| ID | Exception | Rule |
|---|---|---|
| BE-01 | Invoice has no PO number | BR-01 |
| BE-02 | Vendor is not approved | BR-02 |
| BE-03 | Amount differs from the PO by more than 2% | BR-03 |

**System exceptions** (the robot logs the error and stops the run): the input file is missing or open in another program, a required column is missing or a number cannot be read, or the output file cannot be written.

## Team

**Team 1**

| Member |
|---|
| Mousa Ashraf |
| Mohamed Fikry |
| Omar Sherif |
| Toka Khaled |
| Rana ElBadry |
| Aseel Gamal |

**Under the supervision of:** Eng. Mariam Mamdouh · Eng. Sherif Ahmed

---

Sprint 1 · Automation & Agentic AI · Sprints × Raya Information Technology
