# Import and export handlers

How to add a file format to FreeCAD: File > Open, File > Import, File > Export,
drag and drop, and the command line. Target: **FreeCAD 1.1+**. The behavior
described here was checked on 1.1.4 and 26.3.

A format needs an **addon**. A macro can read or write one file on demand, but
cannot add a format to FreeCAD's dialogs (section 8).

## 1. The parts

```text
freecad/MyAddon/
├─ __init__.py        # no FreeCAD imports, so the parser can be tested without FreeCAD
├─ init.py            # registers the format; imported at startup, GUI and console
├─ io_points.py       # handler: open, insert, export
└─ points_format.py   # parser and writer: pure Python, no FreeCAD
```

FreeCAD imports `freecad.MyAddon` at startup and then, if it exists, its `init`
submodule. This lowercase `init.py` inside the package is part of the modern
layout; it is not the legacy `Init.py` in the repository root.

## 2. Registration

```python
# freecad/MyAddon/init.py
"""Console-safe registration, imported by FreeCAD at startup."""

import FreeCAD as App

_HANDLER = "freecad.MyAddon.io_points"
App.addImportType("MyAddon points (*.mypts)", _HANDLER)
App.addExportType("MyAddon points (*.mypts)", _HANDLER)
```

The second argument is an importable module name, not a module object. FreeCAD
imports it on first use, so keep the parser and its dependencies out of
`init.py`.

- Register in `init.py`, not `init_gui.py`; otherwise the format does not exist
  in `freecadcmd`.
- **Do not read `App.GuiUp` in `init.py`.** On 1.1.x the attribute does not
  exist yet, and the `AttributeError` stops the registration. In GUI mode on 26.3
  it is still `0` at that point.
- Write the filter exactly as `Name (*.ext1 *.ext2)`: one space before the
  parenthesis, patterns separated by single spaces. With `(*.a, *.b)` the first
  extension is registered as `a,` and never matches.
- Extension lookup ignores case, so `*.mypts` also handles `FILE.MYPTS`.
- Use a description no other handler has. If two handlers register the same
  text, the dialogs show one entry and only the last one works.
- Do not start the description with `FreeCAD`: that prefix is replaced with the
  application name, and the entry moves to the front of the list.
- Registering an extension that already has a handler is allowed. The user is
  asked to choose when the filter does not decide it; the command line and
  `App.loadFile()` use the handler registered first. Do not take over a core
  format with `changeImportModule()` / `changeExportModule()`.
- Every call adds an entry and there is no function to remove one. Register once,
  at startup.
- FreeCAD 26.3 adds `App.addTranslatableExportType(description, extensions,
  module)`, for example `("My points", ["mypts"], _HANDLER)`. It has no import
  counterpart and does not exist in 1.1.x.

## 3. The handler

FreeCAD calls three module-level functions by name. Implement the ones you
registered; an importer needs both `open` and `insert`.

```python
# freecad/MyAddon/io_points.py
"""FreeCAD import/export handler for .mypts files."""

from pathlib import Path

import FreeCAD as App

from . import points_format


def open(filename):
    """File > Open: load into a new document."""
    points = _read(filename)
    doc = App.newDocument(Path(filename).stem)
    _build(doc, Path(filename).stem, points)


def insert(filename, docname):
    """File > Import: load into the named document, or a new one."""
    points = _read(filename)
    doc = App.listDocuments().get(docname) or App.newDocument(docname)
    try:
        _build(doc, Path(filename).stem, points)
    except Exception:
        doc.abortTransaction()
        raise


def export(objects, filename):
    """File > Export: write the vertices of the objects, in global coordinates."""
    points = [
        tuple(vertex.Point)
        for obj in objects
        if not _has_ancestor_in(obj, objects)
        for vertex in _global_shape(obj).Vertexes
    ]
    if not points:
        raise ValueError("Nothing to export: the objects have no vertices.")
    Path(filename).write_text(points_format.serialize(points), encoding="utf-8")


def _read(filename):
    return points_format.parse(Path(filename).read_text(encoding="utf-8"))


def _build(doc, label, points):
    import Part

    obj = doc.addObject("Part::Feature", "Points")
    obj.Label = label
    obj.Shape = Part.makeCompound([Part.Vertex(*point) for point in points])
    doc.recompute()


def _has_ancestor_in(obj, objects):
    """True if a container of obj is exported too: its shape already includes obj."""
    return any(
        ancestor in objects
        for root, subname in obj.Parents
        for ancestor in root.getSubObjectList(subname)[:-1]
    )


def _global_shape(obj):
    import Part

    paths = set(obj.Parents) or {(obj, "")}
    if len(paths) > 1:
        raise ValueError(f"{obj.Label} appears more than once: export its container instead.")
    root, subname = paths.pop()
    return Part.getShape(root, subname)
```

