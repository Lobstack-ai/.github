<div align="center">

<a href="https://www.lobstack.ai/download">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Lobstack-ai/.github/main/profile/assets/banner-light.png">
    <img src="https://raw.githubusercontent.com/Lobstack-ai/.github/main/profile/assets/banner-dark.png" alt="Lobstack. The computer where AI does the work, beside the LobstackOS desktop." width="900">
  </picture>
</a>

<br>
<br>

[**Download**](https://www.lobstack.ai/download) &nbsp;·&nbsp; [Source](https://github.com/Lobstack-ai/app) &nbsp;·&nbsp; [API](https://www.lobstack.ai/api) &nbsp;·&nbsp; [Docs](https://www.lobstack.ai/docs) &nbsp;·&nbsp; [Pricing](https://www.lobstack.ai/pricing)

</div>

<br>

Computers were built for a person at the keyboard. You read the email before it
went out. You checked the amount before you paid.

Now AI agents are doing that work, with your files, your logins and your money.
**We're building the whole computer for that, not just the agent:** the operating
system, the language, the cloud and the machine it runs on. Every run leaves a
record of what happened and what it cost.

| Product | What it is |
|---|---|
| **LobstackOS**<br><sub>Public beta</sub> | A whole desktop for you and your agents, on the computer you have. For Windows, macOS and Linux. |
| **Lobstack Cloud**<br><sub>With Team and Business</sub> | LobstackOS on a computer we run, so agents work while yours is off. |
| **Lobstack API**<br><sub>Live</sub> | One connection to many AI models, with a receipt on every call. |
| **Astac**<br><sub>Open source</sub> | [The language](https://github.com/Lobstack-ai/astac) where agents have to ask. |
| **Lobstack Computer**<br><sub>In development</sub> | A computer built around LobstackOS. |

<br>

## LobstackOS

Message an agent like a colleague. It works in your files and apps, and stops
before it changes anything.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Lobstack-ai/.github/main/profile/assets/approval-light.png">
    <img src="https://raw.githubusercontent.com/Lobstack-ai/.github/main/profile/assets/approval-dark.png" alt="Approvals in LobstackOS: a plan with its steps, then a GitHub request with its details. Each has Approve and Not Now." width="860">
  </picture>
</div>

<br>

- **The computer decides when to ask, not the AI.** By default, reading goes straight
  through. Writing, running, sending and spending wait for you, with the exact change
  on screen. Sending as you and deleting wait on every setting.
- **Bring any agent.** Claude Code, Codex, Gemini CLI, GitHub Copilot CLI, Hermes
  Agent and others run inside Lobstack, on your own accounts, under the same rules.
- **You can undo it.** One click puts back the files a job changed.
- **It earns more room.** After enough clean approvals, an agent can offer to stop
  asking for that one thing. Moving money and deleting always ask.
- **It stays with you.** Your files and your agents' memory live on your computer.
  When an agent uses a cloud model, the text it needs goes to that model.

Free to download, with no card. [**Download it**](https://www.lobstack.ai/download), or
use Homebrew on a Mac:

```bash
brew install --cask lobstack-ai/tap/lobstack
```

<br>

## The API

Keep the OpenAI SDK you already use. Change the base URL and the key.

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://www.lobstack.ai/api/gateway/v1",
    api_key="lsk_live_...",
)

reply = client.chat.completions.create(
    model="auto",  # or name any model in the list
    messages=[{"role": "user", "content": "Explain a B-tree in two lines."}],
)
```

With `auto`, Astacor picks the cheapest tier that can handle the request, and
never a model above your plan. Every call comes back with a receipt, in the
response headers or at the end of a stream:

```json
{
  "request_id": "2f1c…",
  "requested_model": "claude-opus-5",
  "served_model": "gemini-3.8-flash",
  "routed": true,
  "priced": true,
  "cost_usd": 0.003281,
  "savings_usd": 0.018594,
  "baseline_model": "claude-opus-5",
  "baseline_reason": "named",
  "baseline_cost_usd": 0.021875
}
```

If we don't know a price, `cost_usd` is `null`. It never says `0`, because that
would mean the call was free. A saving always names what it was measured against.

[Quickstart](https://www.lobstack.ai/docs/quickstart) · [Models and prices](https://www.lobstack.ai/models)

<br>

## Open source

| Repository | What it is |
|---|---|
| [**app**](https://github.com/Lobstack-ai/app)<br><sub>Apache-2.0</sub> | The desktop app, the agent runtime and the approval system. |
| [**astac**](https://github.com/Lobstack-ai/astac)<br><sub>Apache-2.0</sub> | The language for agents, its checker and its examples. |
| [**lobstack-gateway**](https://github.com/Lobstack-ai/lobstack-gateway)<br><sub>MIT</sub> | A typed TypeScript client, plus the published spec for the API and its receipt. |
| [**lobstack-cli**](https://github.com/Lobstack-ai/lobstack-cli)<br><sub>MIT</sub> | The API from your terminal, and a local proxy for tools that speak OpenAI. |
| [**lobstack-mcp**](https://github.com/Lobstack-ai/lobstack-mcp)<br><sub>MIT</sub> | An MCP server for Claude Desktop, Claude Code, Cursor, Zed and others. |

Pull requests are welcome. Start with the app's
[contributing guide](https://github.com/Lobstack-ai/app/blob/main/CONTRIBUTING.md).
The hosted API, the Console and lobstack.ai are closed source, and the Lobstack
name and logo aren't part of the licenses.

<br>

## What we don't claim

- **No security certificate yet.** We hold no SOC 2 or other audited certification.
  [Security](https://www.lobstack.ai/docs/security) says what runs today and what doesn't.
- **No promised uptime.** The [status page](https://www.lobstack.ai/status) counts
  real requests, and you can read it any time.
- **No perfect agents.** They make mistakes, and approvals lower that risk without
  removing it. The [threat model](https://github.com/Lobstack-ai/app/blob/main/docs/THREAT-MODEL.md)
  says what each defense catches and misses.

<br>

<div align="center">

Found a security problem? [Report it privately](https://github.com/Lobstack-ai/app/security/advisories/new).
For anything else, write to **hello@lobstack.ai**.

[Website](https://www.lobstack.ai) &nbsp;·&nbsp; [X](https://x.com/lobstackai) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/company/lobstackai) &nbsp;·&nbsp; [About](https://www.lobstack.ai/about)

</div>
