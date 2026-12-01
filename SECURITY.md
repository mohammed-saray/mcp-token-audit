# Security Policy

## Supported versions

Only the latest released version of `mcp-token-audit` receives security fixes.

## Reporting a vulnerability

Please do **not** open a public issue for security problems.
Use GitHub's private reporting: go to the **Security** tab of this repository and choose **Report a vulnerability**.
Include the version, your OS, and the steps to reproduce.

You can expect an acknowledgement within 7 days. Fixes are released as a new version, and the report is credited unless you prefer otherwise.

## Security notes for users

`mcp-token-audit` reads the tool definitions of the MCP servers listed in your own client configuration (Claude Desktop, Claude Code, Codex, Gemini CLI, Cursor):

- **Local servers:** it starts the configured command, with your user permissions and your environment variables, and talks to it over stdio.
- **Remote (HTTP) servers:** it sends MCP requests to the URLs in your configuration.

Only audit servers you already trust. Token counting itself happens locally, and the tool has no other network calls. Do not paste audit output that contains secrets (for example, environment values) into public issues.