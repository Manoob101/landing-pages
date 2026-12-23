---
id: cad-revisions
title: CAD Revisions
description: How Gates stay on the latest version of your files
---

Parts change all the time. The risk is that somebody check version 2 while the designer already saved version 3. Gates avoid this by reading the file from the place where it is saved.

![Files found on an endpoint and the projects linked to them](../../src/data/images/docs-images/endpoint-files.png "full")

## How it work

1. The [Good2Manufacture Client](#connect-factory-cad-libraries/good2manufactured) watch the folder you registered
2. When the server ask for a file , the client give the latest revision
3. The file stay linked to its project , so the checks run on the current geometry

You dont need to upload the same part again after every change.

## What to look at

- **Linked target projects.** The project that belong to each file
- **Run count.** How many times the file was analysed
- **Discovered CAD geometries.** The full path of the file on that PC

## After a design change

1. Save the CAD in the same folder , with the same name
2. Open [Endpoints](https://app.floating-gates.com/?menu=Endpoints) and press **Run Issue Finder Now**
3. Open the project and check if the old issues are gone

> Same file name keep it simple. A copy called `part_final_v2.step` is a different file for Gates.

CAD version history is part of the Enterprise plan , see [Pricing](https://floating-gates.com/pricing).
