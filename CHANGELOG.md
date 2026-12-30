# Changelog

Notable changes to autocad-mcp. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
follow [Semantic Versioning](https://semver.org/). While the version starts with 0, a minor release can change how a tool
behaves.

## [Unreleased]

## [0.1.6] - 2026-12-29

### Security

- **Ask first** and **Read only** now cover files on other computers. Before, the assistant could send a report, an export or a plot to a computer you don't know, or open a project
  from one, without asking you, and Windows could sign in there with your account. Ask first now asks you once for each computer. Read only writes nothing there, and names the
  computer when it opens a project from one. This PC, your mapped drives and the server your open project is on need no question. Full access asks nothing, as before. Affects 0.1.0
  to 0.1.5: update, and pick Ask first if you want to be asked.

### Fixed

- `p3d_asset` and `acad_modify` `move` keep the lines of P&ID equipment connected. Before, the lines at its nozzles lost their From or To in the project. Look for an empty From or
  To at tanks, pumps and any other P&ID equipment that an earlier version moved, and join the line again with `p3d_connect` `line_to_asset`, first to the equipment and then to the nozzle.
- `p3d_asset` `rotate` stops before it turns P&ID equipment with lines on it and names the nozzles and connections Plant removes. It turns it only when it is told to accept that.
  `acad_modify` no longer turns or scales such equipment, or a P&ID line that ends at a reducer or a spec break. Change such
  a line's route with `p3d_line`, or turn it yourself in AutoCAD and check the joint afterwards.
- Equipment with one line, turned by exactly 180 degrees, stays in its place.
- In a project on a network folder, a change to a part no longer puts back the older value of something a colleague has saved on it since.
- `p3d_substitute` by part takes a part of an inch spec in a metric project, refuses a part that turns by another angle while both ends are joined, and says so when Plant agreed
  and changed nothing.
- After a size change that removed a pipe too short for its reducers, with a support or a branch on it, the answer says how to lay the pipe again.
- `p3d_trace` places a valve where it is drawn on its line. On a line that had got a corner since its valve was put in, for instance because a pump was moved, a trace downstream
  could miss the valve and one upstream could add it.

## [0.1.5] - 2026-12-28

### Added

- A new installer for `install.cmd` and `npx @orygn/autocad-mcp install`. Choose which AI apps to set up and what the AI can do in your drawings (Full access, Ask first or
  Read only), see what it will install, and let it run. An update keeps what you had. `verify.cmd` and `uninstall.cmd` have the same look.
- `install.cmd -RequireApproval`, `-ReadOnly` and `-FullAccess` (`--require-approval`, `--read-only`, `--full-access` with npx) set every AI app to that mode.
- `p3d_validate` `clash` can check one line or a few parts against what is around them, and takes a clearance: parts nearer than it are listed with the gap (`clashJson`).
- `p3d_get` gives a steel plate's or grating's outline, thickness and rounded corners (AutoCAD Plant 3D 2027).
- `p3d_pipe` `path` says whether the parts it made join end to end, and where not, between which ports and how far apart.
- `p3d_validate` `pid_3d` gives both rows of a mismatch, and for a type mismatch the class on each side and the rule behind it.
- `p3d_ortho` `update` says which views Plant did not redraw, with Plant's reason where it gives one.

### Changed

- `p3d_undo` with `verify` tells your changes from its own. One call takes back at most one undo step of yours, names it with its command, and stops there. It also names settings that
  went back, and rows an undo left in the project data.
- An undo is refused, with what to do instead, where it could take back the wrong thing or harm the drawing: when nothing of its own is left, after the drawing was closed and
  reopened, with an undo group open, past a project that was loaded again, or past a part swap that lost a joint.
- A change is refused where it would land in the wrong place: with a drawing in front that is not the project's, with a paper space layout in front for new 3D parts, or in a copied
  project that would reach into the original's files. A copy of a project shared in Autodesk's cloud is the shared project itself.
- `p3d_delete`, and `p3d_asset` `move`, `rotate` and `modify_equipment`, refuse a 3D nozzle's row, which stands for the whole equipment. `p3d_nozzle` takes off or changes one nozzle.
- In a project shared in Autodesk's cloud or kept in a Vault, settings, specs, templates, folders, break points, and moving, renaming or removing drawings are left to Project Setup and
  Project Manager. A server started with `--read-only` does not check drawings out.
- Answers say what else a call deletes or writes over, and which of your other open drawings still need a save.
- `p3d_drawing` `register`, and `create` from a drawing, take a 3D drawing only in units that fit the project, as Project Manager does.
- `p3d_get` gives positions as Plant has them, no longer rounded, which could miss a pipe's axis.
- `p3d_pipe` `path` and `convert` without a line group make a line of their own and no longer use the one set in Plant's ribbon.
- In a metric project `p3d_steel` leaves the ladder, railing, stair and footing settings to Plant's own commands.
- `acad_modify` `copy` leaves Plant 3D objects to AutoCAD's own COPY, which gives the copy its data.

### Fixed

- `p3d_steel` `place_member` and `modify_member` take a section in any letters, `W12X26` for `W12x26`. Before, one written otherwise than in Plant's catalogue kept its name and was drawn with the outline of other steel, whichever Plant had handled last.
  Look for members whose Size differs in a letter from the one `p3d_catalog` lists (`W12X26` for `W12x26`, or `W16x45`, which is `W16X45` there), and set their section again with `modify_member`. Do the same for one whose
  shape type was given in other letters, which its Size does not show.
- `p3d_steel` `edit` refuses a member whose section Plant does not find in its lists, one from another catalogue or one written in other letters, and names the call that changes it. Plant's Edit Member dialog makes it another
  section, by hand too.
  Look at such members that were edited with an earlier version.
- `p3d_steel` `edit` keeps a member's material. Plant's Edit Member dialog takes off one that is not in its list, A992 for instance, and the next edit puts A242 in its place; by hand it does the same.
  Check the material of steel members that were edited with `p3d_steel` `edit` in an earlier version.
- `p3d_asset` `set_properties`, `p3d_bulk`, an imported sheet and `p3d_tag` `set` no longer take a steel member's material or end points, which Plant keeps on the member itself. Before, such a value showed in the project's
  data and not in the steel file, and the member's next change removed it. The answer names the call that changes the member.
- `p3d_validate` `clash` measures depth from the parts' bodies and finds overlaps it took for contacts. Run it again on models checked with an earlier version.
- A pipe that the assistant cuts a valve or fitting into is listed at the length it has, so bills of materials count it right. AutoCAD's `AUDIT`, answered Yes, and a save correct a drawing from before, and a pipe cut by hand.
- Opening a project that is already open leaves it as it is, so unsaved work in its drawings keeps its project data.
- A drawing AutoCAD was started with, by a double click for instance, is put right for undo by `p3d_project` `open`; until then
  a change there can be refused.
- Equipment stays whole when a nozzle was taken off and the drawing closed without saving. An equipment edit that breaks a joint names it and is not saved until you decide.
- A preview, or a change order that a part refused, puts back what the parts held before the call, unsaved edits included, and a preview on a P&ID line leaves its valves alone.
- A verified undo of a saved symbol move or turn, or of a line straightened or reversed, is saved too. An undo after a change that has no undo step says how to put that change back.
- Two calls or two AI apps at once no longer get each other's results, and a command waits its turn. A change goes out once, also when the connection drops. A cancelled call that
  has not started does not run later.
- A pipe, part or support asked of the assistant no longer starts Plant's Route Pipe by itself while "Show all line numbers" is ticked in the ribbon's Line Number list. The rest of such a call waited until somebody
  pressed Esc.
- A long call is waited for, and one that runs out of time says whether the work goes on.
- Projects in Autodesk's cloud open signed in when AutoCAD is, and up to date, and `p3d_drawing` `open` checks a drawing out before it is changed. If you changed a drawing of such a
  project with 0.1.4, copy the project's folder before you open it with this version: those changes may be on that computer only, and opening the project, or a check-out, brings the shared version.
  Do not open that copy as a project while you are signed in: it is brought to the shared version too.
- `p3d_steel` finds sections whose standard shares its names with another (CISC W310x39), and places channels and offset members where asked.
- `p3d_pipe` `placeholder` and `custom_part` say when Plant cut the part into a pipe, and work before Plant's own Custom Parts command has run.
- `p3d_bulk` takes 5.50 for 5.5 and refuses a `.csv` that Plant would misread, with how to save it.
- `p3d_iso` puts an insulation symbol only where the isometric prints it. `p3d_catalog` lists plate thicknesses on 2026.
- `p3d_connect`, `p3d_asset` `move` and `p3d_delete` report joins and lost links on P&ID lines as they are.
- A redo holds for a minute and goes on step by step. Nozzle tags stay right through undo, redo and a close without saving.
- `p3d_pipe`, `p3d_pipe_split` and `p3d_steel` `place_grid` take and draw sizes in the project's own units in metric and mixed metric projects. Check the drawn size of pipe and grids made in one with an earlier version.
- `p3d_pipe` `path` and `convert` check the size against the spec first, and list the sizes it has.
- `p3d_report` `steel_sdnf` gives plates and gratings that lie flat their real size and place, and beams set by their top their real length, which Plant's own export gets wrong. Its answer names what else to compare with the drawing. Export again what you made with an earlier version.
- Hints and advice that named the wrong next step are corrected.
- In a project shared in Autodesk's cloud, reading a drawing no longer adds steps to AutoCAD's undo list.
- The installer copes with `&`, `^` and parentheses in the Windows profile's name, puts an app's old entry back if the new one fails, and leaves a settings file alone that it cannot
  read safely.
- A save to a drawing whose file became read-only while it was open is refused with the reason. AutoCAD used to stop on a message box, with the project data saved and the drawing not.
- `p3d_steel` `modify_member` moves the end you name, also on a member that was moved, copied or turned after it was drawn. `trim`, `extend` and `restore` tell you what to do first on such a member.
- `p3d_isometric` `pcf` leaves sheets alone that the project has registered, and in a copied project the original's.

### Security

- Installing and uninstalling ask Windows for administrator rights once. In 0.1.4 and earlier, a program already running under your account could have used that moment to get those
  rights for itself. An installed copy is not affected, and an install with `-PerUser` never asked. Update or remove an earlier version with this release's `install.cmd` or `uninstall.cmd`, not its own. Compare the zip with the SHA-256 its release lists.

## [0.1.4] - 2026-12-16

### Added

- Edits that apply only part of what was asked now say so in the result, beside the list of what was refused:
  `p3d_asset` `set_properties`, `place_equipment` and `modify_equipment`, and `p3d_tag` `set` answer `allApplied` and a
  `partialNote`; `p3d_asset` `place` and `p3d_line` `draw` with properties answer `propertiesNote`. For equipment a
  modify whose update Plant did not complete also counts, and a length Plant's converter rewrites (3'-6" stored as 42)
  does not: `place_equipment` now lists it under `convertedOnWrite`, as `modify_equipment` did.
- `acad_session` action `known_issues`: what we know can go wrong in AutoCAD and Plant 3D around this server, what we
  believe each one is and how sure we are, and what to do, so your agent can explain it when you report something odd.
  It answers with no AutoCAD attached. When a dialog on that list holds AutoCAD, such as its "Unhandled exception" box, a
  call that times out behind it now names the box and says how to tell whether it is the known one.

### Changed

- Three tool titles now say what the tools cover, since clients show the title while a call runs: `p3d_connect` "Connect,
  disconnect or read joints and links" (3D joints, supports and its read actions, not only P&ID links), `p3d_steel` "Place or
  edit structural steel" and `p3d_trace` "Trace connectivity in a P&ID or 3D model".
- `p3d_line` `draw` refuses, before drawing anything, while another open P&ID drawing of the same project has unsaved
  changes. A line draw always saves, and that save also wrote the other drawing's unsaved rows into the project while
  its drawing file stayed unsaved, so closing it without saving later left those rows behind. The refusal names the
  drawings and how to save or discard them. A drawing that was only zoomed or panned does not count.

### Fixed

- `p3d_undo` with `verify` did not bring back an inline valve or fitting whose delete had been saved. Its first step only undid the
  save, and it stopped there, answered that the delete "had already been reversed" and suggested reopening the drawing, which
  loses the part for good. It now goes on until the part is back with its joints, and lists any part Plant deleted along with it
  that is still missing (`rowsStillGone`). After a saved `p3d_pipe_merge` it said reversed with the second pipe still out; fixed too. On an earlier version, call `p3d_undo` once more instead of reopening.
- A verified undo that takes back something done after the change it was asked for, such as a pipe drawn by hand, now says so and
  stops (`reachedAnotherChange`). It read that as nothing undone and took another step.
- `p3d_asset` `place_support` with no part named (`rowId` 0) answered that the support held nothing, also when Plant had joined it
  to a pipe the view showed at that point. It now names what the support was joined to.
- `p3d_pipe` `from_connection_point` could not make a leg straight up or down: every such route was refused after Plant had run and
  been undone. A leg that goes across and up at once is now refused before Plant runs, as `from_nozzle` refuses it.
- With `--require-approval`, other changes, and opening another drawing or project, now wait while an approved call runs
  (`ACAD.APPROVED_CALL_RUNNING`). One sent at the same moment could put the call's later steps in another drawing.
- A pipe support placed where the view showed its pipe left an extra open port on the pipe, which Plant's validation lists as
  "Unconnected port". Plant joins such a support by itself as it is placed, and `p3d_asset` `place_support` then joined it
  again. Plant's own join is now kept.
- `p3d_pipe` `run` did not say so when Plant merged the new run with the pipe it continued in a straight line: Plant does this
  after the call, one of the two rows is gone, and the answer still said two pipes joined to nothing. It now reads both back
  and answers `merged`: the row that is left, the one that is gone, and the pipe's real ends.
- `p3d_ortho` `update` could stop early without saying so: at the first view Plant skipped as current, or whose 3D drawing was
  missing, the views after it were left as they were. Plant also logged "Failed to update" for views it had redrawn. Every
  view is now reached, and `viewResults` says what became of each: updated, already current, a model missing, or nothing
  drawn. A view name the sheet does not have is refused; one that differed only in case used to be passed over silently.
- With `--require-approval`, one approval now covers the whole tool call it was given for. Each request the server made
  inside a call used to need its own: an approved `p3d_undo` of several changes stopped after the first, and one line-to-pipe
  asked seven more times.
- An approval is now bound to the project and drawing it was given in and to the content of any file the call names, and lapses
  after 30 minutes. It was bound to the arguments alone, so a delete approved on a copy of a project also passed on the
  original, where row ids match, and a workbook could change between the approval and the import.
- The refusal shows more of what is being approved: the project and drawing, values up to 1,200 characters (60 before) with
  what is cut counted, the arguments left empty, which changes an undo takes back, and that a line draw saves the drawing
  even with `save` false.
- `p3d_connect` `parts` could crash AutoCAD when one end was a dynamic port, the kind Plant makes on a pipe where a support
  or branch attaches (seen with a support's S1 named against a pipe's D2). It now refuses a dynamic port before reading it,
  and reads only the properties a port has. Joints at ordinary ports, nozzles and olet taps are unchanged.
- Off-page connectors of a class other than OffPageConnector, such as Plant's UtilityConnector or a project's own class
  under Connectors, counted as zero in `p3d_trace` `crossings`, were never reported by `p3d_validate`, and were refused
  by `p3d_connect` `offpage`. They are now counted and paired, and an unpaired one is a `dangling_connector` error, as
  Plant's own validation reports it.
- `p3d_validate` `check` with scope `active_drawing` checked every line group in the project, so other sheets' groups
  were reported beside the open sheet's findings. It now checks the groups with a line on that sheet and says which it
  checked (`lineGroupScope`). A line number two groups share is reported on the group that took it, not on whichever
  group was read first.
- `p3d_line` `draw` with `autoConnect`, ending on a nozzle already placed on equipment, added a second nozzle on the same
  spot: Plant makes a nozzle at every line end it connects to equipment. The draw now takes out the one it made there and
  keeps the placed nozzle, joined to the line as `p3d_connect` `line_to_asset` joins it; an end on bare equipment still
  gets its nozzle. The result lists what was taken out (`duplicateNozzlesRemoved`).
- A dimension `place_equipment` or `modify_equipment` refused (text in a length, for one) was still left in the
  equipment, which was then built from it. The equipment now keeps the value it had.
- `p3d_pipe_split`'s description named a `p3d_get` option that does not exist; it now says `p3d_get` shows both ports.
- An AI client closed without shutting the server down (a closed VS Code window, a crash, a forced reload) could leave
  the server running with nothing to answer. It now stops when the client that started it ends, after letting a call in
  progress finish, for up to a minute. `AUTOCAD_MCP_EXIT_WITH_CLIENT=off` keeps it running, for a client that starts it
  through a launcher which exits straight away.
- AutoCAD could put up an "Unhandled exception has occurred ... Object reference not set to an instance of an object"
  box while the server was working, raised in AutoCAD's own command line code during its idle processing. The plugin no
  longer runs its work inside AutoCAD's idle event. In the test that raised the box in 7 of 12 runs on 0.1.3, it came up
  in none of 12.
- `p3d_pipe_split` could come back as one pipe by the next call: Plant merges two straight pipes it finds touching end
  to end with nothing between them, and at some places it did that to the two halves as soon as the split finished.
  The halves are now joined in the same call by the joint the spec gives two pipe ends (a butt weld for plain-end
  pipe), so they stay two pipes, and the result says whether the split held (`splitHeld`). One `p3d_undo` with
  `verify` true takes the whole split back, the joint included.
- `p3d_asset` `move` placed a pipe at the target plus its own coordinates, not at the target, and answered that it had
  not moved: a pipe's position was read as the drawing origin, which `p3d_get` also reported. A pipe now moves with its
  start point to the point given, `p3d_get` reports that point as its position, and `rotate` refuses a pipe.

## [0.1.3] - 2026-12-10

### Added

- AutoCAD Plant 3D 2026. The plugin loads in AutoCAD 2026 as well as 2027, and every tool works there as far as 2026
  goes. Its API has no steel plates, gratings or footings, no export of the validation summary and no option to put a
  line's isometric sheets into one drawing, so those are refused on 2026, saying this release of Plant 3D has none. Its
  P&ID Line List counts no modelled percentage, so `p3d_linegroup` `pid_line_list` there lists each line's segments,
  assets and 3D line group, without matching segments to pipes or a percentage. Plant 3D 2026 needs .NET 10, which
  Autodesk's update Plant 3D 2026.2 brought and a new install already has; the installer checks for it and says how to
  get it. When Plant 2026's isometric server crashes mid-run, AutoCAD 2026 closes, as Plant 2026 does not catch that
  (2027 does), so save your drawings before producing isometrics there; `p3d_isometric`'s description tells the AI so.

- `p3d_validate` action `clash`: the parts of the open 3D drawing that run into each other, each with both sides (row id,
  class, tag), where, and a depth to sort them by: the overlap's thinnest width, so a part that wraps around another reads
  deeper than it goes in. It checks Plant's parts and plain 3D solids in that drawing. Contacts a plant model has by
  design are counted, not listed: parts joined to each other or through one joint, at any depth (a support's clamp wraps
  its pipe); overlaps under 1/8 in. (3 mm), such as a pipe resting on a beam; and any two steel objects, which Plant
  draws overlapping where they meet, so a member through another member is not reported either. A part thinner than
  1/8 in. is counted the same way, as its overlap reads no deeper than its own thickness. Not seen: other drawings,
  xrefs included; blocks, surfaces and meshes; a part wholly inside another; gratings, which Plant draws as outlines.
  Time follows the heaviest solids: SampleProject's 1-PE-001, 1,570 parts with
  geometry, took about 42 seconds, 36 of them for one imported equipment solid, and AutoCAD is busy while a part is
  meshed. A check the client cuts off is picked up where it stopped by the next check of the same drawing within ten
  minutes, unless a part changed in between.

### Fixed

- `p3d_project` `create` read Plant's project templates, the P&ID style files and the shipped P&ID template from AutoCAD
  2027's default install folder, whichever AutoCAD was running and wherever it was installed, and `p3d_drawing`
  `create` fell back to that P&ID template from there. They now come from the `PLNT3D` folder of the running AutoCAD.
- The server read an `appsettings.json` from the folder the AI client started it in, which for Claude Code is your
  project. A malformed one there stopped the server from starting, and a valid one could change its logging. It now
  looks for one only beside its own exe, where none is installed; its settings come from its command line and
  environment variables.

### Security

- The server is built on .NET 10.0.16. Earlier servers carry 10.0.14 (0.1.0) or 10.0.15 (0.1.1 and 0.1.2), which have
  the advisories 10.0.16 fixes. Most are in parts the server does not use (ASP.NET Core, Linux-only TLS, the NuGet
  client, ZIP archives, COSE, `WinHttpHandler`), and it never calls `SendPacketsAsync` (CVE-2026-133293) or uses QUIC
  (CVE-2026-135352, CVE-2026-139922). Two are denial of service in JSON parsing (CVE-2026-128145, CVE-2026-136570):
  crafted JSON in a tool call or in a settings file in the folder the server starts in (see Fixed), crafted text in a
  drawing's or project's data, which the plugin passes to the server as JSON, or, from 0.1.2, crafted JSON in the npm
  registry's answer to the update check could make the server use excess CPU or memory. Neither discloses data or runs
  code.

## [0.1.2] - 2026-12-08

### Added

- Usage stats. An installed release sends one anonymous report a day to `telemetry.orygn.tech`: counts in bands per tool
  and action, our error codes, and for an unexpected error its type and the method in our code; the version, Windows 10
  or 11, the AI client from a fixed list, the AutoCAD release and toolsets, and the names of optional switches that are
  set. Never drawing, project or file names, arguments, results, error messages or an identifier; a tool or action name
  the AI made up is counted only as unknown. The receiver records the country a report came from and stores no addresses. `AUTOCAD_MCP_TELEMETRY=off`, `DO_NOT_TRACK=1` and CI environments turn it off; `=log` writes the report
  to the log instead. `acad_session` reports whether it is on and why, and the installer says so in its last line.
- An update notice. When a newer release is out, the server says so once per session, in a tool result: the version, how
  to update the copy that is installed (the zip's `install.cmd` or `npx @orygn/autocad-mcp@latest install`), and a link
  to this changelog. An installed release asks the npm registry for the newest version number about once a day, after
  the first tool call, and keeps the answer in `%LOCALAPPDATA%\autocad-mcp\update-check.json`; a build from source never
  asks. The request carries the running version in its user agent and nothing from drawings, projects or tool calls.
  `AUTOCAD_MCP_UPDATE_CHECK=off` turns it off. The release's server is about 3 MB larger for the HTTP client.

- The installer sets up the ChatGPT desktop app and Codex, which read `config.toml` in `.codex` (or `CODEX_HOME`). It adds
  or updates only its own `[mcp_servers.autocad]` table and keeps every other line of the file, which the app also
  writes. The entry raises two Codex defaults that would otherwise get in the way: the 300 s tool timeout, which
  `p3d_isogen` (up to an hour on a large set of PCF files) and a project-wide `p3d_cog` report (up to 8 minutes) can
  outlast, and the 5,000-byte schema limit, over which Codex drops every parameter description (seven
  of the tools are larger). A value you set yourself is kept.

### Changed

- `p3d_isometric` `status` waits for a run in progress: it reads Plant's log every 3 s and answers as soon as the run
  ends, for up to 25 s, with `waitedSeconds` saying how long it waited. A run still going after that is answered with
  `runInProgress` set, as before. A status call can now hold for 25 s, plus the time to read back the sheets of a run that
  has just ended.
- `p3d_nozzle` `edit` works on imported equipment too: it changes a nozzle's size, class, facing or end type as
  Plant 3D's nozzle grip menu does. As on a pump, Plant's undo of the edit leaves the nozzle rows' `Size` text and the
  centre of gravity it wrote to them at their edited values; the `Size` text stays even when the drawing
  is closed without saving.
- `p3d_nozzle` `edit` works on a pump (parametric equipment): it changes a nozzle's size, pressure class, facing or end
  type as Plant 3D's nozzle grip menu does. Plant reshapes the pump around the new nozzle and can move another nozzle's
  port; the result lists every port that moved in `portsMoved`, and an edit that would move a port with a joint on it
  is refused. Plant's undo of such an edit leaves the nozzle rows' `Size` text and the centre of gravity it wrote to
  them at their edited values. A nozzle's own location parameters stay fabricated-only, as in Plant's nozzle editor.
- `p3d_project` `create` makes missing parent folders, as Plant 3D's New Project wizard does, and names the topmost one
  it made in `parentFoldersMade`. It used to refuse a path whose parent did not exist.
- Five tool titles now say what the tools cover. `p3d_asset`, `p3d_find`, `p3d_get` and `p3d_delete` work on equipment,
  piping and supports in 3D as well as on the P&ID, and `p3d_catalog` covers classes, styles and allowed values.

### Fixed

- `p3d_connect` `parts` refused a flanged joint at an equipment nozzle when the part's face missed by a rounding error
  (0.0000013 in one run), so the part had to be moved by hand first. Where the part is joined to nothing else and its
  face is 0.001 or less off along the nozzle's axis, Plant's own routing joint now closes the gap by moving the part onto
  the face, and `closedGap` says how far. A part joined at its other end, or off to the side, is still refused.
- `p3d_tag` `set` left a support's tag at "?" when the support's tag format named two fields or began with text: Plant
  did not compose a new support's tag from such a format on its own. Where Plant's tag does not follow the fields,
  the tag is now composed and written as Plant's Assign Tag dialog does it (unique, written with the fields), and
  `composedBy` says so. `set_format` warns about text before a format's first field, which Plant's composition has no
  place for.
- `p3d_tag` `assign_format` on the P&ID part refused every class, even with a format made for that class, saying it could
  take none. It now offers what Project Setup's P&ID class settings offer: the formats made for the class or a class it
  inherits from. `set_format`'s note no longer says assigning a format is unsupported.
- `p3d_nozzle add` on 3D equipment no longer answers an internal error when the new nozzle lands where one already is.
  It refuses before Plant's rebuild, naming the nozzle that is there and its row, and points at `p3d_nozzle edit`; a
  second nozzle on an existing one's axis (same location, another length), which Plant would accept, is refused the
  same way. `attachment_points` now reports each nozzle's own LOC, H, A and L on fabricated equipment, so a free spot
  can be chosen first. Equipment that already had two nozzles on one spot no longer refuses every later add: Plant's
  'Congruent Nozzle Ports' warning about them is passed on in `plantWarning` and the new nozzle is added.
- `p3d_pipe` `from_nozzle` no longer undoes a good route as an internal error when its last leg ends where a straight
  pipe of the same line begins: Plant joins the two into one pipe through that point, and the result says so in `merged`.
- After `p3d_iso` `import_pcf`, AutoCAD's global geometry tolerance stayed at the PCF file's coordinate precision
  (0.00015 instead of 1e-10) for the rest of the session, as Plant's own PCF import leaves it, and a later edit that
  rebuilds equipment, such as `p3d_nozzle` `edit` on a vessel, could then lose a joint or be refused for one. The import
  now puts the tolerance back and reports the value it found in `toleranceRestored`.
- `p3d_report` `line_list` with a 3D model open answered an empty list for the whole project. It now lists the 3D
  part's line groups, with size, spec and insulation, and says so; scope `active_drawing` lists the ones that model holds.
  `detailed`, which lists P&ID line segments, is refused there. On an isometric or ortho drawing it is refused, as
  `p3d_linegroup` `list` is.
- When a Plant 3D call made Plant raise its "Plant 3D Piping Errors" list, AutoCAD could stop responding until it was
  restarted: placing a fitting whose end met another part's port the wrong way round did it, and clicking the list's
  Close did not clear it. The list is now closed during every Plant call, and what it said comes back in the result as
  `plantErrorList`, or in the refusal's detail when the call refuses. Before, this was done only for `modify_equipment`
  and the routing actions.
- Some refusals came only after the drawing had been opened for the change, which left an empty undo step: the next
  plain undo changed nothing. They now come first and leave no step: `p3d_nozzle` `add` and `edit` (a size, class or
  parameter Plant would not take, an unknown field), `acad_modify` (a scale factor of 0 or less, a missing move or copy
  offset, an erased object, one on a locked layer) and `acad_create` (points or sizes the shape cannot take).
- The Plant 3D tools that group an edit into one undo step left an empty step behind even when they changed nothing:
  `p3d_asset` `set_properties`, `move`, `rotate` and `edit_symbol`, `p3d_tag` `set`, `p3d_cog` `set` and `reset`,
  `p3d_linegroup` `update`, `p3d_iso` `edit_reference_dimension` and `p3d_bulk`. A call refused by the checks made
  before anything is written (a row that does not exist, the wrong kind of drawing, a locked part) or one with nothing
  to change (a part already where it was asked to go, a rotation by whole turns, a row `p3d_bulk` cannot use, a
  `set_properties` or `p3d_tag` `set` call whose every property or field is refused) now leaves no step, so the next
  undo, verified or not, reverses the change before it. A refusal that comes once a write has begun still leaves one:
  a `p3d_bulk` change refused part way, or `p3d_tag` `set` refusing a line number another line already holds, or a
  duplicate tag after a `{next}` number was drawn. A call that does write runs its checks twice.
- `p3d_undo` with `verify` waits for each undo to finish in AutoCAD before it queues another, so that two cannot land
  together and take back more than was asked. After an undo the plugin had not queued itself, such as Ctrl+Z in AutoCAD
  or `acad_undo`, that wait was satisfied before the next undo had run. It now counts those undos too.
- `p3d_asset` `rotate` of a P&ID symbol by less than 0.01 degrees off a whole number of turns (0.005, or 359.996)
  turned it and then reported `rotated: false`, blaming a whole number of turns or Plant keeping the symbol aligned to
  its line. The turn is now checked against half its own size.
- `p3d_nozzle` `add` given a parameter value Plant would not take, such as `{"H": "abc"}`, added the nozzle with Plant's
  default for it and reported success. It is now refused and nothing is added.
- `p3d_tag` `set_format` on the P&ID part with `save` true, while a P&ID drawing was open, brought up AutoCAD's "An error
  occurred during save" message, and AutoCAD waited for someone to answer it before doing anything else. The format is
  now saved to the project without that, and the result's `savedToFile` reports what reading the project's style drawing
  back from disk found. A save that fails leaves the project as it was.
- `p3d_tag` `delete_format` on the P&ID part answered without removing anything, because Plant's own delete looks in the
  wrong place for P&ID formats. It now deletes the format from the project's style drawing, as Project Setup does, and
  refuses one that a class still uses. `goneFromFile` reports what reading the drawing back from disk found.
- When the AI client gave up on a `p3d_isogen` call (ChatGPT ends a tool call at 300 s by default), Plant's isometric
  engine kept running behind it, then stalled with about 800 MB held until it was ended by hand. It is now stopped with
  the call, whether the client cancels it or the call's own time limit runs out.
- On a computer with more than one release of Plant 3D, `p3d_isogen` ran the oldest release's isometric engine on the
  project's newer configuration. It now runs the engine of the AutoCAD it is connected to, or the newest when none is
  running, and the result's `engine` names it.
- `p3d_tag` `set_format` and `assign_format` with an empty `fieldsJson`, and `p3d_connect` `route` with `changesJson` `{}`,
  failed with `ACAD.INTERNAL`. The two `p3d_tag` actions now refuse and name the field they need; `route` runs with no
  options, as it does for `""`.
- Four things the tool descriptions got wrong or left out:
  - `p3d_ortho` `scale` 0 is Plant's own 1:4, not a project setting.
  - `p3d_validate` `set_rule` applies to everyone on the project, and `p3d_undo` does not reverse it.
  - `p3d_ortho` `model_states` with layers "models" erases the frozen and off layers each view stored, at its next update.
  - `p3d_connect` `route` reaches equipment nozzles rather than refusing equipment, and reads `fromPort` and `toPort`.
    A part with more than one port needs one named.
- The entries the installer writes for AI apps now start cmd with `/d`. Without it, a cmd AutoRun set in the registry
  (a `chcp`, a Python environment's hook, a shell's banner) runs first, and anything it prints lands in the connection
  ahead of the server. The next install or `register` updates existing entries without asking again, keeping anything
  you added after the launcher, and `verify` names an entry still in the older form.

## [0.1.1] - 2026-11-30

### Fixed

- `acad_plot` plotted a sheet whose own page setup scales it at 1:1 instead. Isometrics fitted to ANSI B (a custom scale
  such as 1 : 1.486) came out with the bill of materials and title block cut off the page. The layout's own scale, plot
  type and placement are now kept, and a failed plot names the step AutoCAD refused.
- `p3d_validate` action `check` in a 3D drawing reported no missing or incomplete tags at all, though its description
  promises them: a valve reading `?-?` passed unnoticed. It now reports every 3D part whose tag has an unset field, and
  those Plant marked as duplicates with a trailing `?`. Nozzles are judged by their own number, since their composed tag
  does not always follow it. The census gives each class's `tagsComplete` and `tagsIncomplete`.
- `p3d_asset` action `modify_equipment` reset a `PartSubType` set by hand. Plant's rebuild writes back the subtype of the
  package the equipment was placed from, so a heat exchanger set to `TEMATypeBEM` to match its P&ID symbol became
  `General2HeatExchanger` again, and the P&ID-to-3D check reported a type mismatch. The value is now put back after the
  rebuild, and the result's `partSubTypeKept` says so.
- `modify_equipment` hung when the change broke a pipe joint. Moving a nozzle that a flanged pipe is joined to made Plant
  show its "Plant 3D Piping Errors" list, which blocked AutoCAD until it was restarted. The list is now closed, and when
  it opens during the call its rows come back in the result as `plantErrorList`.
- `acad_capture` in mode `view` stretched the picture when the size asked would make the viewport's other side larger
  than 2560 pixels. In a tall viewport, 1600 wide came back 1600x2560 instead of the view's shape. Both sides now scale
  down together, and the result says so.

### Security

- The server is built on .NET 10.0.15. 0.1.0 carried 10.0.14, which a security scanner will flag for the advisories
  10.0.15 fixes. None of them reach the server: they are in ASP.NET Core, Visual Studio, the test and build tools,
  `HttpListener` and CBOR, none of which it uses. (This entry first said 0.1.0 carried 10.0.11 and named
  CVE-2026-111497; 0.1.0 was built on 10.0.14, which already has that fix.)

## [0.1.0] - 2026-11-29

First public release, as a preview.

### Added

- The MCP server and the AutoCAD Plant 3D 2027 plugin, installed together by `install.cmd`, checked by `verify.cmd` and
  removed by `uninstall.cmd`, all three double-clickable. The installer asks for administrator rights for the plugin
  step only, and offers to add the server to Claude Desktop, Claude Code, Cursor, Windsurf and VS Code, keeping
  everything else in their settings.
- 41 tools covering P&ID, 3D piping, equipment, structural steel, isometrics, orthographics and project data. 18 are on by
  default and the rest come in groups; the installer gives Claude Desktop and Claude Code all of them, since those
  clients look tools up as they need them. [TOOLS.md](docs/TOOLS.md) describes each one, and
  [COVERAGE.md](docs/COVERAGE.md) maps every Plant 3D menu command to the tools that do its job: 89 covered, 8 partly
  covered.
- The same release on npm: `npx @orygn/autocad-mcp install` runs the installer, and MCP clients that start servers
  through npx can run `@orygn/autocad-mcp` directly. Listed in the MCP Registry as `io.github.OrygnsCode/autocad-mcp`.
- Spec authoring in `p3d_spec`: parts from Autodesk's catalogues added to a project's pipe spec and taken out again, the
  way the Specs and Catalogs Editor does it. A valve body comes in with the actuator its catalogue maps to its size, so a
  spec can carry real control valves. Both spec files are backed up before each change.
- Project setup with no drawing open: tag formats, picklists, specs and the project's other settings, as Project Setup
  does it, and `p3d_drawing create` makes a new project's first drawing from nothing. `p3d_tag` and `p3d_catalog` take
  a `part`, so the P&ID's and the 3D model's formats and lists can each be read or changed without switching drawings.
  A drawing's DWG Number, which the title block shows as its Drawing Number, takes a value like its area and description.
- P&ID-to-3D object mapping in `p3d_project`: a P&ID class mapped to a 3D class, and its properties to 3D properties,
  so P&ID-3D validation compares them. Both names are checked against the project's own classes first, because Plant
  writes any name it is given into the mapping.
- Joints between parts already placed, in `p3d_connect`: the joint Plant's routing would make, chosen from the joined
  ports' end types - flanged with the gasket and bolt set the spec calls for (at equipment nozzles too), socket weld,
  threaded, lug, and wafer with through-bolts sized as Plant sizes them, and an olet tapped into the pipe it sits on.
  Faces that don't meet are refused rather than joined across the gap.
- Another kind of part in the same place in `p3d_substitute` (a gate valve for a ball valve, say), keeping its joints or
  saying which it lost and putting the old part back.
- Spec parts' properties, such as Material, and a part family's description, written through `p3d_spec`.
- Pipe supports' own dimensions read and set; tag formats given to a class so its objects get tags.
- Isometric title blocks: new attributes filled from line-number properties (revision rows, design conditions), and the
  title block's UNIT taken from the line's pipes. `acad_plot` plots a sheet at its own size.
- Drawings: a new drawing gets its own identity, so its title block names it and not the template it came from;
  registering refuses a drawing made for another kind of project part, and `p3d_project` flags drawings that share an
  identity.
- `--read-only` and `--require-approval`, which refuse every write, or every write not yet approved for that exact call.
- `p3d_undo` and `acad_undo` with `verify`, which check the drawing and the project data after the undo and report whether
  the change actually came back.

### Known limitations

- Some command options aren't offered yet. COVERAGE.md names each one, command by command.
- Plant's isometric server sometimes crashes during a run, most often while drawing reference dimensions. That is a fault
  in Plant 3D. `p3d_isometric` ends such a run right away and reports it. Produce the line again, and restart AutoCAD
  before producing more.
- AutoCAD sometimes shows "Unhandled exception has occurred in a component in your application", most often just
  after a drawing closes. Click Continue; until then tool calls time out, naming the box.
- AutoCAD and the AI client have to run with the same rights. If AutoCAD runs as administrator and the client doesn't,
  the tools can't reach it; `verify.cmd` and the tools say when that is the cause.
- Other MCP clients need the server entry added by hand; the README shows it.
- A plot that switches layouts leaves the drawing marked as changed, so closing it asks to save; nothing in it changed.
- A tag format with a fixed prefix, written through the tools for pipe supports, can leave their tags reading `?`.
  Putting the whole tag in the support's Number works.
- The release isn't code-signed. Windows may warn about the download, and a per-user install (`-PerUser`) is asked about
  at every AutoCAD start until you choose "Always Load".

[0.1.6]: https://github.com/OrygnsCode/autocad-mcp/releases/tag/v0.1.6
[0.1.5]: https://github.com/OrygnsCode/autocad-mcp/releases/tag/v0.1.5
[0.1.4]: https://github.com/OrygnsCode/autocad-mcp/releases/tag/v0.1.4
[0.1.3]: https://github.com/OrygnsCode/autocad-mcp/releases/tag/v0.1.3
[0.1.2]: https://github.com/OrygnsCode/autocad-mcp/releases/tag/v0.1.2
[0.1.1]: https://github.com/OrygnsCode/autocad-mcp/releases/tag/v0.1.1
[0.1.0]: https://github.com/OrygnsCode/autocad-mcp/releases/tag/v0.1.0
