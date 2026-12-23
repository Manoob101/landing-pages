---
id: manuf-contraints
title: Manufacturing Constraints
description: Register a design playbook to enforce rules on the device you have to produce.
---

Every factory has rules like "no wall under 1 mm on this machine". Usually they are in a PDF or in the head of one person. In Gates they go in the **Design Playbook** , and every file is checked against it.

![An endpoint covered by the design playbook](../../src/data/images/docs-images/endpoint-playbook.png)

## What to put in it

- Minimum wall thickness
- Minimum distance between holes , and from a hole to the edge
- Which shapes your tools cant reach
- The tightest tolerance you can hold

## One playbook , one machine

A playbook is attached to a machine. This pair is what the analysis use , because a wall that is fine for a CNC can be too thin for a 3D printer. So before you write the rules , set your [Production Machines](#prepare-your-factory/production-machines).

## Set it up

1. Open **Design Playbook** in the left menu
2. Choose the machine
3. Add your rules
4. Run the analysis on a part you already know , and see if the result make sense

If the menu is grey , your plan dont include it.

## Check that it is used

Open [Endpoints](https://app.floating-gates.com/?menu=Endpoints). Each PC show **Covered by design Playbook: Yes** or **No**. If it say No , the files on that PC have no rules to be checked against.

> Start with the 5 rules that cost you most money when somebody forget them. Too many rules on day one give too many issues , and people stop reading.
