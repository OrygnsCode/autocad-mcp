<div align="center">

# autocad-mcp

**An MCP server that lets AI agents work in AutoCAD and its industry toolsets the way an engineer does.**

![Version](https://img.shields.io/badge/version-0.1.6%20Preview-0b7285)
![AutoCAD](https://img.shields.io/badge/AutoCAD-2026%20%7C%202027-c92a2a)
![Toolsets](https://img.shields.io/badge/toolsets-Plant%203D-e8590c)
![Windows](https://img.shields.io/badge/platform-Windows%2011-1971c2)
![MCP](https://img.shields.io/badge/MCP-server-5f3dc4)
![Free to use](https://img.shields.io/badge/licence-free%20to%20use-2b8a3e)

[Install](#install) | [Connect your client](#connect-your-ai-client) | [What's covered](docs/COVERAGE.md) | [Tool reference](docs/TOOLS.md) | [Changelog](CHANGELOG.md)

</div>

---

autocad-mcp runs inside AutoCAD and works through each toolset's own API, so an agent reaches the engineering data a
toolset keeps, not just the geometry on screen.

**AutoCAD Plant 3D, 2026 and 2027, is the first toolset it supports, and it goes deep.** More of AutoCAD's specialized
toolsets are planned.

It is not a remote control for drawing lines. In Plant 3D a valve on a P&ID is a row in the project database, the line it
sits on is another row, and the connection between them is a third. autocad-mcp works at that level: equipment, valves,
instruments, line numbers, tags, specs and connectivity, in the P&ID and in the 3D model, and the deliverables that come out
of them.

https://github.com/user-attachments/assets/8b50cdba-1fd4-49a2-9968-7776f135a7e2

Unit 100, built by Claude through autocad-mcp from an empty project. Every request, drawing and film is at
[autocad-mcp.orygn.tech](https://autocad-mcp.orygn.tech).

> [!NOTE]
> **This is a preview.** 89 of the 97 Plant 3D commands that make sense for an agent are fully covered and the other 8
> are partly covered ([see which](docs/COVERAGE.md)). It is early, and your feedback decides what gets finished next.

## What an agent can do with it in Plant 3D

- **P&ID**: place and tag equipment, valves and instruments; draw lines and connect them; manage line groups and off-page
  connectors; label objects; run Plant's validation and work through what it finds.
- **3D piping**: place pipe, fittings and valves from the project's specs; route pipe from a nozzle or an open pipe end,
  level or sloped, with the joints, flanges and welds the spec calls for; join parts already placed with the joint Plant's
  routing would make (flanged with gasket and bolt set, socket weld, threaded, wafer, an olet tapped into its pipe); split,
  merge and substitute parts, including another kind of valve in the same place; add, change and remove nozzles; place
  and convert pipe supports and set their dimensions.
- **Pipe specs**: read what a spec allows, and add parts from Autodesk's catalogues to a project spec or take them out
  again, as the Specs and Catalogs Editor does. Valve bodies come in with their actuators, so a spec can carry real
  control valves.
- **Equipment and steel**: place parametric equipment, import Inventor equipment packages, turn plain solids into
  equipment; place members, stairs, ladders and railings, and on Plant 3D 2027 plates and grating, and cut, trim, mitre and extend them.
- **Isometrics**: produce registered isometrics and their bills of materials by line number, quick isos and DWF sets, and
  set up what goes on the sheet: messages, reference dimensions, title block, tables, themes.
- **Orthographics**: create, edit and regenerate views, annotate them, place bills of materials, and trace a graphic back
  to the 3D object it shows.
- **Project data**: create projects and set them up (tag formats, picklists, specs) before a drawing exists, open
  drawings, read and change project settings, run reports, export and import through the Data Manager, compare projects.
- **Undo that tells you whether it worked**: `p3d_undo` with `verify` checks the drawing and the project data afterwards
  and reports what actually came back, not just that the command ran.

## How it works

```mermaid
flowchart LR
    client["Your AI client"] -- "stdio" --> server["autocad-mcp server"]
    server -- "local named pipe" --> plugin["Plugin inside AutoCAD"]
    plugin --> toolset["Toolset module<br/>(Plant 3D today)"]
    toolset --> project[("Your project<br/>drawings and database")]
```

Your MCP client talks to a small server on your machine. The server talks to a plugin running inside AutoCAD over a local
named pipe protected by a per-session token. There is no language model inside autocad-mcp and no cloud service. It makes
two network requests of its own: whether a newer version exists, and one anonymous usage report a day (see Updates and
Usage stats).

Running inside AutoCAD is what makes the engineering data reachable. From outside, through COM or AutoLISP, a P&ID is just
blocks and polylines. The trade-off is that AutoCAD has to be running on the same machine. Each toolset is a module of its
own inside the plugin, which is how new toolsets get added.

## Requirements

- Windows 11
- AutoCAD Plant 3D 2026 or 2027, signed in. The installer checks which AutoCAD you have and stops before installing anything
  if it finds neither 2026 nor 2027. Plant 3D 2026 needs .NET 10, which Autodesk's update Plant 3D 2026.2 brought and a
  new install already has, and the installer checks for that too.
- An MCP client, such as Claude Desktop or Claude Code

The server is self-contained, so you don't need .NET installed for it.

## Install

1. Download `autocad-mcp-0.1.6-win-x64.zip` from [Releases](../../releases). Right-click it, choose **Extract All**, and
   open the folder it creates.
2. Close AutoCAD, then double-click `install.cmd`. Windows first says the publisher could not be verified, because the
   release isn't code-signed yet: choose **Run**. The installer asks two things: which AI apps to set up, and what the AI
   can do in your drawings. That is **Full access** unless you pick **Ask first** or **Read only** (see [Safety](#safety)).
   It then shows what it will install, and **Enter** starts it. Windows asks once for administrator rights, naming
   Windows PowerShell, which runs the plugin step.
3. Start AutoCAD Plant 3D, then double-click `verify.cmd` in the same folder. It checks that AutoCAD loaded the plugin
   and that the server can reach it.
4. Restart your AI client and ask it to call `acad_session`. Claude Desktop keeps running in the system tray when you
   close its window, so quit it from there.

To remove it, close AutoCAD and double-click `uninstall.cmd`: the plugin, the server, and this install's entry in each AI
client. Its logs stay in `%LOCALAPPDATA%\autocad-mcp`; delete that folder if you like.

The plugin goes into `%PROGRAMFILES%\Autodesk\ApplicationPlugins`, the one plugin folder AutoCAD trusts without a digital
signature, so that step needs administrator rights. The server and your client settings stay in your own profile.
`install.cmd -PerUser` installs the plugin into your profile instead and needs no admin rights, but AutoCAD will then ask
about the plugin at every start until you choose **Always Load**.

Without a signature, your browser may also warn about the download. Each release lists its SHA-256 checksum, and the zip
includes `SHA256SUMS.txt` for every file inside it.

Releases aren't code-signed yet. If your company only allows signed software on workstations, [let us know](../../issues/new/choose):
signing is planned, and requests from engineering teams move it up the list.

From a terminal in that folder (right-click inside it and choose **Open in Terminal**), `install.cmd` also takes these:

| Run | What it does |
|---|---|
| `.\install.cmd -Register` | Only adds the server to the AI clients found now, with no administrator prompt. Use it after installing a new client, which gets full access unless you add `-ReadOnly` or `-RequireApproval`. |
| `.\install.cmd -NoRegister` | Installs without touching any client's settings, and saves the entry for you to add. |
| `.\install.cmd -Yes` | Installs without asking anything, for every client found; an update, for the ones already set up. |
| `.\install.cmd -PerUser` | Installs the plugin for you only, with no administrator prompt (see above). Where it is installed for everyone, uninstall that first. |
| `.\install.cmd -FullAccess` | Sets up every client with writes on, as a first install does. It takes the two below back. |
| `.\install.cmd -RequireApproval` | Sets up every client so each write waits for your approval (see [Safety](#safety)). |
| `.\install.cmd -ReadOnly` | Sets up every client so every write is refused (see [Safety](#safety)). |
| `.\install.cmd -Verify` | The same check as `verify.cmd`. |
| `.\install.cmd -Uninstall` | The same as `uninstall.cmd`. |

### With npm

If you have Node.js 18 or later, the same release also installs from npm. Close AutoCAD, then in a terminal:

```
npx @orygn/autocad-mcp install
```

Then start AutoCAD Plant 3D and run `npx @orygn/autocad-mcp verify`. `npx @orygn/autocad-mcp uninstall` removes it,
`register` adds it to AI clients installed later, and `--per-user`, `--yes`, `--no-register`, `--full-access`,
`--require-approval` and `--read-only` work like the switches above.

### Updates

When a newer release is out, the server says so once per session, in a tool result: the new version, how to update the
copy you installed (from the zip or from npm), and a link to the changelog. To know, an installed release asks the npm
registry for the newest version number of `@orygn/autocad-mcp` about once a day, starting after the first tool call. The
request carries the version you run in its user agent; nothing from your drawings, projects or tool calls is sent. To turn
it off, set `AUTOCAD_MCP_UPDATE_CHECK=off` in the server's environment (an `env` block in the client's entry, as for the
switches under Safety).

### Usage stats

An installed release sends one anonymous report a day to `telemetry.orygn.tech`, so we can see which tools are used and
which fail, and fix the right things. It holds counts of tool use and errors and the versions involved. It never holds
drawing, project, line or tag names, file paths, what you asked or what came back, or any identifier for you or your
machine, and it is never sold or shared. `acad_session` says whether it is on. To turn it off, set
`AUTOCAD_MCP_TELEMETRY=off` in the server's environment (`DO_NOT_TRACK=1` works too); `AUTOCAD_MCP_TELEMETRY=log` writes
the report to the server's log instead, so you can see what would be sent.

## Connect your AI client

`install.cmd` looks for these clients and sets up every one it finds, except those you untick:

| Client | Where the entry goes |
|---|---|
| Claude Desktop | its `claude_desktop_config.json`, in the folder the app reads. Current Windows versions keep it somewhere other than `%APPDATA%\Claude`, and the installer finds the right one. |
| Claude Code | added through `claude mcp add-json`, for all your projects |
| Cursor | `%USERPROFILE%\.cursor\mcp.json` |
| Windsurf | `%USERPROFILE%\.codeium\windsurf\mcp_config.json` |
| VS Code | your user `mcp.json` (the default profile) |
| ChatGPT / Codex | `%USERPROFILE%\.codex\config.toml` (or `CODEX_HOME`), its `[mcp_servers.autocad]` table |

Everything else in those files is kept: your other servers, and anything you've added to the `autocad` entry, such as an
`env` block. The installer saves a copy of each file before changing it, and of the entry Claude Code replaces itself. It
won't rewrite a file that has comments in it or isn't saved as UTF-8; it gives you the entry to add instead.

Restart the client afterwards. Claude Desktop keeps running in the system tray when its window is closed, so quit it from
there. If Claude Desktop has never been opened, open it once, quit it, then run
`install.cmd` again: it names a client without the entry, and **C** adds it. The clients already set up are updated and keep
how each one handles changes.

For any other MCP client, add this entry to its configuration:

```json
{
  "mcpServers": {
    "autocad": {
      "command": "cmd.exe",
      "args": ["/d", "/c", "C:\\Users\\<you>\\.mcp-servers\\autocad-mcp\\run.cmd"]
    }
  }
}
```

Or add it to Claude Code yourself, from Command Prompt:

```
claude mcp add --scope user autocad -- cmd.exe /d /c "%USERPROFILE%\.mcp-servers\autocad-mcp\run.cmd" --tool-group all
```

The server stops when the client that started it ends, even when the client was closed without shutting it down. If your
client starts it through a launcher that exits straight away, set `AUTOCAD_MCP_EXIT_WITH_CLIENT=off` in the entry's `env`
block.

## Safety

> [!WARNING]
> **Writes are on by default, and this changes real project data.** Work on a copy of any project that matters, the same
> way you would trial any automation before running it on production drawings. That does not work for a project shared in
> Autodesk's cloud or with its data on SQL Server: a copy of its folder is still the live project.

The server tells the agent to name the project it changes, with its first change at the latest. Autodesk's shipped sample
projects are never written to; to try it on one, copy the project's folder somewhere else and open the copy.

Open a copy as a project first, and its drawings after that. If a drawing of the copy is already open when Plant 3D loads
the original, as after a double-click, Plant 3D takes it for the original's, and saving it changes the original project's
data.

The AI model you connect decides what to do, so check what it changes before relying on it, as you would anyone's work.

Two switches change how writes work. With both, Read only wins and nothing is written:

| Start the server with | What happens |
|---|---|
| `--read-only` or `AUTOCAD_MCP_READ_ONLY=1` | Every write is refused, and the 14 tools that only write are not offered. Reading works as normal. |
| `--require-approval` or `AUTOCAD_MCP_REQUIRE_APPROVAL=1` | Every write is refused until it is approved. The refusal shows the call with its arguments, the project and drawing it would change, and anything else it does. An approval covers that one call only, and lapses after 30 minutes. Opening from or exporting to another computer is asked once for each computer, and that yes holds until the server ends. |

The agent shows you the held write and asks; when you agree, it records the approval with `p3d_approve`. That approval
is only yours if your AI client asks you before it runs `p3d_approve`, so keep that tool on "ask every time": in
Claude Desktop's Manual permission mode that is Allow once, and in any client it means not letting `p3d_approve` run
without asking and not using a mode that allows every tool. Otherwise the agent can approve its own writes.

The installer calls them **Read only** and **Ask first**. To set one without being asked, `install.cmd -ReadOnly` or
`-RequireApproval` (`npx @orygn/autocad-mcp install --read-only` or `--require-approval`) writes it into every AI client
entry the installer sets up. You can also add it to
`args` after the launcher path, or put the variable in an `env` block in the same entry. Installing again keeps either.

**Projects shared in Autodesk's cloud.** Sign in to Autodesk in AutoCAD first. Opening the project brings your
computer's copy of it up to date, in read-only mode too. Opening a drawing to change it checks it out to you, so
nobody else can edit it until it is closed, and each save goes to the shared project, as it does when you work in
Project Manager. In read-only mode a drawing opens for reading and is not checked out. Project settings, specs,
isometric break points, and moving, renaming or removing drawings and folders are left to Project Setup and Project
Manager there. The assistant does not break a pair of off-page connectors there: Plant 3D does not pass that on to the
others. **A copy of the project's folder is still the shared project:** opened while you are signed in, it is brought up
to date with the server, and what is saved in it goes to everybody. Plant 3D makes these connections, not autocad-mcp.

## Tools

18 tools are on by default: enough to open a project, read it, and build and connect a model. The rest come in groups,
because many MCP clients put every tool's description into every message and share one tool budget across every server
you connect. Claude Desktop and Claude Code look tools up only when they need them, so `install.cmd` sets them up with
all 40. To choose the groups yourself, put `AUTOCAD_MCP_TOOL_GROUPS` in the entry's `env` block: the installer then
leaves that choice alone.

```json
"env": { "AUTOCAD_MCP_TOOL_GROUPS": "iso,pipe" }
```

`all` turns on all 40. The same choice can go in `args`, after the launcher's path: `"--tool-group", "iso", "--tool-group", "pipe"`.

| Group | Adds |
|---|---|
| `base` | plain AutoCAD drafting and inspection, and a round-trip connectivity check |
| `iso` | isometrics and orthographics |
| `pipe` | editing pipe already placed, and nozzles |
| `reports` | reports and centre of gravity |
| `steel` | structural steel |
| `events` | what changed in a drawing while the agent wasn't looking |

A tool that isn't on is still described to the agent, so it can tell you which group to turn on. Every tool, action and
parameter is in the [tool reference](docs/TOOLS.md).

## Limitations

- **AutoCAD Plant 3D 2026 and 2027 on Windows only.** Plant 3D 2025 isn't supported yet. If a project ties you to an
  earlier version, [open an issue](../../issues/new/choose) and say which one; that tells us where to look next.
- **Some things need Plant 3D 2027.** On 2026 the tools can't work with steel plates, gratings and footings, export the
  validation summary, or put a line's isometric sheets into one drawing, and the P&ID line list has no modelled
  percentage. They say so when you ask for one of these.
- **AutoCAD and your AI client need the same rights.** If AutoCAD runs as administrator and the client doesn't, Windows
  keeps the two apart and the tools can't reach AutoCAD. Start AutoCAD normally; `verify.cmd` and the tools say so when
  this is the cause.
- **Some options aren't offered yet.** Where a part of a command isn't covered, the tool does the rest of the job and says
  what it left out. [COVERAGE.md](docs/COVERAGE.md) lists them command by command. In routing, for example, pipe bends
  drawn point by point, branch fittings picked from the spec's branch table, cutback elbows and size changes along a run
  are still to come.
- **An isometric run can stop part way.** Make that isometric again, then restart AutoCAD before you make others. On Plant
  3D 2026 AutoCAD closes when it happens, so save your drawings before you make isometrics there. Make them in one Plant
  3D session at a time: a run in one session can stop a run in another.
- **Isometrics while another drawing has the model attached.** After a 3D model was changed and closed, or its isometric
  break points were set or cleared, close every open drawing that has that model attached, and open those drawings again
  before you make the isometric or a PCF. Otherwise they show the line as it was, without a warning.
- **A bill of materials can count too much pipe.** Where a valve or fitting was cut into a pipe by hand, or
  with an earlier version, tables and reports can still have the pipe at its first length. Isometrics show the right
  lengths, and what the assistant cuts now is put right. To correct a drawing, open it, run AutoCAD's AUDIT, answer Yes to
  fixing errors, and save.
- **Save your other open drawings too.** When the assistant saves, project data of your other open drawings of the
  same kind is saved with it. The answer names them; save them before you close them.
- **Starting AutoCAD by double-clicking a drawing.** Plant 3D may not record that drawing for undo then. The assistant
  opens the project again first, which puts it right. If something is unsaved, save, close and open the drawing. In a copy
  that isn't open as a project yet, close it without saving instead (see [Safety](#safety)).

[Known issues](docs/KNOWN-ISSUES.md) has the smaller ones, each with what to do.

## Feedback and bug reports

This is a preview, so reports genuinely help. [Open an issue](../../issues/new/choose) with:

- what you asked the agent to do, and what happened instead
- the tool call and its result, if your client shows them
- your AutoCAD Plant 3D version
- the logs, `%LOCALAPPDATA%\autocad-mcp\plugin.log` and `loader.log` (they can contain project and drawing names, so look
  them over first)

For a security problem, please don't open a public issue. See [SECURITY.md](SECURITY.md).

## Licence

Free to use, for personal or commercial work, under the [licence](LICENSE.md). The source code is not published.

AutoCAD and AutoCAD Plant 3D are registered trademarks of Autodesk, Inc. autocad-mcp is an independent product of
[Orygn LLC](https://orygn.tech) and is not affiliated with, endorsed by or supported by Autodesk.
