---
id: add-an-endpoint
title: Add an Endpoint
description: Connect a PC so Gates can check the CAD files on it
---

An endpoint is a PC or a server in your factory that keep CAD files. When you add it , Gates can read the folder you choose.

## Before you start

- The [client](#connect-factory-cad-libraries/good2manufactured) is installed and running on that PC
- Port **9997** is open
- You know the IP address of the PC and the path of the CAD folder
- You have at least one [machine](#prepare-your-factory/production-machines) with a material

## Add it

Open [Endpoints](https://app.floating-gates.com/?menu=Endpoints) and fill the form:

![Form to add a new library](../../src/data/images/add_lib.png "full")

| Field | What to write |
| --- | --- |
| IP Address | The address of the PC , like `192.168.1.2` |
| Port | Always 9997 , you cant change it |
| Library Root Path | The folder with the CAD , like `C:\CAD` |
| Warning Email | Who get the email when a problem is found |
| Library Name | Optional. Use a name people know , like "Downstairs Lab PC" |
| Compatible Machine | The machine that will make these parts |

Then press **Add Remote Library**.

## Tips

- You can select only one machine for each library. The parts are checked for that machine , so keep the CNC parts and the 3D print parts in different folders
- Give a fixed IP to the PC. If the IP change , Gates lose it
- Dont use the whole disk as root path , choose only the CAD folder

Next , [test the endpoint](#connect-factory-cad-libraries/test-and-sync-endpoints).
