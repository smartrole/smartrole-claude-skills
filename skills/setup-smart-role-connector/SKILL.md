---
name: "setup-smart-role-connector"
description: "Guide the user through signing in to the Smart Role MCP server bundled with this plugin so the other skills can create and manage personas, soft skills, scorecards, scenarios, and training paths"
---

This skill only applies when the user wants to use the other skills in this plugin (creating virtual customers, soft skills, or scenarios) and the Smart Role MCP tools are not yet available in the conversation.

Check whether Smart Role MCP tools are already available before doing anything else. If they are, skip this skill entirely and proceed with the user's request.

This plugin declares the Smart Role MCP server itself (the `smart-role` server in the plugin's `.mcp.json`), so there is no server to add by hand. If the Smart Role MCP tools are not available, the user most likely has not signed in yet. Tell them to sign in to the Smart Role server that came with this plugin:

- In Claude (web or desktop): open Settings, then Connectors, find Smart Role in the list, and click Connect. Claude opens a Smart Role sign-in page: they sign in to their Smart Role workspace and approve the access.
- In Claude Code: run `/mcp`, choose `smart-role`, then sign in and approve the access.

Mention that the connection only sees the Smart Role workspace they approve, with their permissions in it. More details are on the MCP page of their Smart Role settings (https://app.smartrole.ai/settings/mcp).

Once the user confirms they are signed in, or once Smart Role MCP tools appear in the available tools, proceed with their original request using the other skills in this plugin.

Do not attempt to call any Smart Role MCP tool before confirming it is available. Do not tell the user to add any other MCP server or connector, and never ask for, guess, or handle access tokens, API keys, or passwords on the user's behalf.
