# Known issues

These are the problems we know about, and what to do about each one. Most happen only in the situation described. A few
come and go, and some depend on which AI you use and how you ask. Some of them happen in AutoCAD or Plant 3D on their own
too. Check what the assistant built before you rely on it, and if something looks wrong, tell us.

What to know before you start is under [Limitations](../README.md#limitations) in the README.

## Isometrics

- **An isometric run stops part way**, most often while reference dimensions are drawn. The assistant says that the run
  ended abnormally. Make that isometric again, which works, and then restart AutoCAD before you make others. On Plant 3D
  2026 AutoCAD closes when it happens, so save your drawings before you make isometrics there.
- **Isometrics in two Plant 3D sessions at once.** A run started by hand in a session that has made isometrics before can
  stop a run in another session. The assistant's own runs never do that, and when one of them is stopped it says that
  another program ended it. Make isometrics in one session at a time. On Plant 3D 2026 the AutoCAD whose run was stopped
  closes too, so save your drawings first.

## Modelling

- **Putting a valve or fitting into a pipe.** It is cut in only when the view shows the spot and the point is
  exactly on the pipe's centreline. Otherwise it is placed on its own, and the answer says so: undo it, and try again
  or cut it in by hand. For a pipe that runs along X, Y or Z, the coordinates `p3d_get` gives for its ends are exact
  enough as long as nothing is rounded; have your agent work the point out from those, with the spot in view. On a
  slanted pipe the point can miss even so, most of all far from the drawing's origin.
- **A nozzle whose size shows two numbers**, such as 6"x8". The assistant can't start a pipe from it directly and says
  so. Ask it to lay a pipe of the nozzle's nominal size out from the nozzle first, and then to connect the two.
- **After changing equipment, save or undo before you close the drawing.** Closed without saving, Plant 3D can refuse
  nozzle edits for the rest of the session ("Part row doesn't exist"). Restarting AutoCAD clears it.
- **Lines whose tag is more than the number.** Where a project's 3D line tags hold more than the line number (`9901-P` for
  line 9901), a custom part or placeholder put into such a line lands in a new line with the bare number, and so does a
  support on a pipe that is in no line. Pipe goes to the right line, but an empty line with the bare number stays behind.
  The assistant can move such a part to its line.
- **A spec written on a 3D part changes the word, not the part.** Asked for as a property, CS300 on a CS150 valve goes into
  the project's data, while the valve in the model stays the CS150 one. Ask the assistant to substitute the part instead.
- **Steel ladders.** The assistant can place a steel ladder too far from its platform, or too close. Tell it how far
  off the ladder should stand, and check it. A ladder on a vessel's own platform can have the railing closed across it.
  Check that a person can step off.
- **Stair treads in an SDNF file.** Plant writes stair treads, and other plates that stand on their side, lower than they are
  in the drawing: a tread by half the stair's width. Compare them with the drawing before you pass the file on.
- **A tag format with a fixed prefix may not tag pipe supports.** A format such as `PS-` followed by a number, written
  through the tools for the Support class, can leave the tags reading `?`. Putting the whole tag in the support's Number
  works.

## Drawings and saving

- **Moving P&ID equipment.** When the assistant moves a vessel or pump, the lines at its nozzles come along in the
  drawing but lose their connection to it in the project: their From or To goes empty. Move it yourself with AutoCAD's
  MOVE command, or have the assistant undo the move before you close the drawing. To find lines this already happened
  to, look for an empty From or To at a tank or pump.
- **Turning P&ID equipment.** Turning a vessel or pump removes the nozzles its lines use, in AutoCAD as well, and
  leaves the lines where they were. The assistant doesn't say so. Have it undo the turn before you save.
- **A drawing that never finishes opening.** AutoCAD can stop responding if the External References palette is open
  and Autodesk's Desktop Connector is installed. Close the palette first.
- **Saves in a project shared in Autodesk's cloud.** A save right after another drawing's save can be refused. Ask for it
  again.
- **Two people in one project on a network folder.** While you have the project open, the assistant can read a part as
  it was before a colleague's last save. If it then changes something else on that part, their change goes back to the
  old value, and nothing says so. Do not have the assistant change parts a colleague is working on.
- **Backing up a project others are working in.** A backup made while a colleague is saving can hold only half of that
  save. Make it when nobody else is saving in the project.
- **Ortho views and locked layers.** A view made while the current layer is locked comes out empty, and deleting a view
  whose viewport is on a locked layer leaves the viewport on the sheet. The assistant says it worked both times. Unlock
  the layer first.
- **A plot that switches layouts leaves the drawing marked as changed.** `acad_plot` makes the layout it plots current and
  then puts yours back. AutoCAD counts that as a change, so closing the drawing asks to save. The plot itself changes
  nothing in it, and its answer says whether the drawing had unsaved changes before and has any after.
- **AutoCAD sometimes shows "Unhandled exception has occurred in a component in your application"** (Object reference
  not set to an instance of an object), most often just after a drawing closes. Click **Details**: if it mentions
  CommandEditor, this is a known AutoCAD timing issue, and **Continue** is safe and loses nothing. If it names something
  else, it isn't one we know: copy the text under Details before you choose, and
  [send it to us](../../../issues/new/choose). Until someone answers the box, AutoCAD can't take tool calls; they time
  out and name the box, so your agent can ask you to answer it.

## Undo

- **Undo and scripts.** A change that a script or an add-in makes outside a command gets no undo step of its own in AutoCAD:
  it goes into the step before it. If that step is an unsaved change by the assistant, one undo takes both back.
  `p3d_undo` with `verify` names what else went.
- **Undo with two AI clients in one drawing.** An undo asked of one client can take back the other's last change. Let
  one client at a time write in a drawing.
- **Making a short pipe a smaller size.** If a support or branch sits on a pipe that's too short for its new size,
  Plant can remove it along with the pipe, and the assistant won't undo that. Save the drawing before you ask for the
  change, so you can close it without saving.
- **Ctrl+Z after an undo by the assistant.** After the assistant has undone a change, your next Ctrl+Z may change nothing.
  Press it again.

## More than one AutoCAD

- **One AutoCAD at a time.** The server drives the AutoCAD running on the same machine. With more than one open,
  `acad_session` lists them and lets you pick.
