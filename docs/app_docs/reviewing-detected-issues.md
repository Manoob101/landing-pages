---
id: reviewing-detected-issues
title: Reviewing Detected Issues
description: Read an issue, find it on the part, and close it
---

Every problem Gates find become an issue inside the project. Gates never change your geometry , so each issue need a person to decide.

![Issues in the project side panel](../../src/data/images/docs-images/issue-list.png)

## Read an issue

| Part | Meaning |
| --- | --- |
| Title | What is wrong , like `Undercut` |
| On surface | The number of the faces with the problem |
| Reply box | Talk about it with the others on the project |
| Switch | **ISSUE** mean open , **OK** mean closed |

A line go from the issue to the surface on the 3D model , so you see where it is.

## Review them

1. Start with the issues that stop the part from being made , like undercuts
2. Look at the surface on the model and on the drawing
3. Decide : change the design , change the machine , or accept it
4. Write the reason in the reply box
5. Turn the switch to **OK**

A closed issue stay in the list in green with the date , so later you can see who had the doubt and what was decided.

## If you change the design

Dont close the issue by hand before checking. Update the CAD , run the analysis again and see if it is still there.

## Common ones

- **Undercut** : the tool cant reach the surface
- **HolesTooClose** : not enough material between 2 holes
- **MaterialTooThin** : the wall can bend or break
- **Dimensional Tolerance too Small** : tighter than what the machine can do
