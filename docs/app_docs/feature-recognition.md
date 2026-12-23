---
id: feature-recognition
title: Feature Recognition
description: Find the holes, pockets and walls that a machine has to make
---

For a CAD viewer a part is only surfaces. For a machinist it is holes , pockets , slots and walls. Feature recognition give Gates the machinist view.

![112 features recognized on one part](../../src/data/images/docs-images/feature-detection.png)

## Why it matter

Most manufacturing problems belong to a feature , not to the whole part. Some examples:

- 2 holes too close to each other
- A wall too thin for the material
- An undercut that a 3-axis tool cant reach
- A slot where no tool is available

If Gates know where the features are , it can check each one against your machine and your rules.

## How it work

Gates map the features and how they are connected to each other , like a graph. So it see that a hole is near a wall , not only that there is a hole. More about it in [Gates components](#core-components).

## Turn it on

1. Open [Factory Features](https://app.floating-gates.com/?menu=Factory+Features)
2. Set **Manufacturing Features Discovery** to ON

If the switch is grey , your plan dont include it. Feature recognition start from the Standard plan.

## Read the result

The number of features is shown in the Issue Discovery panel. When a feature has a problem , you see its name in the issue , for example `Slot/1-2: Tools Not Available`.
