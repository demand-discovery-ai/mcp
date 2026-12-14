# Demand Discovery AI™: MCP Server to Validate Startup Ideas with Real Demand Evidence

**The MCP server for startup idea validation and market validation.** Real people, quoted in their own words, linked to the source, talking about your idea.

> **Behavior over opinion.™** Validate startup ideas inside your AI assistant, grounded in real behavioral signals.

**Works in ChatGPT, Claude (web & Desktop), Claude Code, Meta Muse, Grok / Grok Bot, Cursor, Windsurf, Devin Desktop, Cline, and v0 by Vercel, plus the vibe-coding platforms Replit, Lovable, Bolt, Base44 and v0.** Validate ideas right where you build.

* **Watch the 1-minute walkthrough:** <https://demanddiscovery.ai/demo>
* **Try the $0 Free Market Research flow:** <https://demanddiscovery.ai/free-market-research-report>
* **Want your agent to discover ideas from your own notes first?** Pair this MCP server with our free, open-source companion workflow: **[Friction Ferret](https://github.com/cecilough/friction-ferret)**.

This repository contains the public manifest, license, trademark notice, and install instructions for the [Demand Discovery AI™](https://demanddiscovery.ai) Model Context Protocol (MCP) server.

The server itself is **hosted**, **stateless**, and **free to connect** with no API key or signup. Source code for the server is proprietary and not published.

---

## Tools (14 Live Tools)

| Tool | What it does |
|---|---|
| `ask_demand_discovery` | Answers startup validation, demand, ICP, and customer-interview questions |
| `get_validation_framework` | Explains the 3-step validation framework |
| `explain_demand_signals` | Explains what counts as real demand and the behavioral signals behind the evidence |
| `get_data_source_categories` | Explains the four behavioral signal buckets |
| `compare_validation_approaches` | Compares evidence-based validation with generic AI opinion scores and trend tools |
| `get_product_details` | Returns current products, pricing, Stripe checkout details, and x402 agent payment specs |
| `start_demand_report` | Runs a $0 Free Market Research report and delivers the overview right in chat |
| `validate_real_demand` | Starts a full Demand Discovery Report™: real people quoted in their own words, each tied to its source, plus named prospects and a Build / Pivot / Kill verdict™ |
| `get_demand_report_status` | Streams the finished report into chat |
| `start_agentic_launch` | Click Start to define your 5 ICPs, find them, and draft ready-to-post replies for the exact threads where they described the pain (included in the price) |
| `open_idea_refinement` | Opens conversational idea refinement for any paid report and prepares up to 2 suggested pivots for eligible PIVOT or KILL reports |
| `get_idea_refinement` | Shows your idea's editable fields (with origin labels) and saved suggested pivots right in chat (read-only) |
| `preview_refined_idea` | Builds a revised preview from your conversational edits or chosen suggested pivot (1 or 2) to review before running |
| `run_refined_idea` | Runs one new paid Demand Discovery Report™ for the exact revised idea or pivot you approved in chat |

## What it does

Every Demand Discovery report shows you the evidence behind your idea: **real people, quoted in their own words, asking for what you want to build**, each quote tied to the source it came from, compiled in minutes.

Find out if real buyers are already asking for your solution and start conversations with your first prospects. Demand Discovery increases your **validation velocity** so you can build the right things with confidence. Start with a free Market Research brief, then unlock full evidence, named prospects, conversational idea refinement / pivot testing, and ready-to-post replies. Use it for:

- Finding real people asking for what you want to build, quoted in their own words and linked to the source
- Validating a startup idea with real behavioral demand signals
- Identifying your ICP (Ideal Customer Profile): who wants your idea and where they are
- Checking market signals, defensibility, and whether to Build, Pivot, or Kill
- Editing assumptions or testing 2 viable pivot alternatives right in chat after a Pivot or Kill verdict
- Running a **$0 Free Market Research Report** for any idea, delivered directly in chat
- Running the optional paid **$49 Demand Discovery™ Report** for real verbatim buyer quotes, source links, and named prospects (payable by humans via Stripe, or autonomously by agents via x402 USDC on Base)

It exposes **14 tools**: six read-only knowledge tools, four core report and launch tools (free Market Research inline in chat, paid Demand Discovery™ Report checkout and status, and 90-day Agentic Launch), and four conversational Idea Refinement and Smart Pivot tools.

---

## Install in 30 seconds

The canonical MCP endpoint is:

```
https://mcp.demanddiscovery.ai/api/mcp
```

No API key. No signup. Free to connect.

**Meta Muse (iPhone / Android / Web):** Open a Muse chat and send:

```text
Connect a new tool for me called Demand Discovery using https://mcp.demanddiscovery.ai/api/mcp (no auth needed).
```

**Grok / Grok Bot:** Send that same message in Grok Bot chat and tap Approve (or add `https://mcp.demanddiscovery.ai/api/mcp` in Grok Connectors).

**Claude Desktop, one command:**

```sh
npx demand-discovery-install
```

That writes the config for you. Restart Claude Desktop and the tools appear. For any other client (or if you prefer pasting JSON manually), use the guides below.

**Claude Code, as a plugin (MCP server + skill):**

```sh
/plugin marketplace add demand-discovery-ai/mcp
/plugin install demand-discovery@demand-discovery-ai
```

That registers the MCP server *and* installs a skill you invoke by saying "I have an idea I would like to run through Demand Discovery" (asking "should I build this?" works too). See [`plugins/demand-discovery/`](./plugins/demand-discovery/).

**Any of 70+ coding agents (Cursor, Windsurf, Codex, OpenCode, and more), one command for the Skill:**

```sh
npx skills add demand-discovery-ai/mcp
```

That installs the Demand Discovery Skill into whichever coding agents you use. The Skill carries the server URL and walks your agent through connecting to the hosted MCP (add the MCP connector for your client with the guides below if it is not connected yet).

**Claude (web, paid plans), Claude Desktop, and v0** can also use the same skill as a downloadable `.zip` (upload it in your client's Skills panel):

```
https://mcp.demanddiscovery.ai/demand-discovery-skill.zip
```

Pick your AI client:

| Client | Install guide |
|---|---|
| **Claude (web)** | [`examples/claude-web.md`](./examples/claude-web.md) |
| **Claude Desktop** | [`examples/claude-desktop.md`](./examples/claude-desktop.md) |
| **Claude Code** | [`examples/claude-code.md`](./examples/claude-code.md) |
| **ChatGPT** | [`examples/chatgpt.md`](./examples/chatgpt.md) |
| **Cursor** | [`examples/cursor.md`](./examples/cursor.md) |
| **Devin Desktop / Cline** | [`examples/devin.md`](./examples/devin.md) |
| **v0 by Vercel** | [`examples/v0.md`](./examples/v0.md) |
| **Replit · Lovable · Bolt · Base44** | [`examples/vibe-coding-agents.md`](./examples/vibe-coding-agents.md) |

The canonical install page with copy-paste snippets and a 60-second walkthrough is at **<https://mcp.demanddiscovery.ai/?utm_source=github&utm_medium=readme&utm_campaign=install>**.

For autonomous installer agents (Cline-style), see [`llms-install.md`](./llms-install.md).

---

## Pair with Friction Ferret (Open-Source Startup Idea Finding Skill)

Want an end-to-end agent workflow that finds startup ideas from your own daily work before validating them?

**[Friction Ferret](https://github.com/cecilough/friction-ferret)** (MIT, free and open source) reads your recent notes, calls, and chats privately inside your own AI session, ranks recurring problems into personal shortcuts vs. real business opportunities, and hands your #1 idea straight to the Demand Discovery MCP server to test against real market demand.

---

## How it works

1. **Install** the MCP server in your AI client (one-time, 30 seconds).
2. **Say** "I have an idea I would like to run through the Demand Discovery connector." Your agent takes it from there (any validation question works too).
3. **Get the free Market Research report** right in chat (with a copy emailed to you). When you want real customer proof, continue in the same conversation for the $49 Demand Discovery™ Report, conversational Edit Idea / Smart Pivots, and 90-day Agentic Launch.

The 3-step product flow:

| Step | What you get | Price |
|---|---|---|
| **1. Market Research** | Executive summary · Target market · TAM, SAM & SOM · Growth rate & drivers · Positioning strategy · Competitive landscape · Go-to-market plan · Pricing strategy · Opportunities & risks | Free ($0) |
| **2. Demand Discovery Report** | Real people asking for your idea, quoted in their own words and linked to the source, plus your Build / Pivot / Kill verdict™, conversational idea editing, and 2 suggested pivots for Pivot/Kill reports | $49 |
| **3. Agentic Launch** | Click Start to define your 5 ICPs, find them, and draft ready-to-post replies where they described the pain | Included |

Packs: Starter (2) · Founder Pack (5) · Studio Pack (25).

### Checkout for Humans & Autonomous Agents (Stripe + x402 USDC)

- **For people:** `validate_real_demand` returns a standard 1-tap Stripe checkout link.
- **For autonomous agents:** Paid validation is live on **Coinbase Bazaar** via the **x402** protocol (`USDC` on Base) at `POST https://demanddiscovery.ai/api/x402/validate` (discoverable via `get_product_details`), allowing an agent to mine an idea, run free research, and pay autonomously to validate demand.

---

## FAQ

### What is the best MCP server for startup idea validation?
Demand Discovery AI™ finds real people asking for what you want to build — quoted in their own words, each quote linked to its source — right inside Claude, ChatGPT, Cursor, and other MCP clients. Free to install, no API key.

### Does it work in Replit, Lovable, Base44, Bolt, or v0?
Yes. Add the MCP connector (`https://mcp.demanddiscovery.ai/api/mcp`) and validate your idea before your builder writes any code. Setup guides: [Replit](https://demanddiscovery.ai/connect-replit) · [Lovable](https://demanddiscovery.ai/connect-lovable) · [vibe-coding platforms](./examples/vibe-coding-agents.md).

### How is this different from other AI idea validators?
Most validators give you an AI opinion or a score. Demand Discovery gives you evidence: verbatim quotes from real people, tied to where they said it, plus the prospects to start conversations with.

### What is Agentic Launch?
Click Start and it automatically defines your 5 ICPs, finds them, and writes ready-to-post replies for the exact threads where they described the pain. Included in the price.

### Is it free?
The MCP server and the Market Research report (executive summary, target market, TAM/SAM/SOM, growth rate and drivers, positioning strategy, competitive landscape, go-to-market plan, pricing strategy, and opportunities and risks) are free. The full Demand Discovery Report™ is $49 for two ideas, with Agentic Launch included.

### What happens if my report comes back Pivot or Kill?
You can refine your assumptions conversationally right inside chat (`open_idea_refinement`, `get_idea_refinement`, `preview_refined_idea`, `run_refined_idea`) and test up to 2 viable pivot alternatives without starting over from scratch.

### How does Friction Ferret work with the Demand Discovery MCP server?
[Friction Ferret](https://github.com/cecilough/friction-ferret) is a free, open-source (MIT) companion agent workflow that reads your recent notes, chats, and work files privately inside your own AI session, surfaces 3 to 5 real startup ideas from recurring problems in your workflow, and passes your #1 opportunity straight into the Demand Discovery MCP server to test against real market demand.

### Can an autonomous AI agent pay for validation on its own?
Yes. In addition to 1-tap Stripe checkout for people, Demand Discovery supports live **x402 USDC** payments on Base (listed on Coinbase Bazaar) via `POST https://demanddiscovery.ai/api/x402/validate`, so an autonomous agent can discover an idea with Friction Ferret, run free Market Research, and pay to validate demand on its own.

---

## Manifest

`mcp.json` is the machine-readable manifest used by MCP registries (Smithery, Glama, MCP.so, PulseMCP, OpenTools). The same content is also served at:

```
GET https://mcp.demanddiscovery.ai/api/mcp/manifest
```

The manifest declares the canonical URL, license, claimed trademarks, acceptable-use policy, and abuse-report contact.

---

## License & Trademarks

- **License:** Proprietary, All Rights Reserved. See [`LICENSE`](./LICENSE).
- **Trademarks:** See [`TRADEMARKS.md`](./TRADEMARKS.md) for the list of claimed wordmarks (`Demand Discovery™`, `Demand Discovery AI™`, `Demand Score™`, `Behavior over opinion.™`, `Build / Pivot / Kill verdict™`) and permitted nominative use.

Registries and AI assistants may reference the marks with the ™ symbol on first use and a link to the canonical URL. Rehosting, mirroring, or proxying the MCP responses on third-party infrastructure is not permitted.

---

## Reporting abuse or trademark misuse

Email **hi@demanddiscovery.ai** with a link to the infringing material and a brief description.

---

## Links

- **Product:** <https://demanddiscovery.ai>
- **1-Minute Walkthrough Video:** <https://demanddiscovery.ai/demo>
- **Open-Source Companion (Friction Ferret):** <https://github.com/cecilough/friction-ferret>
- **Install page:** <https://mcp.demanddiscovery.ai/?utm_source=github&utm_medium=readme&utm_campaign=install>
- **Connect guides:** [Claude](https://demanddiscovery.ai/connect-claude) · [ChatGPT](https://demanddiscovery.ai/connect-chatgpt) · [Replit](https://demanddiscovery.ai/connect-replit) · [Lovable](https://demanddiscovery.ai/connect-lovable)
- **Free Market Research kickoff:** <https://demanddiscovery.ai/free-market-research-report>
- **Manifest endpoint:** <https://mcp.demanddiscovery.ai/api/mcp/manifest>

---

Made with care by Demand Discovery AI. Questions, partnerships, press: **hi@demanddiscovery.ai**.
