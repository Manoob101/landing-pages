---
id: test-and-sync-endpoints
title: Test and Sync Endpoints
description: Check that a PC answers, then bring its files into projects
---

After you add an endpoint , check that the server can really see it. Then sync the files.

![Two endpoints , one open with its files](../../src/data/images/docs-images/2-endpoints.png "full")

## Test it

1. Open [Endpoints](https://app.floating-gates.com/?menu=Endpoints)
2. Press **Test Presence** on the top right
3. Open the endpoint and look at **Remote Directory Found**. It should say **Reachable**

## Sync the files

| Button | What it do |
| --- | --- |
| Find Files | Look in the folder and list the CAD it find |
| Sync Files to Projects | Make a project for the files , or update the linked one |
| Run Issue Finder Now | Start the analysis without waiting |
| Trash icon | Remove the endpoint from Gates |

Use them in this order , from left to right. The files appear under **Discovered CAD geometries** and the projects under **Linked target projects**. Click a project name to open it.

## If it is not reachable

- Is the PC on and connected to the network?
- Is the client running? In the terminal it should say `Server listening on port 9997`
- Is port 9997 open in the firewall?
- Is the IP still the same?
- Is the path correct? Check for a typing mistake

Most of the time it is the firewall. Install steps for [Windows](#connect-factory-cad-libraries/good2manufactured/install-good2manufactured-win) , [Linux](#connect-factory-cad-libraries/good2manufactured/install-good2manufactured) and [macOS](#connect-factory-cad-libraries/good2manufactured/install-good2manufactured-mac) show how to open it.
