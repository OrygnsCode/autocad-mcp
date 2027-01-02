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
- **Isometrics of a line with a missing model.** If one of the line's 3D models is missing or can't be read, the
  isometric is made without that part of the line and its material, and nothing says so. Check that all the line's
  models open before you ask for the isometric.
- **Reference dimensions to an object.** When the assistant adds a reference dimension to an isometric and measures it
  to a beam, a plate or a piece of equipment, Plant 3D can take another point of it than its middle, such as the end of
  a beam. The isometric then prints that distance, and nothing says so. Check these dimensions against the model, or
  give the point to measure to as coordinates instead of naming the object; the dimension's message then has no tag or
  line number.

## Modelling

- **Putting a valve or fitting into a pipe.** It is cut in only when the view shows the spot and the point is
  exactly on the pipe's centreline. Otherwise it is placed on its own, and the answer says so: undo it, and try again
  or cut it in by hand. For a pipe that runs along X, Y or Z, the coordinates `p3d_get` gives for its ends are exact
  enough as long as nothing is rounded; have your agent work the point out from those, with the spot in view. On a
  slanted pipe the point can miss even so, most of all far from the drawing's origin.
- **Splitting a pipe where the spec has two schedules in that size.** One half can come out in the other schedule. Check
  the schedule of both halves.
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
- **Heights and directions.** The height you give is the middle of a beam, the top of a footing, the lower end of a
  vertical vessel's shell and the centre line of a horizontal one. Nozzle angles on a vertical vessel start at +X and
  run counter-clockwise; on a horizontal one 0 is the side and 90 the top. Say what your height and angle mean, and check
  elevations after the assistant has placed something.
- **Steel ladders.** The assistant can place a steel ladder too far from its platform, or too close. Tell it how far
  off the ladder should stand, and check it. A ladder on a vessel's own platform can have the railing closed across it.
  Check that a person can step off.
- **Railings on steel platforms.** The assistant places a railing along the points it is given, and doesn't leave an
  opening for a ladder or a stair by itself. Tell it where the openings go, and check that a person can step through.
- **Changing a placed ladder or railing.** An edit to a placed ladder or railing, such as its rung spacing or width, or
  a grating's pattern, isn't always kept. It can be gone when the drawing is opened again, even though the assistant
  says it worked, because Plant 3D's own Edit window doesn't always mark it as changed. Check it after you reopen the
  drawing, or place a new one with the settings you want instead.
- **Changing the thickness of a plate or grating.** On Plant 3D 2027, a steel plate or grating can move up or down when
  you change its thickness in a drawing that was closed since the plate was placed. Tell the assistant which side it
  should be on (Down, Up or Center) in the same request as the thickness, and check its height afterwards. That also
  puts back one that has already moved.
- **Trimming a beam.** When you trim a beam or column to a plane without saying which end to remove, the wrong part can
  be cut away. Tell the assistant which end goes, the start or the end, and check the beam afterwards.
- **Trimming or extending a beam a second time.** Once one end of a beam or column has been cut back past the middle of
  the length it was drawn with, trimming or extending that end again can change the other end instead, and the assistant
  still says it worked. Ask it to restore that end first and then to trim it once, and check the beam afterwards.
- **Pipe supports.** The assistant can place a support that holds the pipe but stands on nothing. Check that every
  support reaches steel, the ground or a vessel.
- **Stair treads in an SDNF file.** Plant writes stair treads, and other plates that stand on their side, lower than they are
  in the drawing: a tread by half the stair's width. Compare them with the drawing before you pass the file on.
- **A tag format with a fixed prefix may not tag pipe supports.** A format such as `PS-` followed by a number, written
  through the tools for the Support class, can leave the tags reading `?`. Putting the whole tag in the support's Number
  works.

## Drawings and saving

- **Turning P&ID equipment.** Plant removes the nozzles a vessel's or pump's lines use when it is turned, in AutoCAD
  as well, and leaves the lines where they were. The assistant names them and asks before it turns one. Turn equipment
  before you connect it.
- **Moving a P&ID line into another line group.** The line goes into its new group, but its tag keeps the old line
  number until something else on the line is changed. Moved there and back before the drawing is saved, it can end up in
  both groups. Ask the assistant to take the line out of its group first and then add it to the new one. The last line of
  a group can't be taken out: move it, then have any property of it changed. The detailed line list shows lines that were
  left like that: the tag has another number than the group, or the line stands under two.
- **Turning or deleting a P&ID reducer, or moving it off its line.** Where its two lines differ in size, Plant 3D asks
  in a window which size to keep, and AutoCAD waits until you answer. One of the two lines then loses what was typed on
  it, so have both read first. Turning a reducer changes nothing: it goes back to how it stood.
- **Changing a label format, or syncing a P&ID's styles.** Now and then AutoCAD closes while the assistant does this,
  and what isn't saved is lost. Save your drawings before you ask for it. The next version fixes it.
- **A drawing that never finishes opening.** AutoCAD can stop responding if the External References palette is open
  and Autodesk's Desktop Connector is installed. Close the palette first.
- **Saves in a project shared in Autodesk's cloud.** A save right after another drawing's save can be refused. Ask for it
  again.
- **Two people in one project on a network folder.** While you have the project open, the assistant can read a part as
  it was before a colleague's last save. Ask it to change only parts nobody else is working on.
- **Backing up a project others are working in.** A backup made while a colleague is saving can hold only half of that
  save. Make it when nobody else is saving in the project.
- **Ortho views and locked layers.** A view made while the current layer is locked comes out empty, and deleting a view
  whose viewport is on a locked layer leaves the viewport on the sheet. The assistant says it worked both times. Unlock
  the layer first.
- **Updating an ortho view while a model can't be opened.** The view is updated without that model's parts and the
  labels on them are removed, and nothing says so. Close the drawing without saving, before you save anything else, to
  keep them. Anything you hadn't saved in that drawing is lost.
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

- **Undo after you've worked in the same drawing.** An undo takes back the last change. If that was yours, the assistant
  says so and saves nothing. If you had saved your work, the file still has it: close the drawing without saving, before
  anything else in the project is saved, and open it again. Anything you hadn't saved is lost then. Don't ask for another
  undo first: it takes back the assistant's change too and saves the drawing without your work.
- **Undo and scripts.** A change that a script or an add-in makes outside a command gets no undo step of its own in AutoCAD:
  it goes into the step before it. If that step is an unsaved change by the assistant, one undo takes both back.
  `p3d_undo` with `verify` names what else went.
- **Undo with two AI clients in one drawing.** An undo asked of one client can take back the other's last change. Let
  one client at a time write in a drawing.
- **Making a short pipe a smaller size.** If a support or branch sits on a pipe that's too short for its new size,
  Plant can remove it along with the pipe, and the assistant won't undo that. It says how to lay the pipe again. Or
  save the drawing before you ask for the change, so you can close it without saving.
- **Ctrl+Z after an undo by the assistant.** After the assistant has undone a change, your next Ctrl+Z may change nothing.
  Press it again.
- **Undoing the split of a P&ID line.** After the assistant has split a P&ID line, the first Ctrl+Z can take back only a
  change Plant 3D made to the new flow arrow. Press Ctrl+Z once more, or ask the assistant to undo the split: it takes
  both back in one go.

## More than one AutoCAD

- **One AutoCAD at a time.** The server drives the AutoCAD running on the same machine. With more than one open,
  `acad_session` lists them and lets you pick.
