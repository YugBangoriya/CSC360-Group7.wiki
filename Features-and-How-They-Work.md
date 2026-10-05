# Features and How They Work

← [Project Overview](Project-Overview) | [Technical Architecture](Technical-Architecture) →

---

## Tree Explorer

**What it does for you**
The Explorer is the left panel. It shows your entire tree — every folder and item you have created, nested the way you organised them. You can search it, expand and collapse folders, right-click to get options, and drag nodes to reorganise them. It is the main navigation control for the whole app.

**How it works technically**
The Explorer is built on JavaFX's `TreeView` control. Each visual row corresponds to a `TreeItem<TreeNode>` object. The data underneath (the actual `TreeNode` objects with their names, properties, and children) and the visual tree items are kept separate — the `TreeItem` hierarchy is rebuilt from the data model whenever the data changes or a search is active.

Custom `TreeCell`s render each row: they show an SVG icon (folder open, folder closed, or file — drawn as vector paths, not image files) alongside the node's name. Each cell also manages expand/collapse listeners so the folder icon switches between open and closed as the user clicks the disclosure arrow.

---

## Search and Filter

**What it does for you**
Type anything into the search bar and the tree narrows down instantly. Only nodes whose name or properties match your query stay visible — and their parent folders stay visible too, so you can always see where a match lives in the hierarchy. Click the ✕ button to clear the search and see everything again.

**How it works technically**
Search runs a recursive walk through the data tree using `buildFilteredTreeItem()`. A node is included in the result if its name contains the query, any of its property keys or values contain the query, or at least one of its children would be included (so the path to a match is always shown). The raw data tree is never touched — only the `TreeItem` hierarchy attached to the `TreeView` changes. All matched nodes auto-expand so nothing is hidden behind a collapsed folder.

---

## Property Editor

**What it does for you**
Click any node in the Explorer and the centre panel fills with that node's details: its name at the top and a table of key-value properties below. You can rename the node, add new properties, edit existing ones by double-clicking, and delete properties you no longer need. Every change applies as you type — you never lose work by clicking somewhere else.

**How it works technically**
The Property Editor is a `VBox` containing a name `TextField` and a `TableView<PropertyEntry>`. Each row in the table is a `PropertyEntry` — a small object that wraps a key and value as JavaFX `StringProperty` fields so the table can bind to them directly.

A `loading` boolean guards the name field's text listener. When the controller populates the panel (for example, after clicking a different node), `loading = true` so the programmatic field updates do not trigger a save. The moment the user types, `loading = false` and every keystroke calls `applyEditsToNode()` in the controller, pushing the change to the data immediately.

---

## JSON Preview

**What it does for you**
The right panel always shows the selected node — and everything nested inside it — as formatted JSON. This updates live as you edit. Three buttons sit above it: **Copy** puts the JSON on your clipboard with a brief "Copied! ✓" confirmation, **Export** saves it to a `.json` file you choose, and **Import** loads a `.json` file into the tree.

**How it works technically**
`JsonPreviewPanel` holds a read-only `TextArea` set to monospace green text (in dark mode). The controller calls `setJson()` whenever the selection or any edit changes, replacing the text area content with the output of `JsonFormatter.format(currentNode)`.

The Copy button uses a `PauseTransition` (not a background thread) to restore its label after two seconds — so the UI never blocks during the feedback animation. The Export and Import actions use JavaFX `FileChooser` dialogs.

---

## JSON Formatter and Parser (Hand-written, No Libraries)

**What it does for you**
Grove can save any part of your tree as a `.json` file and load it back perfectly. It also handles importing generic JSON files — even ones not created by Grove — and maps them intelligently into the tree structure.

**Why no library was used**
Using an external library like Gson or Jackson would have been one line of code. Writing the formatter and parser from scratch was a deliberate choice: the course had just covered recursive algorithms and the thinking behind them, and implementing a recursive descent parser is a direct application of that. The parser handles objects, arrays, strings (with all escape sequences), booleans, null, integers, and floats.

**How the formatter works technically**
`JsonFormatter.format(TreeNode)` walks the tree recursively and builds indented JSON line by line using a `StringBuilder`. Indentation is two spaces per level. A helper `escape()` method handles all six standard JSON escape sequences.

**How the parser works technically**
`JsonParser.parse(String)` is a recursive descent parser. It uses a single `int[] pos` cursor (a one-element array passed by reference) to track where it is in the input string. Every parse method — `parseObject`, `parseArray`, `parseString`, `parseNumber` — reads from `pos[0]` and advances it as it consumes characters. After parsing into a generic `Map<String,Object>`, `mapToTreeNode()` converts the result into a `TreeNode` tree. It recognises Grove's own export format and also handles arbitrary JSON gracefully.

---

## Drag and Drop

**What it does for you**
You can drag any node — folder or item — and drop it somewhere else in the tree. Drop it onto a folder to move inside, or onto the top or bottom edge of a row to place it just above or below. The app blocks drops that would break the tree: you cannot drop a folder into its own subtree (that would create a loop), drop onto itself, or drop into a non-folder.

**How it works technically**
Drag-and-drop is implemented using JavaFX's `Dragboard` API on each `TreeCell<TreeNode>`.

