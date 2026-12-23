---
id: connect-mistral
title: Mistral
description: Register the AI Connect MCP server with Mistral using your Gates API key.
---

With this connection you can ask Mistral about your parts , and it get the answer from Gates.

## 1. Get the key

Open the [Licence and API Key page](https://app.floating-gates.com/profile) , press **Generate** and copy the key. It is shown only one time , so save it.

## 2. Add the connector

Open [Mistral Studio](https://console.mistral.ai/connectors) , go to **Connectors** and press **New connector**. Choose a custom one and fill it like this:

![Custom connector in Mistral](../../src/data/images/docs-images/custom-connector.png)

| Field | Value |
| --- | --- |
| Server | `https://app.floating-gates.com/api/mcp` |
| Title | Floating Gates |
| Authentication Method | Custom |
| Connection header | Authorization |
| Global header | Bearer |
| Value | Your Gates API key |

To see the last 2 fields , turn on **Advanced headers settings**. Then press **Create and connect**.

## 3. Try it

Start a chat , select the Floating Gates connector and ask something simple:

> Did you find any issues today?

![Mistral answer with the issues of the day](../../src/data/images/mistral_output.png)

## If it dont work

- Copy the key again , without spaces
- Did you rotate or revoke the key? The old one stop working
- Check the server address , it must finish with `/api/mcp`

> The key open your factory data. Dont put it in a chat or in a shared document.
