# Code Walkthrough

← [Setup and Run Guide](Setup-and-Run-Guide) | [Concepts from Class](Concepts-from-Class) →

---

## Five Patterns Worth Understanding First

These five code blocks are the most important patterns in the project. Everything else in the codebase is either a variation of one of these or a straightforward JavaFX component.

---

### 1. Recursive-Descent JSON Parser — The Cursor Pattern

**What it does:** Reads a JSON string character by character and builds a `TreeNode` tree from it. No library used.

**Why it matters:** A recursive descent parser is one of the clearest examples of how recursive algorithm thinking translates into real code. The parser defines one method per grammar rule, and each method can call the others when it encounters a nested structure — objects inside objects, arrays inside objects, and so on. This is the same principle behind every interpreter, compiler, and data-format reader.

The trick is the `int[] pos` cursor — a one-element array passed by reference. Every parse method advances `pos[0]` as it reads characters, so the position carries through the entire call chain without needing a shared mutable field.

```java
// Entry point — the one method callers use
public static TreeNode parse(String json) throws IllegalArgumentException {
    String trimmed = json.trim();
    if (!trimmed.startsWith("{"))
        throw new IllegalArgumentException("JSON must start with '{'.");
    Map<String, Object> map = parseObject(trimmed, new int[]{0});
    return mapToTreeNode("Root", map);
}

// String parsing — handles all escape sequences
private static String parseString(String s, int[] pos) {
    consume(s, pos, '"');
    StringBuilder sb = new StringBuilder();
    while (pos[0] < s.length()) {
        char c = s.charAt(pos[0]++);
        if (c == '"') return sb.toString();          // end of string
        if (c == '\\' && pos[0] < s.length()) {
            char next = s.charAt(pos[0]++);
            switch (next) {
                case 'n' -> sb.append('\n');
                case 't' -> sb.append('\t');
                case 'u' -> { /* 4-hex Unicode escape */ }
            }
        } else sb.append(c);
    }
    return sb.toString();
}
```

---

### 2. Drop Zone From Y Coordinate

**What it does:** Decides whether a dragged node should land above, inside, or below a target cell — based purely on where the mouse cursor is within that cell's height.

**Why it matters:** This is the entire "intelligence" of the drag-and-drop system. The visual feedback the user sees (the top/middle/bottom highlight) comes directly from this calculation. Items split 50/50; folders split into three zones because you need a way to drop inside a folder without always ending up above or below it.

```java
private DropPosition positionFor(TreeCell<TreeNode> cell, DragEvent event) {
    double h = cell.getHeight();
    double y = event.getY();
    boolean isFolder = cell.getTreeItem().getValue().isFolder();
    boolean isRoot   = cell.getTreeItem().getParent() == null;

    if (isRoot)     return DropPosition.INTO;              // can't go above/below root
    if (!isFolder)  return y < h / 2 ? DropPosition.ABOVE : DropPosition.BELOW;
    if (y < h * 0.25) return DropPosition.ABOVE;
    if (y > h * 0.75) return DropPosition.BELOW;
    return DropPosition.INTO;                              // middle 50% → drop inside folder
}
```

---

### 3. Cycle-Safe Drop Validation

**What it does:** Prevents the drop if it would break the tree — specifically if the dragged node is an ancestor of the target (which would create a loop).

**Why it matters:** A tree where node A contains node B contains node A is not a tree anymore — it is a cycle, and it would cause infinite recursion in any code that walks the tree. The validation runs before every drop and rejects the operation silently if it would create that situation.

```java
static boolean isValidDrop(TreeItem<TreeNode> dragged,
                            TreeItem<TreeNode> target,
                            DropPosition pos) {
    if (dragged.getParent() == null || dragged == target) return false;
    if (pos == DropPosition.INTO && !target.getValue().isFolder()) return false;
    if (dragged.getValue().containsInSubtree(target.getValue())) return false;
    return true;
}

// In TreeNode.java — recursive membership check
public boolean containsInSubtree(TreeNode other) {
    if (other == this) return true;
    for (TreeNode child : getChildren())
        if (child.containsInSubtree(other)) return true;
    return false;
}
```

---

### 4. Status Label Fade

**What it does:** Shows a green "Saved" or red error message after an action, then smoothly fades it out so it does not clutter the panel permanently.

**Why it matters:** This is one of three places Grove uses animation. It is a direct application of `FadeTransition` — the same class covered during the splash screen and the copy button. Linear interpolation of opacity is one of the simplest animation primitives, but it makes the UI feel more polished than a label that either stays visible or vanishes abruptly.

```java
public void setStatus(String message, boolean error) {
    statusLabel.setText(message);
    statusLabel.getStyleClass().removeAll("saved-label", "error-label");
    statusLabel.getStyleClass().add(error ? "error-label" : "saved-label");
    statusLabel.setOpacity(1.0);

    // FadeTransition: opacity 1.0 → 0.0 over 2.5s, after a 0.6s hold
    FadeTransition fade = new FadeTransition(Duration.seconds(2.5), statusLabel);
    fade.setFromValue(1.0);
    fade.setToValue(0.0);
    fade.setDelay(Duration.seconds(0.6));
    fade.play();
}
```

