---
id: connect-claude
title: Claude
description: Register the AI Connect MCP server with Anthropic using your Gates API key.
---

With this connection Claude can read the issues and projects of your factory from Gates.

## 1. Get the key

Open the [Licence and API Key page](https://app.floating-gates.com/profile) and press **Generate**. Copy the key , it is shown only one time.

![Where to generate the key](../../src/data/images/docs-images/generate-api-keys.png "full")

## 2. Add the connector in Claude

1. Open [Connectors](https://claude.ai/customize/connectors) in Claude
2. Press **Add** , then **Add custom connector**
3. Server URL : `https://app.floating-gates.com/api/mcp`
4. For the sign-in choose **API key** , paste your key and send it as **Authorization: Bearer**
5. Press **Add**

If you see **Request headers** in place of API key , add the header `authorization` with the value `Bearer your-key`.

On Team and Enterprise plans the owner add it first , from the organization settings. Then each person press **Connect**.

## Or use Claude Code

```bash
claude mcp add --transport http floating-gates https://app.floating-gates.com/api/mcp --header "Authorization: Bearer your-key"
```

Check it with `claude mcp list`. It should say connected.

## 3. Try it

Ask Claude something like:

> Which issues are still open in my projects?

## If it dont work

- The value need the word `Bearer` and one space before the key , if you write the header by hand
- If you rotate the key , remove the connector and add it again
- A shared connector use one key for everybody , so share it only with people who can see your projects
