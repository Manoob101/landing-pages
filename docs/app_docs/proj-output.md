---
id: proj-output
title: Project Output
description: What you get back after a part is analysed
---

When you run the analysis on a project , Gates dont do only one check. It go through 4 steps , and each step use the result of the one before.

![The 4 steps of Issue Discovery](../../src/data/images/docs-images/issue-discovery-panel.png)

## The 4 steps

| Step | What it do | What you get |
| --- | --- | --- |
| Tolerance analysis | Read the GD&T , so later checks know which faces carry tolerances | Number of GD&T items found |
| Manufacturing feature detection | Find holes , pockets , walls and other features | Number of features found |
| Economic analysis | Estimate the cost from material , machine and tolerances | A quoted price |
| Issue Discovery | Compare all the results and write the problems on the model | List of issues |

In the example above , Gates read 48 GD&T items and 112 features , then finish with no issues.

## Where to read each result

- [GD&T Data Extraction](#working-with-projects/proj-output/gdnt-recognition)
- [Feature Recognition](#working-with-projects/proj-output/feature-recognition)
- [Economic Analysis](#working-with-projects/proj-output/automatic-quotations)
- [Detected Issues](#working-with-projects/proj-output/reviewing-detected-issues)

## Run it again

Changed the material , the machine or a tolerance? Press **Re-run Discovery** at the bottom of the panel. The old result was for the old choices.

> 0 issues mean Gates found nothing against your rules. It dont replace your own design review.