---

### 5. SVG Icons — No Image Files

**What it does:** Draws the folder and file icons in the tree using vector paths defined in Java code, not imported image files.

**Why it matters:** These icons are `SVGPath` nodes — the same class used in browser SVG rendering. The path data uses standard SVG commands: `M` (move to), `L` (line to), `Q` (quadratic Bézier), and `Z` (close). The fill colour is not in the Java code at all — it reads from `.icon-folder { -fx-fill: ... }` in whichever CSS theme is active. Swapping themes changes the icon colour automatically, with no Java change needed.

```java
private static Node createIcon(boolean folder, boolean open) {
    SVGPath path = new SVGPath();
    if (folder) {
        // Folder: tab on top-left + rectangular body with rounded corners
        path.setContent(
            "M0 2 Q0 0 2 0 L5.5 0 L7 2 L12 2 Q14 2 14 4 L14 10 Q14 12 12 12 L2 12 Q0 12 0 10 Z"
        );
        path.getStyleClass().add(open ? "icon-folder-open" : "icon-folder");
    } else {
        // File: rectangle with folded top-right corner
        path.setContent(
            "M1 0 L8 0 L12 4 L12 12 Q12 13 11 13 L1 13 Q0 13 0 12 L0 1 Q0 0 1 0 Z"
        );
        path.getStyleClass().add("icon-file");
    }
    return path;
}
```

---

## File-by-File Reference

<details>
<summary><strong>Main.java</strong> — The Launcher</summary>

**What it does:** Starts the app. That is all.

```java
public class Main {
    public static void main(String[] args) {
        App.main(args);
    }
}
```

**Why it exists:** When an IDE runs a class directly (without Maven), it skips the `--module-path` and `--add-modules` flags that JavaFX requires. `App` extends `Application` — a JavaFX class — so running it directly throws a "JavaFX runtime components are missing" error in some IDEs. A plain non-JavaFX `Main` that delegates to `App` sidesteps this. Always run via `mvn javafx:run` regardless.

</details>

<details>
<summary><strong>App.java</strong> — Window Setup</summary>

**What it does:** Creates the main window, adds the top header bar (app title + theme toggle button), wires `Ctrl+T` as a keyboard shortcut, and shows the `Stage`. The splash screen runs first — `start()` now just shows `SplashScreen` and passes a callback that builds the window once the splash finishes.

**Key structure:**
- `start(Stage)` → `new SplashScreen(() -> launchApp(stage)).show()`
- `launchApp(Stage)` → builds the `BorderPane`, creates `Scene`, applies theme, shows window

The only reason `launchApp` is extracted as a separate method is so the splash callback stays a single readable line.

</details>

<details>
<summary><strong>SplashScreen.java</strong> — Startup Animation</summary>

**What it does:** Shows a 480×300 dark navy floating card with the Grove name, tagline, course attribution, a tree diagram, and a filling progress bar. Fades in on open, fades out when the timer ends, then fires the callback to show the main window.

**Animations used:**
- Entry: `FadeTransition` + `ScaleTransition` (0.92→1.0) in a `ParallelTransition`
- Progress: `Timeline` with `KeyValue(progressProperty, EASE_BOTH)`
- Text cycle: second `Timeline` with timed `KeyFrame`s
- Exit: `FadeTransition` in reverse, `onComplete` fires in `setOnFinished`

**Tree diagram:** drawn with `Rectangle` and `Line` nodes (geometric primitives from Sessions 1–3), not an image file.

**Why `StageStyle.TRANSPARENT`:** removes the window chrome (title bar, border) so the card's rounded CSS corners and drop shadow show cleanly on any desktop background.

</details>

<details>
<summary><strong>TreeNode.java</strong> — The Data</summary>

**What it does:** Holds everything about one node: its unique ID, name, whether it is a folder, its list of children, and its map of properties.

| Field | Type | What it holds |
|:------|:-----|:--------------|
| `id` | `String` (UUID) | Unique identity — used as the drag-and-drop payload |
| `name` | `String` | What the user sees in the tree |
| `isFolder` | `boolean` | Folders can have children; items cannot |
| `children` | `List<TreeNode>` | Ordered child list |
| `properties` | `LinkedHashMap<String,String>` | Key-value pairs, insertion-ordered |

Both `children` and `properties` have null guards in their getters — so if a file was saved with an older version of `TreeNode` that lacked a field, loading it does not throw a `NullPointerException`.

</details>

<details>
<summary><strong>PropertyEntry.java</strong> — One Table Row</summary>

**What it does:** Wraps one key-value pair as JavaFX `StringProperty` fields. `TableView` binds to `keyProperty()` and `valueProperty()` directly — when the user edits a cell and presses Enter, the `onEditCommit` handler calls `setKey()` or `setValue()`, and the change propagates through the binding automatically.

