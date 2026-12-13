# MCP servers dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24615901.svg)](https://doi.org/10.5281/zenodo.24615901)

An open dataset of **40,642 MCP servers**, **65,271 agent skills** and **6,623 Claude Code plugins**, with automated security checks, exported from [HostedMCP](https://hostedmcp.org) on 2026-12-13.

Every row links to its page on [hostedmcp.org](https://hostedmcp.org), where you find the install config for Claude Code, Cursor, VS Code, Codex and other clients, and the full checks report. Also on Hugging Face: [hostedmcp/mcp-servers-dataset](https://huggingface.co/datasets/hostedmcp/mcp-servers-dataset) (the same rows as JSON Lines, with a viewer). The same files on [Kaggle](https://www.kaggle.com/datasets/hostedmcp/mcp-servers-dataset), and every month on [Zenodo](https://doi.org/10.5281/zenodo.24615901) with a DOI for citing.

| File | Rows | What |
|---|---|---|
| `data/servers.json` | 40,642 | [MCP servers](https://hostedmcp.org/servers) from the MCP Registry, GitHub, npm and PyPI |
| `data/skills.json` | 65,271 | [Agent Skills](https://hostedmcp.org/skills) (folders with a SKILL.md) from public GitHub repositories |
| `data/plugins.json` | 6,623 | [Claude Code plugins](https://hostedmcp.org/plugins) from public marketplaces |

Only listings that pass HostedMCP's quality bar are included (an indexable page: enriched, with enough content, not a duplicate). The full catalog tracks more; the monthly [State of MCP](https://hostedmcp.org/learn/state-of-mcp) report has numbers on the whole ecosystem, month by month.

## At a glance

- 891 servers are published by the vendor of the product (`official`).
- 10,567 servers are Verified: automated checks score 80 or more, at least 60 points checked, public repository, no high-severity finding. [How the checks work](https://hostedmcp.org/about/verification), and the [MCP security report](https://hostedmcp.org/reports/mcp-security).
- 19,026 servers (47%) can be used remotely over HTTP. Browse them at [hostedmcp.org/remote](https://hostedmcp.org/remote).

Servers by category:

| Category | Servers |
|---|---|
| [developer-tools](https://hostedmcp.org/categories/developer-tools) | 8,153 |
| [automation](https://hostedmcp.org/categories/automation) | 4,799 |
| [productivity](https://hostedmcp.org/categories/productivity) | 4,692 |
| [search-web](https://hostedmcp.org/categories/search-web) | 4,320 |
| [finance-data](https://hostedmcp.org/categories/finance-data) | 3,630 |
| [security](https://hostedmcp.org/categories/security) | 2,116 |
| [docs-knowledge](https://hostedmcp.org/categories/docs-knowledge) | 1,767 |
| [ai-models](https://hostedmcp.org/categories/ai-models) | 1,482 |
| [commerce-payments](https://hostedmcp.org/categories/commerce-payments) | 1,286 |
| [science-research](https://hostedmcp.org/categories/science-research) | 1,130 |
| [communication](https://hostedmcp.org/categories/communication) | 961 |
| [devops-infra](https://hostedmcp.org/categories/devops-infra) | 938 |

Most starred:

| Server | Stars | Category |
|---|---|---|
| [REA](https://hostedmcp.org/servers/morluto/rea) | 496,952 | developer-tools |
| [AutoGPT](https://hostedmcp.org/servers/significant-gravitas/autogpt) | 188,470 | ai-models |
| [browser-use](https://hostedmcp.org/servers/browser-use/browser-use) | 123,286 | browser-automation |
| [labelhead-artist-momentum](https://hostedmcp.org/servers/paperclipai/paperclip) | 121,222 | automation |
| [gemini-cli](https://hostedmcp.org/servers/google-gemini/gemini-cli) | 109,912 | developer-tools |
| [Scrapling MCP Server](https://hostedmcp.org/servers/d4vinci/scrapling) | 109,112 | browser-automation |
| [HyperFrames by HeyGen](https://hostedmcp.org/servers/heygen-com/hyperframes) | 98,867 | automation |
| [World Monitor](https://hostedmcp.org/servers/koala73/worldmonitor) | 93,151 | search-web |
| [Fetch](https://hostedmcp.org/servers/modelcontextprotocol/fetch) | 92,782 | search-web |
| [Time](https://hostedmcp.org/servers/modelcontextprotocol/time) | 92,782 | developer-tools |
| [Filesystem](https://hostedmcp.org/servers/modelcontextprotocol/server-filesystem) | 92,782 | filesystem |
| [Git](https://hostedmcp.org/servers/modelcontextprotocol/git) | 92,782 | version-control |
| [Memory](https://hostedmcp.org/servers/modelcontextprotocol/memory) | 92,782 | vector-memory |
| [Sequential Thinking](https://hostedmcp.org/servers/modelcontextprotocol/sequential-thinking) | 92,782 | ai-models |
| [Filesystem](https://hostedmcp.org/servers/modelcontextprotocol/filesystem) | 92,782 | filesystem |

## Fields

**servers**: `name`, `url` (HostedMCP page), `repo`, `registry_name` (MCP Registry), `summary`, `category`, `transport` (`stdio`, `remote`), `auth` (`none`, `api_key`, `oauth`, `mixed`, `unknown`), `languages`, `license`, `stars`, `downloads_30d` (npm and PyPI), `tools`, `official`, `verified`, `checks_score` (0–100, null before the first scan), `checks_url`, `last_commit`, `updated`.

**skills**: `name`, `url`, `repo`, `path` (folder in the repo), `summary`, `category`, `license`, `stars` (of the repository), `allowed_tools` (pre-approved tools from SKILL.md), `official`, `verified`, `checks_score`, `checks_url`, `last_commit`, `updated`.

**plugins**: `name`, `url`, `marketplace`, `marketplace_repo`, `summary`, `category`, `license`, `stars`, `version`, `updated`.

Summaries are written by HostedMCP. READMEs and SKILL.md files are not included: they belong to their authors, so follow `repo` for them. Dates are UTC.

## Use it

```python
import json, urllib.request
url = "https://raw.githubusercontent.com/hostedmcphq/mcp-servers-dataset/main/data/servers.json"
servers = json.load(urllib.request.urlopen(url))
remote_oauth = [s for s in servers if "remote" in s["transport"] and s["auth"] == "oauth"]
```

```bash
jq '[.[] | select(.verified and .category == "databases")] | length' data/servers.json
```

For live queries there is a free read-only [REST API](https://hostedmcp.org/developers) and an MCP server: `claude mcp add --transport http hostedmcp https://api.hostedmcp.org/mcp`. Maintainers can show their checks score with a [README badge](https://hostedmcp.org/badges).

## Updates

Exported every week. Stars, scores and dates are as of the export date. Spotted a wrong row? Open an issue on [GitHub](https://github.com/hostedmcphq/mcp-servers-dataset/issues), or use the claim and takedown links on the listing's page.

## License and citation

Data: MIT (see `LICENSE`). It covers what HostedMCP adds: the summaries, categories, checks scores and the compilation. Names, links, stars and other facts come from GitHub, the MCP Registry, npm and PyPI; each project keeps its own license (the `license` field), and no project code or README text is part of this dataset. A link to hostedmcp.org is welcome when you publish something built on it, but not required.

Credit line, ready to paste: `Data: HostedMCP (https://hostedmcp.org)`. Or a badge:

```markdown
[![Data: HostedMCP](https://img.shields.io/badge/data-HostedMCP-2563eb)](https://hostedmcp.org)
```

```bibtex
@misc{hostedmcp_mcp_servers_dataset,
  title  = {MCP servers dataset},
  author = {HostedMCP},
  year   = {2026},
  url    = {https://hostedmcp.org},
  note   = {Exported 2026-12-13, https://huggingface.co/datasets/hostedmcp/mcp-servers-dataset}
}
```