```python
# freecad/MyAddon/points_format.py
"""Read and write the .mypts text format: one "x y z" per line, in mm."""

import math


class FormatError(ValueError):
    """The file is not valid .mypts data."""


def parse(text):
    points = []
    for number, line in enumerate(text.splitlines(), start=1):
        if not line.strip():
            continue
        try:
            x, y, z = map(float, line.split())
        except ValueError as error:
            raise FormatError(f"line {number}: expected three numbers") from error
        if not all(map(math.isfinite, (x, y, z))):
            raise FormatError(f"line {number}: coordinates must be finite")
        points.append((x, y, z))
    if not points:
        raise FormatError("the file contains no points")
    return points


def serialize(points):
    return "".join(f"{x!r} {y!r} {z!r}\n" for x, y, z in points)
```

The module's own `open` hides the builtin inside that module. Use `Path`
methods, or `builtins.open`, to read and write files there.

## 4. Who calls what

| Action | Call |
|---|---|
| File > Open, `Gui.loadFile(path)` | `open(filename)` |
| File > Import, drag and drop on the main window | `insert(filename, docname)` inside a transaction |
| File > Export | `export(objects, filename)` with the selected objects |
| `freecadcmd input.mypts` | `open(filename)` |
| `freecadcmd input.mypts --output=out.mypts` | `open(filename)`, then `export(App.ActiveDocument.Objects, filename)` |
| `App.loadFile(path, docname)` | `insert(filename, docname)`; `docname` is `""` when omitted |

- `docname` may name a document that does not exist (drag and drop with nothing
  open, or `App.loadFile(path)`). Create it, as above.
- `newDocument("a b")` makes a document *named* `a_b` with the label `a b`. Keep
  the returned object; do not look it up again by the name you asked for.
- On 1.1.x the export file name can arrive without an extension. 26.3 adds it.

## 5. Options dialogs

Add `importOptions` or `exportOptions` to the handler to ask the user for
settings. The GUI calls them first and passes on what they return:

```python
def importOptions(filename):
    """Called only by the GUI, before open() and insert()."""
    import FreeCADGui as Gui
    from PySide import QtWidgets

    scale, accepted = QtWidgets.QInputDialog.getDouble(
        Gui.getMainWindow(), "Import points", "Scale:", 1.0, 0.001, 1000.0, 3
    )
    if not accepted:
        raise App.Base.AbortIOException("Import cancelled")
    return {"scale": scale}


def open(filename, options=None): ...
def insert(filename, docname, options=None): ...
def export(objects, filename, options=None): ...
```

- Import options arrive as the keyword `options`; export options as the third
  positional argument. When the handler defines the matching function, its
  `open`, `insert`, or `export` must accept them.
- Always give `options` a default. The command line and `App.loadFile()` never call
  these functions, not even in a GUI session.
- Raising `App.Base.AbortIOException` cancels an **import** silently. In
  `exportOptions` it is shown to the user as an "Export failed" message.
- `AbortIOException` derives from `BaseException`: `except Exception` does not
  catch it.
- For settings that rarely change, use a preference page in the existing group
  instead of a dialog: `Gui.addPreferencePage(path, "Import-Export")`.

## 6. Import rules

