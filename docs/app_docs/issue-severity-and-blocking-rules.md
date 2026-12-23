---
id: issue-severity-and-blocking-rules
title: Issue Severity and Blocking Rules
description: Which issue to fix first, and who decides if the part can go on
---

Not every issue has the same weight. The label on top of the issue tell you how serious it is.

![A warning opened by a person](../../src/data/images/docs-images/issue-card.png)

## The levels

| Level | Meaning | Example |
| --- | --- | --- |
| Critical | The part cant be made like this | Undercut that no tool can reach |
| Warning | It can be made , but with risk or extra cost | A flatness that need grinding |
| Info | Good to know , nothing to change | A radius that match your tool |

The second label tell who found it. **HUMAN FOUND** mean a person opened it.

## What block a part

Gates flag , a person decide. It never change the CAD and it never throw away a file alone.

An issue stay open until somebody turn the switch from **ISSUE** to **OK**. So a simple rule for your team can be:

1. **Critical open** : dont send a price , dont start the machine
2. **Warning open** : somebody technical must write a reply and close it
3. **Only info** : go on

## Before you commit

- Filter the Projects page with **Show Problematic Only**
- Open each project and read the open issues
- Close them with a reason , not only with a click

> If you accept a critical issue , write why. In 6 months somebody will ask.

To change what Gates look for , edit your [Manufacturing Constraints](#prepare-your-factory/manuf-contraints).
