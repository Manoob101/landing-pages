---
id: working-with-projects
title: What is a Project
description: One part, its drawing, and everything Gates find about it
---

A project is the place where one part lives inside Gates. It keep the CAD , the GD&T drawing , your choices and the results together , so nobody has to search in emails for the last version.

![A project open in the workspace](../../src/data/images/docs-images/project-workspace.png "full")

## What is inside

- **CAD model.** The 3D part , you can rotate it and click its surfaces
- **GD&T document.** The drawing in PDF. It is optional , but without it there is no drawing to read tolerances from
- **Materials and manufacturing method.** What the part is made of and on which machine
- **Tolerances and surface finish.** Read from the drawing or added by you
- **Issues.** Problems found by Gates or written by a person

## Where projects come from

| Source | How it start |
| --- | --- |
| Huckster Interface | A customer or supplier upload a file on your portal |
| Internal endpoints | Gates find the file on a PC in your factory and sync it |
| You | You create it by hand , see [Create a Project](#working-with-projects/create-a-project) |

In the [Projects page](https://app.floating-gates.com/?menu=Projects) you can filter by source , so customer work and internal work dont mix.

> If a new project is not in the list , check the **Show Committed Only** filter. When it is ON , projects that are not committed yet are hidden.

## What happen next

1. The part is analysed , see [Project Output](#working-with-projects/proj-output)
2. You or the customer fix the issues
3. A price is agreed and the work start , see [Manufacturing Commitments](#working-with-projects/interact-with-your-first-order)