1. When a drag starts (`onDragDetected`), the dragged node's UUID goes into the `Dragboard`. A reference to the dragged `TreeItem` is stored separately — live Java object references cannot travel through the `Dragboard`.
2. As the user hovers (`onDragOver`), the cursor's Y position within the target cell determines the drop zone — top 25% is ABOVE, middle 50% is INTO (folders only), bottom 25% is BELOW. A CSS class is applied to show the visual drop indicator.
3. On release (`onDragDropped`), the controller is called with the dragged node, target node, and position.
4. After the drop (`onDragDone`), the indicator CSS is removed.

Cycle prevention uses `containsInSubtree()` — a recursive walk that checks whether the dragged node already contains the target before allowing the drop.

---

## Light and Dark Theme

**What it does for you**
Toggle between light and dark with the button in the top-right corner or `Ctrl+T`. Grove remembers your choice and applies it next time you open the app — you never have to set it again.

**How it works technically**
`ThemeManager` stores the current theme in `java.util.prefs.Preferences` — the platform's native preference store (Windows Registry, macOS `~/Library/Preferences`, Linux `~/.java/.userPrefs`). On startup, it reads back the saved value, defaulting to dark if nothing has been saved yet.

Both CSS files — `dark-theme.css` and `light-theme.css` — define exactly the same set of class names. Every colour in the app is referenced through those class names. Switching theme is literally one operation: clear the current stylesheet from the `Scene` and add the new one. JavaFX applies it on the next render pulse with no restart and no flicker. The SVG icon fills change colour automatically because they read their colour from the CSS class, not from hard-coded values in Java.

---

## Auto-Save and Persistence

**What it does for you**
Every change — adding a node, renaming it, reordering, editing a property — is saved to disk automatically. A manual **Save to Disk** button is also available in the Property Editor for an explicit write. When you close and reopen Grove, everything is exactly where you left it, with zero risk of losing work.

**How it works technically**
`PersistenceUtil` serialises the entire `TreeNode` tree to a file called `tree_data.ser` in your home directory using Java's `ObjectOutputStream`. `TreeNode` implements `Serializable` with a fixed `serialVersionUID = 1L`.

`save()` is called after every mutation and returns a boolean — so if the write fails, the status bar can show an error. `load()` reads the file on startup and falls back to a built-in default tree (the Acme Tech Ltd sample) if the file does not exist or cannot be read.

> The `.ser` file is not human-readable. If `TreeNode`'s fields change between versions, the old file may not load correctly. Deleting `~/tree_data.ser` resets the app to the sample tree. A future version could switch to JSON persistence — the parser and formatter are already there.

---

## Status Bar

**What it does for you**
The thin bar at the very bottom of the Grove window updates itself after every change. On the left it shows a live count of every node in the tree broken down by type. On the right it confirms the last save with a timestamp, so you always know your data is safe without having to do anything.

A typical status bar reads:
```
Total Nodes: 29  |  Folders: 12  |  Items: 17          Auto-saved ✓  09:42:31
```

**How it works technically**
`MainController` builds the status bar as an `HBox` with two labels: `statsLabel` on the left and `saveStatusLabel` on the right, separated by a spacer set to `Priority.ALWAYS` so they sit at opposite ends. The bar sits in `mainContainer.setBottom()`, below the `SplitPane` that holds the three panels.

`updateStats()` is called after every mutation. It counts the tree recursively using `countNodes()` and `countFolders()`, then formats the result into `statsLabel`:

```java
statsLabel.setText(String.format(
    "Total Nodes: %d  |  Folders: %d  |  Items: %d",
    totalNodes, totalFolders, totalItems
));
```

`updateSaveStatus()` is called by `autoSave()` and `saveToDisk()` after a successful write. It prepends a timestamp using `DateTimeFormatter` and sets `saveStatusLabel` to `"Auto-saved ✓  HH:mm:ss"`. If the save fails, `saveStatusLabel` shows `"Save failed!"` in red instead.

---

## Startup Splash Screen

**What it does for you**
When you launch Grove, a brief splash screen appears before the main window. It shows the app name, course and team information, a small tree diagram, and a progress bar. After about three seconds it fades out and the main editor appears.

**How it works technically**
`SplashScreen` creates a separate, decoration-free `Stage` using `StageStyle.TRANSPARENT` with a `DropShadow` effect to give it a floating card look. The entry animation combines a `FadeTransition` (opacity 0 → 1) and a `ScaleTransition` (scale 0.92 → 1.0) running simultaneously in a `ParallelTransition`. The progress bar fills using a `Timeline` with `KeyValue` and `EASE_BOTH` interpolation — so it accelerates in the middle and decelerates at both ends. The loading text cycles through four messages using a second `Timeline` with timed `KeyFrame`s. The exit is a `FadeTransition` in reverse, and `onComplete` fires after it finishes, showing the main window.

The tree diagram inside the splash is drawn using JavaFX `Rectangle` and `Line` nodes — the same geometric primitives covered in Sessions 1–3 of the course.

---

← [Project Overview](Project-Overview) | [Technical Architecture](Technical-Architecture) →