- **Read and validate the whole file before touching the document.** An invalid
  file then leaves no new document and no partial objects.
- **Do not open a transaction in `insert`.** The GUI already did, and the user
  gets one undo step. A script that calls `App.loadFile()` opens its own around
  the call.
- **Abort the transaction if building fails**, as in `insert` above. FreeCAD does
  not: the half-built objects stay in the document, and on 26.3 the transaction
  stays open as well.
- Raise an exception with a useful message; FreeCAD prints it in the Report view.
  Do not return an error value and do not open a message box in the handler: it
  also runs in the console.
- Call `doc.recompute()` at the end.
- FreeCAD lengths are millimetres. Convert when reading and writing, and state
  the unit of the format if the file does not carry one.
- The file is untrusted input: check counts, ranges, and `nan`/`inf`, and follow
  `quality-checklist.md`, section 3, for XML, archives, and paths.
- For slow files use `Base.ProgressIndicator` (`preferences-and-widgets.md`).
- Set colors and other view properties only when `App.GuiUp` is true. At call
  time, unlike in `init.py`, the attribute exists.

## 7. Export rules

- `objects` contains document objects only. If the user picked a box inside a
  `Part`, you receive the box and its path is lost, so `obj.Shape` is in the
  coordinates of its container. Recover the path from `obj.Parents` as in
  `_global_shape`, and refuse objects that appear more than once through links.
  See `rotations-and-placements.md`, section 7.
- A container's shape already includes its children. The list can hold both,
  always so from the command line, which passes every object in the document;
  skip the children, as in `_has_ancestor_in`.
- That list also holds origins, sketches, VarSets, and the operands of booleans.
  Decide which types the format can represent. `Part.getShape(obj)` returns a
  null shape for objects without geometry.
- Build the complete output first, then write the file, so a conversion error
  does not destroy an existing file.
- Raise when there is nothing to export. The GUI shows the message; writing an
  empty file hides the problem.
- An exporter does not change the document.

## 8. Macros

A macro registers nothing. To load a file whose format already has a handler:

```python
doc.openTransaction("Import points")
try:
    App.loadFile(path, doc.Name)
    doc.commitTransaction()
except Exception:
    doc.abortTransaction()
    raise
```

For a format of its own, the macro asks for the path with
`QtWidgets.QFileDialog.getOpenFileName()`, parses the file, and then changes the
document in one transaction (`macros.md`, section 4). If users expect the format
in File > Import, build an addon.

## 9. Tests

Test the parser with plain Python, including bad input. This works because
neither `__init__.py` nor `points_format.py` imports FreeCAD:

```python
import pytest

from freecad.MyAddon import points_format


def test_round_trip():
    points = [(0.0, 0.0, 0.0), (10.0, 5.5, -1e-9)]
    assert points_format.parse(points_format.serialize(points)) == points


@pytest.mark.parametrize("text", ["", "1 2", "1 2 x", "nan 0 0"])
def test_rejects_bad_input(text):
    with pytest.raises(points_format.FormatError):
        points_format.parse(text)
```

Then test the registered handler from the command line, in a real installation:

```bash
freecadcmd input.mypts --output=output.mypts
```

**The exit status is 0 even when the import or export fails.** Check that the
output file exists and compare its contents. `--output` is not listed in
`--help`.

Also check by hand: Open, Import into a non-empty document followed by one undo,
an invalid file, export of an object inside a moved `Part`, and cancelling the
options dialog.

## 10. Checklist

- [ ] Registered once, in `init.py`; works in `freecadcmd`.
- [ ] Filter text is unique and uses the `Name (*.a *.b)` form.
- [ ] `open` and `insert` both exist; `insert` creates a missing document.
- [ ] Invalid files raise before the document changes; build errors roll back.
- [ ] One undo removes the import.
- [ ] Export uses global coordinates, handles containers once, and writes the file
      last.
- [ ] `options` has a default; no dialogs outside `importOptions`/`exportOptions`.
- [ ] Units are explicit.
- [ ] Parser has round-trip and bad-input tests that run without FreeCAD.
