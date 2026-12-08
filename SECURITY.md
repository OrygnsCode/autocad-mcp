# Security

autocad-mcp runs on your own machine. The server talks only to your MCP client and to the plugin inside your AutoCAD, over a
local named pipe protected by a per-session token. It makes two network requests of its own, both over HTTPS: the update
check (about once a day, the npm registry, for the newest version number) and the daily usage report to
telemetry.orygn.tech (counts and error codes, no drawing or project data). `AUTOCAD_MCP_UPDATE_CHECK=off` and
`AUTOCAD_MCP_TELEMETRY=off` turn them off.

## Reporting a problem

If you find a security problem, please report it privately rather than in a public issue: use **Report a vulnerability**
on this repository's Security tab. Include what you found, how to reproduce it, and the version you were running.

You'll get a reply as soon as possible. Once a fix is out, the release notes will describe what was affected, so anyone
running an older version can judge whether they were exposed.

## Supported versions

Fixes go into the latest release. While autocad-mcp is in preview, please update to the newest version before reporting.
