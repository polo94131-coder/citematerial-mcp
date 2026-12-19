# CiteMaterial MCP

Primary-sourced industrial supply early warning: what changed, rules-based supply risk with named evidence and honest refusals, verified disruptions, export controls, facilities and dependency chains.

Remote MCP, read-only, no key and no account:

```
https://citematerial.com/mcp
```

This repository is documentation only. It contains no pipeline code and no dataset dump. The live service, data, methodology and developer documentation are at [citematerial.com](https://citematerial.com).

## What it is

CiteMaterial is a primary-sourced early-warning system for industrial supply: critical minerals, semiconductor materials and gases, battery and fertiliser chains, and the facilities, companies and export controls behind them.

Ask what changed, which materials are under documented pressure, what dated risks are coming, and what evidence supports each assessment. Every record cites its primary source — government publications, exchange and company filings, official announcements — with period, basis and evidence class.

Supply risk is rules-based and transparent: published methodology, named drivers, caps and floors, and insufficient evidence as a first-class result. Where the public record has no defensible denominator, CiteMaterial refuses a share or score instead of estimating one.

Also included: verified disruptions with lifecycle and detection dates, unconfirmed primary-source discoveries kept strictly separate from confirmed events, dependency chains that distinguish technical dependency from documented commercial supply, facility and company records, coverage and source-freshness audits, an append-only assessment record, and assumption-labelled scenarios that refuse invented losses.

Official MCP Registry entry: `com.citematerial/citematerial` — see [`server.json`](server.json) in this repository.

## Connect

Transport is Streamable HTTP, read-only, with no authentication and no session to keep. Clients name the same endpoint differently, and pasting one client's block into another is silently ignored — use the shape for your client.

### Claude Code

```sh
claude mcp add --transport http citematerial https://citematerial.com/mcp
```

### Claude (web / desktop)

Add a custom connector where your plan supports one, with this URL and no authentication:

```
https://citematerial.com/mcp
```

### Cursor

`~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "citematerial": { "url": "https://citematerial.com/mcp" }
  }
}
```

### VS Code

`.vscode/mcp.json` — note the root key is `servers`, not `mcpServers`:

```json
{
  "servers": {
    "citematerial": {
      "type": "http",
      "url": "https://citematerial.com/mcp"
    }
  }
}
```

### Other clients

```sh
# Codex
codex mcp add citematerial --url https://citematerial.com/mcp

# Gemini CLI
gemini mcp add --transport http citematerial https://citematerial.com/mcp
```

### Generic / no MCP client

The same evidence base is available over plain HTTP, with no key:

```sh
curl https://citematerial.com/api/v1/health
curl https://citematerial.com/api/v1/materials/copper
curl https://citematerial.com/api/v1/disruptions.slim
```

Any MCP client that supports a remote Streamable HTTP server can use `https://citematerial.com/mcp` directly. The server is authoritative for its tool names and schemas — call `tools/list` rather than hard-coding a tool list from documentation.

## Example prompts

- Which materials are critical or high supply risk, and what is the primary driver for each?
- What changed in industrial supply recently, dated by when the fact changed, not when it was recorded?
- What export-control, expiry or restart dates are coming up for graphite and cobalt?
- Trace what silicon wafers depend on and what depends on them, without claiming supplier relationships.
- Why can't you give germanium a China share of world production?
- Which facilities produce a given material, who operates them, and what does the primary source actually state?
- Is this specific industrial claim supported by stored primary evidence, and what is simply not known from public sources?

## What it refuses

Stated plainly, because the refusals are the product:

- **No shortage probabilities.** A confirmed date is not a confirmed outcome, and no probability field is published.
- **No price assessments, price forecasts or trading advice.** Assessments describe documented public evidence at a stated date and methodology version; they are not predictions.
- **No invented shares or scores.** Where there is no defensible denominator in the public record, the result is insufficient evidence — a finding, not low risk.
- **Missing data is never zero or low risk,** and capacity is never production.
- **No invented losses in scenarios.** Scenario inputs are labelled as assumed, observed or refused.
- **No private supplier pricing and no customer bill-of-materials mapping.** A documented agreement is not evidence of current shipments.

Limitations: public sources only, a daily pipeline rather than real-time news, no analyst coverage, and uneven depth — the tools name their own gaps. Always check the cited primary source before acting on a record.

## SDKs and other surfaces

Thin, zero-dependency clients are served live from the site, so they never drift from the API they wrap:

- Python (standard library only): https://citematerial.com/sdk/citematerial.py
- JavaScript (Node or browser, global `fetch`): https://citematerial.com/sdk/citematerial.mjs

- Site: https://citematerial.com
- Developer docs: https://citematerial.com/developers/
- Methodology: https://citematerial.com/methodology/
- llms.txt: https://citematerial.com/llms.txt
- OpenAPI: https://citematerial.com/api/v1/openapi.json
- Privacy: https://citematerial.com/privacy/
- Terms: https://citematerial.com/terms/

Responses carry dataset version, release identity, source URLs and limitations, so answers can be cited and re-checked.

## Licence

Two different things, do not confuse them:

- **This repository** — its documentation and configuration snippets — is MIT-licensed. See [`LICENSE`](LICENSE). The MIT grant does not cover the CiteMaterial name or icon.
- **The CiteMaterial service and data are not MIT-licensed.** Data, API responses and MCP tool outputs are under the CiteMaterial Discovery Licence at https://citematerial.com/license/ . In short: per-record API and MCP access is free and keyless for internal research, evaluation and AI-agent retrieval, with attribution; bulk extraction, mirroring or resale of the raw datasets is not permitted; underlying figures remain subject to their original publishers' terms. Read the licence page for the governing text.

Core access is permanently free: no key, account, paywall, trial or paid tier.

## Contact

citematerial@gmail.com — corrections with a primary source are especially welcome.
