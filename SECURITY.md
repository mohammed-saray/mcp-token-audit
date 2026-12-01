# Security Policy

## Supported versions

Only the latest released version of `mcp-token-audit` receives security fixes.

## Reporting a vulnerability

Please do **not** open a public issue for security problems.
Use GitHub's private reporting: go to the **Security** tab of this repository and choose **Report a vulnerability**.
Include the version, your OS, and the steps to reproduce.

You can expect an acknowledgement within 7 days. Fixes are released as a new version, and the report is credited unless you prefer otherwise.

## Security notes for users

`mcp-token-audit` starts the MCP servers listed in your own client configuration (Claude Desktop, Claude Code, Codex, Gemini CLI, Cursor) in order to read their tool definitions. Those commands run with your user permissions and your environment variables.

- Only audit servers you already trust.
- The tool does not send tool definitions or configuration anywhere; it only counts tokens locally.
- Do not paste audit output that contains secrets (for example, environment values) into public issues.