</details>

<details>
<summary><strong>ExplorerPanel.java</strong> — Left Panel</summary>

**What it does:** The entire left panel — search bar, toolbar buttons, the `TreeView`, right-click context menu, and drag-and-drop. It never touches the data. Every user action fires a callback that `MainController` handles.

**Callbacks exposed:**
- `setOnAdd(Consumer<Boolean>)` — true = folder, false = item
- `setOnRename(Runnable)`
- `setOnDelete(Runnable)`
- `setOnDuplicate(Runnable)`
- `setOnMove(MoveHandler)` — `void move(TreeNode, TreeNode, DropPosition)`

**Cell listener management:** Each `TreeCell` adds an expand/collapse listener to its current `TreeItem` so the icon switches between open-folder and closed-folder SVG. When the cell is recycled for a different row, the listener is removed from the old `TreeItem` before the new one is attached — without this, one orphaned listener accumulates per recycle, leaking memory.

</details>

<details>
<summary><strong>PropertyEditorPanel.java</strong> — Centre Panel</summary>

**What it does:** Shows the selected node's name and properties. Both are editable inline. The `loading` boolean prevents edit callbacks from firing while the panel is programmatically populated. The green **Save to Disk** button triggers an explicit write via `MainController.saveToDisk()` — separate from the auto-save that fires after every mutation. `setStatus()` drives a `FadeTransition` on the status label for save/error feedback. `setEnabled()` disables the entire panel when no node is selected, and a hint label guides the user when a folder node is selected.

</details>

<details>
<summary><strong>JsonPreviewPanel.java</strong> — Right Panel</summary>

**What it does:** Displays the selected node's JSON in a monospace text area. Three buttons: Copy (with animated confirmation), Export (FileChooser → file write), Import (FileChooser → parse → choice dialog). `setWrapText(false)` is deliberate — wrapping breaks the visual indentation of the JSON.

</details>

<details>
<summary><strong>MainController.java</strong> — The Brain</summary>

**What it does:** The single place where the data changes. Holds the root `TreeNode`. Receives callbacks from all three panels, updates the model, refreshes the views, and calls `autoSave()` after every mutation.

| Method | What it does |
|:-------|:-------------|
| `addNode(boolean)` | Dialog → creates node → updates data + TreeItem list |
| `renameNode()` | Dialog → updates name → refreshes tree row |
| `deleteNode()` | Confirmation dialog with child count → removes from data + items |
| `duplicateNode()` | Deep copies subtree with new UUIDs → inserts after source |
| `moveNode(...)` | Removes from old parent, inserts at new position (data + items) |
| `exportJson()` | FileChooser → writes `JsonFormatter.format(current)` |
| `importJson()` | FileChooser → reads file → parses → choice dialog → applies |
| `deepCopy(TreeNode)` | Pre-order recursive copy; each node gets a fresh UUID |

</details>

<details>
<summary><strong>JsonFormatter.java</strong> — Tree to Text</summary>

**What it does:** Converts any `TreeNode` (and its entire subtree) into a pretty-printed JSON string. Indentation is two spaces per level. `escape()` handles all six standard JSON escape sequences. Fully recursive — calls itself for each child node.

</details>

<details>
<summary><strong>JsonParser.java</strong> — Text to Tree</summary>

**What it does:** Reads a JSON string and builds a `TreeNode` tree from it. Handles Grove's own export format and arbitrary JSON (mapping object keys to child folders, primitive values to properties). See the cursor-pattern code block at the top of this page for the core implementation.

</details>

<details>
<summary><strong>PersistenceUtil.java</strong> — Save and Load</summary>

**What it does:** Writes the root `TreeNode` to `~/tree_data.ser` after every change and reads it back on startup. Falls back to `createDefaultTree()` if the file does not exist or cannot be read.

`createDefaultTree()` builds the Acme Tech Ltd sample tree: five levels, nodes with the same name (search testing), values with special characters (JSON escape testing), and an empty folder (drag-and-drop practice).

</details>

<details>
<summary><strong>ThemeManager.java</strong> — Theme Switching</summary>

**What it does:** Reads the saved theme from `java.util.prefs.Preferences` on startup, applies the matching CSS file to the Scene, and swaps it when `toggle()` is called. Both CSS files use the same class names — switching is one `scene.getStylesheets()` operation, no restart needed.

</details>

<details>
<summary><strong>dark-theme.css / light-theme.css</strong> — Visual Design</summary>

**What they do:** Define every colour in the app using named CSS variables. The dark theme uses a Navy Terracotta palette; the light theme uses a Warm Sand palette. Drop-indicator classes (`drop-into`, `drop-above`, `drop-below`) are applied and removed by the drag-and-drop code to show the landing zone visually.

The JSON preview monospace green text, icon fill colours, and button hover states all come from these files. No colour is hard-coded in Java.

</details>

---

← [Setup and Run Guide](Setup-and-Run-Guide) | [Concepts from Class](Concepts-from-Class) →
