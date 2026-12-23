---
id: automatic-library-analysis
title: When DfM Analysis happen?
description: The moments when Gates check your files
---

You dont have to remember to check a file. Once an endpoint is connected , Gates work in the background and keep its files under analysis.

![Dashboard with the documents under analysis](../../src/data/images/output.png "full")

## When it run

| Where the file is | When it is checked |
| --- | --- |
| On an endpoint | In the background , while the client is running |
| On an endpoint , but you need it now | When you press **Run Issue Finder Now** |
| In an open project | When you start the analysis , or press **Re-run Discovery** |

## Read the dashboard

- **Documents coming from cloud** : projects that arrived online
- **Local documents under analysis** : files from your endpoints
- **Possible manufacturing issues** : problems waiting for a person
- **Connected endpoints** : PCs that Gates can reach

If the issues box is red , start from there.

## When something is found

Gates write the issue in the project and send an email to the **Warning Email** of that endpoint. It dont touch the CAD.

## When nothing is checked

1. The client is not running on that PC
2. The endpoint has no design playbook , see [Manufacturing Constraints](#prepare-your-factory/manuf-contraints)
3. **Parse your Network for Manufacturability** is OFF in [Factory Features](https://app.floating-gates.com/?menu=Factory+Features)

> A PC that is off cant be checked. If the CAD is important , keep it on a machine that stay on.
