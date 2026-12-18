# ui

Widgets for Quirk's [`window`](https://github.com/AlexVachon/quirk-window)
package: labels, buttons, checkboxes, text fields and areas, sliders,
lists and dropdowns, laid out in rows, columns and scroll views, with
mouse, keyboard, Tab focus, the clipboard and tooltips handled for you.

```quirk
use ui

app := ui.App("Greeter", 360, 220)
name := ui.TextInput(placeholder="Your name")
greeting := ui.Label("")
app.root = ui.Column([
    ui.Label("What's your name?"),
    ui.Row([name, ui.Button("Greet", on_click=fn() { greeting.text = "Hello, " + name.text + "!" })]),
    greeting,
], padding=16)
app.run()
```

## Widgets

| | |
|---|---|
| `ui.Label(text, color=, align=)` | Text (`"\n"` for more lines) |
| `ui.Button(text, on_click=)` | Click, or Enter / Space when focused |
| `ui.Checkbox(text, checked=, on_change=)` | `on_change(checked)` |
| `ui.RadioGroup(options, selected=, on_change=)` | One of several; click or arrows; `on_change(index, item)` |
| `ui.TextInput(text=, placeholder=, on_change=, on_submit=, columns=)` | One-line field; Enter submits |
| `ui.TextArea(text=, rows=, columns=, on_change=, wrap=)` | Multi-line text; scrolls; Enter starts a line; `wrap=true` breaks long lines at spaces |
| `ui.Slider(min=, max=, value=, on_change=, step=)` | Drag or arrow keys |
| `ui.ProgressBar(value=, max=, show_text=)` | A filled bar; set `value` as work progresses |
| `ui.ListView(items, on_select=, rows=)` | Click / arrows / wheel; `on_select(index, item)` |
| `ui.Dropdown(options, selected=, on_change=)` | Pick one from a list that opens below; `on_change(index, item)` |
| `ui.TreeView(roots, on_select=, rows=)` | `ui.TreeNode(text, children, expanded=, data=)`s; click the arrow / double-click / Left / Right to expand and collapse |
| `ui.Table(columns, rows, on_select=, visible_rows=, editable=, on_edit=)` | Rows of values under headers; click a header to sort (again: reverse); `on_select(index, row)`; with `editable=true`, double-click / Enter / F2 edits a cell, `on_edit(index, column, value)` |
| `ui.DatePicker(year, month, day, on_change=)` | A date field with a month calendar; `text()` is "YYYY-MM-DD"; `ui.days_in_month`, `ui.weekday` |
| `ui.ColorPicker(color=, on_change=)` | Saturation / brightness square, hue strip, swatch with its hex code; `ui.hsv_to_color`, `ui.color_to_hsv` |
| `ui.ListItem(text, icon=, data=)` | An entry with an image icon, for a ListView or a Table cell; `.str()` is its text |
| `ui.Canvas(on_draw=, on_event=, width=, height=)` | Draw it yourself: `on_draw(win, x, y, w, h)` each frame (clipped), `on_event(e)` for its mouse / key events |
| `ui.ListView(..., reorderable=, on_reorder=)` | With `reorderable=true` rows move by dragging; `on_reorder(from, to)` |

## Menus

```quirk
file := ui.Menu([
    ui.MenuItem("Open", on_click=open_file, shortcut="Ctrl+O"),
    ui.MenuItem("-"),                                   // a separator
    ui.MenuItem("Quit", on_click=fn() { app.close() }),
])
app.root = ui.Column([ui.MenuBar(["File"], [file]), content])
app.on_key = fn(e) { if e.ctrl and e.key == "o" { open_file() } }
```

