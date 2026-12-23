---
id: gdnt-recognition
title: GD&T Recognition
description: Gates read the tolerances from your drawing and put them on the 3D model
---

GD&T say how precise each surface must be. Normally it stay in a PDF and somebody has to read it line by line. Gates extract it and place it on the 3D part.

![GD&T placed on the 3D model](../../src/data/images/docs-images/gdt-on-model.png)

## What you need

- A CAD file of the part , for example STEP
- The GD&T drawing in PDF

On the Huckster Interface the PDF is matched **by file name** , so give both files the same name:

```text
bracket.step
bracket.pdf
```

## What it extract

- Dimensions with their limits , like `R 0.125 ±0.02`
- Diameters , like `Ø 1.25 ±0.008`
- Geometric tolerances with their datums , like `0.05 | D B C`

Each one is connected with a line to the surface it belong to. The same list is in the side panel under **Tolerances**.

## Check the result

1. Open the project and keep the PDF next to the model
2. Compare the most critical tolerances first
3. If one is wrong , remove it with the **x** next to it

> The tolerances are used by the next checks and by the price. 2 minutes here save you a wrong quote later.

To understand what Gates do with them , read [GD&T Results and Tolerances](#understanding-dfm-checks/gdt-results-and-tolerances).
