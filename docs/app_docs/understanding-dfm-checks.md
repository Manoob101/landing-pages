---
id: understanding-dfm-checks
title: Understanding DfM Checks
description: What Gates look at before it says a part can be made
---

DfM mean Design for Manufacturing. The question is simple : can this part be made , with my machine , at a normal cost?

![Issues found on a part](../../src/data/images/screenshot0.png)

## What is compared

Gates put 3 things together:

1. **The part** : its shape and its features
2. **The drawing** : the GD&T and tolerances
3. **Your factory** : machine , material and the rules in your design playbook

The same part can be fine in one factory and impossible in another. So the result is only as good as your [factory setup](#prepare-your-factory).

## Examples of checks

| Issue | Why it is a problem |
| --- | --- |
| Undercut | The tool cant reach the surface |
| Holes too close | The material between them can break |
| Material too thin | The wall bend or vibrate during machining |
| Sharp corner not possible | A round tool always leave a radius inside |
| Tools not available | You dont have a tool for this feature |

## From check to decision

The numbers under each issue are the faces of the model where it was found. Gates show the problem , then a person decide to change the part , change the machine or accept it.

## Go deeper

- [GD&T Results and Tolerances](#understanding-dfm-checks/gdt-results-and-tolerances)
- [Issue Severity and Blocking Rules](#understanding-dfm-checks/issue-severity-and-blocking-rules)
- [Reviewing Detected Issues](#working-with-projects/proj-output/reviewing-detected-issues)
