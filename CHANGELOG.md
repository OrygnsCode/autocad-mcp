# Changelog

Notable changes to autocad-mcp. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
follow [Semantic Versioning](https://semver.org/). While the version starts with 0, a minor release can change how a tool
behaves.

## [0.1.0] - 2026-11-06

First public release, as a preview.

### Added

- The MCP server and the AutoCAD Plant 3D 2027 plugin, installed together by `install.cmd`, checked by `verify.cmd` and
  removed by `uninstall.cmd`, all three double-clickable. The installer asks for administrator rights for the plugin
  step only, and offers to add the server to Claude Desktop, Claude Code, Cursor, Windsurf and VS Code, keeping
  everything else in their settings.
- 41 tools covering P&ID, 3D piping, equipment, structural steel, isometrics, orthographics and project data. 18 are on by
  default and the rest come in groups; the installer gives Claude Desktop and Claude Code all of them, since those
  clients look tools up as they need them. [TOOLS.md](docs/TOOLS.md) describes each one, and
  [COVERAGE.md](docs/COVERAGE.md) maps every Plant 3D menu command to the tools that do its job: 88 covered, 9 partly
  covered.
- The same release on npm: `npx @orygn/autocad-mcp install` runs the installer, and MCP clients that start servers
  through npx can run `@orygn/autocad-mcp` directly. Listed in the MCP Registry as `io.github.OrygnsCode/autocad-mcp`.
- Spec authoring in `p3d_spec`: parts from Autodesk's catalogues added to a project's pipe spec and taken out again, the
  way the Specs and Catalogs Editor does it. A valve body comes in with the actuator its catalogue maps to its size, so a
  spec can carry real control valves. Both spec files are backed up before each change.
- Project setup with no drawing open: tag formats, picklists, specs and the project's other settings, as Project Setup
  does it, and `p3d_drawing create` makes a new project's first drawing from nothing. `p3d_tag` and `p3d_catalog` take
  a `part`, so the P&ID's and the 3D model's formats and lists can each be read or changed without switching drawings.
- `--read-only` and `--require-approval`, which refuse every write, or every write a person hasn't approved.
- `p3d_undo` and `acad_undo` with `verify`, which check the drawing and the project data after the undo and report whether
  the change actually came back.

### Known limitations

- Some command options aren't offered yet. COVERAGE.md names each one, command by command.
- Plant's isometric server sometimes crashes during a run, most often while drawing reference dimensions. That is a fault
  in Plant 3D. `p3d_isometric` ends such a run right away and reports it. Produce the line again, and restart AutoCAD
  before producing more.
- AutoCAD and the AI client have to run with the same rights. If AutoCAD runs as administrator and the client doesn't,
  the tools can't reach it; `verify.cmd` and the tools say when that is the cause.
- Other MCP clients need the server entry added by hand; the README shows it.
- The release isn't code-signed. Windows may warn about the download, and a per-user install (`-PerUser`) is asked about
  at every AutoCAD start until you choose "Always Load".

[0.1.0]: https://github.com/OrygnsCode/autocad-mcp/releases/tag/v0.1.0
