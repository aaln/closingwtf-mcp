# closing.wtf for AI agents

[closing.wtf](https://closingwtf.com) is a free tool that reads a mortgage document and explains it in plain
language. This repository lets coding agents use it: an agent can upload a Loan Estimate, a Closing Disclosure or
a monthly mortgage statement (PDF), get the report back, and help you act on it. No account or payment is needed.

## Claude Code

```
/plugin marketplace add aaln/closingwtf-mcp
/plugin install closingwtf@closingwtf
```

The plugin adds the closing.wtf MCP server and a skill, `/closingwtf:mortgage-review`. Then ask, for example:
"Review the Loan Estimate at ~/Downloads/loan-estimate.pdf".

To add only the MCP server, without the skill:

```
claude mcp add --transport http closingwtf https://closingwtf.com/api/mcp
```

## Other agents

The server is a remote MCP server (Streamable HTTP) at `https://closingwtf.com/api/mcp`. It needs no key.

Codex CLI, in `~/.codex/config.toml`:

```toml
[mcp_servers.closingwtf]
url = "https://closingwtf.com/api/mcp"
```

Gemini CLI, in `~/.gemini/settings.json`:

```json
{ "mcpServers": { "closingwtf": { "httpUrl": "https://closingwtf.com/api/mcp" } } }
```

VS Code, in `.vscode/mcp.json`:

```json
{ "servers": { "closingwtf": { "type": "http", "url": "https://closingwtf.com/api/mcp" } } }
```

Any other client that supports remote MCP servers: add the URL above.

## Tools

| Tool | What it does |
| --- | --- |
| `prepare_upload` | Returns a one-time command that uploads a PDF straight to closing.wtf's storage. |
| `analyze_document` | Analyzes the uploaded document and returns the report. |
| `get_analysis` | Returns a report by id, as Markdown or JSON. `"sample"` returns an example. |
| `mortgage_payment` | Monthly principal and interest, and total interest. |
| `compare_rate_offers` | Two rates on the same loan, with the break-even on points or fees. |
| `extra_payment` | What paying extra each month does to the payoff date and interest. |
| `refinance_break_even` | Keeping a loan versus a refinance you have been quoted. |

## What happens to a document

The agent asks before uploading. The PDF goes straight from your computer to closing.wtf's storage and is
analyzed there. The report can be opened by anyone who has its link, and is removed after 60 days. See the
[Privacy Policy](https://closingwtf.com/legal/privacy-policy.pdf) and
[Terms of Service](https://closingwtf.com/legal/terms-of-service.pdf).

Reports are general guidance drawn from your document, not legal or financial advice.

## License

The plugin and skill in this repository are released under the [MIT License](LICENSE). The closing.wtf service itself is covered by its Terms of Service.
