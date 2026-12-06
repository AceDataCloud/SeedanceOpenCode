# Seedance by Ace Data Cloud for OpenCode

## Connect directly to Seedance

This plugin is retired. OpenCode can connect directly to the maintained Seedance MCP at `https://seedance.mcp.acedata.cloud/mcp`. Set `ACEDATACLOUD_API_KEY` in the environment that starts OpenCode using your [Ace application key](https://platform.acedata.cloud/console/applications).

**OpenCode 2.x** — run this in your project and start a new session.

```sh
opencode mcp add seedance --url https://seedance.mcp.acedata.cloud/mcp --header 'Authorization=Bearer {env:ACEDATACLOUD_API_KEY}'
```

**OpenCode 1.x** — merge this entry into your project's `opencode.json`, then run `opencode mcp list`.

```json
{
  "mcp": {
    "seedance": {
      "type": "remote",
      "url": "https://seedance.mcp.acedata.cloud/mcp",
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:ACEDATACLOUD_API_KEY}"
      }
    }
  }
}
```

Once the direct connection is working, remove your previous plugin target with `opencode plugin remove` on 2.x. For an existing generation, use `seedance_get_task` with the original task ID in `task_id`. [Available tools](https://seedance.mcp.acedata.cloud/.well-known/mcp/server-card.json) · [Previous plugin release](https://github.com/AceDataCloud/SeedanceOpenCode/releases/tag/v0.1.0)

## Archived plugin guide

Native **OpenCode 2.0.26+** plugin: Seedance video tools and same-task results,
with a native `/connect` credential entry, hosted MCP and task Skill. It reuses
[SeedanceMCP](https://github.com/AceDataCloud/SeedanceMCP), not a duplicate API/billing client.
Independent Ace integration; not made or endorsed by Seedance or OpenCode.
[简体中文](readme/README_zh_Hans.md) · [Privacy](PRIVACY.md).

## 1. Install the released plugin

Requires **OpenCode 2.0.26+**. Check `opencode --version`; OpenCode 1 has a different plugin API.
See [OpenCode's plugin manager](https://opencode.ai/v2/docs/plugins/).

The implementation is merged on `main`. Install through the official Git-package mechanism:

```bash
opencode plugin add github:AceDataCloud/SeedanceOpenCode
```

For a fixed version, use the **v0.1.0** Git release:

```bash
opencode plugin add 'github:AceDataCloud/SeedanceOpenCode#v0.1.0'
```

If your network cannot reach the HTTPS shortcut, the official Git SSH form uses your existing GitHub SSH access:

```bash
opencode plugin add 'git+ssh://git@github.com/AceDataCloud/SeedanceOpenCode.git#v0.1.0'
```

[Release notes and source archive](https://github.com/AceDataCloud/SeedanceOpenCode/releases/tag/v0.1.0).
Git release and npm publication are separate: npm availability is not claimed here.
The [community-directory submission](https://github.com/anomalyco/opencode/pull/56666) was closed without merging.
If you installed an earlier candidate target, remove that exact target with `opencode plugin remove`
before adding the released target. Install only one copy.

Installing registers **Seedance by Ace Data Cloud** as a native key/env connection,
a fixed hosted MCP server, and a task Skill. It does not select your chat model or authorize generation.

## 2. Register/sign in and get the right token

Open [Ace Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=opencode_seedance_readme_key).
Find **General application**.
Check Seedance access, balance and [current pricing](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=opencode_seedance_readme_pricing).
Copy the API Key, or **Manage Keys → Create** a separate `OpenCode Seedance` key.

![Copy application key / Manage Keys; Ace account screenshot](assets/get-api-key-en.png)

Review expiry, usage limit and **Allowed APIs**. For this basic workflow permit
`/seedance/videos` and `/seedance/tasks`. Advanced operations may require additional APIs.

![Create a key; credentials redacted](assets/create-api-key-en.png)

Screenshots reused from the author-owned SunoDify tutorial commit
`8d3d03570e73324220f111f7fe343da0792a8071`, collected 2026-10-18. These are Ace account
screens, not OpenCode. The shown `Dify tutorial` name is a source example; use
`OpenCode Seedance`. Copy a raw token without `Bearer `, spaces or quotes. A
`platform-...` management token is not an application key. No trial amount is promised.

## 3. Paste in OpenCode

Reload the plugin, enter `/connect`, choose **Seedance by Ace Data Cloud →
Ace Data Cloud API Token — Seedance**, and paste the token. OpenCode stores it;
the plugin resolves it in memory for the fixed `seedance.mcp.acedata.cloud` destination.
Without a key the server remains disabled. Use `/mcp` to check its connection.
For env setup, export `ACEDATACLOUD_SEEDANCE_API_TOKEN` **to the server process**
before starting. Existing background services do not inherit another shell's env;
`opencode --standalone` provides an isolated first session.

![Official OpenCode TUI reference, not this plugin or Ace execution](assets/opencode-original-1.png)

Official original collected 2026-10-17, capture date/version unknown. It is a real
OpenCode interface reference, not a screenshot of this plugin's dialog. Native UI
capture is queued, not fabricated. Sources: [SOURCES](docs/SOURCES.md).

## 4. First use and task results

```text
Use seedance_list_models to inspect current Seedance models. Do not generate any media.
```

Your chat model may bill for conversation even when no service generation runs.
After explicit price/budget approval, submit `seedance_generate_video` once. Preserve `task_id`.
Query `seedance_get_task(task_id=...)` with that same ID until the returned task confirms
success and final media URLs. Pending/processing or a preview link is not completion.
Never resubmit a generation to poll. No automatic paid retries or model fallback.
The existing MCP owns response normalization; inspect its current returned status.

## Troubleshooting

| Symptom | Action |
|---|---|
| No entry | Verify OpenCode 2, exact plugin target and reload. |
| Disabled/401/403 | Check raw token, service access, expiry, restrictions and balance. |
| Pending | Query same task ID, do not generate again. |
| 429/5xx/timeout | Keep task/trace ID, inspect original status before new charge. |
| Existing same-name server | User configuration takes precedence; plugin does not overwrite it. |

Model chat and Seedance charges are separate. Installation/connection is not final
media, unique billing or customer-revenue proof. [Report a problem](https://github.com/AceDataCloud/SeedanceOpenCode/issues).

[Reproduce the free packed-package host check](docs/VERIFY.md). This is not a generation, official-listing or billing test.
