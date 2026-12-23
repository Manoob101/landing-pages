---
id: gdt-results-and-tolerances
title: GD&T Results and Tolerances
description: How to read the tolerances and what they do to cost and issues
---

After the drawing is read , the tolerances are listed in the project next to the material and the machine.

![Material , machine and tolerances of a project](../../src/data/images/docs-images/project-side-panel.png)

## Read one line

`0.05 in | D B C` mean:

- the symbol in front is the type of control , here a surface profile
- **0.05 in** is the size of the zone where the surface must stay
- **D B C** are the datums , the surfaces you measure from , in this order

## Typical issues

| Issue | What to do |
| --- | --- |
| Dimensional tolerance too small | Relax it , or choose a more precise machine |
| Tolerance uncorrelated | Gates cant connect it to a surface. Check the drawing |

## Is it too tight?

Each machine has a precision. On the Machines page , for example , FDM show ±0.1 mm , SLS ±0.03 mm and SLA ±0.005 mm. If the drawing ask ±0.01 mm and the part go on an FDM printer , it will not work.

## Tolerance and price

Tight tolerance cost more. The surcharge come from the table you set in [Economics](#prepare-your-factory/economics) , and it is a separate line in the quote.

> Before you pay for a tight tolerance , ask if the part really need it. Many times ±0.05 do the same job as ±0.01.

## Wrong value?

Remove it with the **x** and compare again with the PDF. See [GD&T Data Extraction](#working-with-projects/proj-output/gdnt-recognition).