Click a title (or move over another while one is open); Up / Down /
Enter / Escape, Left / Right between menus. A `shortcut` ("Ctrl+S",
"Ctrl+Shift+N", "F5", "Delete"; Ctrl is also Cmd) runs its item from
anywhere in the window — menu bar items always, a right-click menu's
while its widget has the focus. `app.on_key` sees every key first.
`app.on_focus = fn(focused) { ... }` is told when the window gains or
loses the keyboard focus (the user came back to it: something to refresh).
`MenuItem(..., bound=false)` only shows its shortcut (the focused widget
handles that key itself — Ctrl+Z in an editor, not the menu).
`MenuItem(..., detail="For complex work", checked=true)`: a second,
dimmer line under its text, and a ✓ before it (a pick of what's in
force: a model, a mode). `menu.min_width`: at least that wide (a menu
opened under a button with `menu.open_under(x, y, w, h)`: as wide as it, above it when there's no room below). `menu.on_dismiss`: told when it closes without a pick.
A right-click on a `TreeView` / `ListView` row selects it (without
`on_select`) before its widget's `context_menu` opens; `tree.node_at(x, y)`.
`MenuBar(titles, menus, flat=true)` draws no bar of its own (for
`app.title_bar.content`): a title is lit when hovered or open. `app.title_bar.trailing` is a widget on the bar's right, just before the window's buttons (an Update button). Any widget can have a right-click menu:
`widget.context_menu = ui.Menu([...])`; `menu.open_at(x, y)` opens one
from code. With no menu, a widget whose `wants_right_click(px, py)` says
so gets the right-click itself, and its release (a terminal whose program
has the mouse).

## Fonts and animation

```quirk
app.theme.font = window.load_font("/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf", 15)
```

Every widget then lays out and draws in that font (proportional text,
any character it has — text fields place the cursor by real widths).
Without one, the built-in 8x16 font is used.

Text fields work with input methods (Chinese, Japanese, Korean, dead
keys): the text being composed shows at the cursor, underlined, and the
input method's candidate list opens next to it. Characters the theme's
font doesn't have come from the system's fonts (window 1.6) — or add one:
`app.theme.font.add_fallback(path)`.

Right-to-left text (Hebrew, Arabic, mixed with Latin) is drawn in
reading order with Arabic letters joined; text fields and areas put
right-to-left lines against the right edge, and the cursor, clicks,
selection and the arrow keys follow the visual order (needs a TrueType
font).
On a Retina / 150-200% screen everything is drawn at full resolution at
the same size (window 1.4).

```quirk
app.animate(250, fn(t) { box.width = ui.lerp(40, 300, t) }, ease="out", on_done=fn() { print("done") })
```

`on_step(t)` gets the eased progress each frame (the last call is 1.0);
`ease` is "linear", "in", "out", "in_out" or "back". `animate` returns an
`Animation` with `cancel()`; `app.animating()` says whether one runs.

## Window layout

```quirk
app.root = ui.Column([
    ui.MenuBar(["File"], [file_menu]),
    ui.Toolbar([ui.ToolButton("Save", icon="icons/save.png", on_click=save, tooltip="Save"),
                ui.ToolButton("-"),
                ui.ToolButton("Run", on_click=run)]),
    ui.SplitView(file_list, editor, ratio=30),     // drag the divider
    ui.StatusBar(["Ready", "Ln 1, Col 1"]),
], spacing=0)
```

`ui.SplitView(a, b, vertical=false, ratio=50, min_size=40)`;
`status.set(1, "Ln 7, Col 3")`. A ToolButton's icon is any image file
(PNG, JPEG, BMP, GIF, TGA); a missing one draws as an empty box.

## Dialogs and drag and drop

```quirk
ui.FileDialog(mode="open", dir=".", filter="*.qk", on_pick=fn(path) { load(path) }).show()
```

`mode` is `"open"`, `"save"` (with a name field) or `"folder"`. While open
it takes all input: double-click / Enter opens a folder or picks a file,
Backspace goes up, Escape cancels (`on_cancel`).

A command palette / quick open — a search field over a list at the top of
the window, under the title bar:

```quirk
pal := ui.Palette(on_query=fn(q) { return rows_for(q) }, on_pick=fn(it) { run(it) },
                  placeholder="Type a command")
pal.show()                    // or pal.show(">") with text typed
```

`on_query(text)` gives the rows for what's typed, each time it changes:
`ui.PaletteItem(label, detail="", hint="", data=null, marks=[], detail_marks=[])`
(a muted detail after the label, a hint such as a shortcut on the right,
`marks` the character indices drawn bold in the accent colour — what a
fuzzy matcher found), or any value with `.str()`. Up / Down (wrapping), Page
Up / Down, Ctrl+Home / End move; Enter or a click picks (`on_pick(item)`);
Escape or a click outside closes (`on_cancel`).

Any widget can be dragged onto another: `card.on_drag = fn() => card_id`
makes it draggable (return `null` to refuse), `bin.on_drop = fn(data) {
... }` accepts drops. A label follows the mouse and the target under it is
outlined; `app.dragging()` says whether a drag is on.

Text fields and areas: Shift + arrows / Home / End or a mouse drag
select; double-click selects a word, triple-click a line; Ctrl+A / C /
X / V select all, copy, cut and paste through the system clipboard
(Cmd on macOS); Ctrl+Z / Ctrl+Y (or Ctrl+Shift+Z) undo and redo —
typing a word is one step; Ctrl + Left / Right / Backspace / Delete work
by word.
From code: `field.selected_text()`, `field.select(start, end)`,
`field.select_all()`, `field.copy()`, `cut()`, `paste()`.

Tooltips: set `widget.tooltip = "Hint"`, or inline:
`ui.tooltip(ui.Button("Save", on_click=save), "Write the file")`.
`app.tooltip_delay` (ms, default 500) is how long the mouse rests first.
A widget whose parts say different things overrides
`tooltip_at(px, py) -> String` ("" for none there) — a code editor's error
under the mouse; a new text waits the delay again.
A text that comes later (a language server's answer): `app.refresh_tip()`
asks the widget under the mouse again; it shows once the mouse has rested
the delay since it last moved (not after a click or a key).

The mouse pointer follows the widget under it: text fields show the I-beam,
a split view's bar the resize arrows (while dragged too), the rest the
arrow. A widget of your own overrides `pointer_at(px, py) -> String`
("hand", "text", "resize_ew"... — see `window.Window.set_pointer`; "" leaves
it to the widget around it).

## Layout

`ui.Column(children, padding=, spacing=)` stacks top to bottom,
`ui.Row(...)` side by side, `ui.Panel(...)` is a Column on a raised
surface, `ui.Spacer()` takes free space. `ui.ScrollView(content,
height=200)` shows `content` in an area that scrolls (wheel, scroll bar,
or Tab to a widget out of view) when the content is taller.
`ui.Tabs(["General", "Advanced"], [page1, page2])` shows one page under a
row of tabs (click, Left / Right, or Ctrl+Tab); `tabs.add(title, page)`; `tabs.description = fn(i)` dimmer text after a tab's title, `tabs.tab_tip = fn(i)` a tab's tooltip. Any widget with `expand = true`
gets a share of its container's free space; `visible = false` hides it,
`enabled = false` dims it.

A Row's or Column's children can line up across it — `align="stretch"`
(the default), `"start"`, `"center"`, `"end"` — and, when none expands,
along it — `justify="start"` (the default), `"center"`, `"end"`,
`"between"`:

```quirk
header := ui.Row([title, ui.Button("Close")], justify="between", align="center")
```

| | |
|---|---|
| `ui.Align(child, h=, v=, margin=)` | `child` at its own size in the box it gets: `h` / `v` "start", "center", "end", "stretch"; `ui.Center(child)` both centred |
| `ui.Pad(child, all=, x=, y=, top=, right=, bottom=, left=)` | room on each side (the most specific wins) |
| `ui.Sized(child, width=, height=, min_width=, max_width=, min_height=, max_height=, h=, v=)` | a fixed size, or limits; `h` / `v` place it when there's more room: `ui.Sized(text, max_width=600, h="center")` |
| `ui.Stack([base, overlay, ...])` | each over the whole box, the last on top (drawn over, clicked first): `ui.Stack([page, ui.Align(toasts, h="end", v="end", margin=10)])` |
| `ui.Wrap(children, spacing=, line_spacing=, align=)` | side by side, onto a new line when one is full (tags, chips); its height follows its width |

The wrappers (Align, Pad, Sized) expand when their child does, take no
room while it's hidden, and are only their child's box for the mouse —
what's under one in a Stack still gets the clicks around it.

## App

`ui.App(title, width, height, theme=, resizable=, headless=)` opens the
window; `title_bar=true` draws ui's own title bar. Window options:
`min_width=`, `min_height=`, `max_width=`, `max_height=` (how far it can be
resized), `maximized=`, `fullscreen=`, `always_on_top=`, `icon=` (an image
file), `fade=` (ms: invisible until the first frame is drawn — no blank
window while the app builds — then faded in, and faded out as it closes;
`app.fade` changes it, 0 turns it off; where the system can't make a
window see-through it just shows). Later, `app.win` is the `window.Window`: `set_size`, `move`,
`center`, `set_fullscreen`, `set_always_on_top`... `app.when_closing(fn)`
runs just before the window closes (its size and place readable: open
there next time), `app.when_closed(fn)` after (free what you loaded). Set `root`, then `run(fps=60)`. `app.on_frame = fn() { ... }`
runs every frame; `app.step()` runs one frame and `app.dispatch(event)`
routes one event — for your own loop or headless tests. Themes:
`ui.dark()` (default), `ui.light()`, or your own `ui.Theme`.

Your own widgets: subclass `ui.Widget` and override `measure`, `draw`,
`handle` (and `children` for containers); they can take styles too (see Styles).

## Styles

A `ui.Style` says how a widget looks: `background`, `color` (its text),
`accent` (what's lit on it: a checkbox's tick, a slider's fill, a
progress bar, a focused field's border), `border`, `border_color`,
`radius`, `padding`, `font_size`, `weight` — its colours while it's
`hover`ed, `pressed`, `focused`, `selected` or `disabled` (each one a
Style), and `parts`: the Styles of its pieces (a list's rows, a table's
header). Every field is unset by default: unset, it's the widget's own
look, as before.

```quirk
save := ui.Button("Save", style=ui.Style(background=green, radius=6, padding=8,
                                         hover=ui.Style(background=light_green),
                                         pressed=ui.Style(background=dark_green)))
```

For every widget of a kind, set it on the theme; a class picks some of them:

```quirk
app.theme.set_style("button", ui.Style(radius=6))
app.theme.set_style("button.danger", ui.Style(background=red, hover=ui.Style(background=dark_red)))
delete := ui.Button("Delete", class_name="danger")
ui.styled(ui.Label("NEW"), class_name="badge")      // inline, for any widget
```

Parts: on the theme as `"kind.part"` (a class's: `"kind.class.part"`),
or in a widget's own style:

```quirk
app.theme.set_style("list_view.row", ui.Style(hover=ui.Style(background=grey), selected=ui.Style(background=blue)))
app.theme.set_style("tree_view.sidebar.row", ui.Style(selected=ui.Style(background=green)))   // class "sidebar"
table.style = ui.Style(parts={"header": ui.Style(background=dark)})
```

| Kind | Its parts |
|---|---|
| `label`, `button`, `checkbox`, `radio`, `slider`, `progress`, `tool_button` | — |
| `text_input` | `placeholder` |
| `text_area`, `scroll_view` | `scrollbar` |
| `list_view` | `row`, `scrollbar`, `drop` |
| `table` | `header`, `row`, `alt_row`, `cell`, `scrollbar` |
| `tree_view` | `row`, `guide`, `detail`, `action`, `highlight`, `scrollbar` |
| `tabs` | `tab`, `close` |
| `menu` | `item`, `shortcut`, `separator`, `shadow` |
| `menu_bar` | `title` |
| `dropdown` | `arrow`, `list`, `row`, `shadow`, `scrollbar` |
| `date_picker` | `icon`, `calendar`, `weekday`, `day`, `shadow` |
| `palette` | `row`, `detail`, `match`, `separator`, `shadow`, `scrollbar` (its field: `text_input.palette`) |
| `split_view` | `divider` |
| `toolbar`, `color_picker` | — / `marker` |
| `status_bar` | `lead` |
| `column`, `row`, `panel` | — (`background`, `border`, `radius`) |
| `file_dialog` | `path`, `shadow` |
| `title_bar` | — (and the kinds `title_bar.button`, `title_bar.close`) |
| `tooltip` | — (the theme's only) |

Each widget's doc says what its fields colour there. A widget's look is
merged from, each over the one before: the theme's kind, its classes
(`class_name`, spaces between more), its own fields (`color=`,
`radius=`... — 0 there is unset), its `style`. A state's colours replace
the widget's while it's in it; unset, the widget's own shade (a hovered
button a little lighter). Your own widgets: `st := ui.style_for(self,
"my_widget", t)`, `st.state(self.enabled, self.hovered, self.pressed,
self.focused)` for the colours of the state it's in, and
`ui.part_for(self, "my_widget", "row", t, st)` for a part's.

### Theme files

A theme — its colours and styles — can live in a JSON file:
`app.theme = ui.load_theme("ocean.json")`; `ui.save_theme(theme, path)`
writes one (`theme_to_json` / `theme_from_json` for the text).

```json
{
  "name": "Ocean",
  "base": "light",
  "colors": {"background": "#d0e8f0", "surface": "#e4f2f7", "accent": "#006688"},
  "styles": {
    "button": {"radius": 6, "hover": {"background": "#0088aa"}},
    "button.secondary": {"background": "#88ccdd"},
    "list_view.row": {"selected": {"background": "#b0d8e4"}}
  },
  "editor": {"background": "#eef7fa", "keyword": "#7a3e9d", "selection": "#b0d8e4"}
}
```

`base` ("dark", the default, or "light") gives what isn't set, and is kept
as `theme.base` (an app's other colours can follow it). `colors` are the
Theme's (`ui.THEME_COLOURS`); `styles` are by name as `set_style` takes them,
with a Style's fields, its states and `parts`. A misspelled field or a bad
colour is a `ui.ThemeError` saying where (`ocean.json:
styles.button.hover.backgrond: not a style's field`), not ignored.
`editor` is a code editor's colours by name (`theme.editor`: name →
colour) — its token kinds and its own (background, selection, cursor...);
the names are the editor's to know, so here only their colours are checked.

### When something throws

An exception from a handler (a button's `on_click`, a key, a menu item), a
timer, an animation, `on_frame`, the layout or the drawing ends the program
— unless the app has `on_error`: then it's given there and the app goes on.

```quirk
app.on_error = fn(e, what) { show_error(String(what) + ": " + e.message) }
```

`what` says what was running: `"a mouse_up"`, `"a key_down"`, `"a timer"`,
`"an animation"` (it stops), `"on_frame"`, `"drawing"` (the frame is still
shown). The same exception again within 3 seconds isn't given again (a draw
that throws every frame). Leave it unset in tests: they fail on it.

### Slow frames

Run an app with `QUIRK_UI_FRAMES=1` and each slow frame prints what took
its time (ms): the events handled (how many), timers and animations,
layout, draw and present — `ui frame 41 ms: events 2 (1) · timers 0 ·
layout 1 · draw 30 · present 8`. `QUIRK_UI_FRAMES=<file>` adds the lines to
that file instead (a Windows app has no console). The first line says what
draws the window — `ui frames: renderer direct3d11 · scale 1.5 · 2880x1700
pixels`; a renderer marked `(software)` (or `software`) means no GPU driver
was found and everything is drawn by the processor. Slow: the frame's work
(all but present, which waits for the screen's refresh) 8 ms or more, or
the whole frame 33 ms or more.

### The widget inspector

Which style names a widget answers to, and what it was drawn with:
`app.inspect()` opens the inspector (`app.inspect(false)` closes it), and
any app run with `QUIRK_UI_INSPECT=1` opens and closes it with F12. The
widget under the mouse is outlined and a card says:

- its type (your own widget's struct's name too) and its name;
- the theme styles that name it — `button`, `button.secondary` — with
  "(set)" by the ones the theme has: the keys to put in a theme file's
  `styles`;
- the style it was last drawn with: its colours (with a sample), sizes,
  states' colours and parts;
- its box, its least size, its state, and what it's inside.

A click pins a widget (a right-click follows the mouse again); Up / Down /
Left / Right go to its parent, its first child, its siblings; Ctrl+C
copies the card as text; Escape closes it. The widgets don't get the mouse
while it's open. `ui.inspect_rows(w, root, theme)` and `ui.inspect_text`
give the card for a widget without opening it.

## Accessibility

`app.accessibility()` is the window as assistive technology (a screen
reader) sees it: a tree of `ui.AccessNode`s — `role` ("button",
"checkbox", "textbox", "slider", "list" / "listitem", "tab", "menu" /
"menuitem", "table" / "row" / "cell", "treeitem"...), `name`, `value`,
`states` ("focused", "checked", "selected", "expanded", "disabled"...)
and the box of every visible widget and item. Names come from what a
widget shows, a Label just before it, a placeholder or tooltip — set
`w.accessible_name` (and `accessible_description`) where that isn't
enough, e.g. icon-only buttons.

```quirk
print(app.accessibility().dump())
app.on_access = fn(e) { print(e.kind + ": " + e.node.describe()) }   // "focus" / "value" / "announce"
app.announce("Saved")
```

On Windows the tree reaches screen readers (NVDA, Narrator, JAWS)
through UI Automation: they read names, values and states, follow focus,
and can press buttons, toggle checkboxes, set fields and sliders, and
select list / tab / tree items. Experimental for now — set
`QUIRK_ACCESSIBILITY=1` to turn it on. macOS and Linux are next.

## Requirements

- The Quirk compiler 7.33.0+ and `window` 1.3.0+ (clipping, the clipboard, fonts).
- SDL2 for `window` (`sudo apt install libsdl2-2.0-0` / `brew install sdl2`).

Bundled with the compiler at `<QUIRK_HOME>/packages/ui/`, so `use ui`
works out of the box; this repo is its canonical home:

```bash
quirk install ui            # latest tag from this repo
quirk install ui@1.0.0      # pinned
```

## License

MIT (see [`LICENSE`](LICENSE)).
