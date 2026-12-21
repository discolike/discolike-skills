---
name: setup
description: DiscoLike setup — connect the agent to DiscoLike. Use when no DiscoLike MCP tools are visible, when `discolike auth status` or `account usage` fails on auth, or when the user asks to set up, connect, or log in to DiscoLike. Checks the connection and tells the user how to sign in.
allowed-tools: Read
---

# DiscoLike setup

This plugin includes the hosted DiscoLike MCP server. Signing in to it is all most users need. The `discolike` CLI is optional, for users who already have it. Stop at the first step that proves a working connection.

The user does every sign-in. Do not install packages, create accounts, or ask for, read, or store credentials.

## 1. Check MCP

If tools named `discover-similar-companies` or `account-status` are in your tool list, call `account-status`. Success means DiscoLike is connected: name the plan and remaining quota in one line and stop.

## 2. Ask the user to sign in

If the tools are missing or fail on auth, ask the user to open their client's MCP server or connector settings (`/mcp` in Claude Code), choose `discolike`, and sign in through the browser. Then repeat step 1.

A user without an account creates one at discolike.com/signup first. Stop until they have confirmed it by email and picked a plan.

## 3. Check the CLI, if the user already has it

Only when the user wants the CLI:

```bash
discolike auth status; echo "exit_code=$?"
```

- **exit_code=0** with `"valid": true`: signed in. The skills need version 0.4.1 or later; check with `discolike --version`.
- **exit_code=3**: not signed in. Ask the user to run `discolike auth login` in their own terminal.
- **exit_code=5**: network. Say so and stop; nothing here fixes that.
- **command not found**, or an older version: use MCP instead, or point the user to the CLI documentation at docs.discolike.com.

Verify with `discolike account usage --format json` and report the plan and remaining quota in one sentence.

## After setup

Return to whatever the user asked for. If setup was the whole request, offer one concrete first task: a free count for their ICP, or a 25-record discovery sample.

## Troubleshooting

| Symptom                                | Cause                                              | Fix                                                                |
| -------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------ |
| MCP tools missing after signing in     | Client needs a restart, or OAuth was not completed | Restart the client, retry the authorization                        |
| `auth status` exit 3 right after login | Expired OAuth session                              | The user runs `discolike auth logout`, then `discolike auth login` |
