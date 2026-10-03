# Code Walkthrough

← [Setup and Run Guide](Setup-and-Run-Guide) | [Concepts from Class](Concepts-from-Class) →

---

## Critical Code Blocks

The five most important patterns in the codebase — read these first.

### 1. Recursive-Descent JSON Parser — Cursor Pattern

The parser uses a single-element `int[]` as a pass-by-reference cursor. Every parse method advances `pos[0]` as it consumes characters. This avoids a wrapper class while keeping the parser side-effect free from the caller's perspective.

```java
// JsonParser.java — entry point
public static TreeNode parse(String json) throws IllegalArgumentException {
    String trimmed = json.trim();
    if (!trimmed.startsWith("{"))
        throw new IllegalArgumentException("JSON must be an object starting with '{'.");
    Map<String, Object> map = parseObject(trimmed, new int[]{0});
    return mapToTreeNode("Root", map);
}

// String parsing handles all six JSON escape sequences
private static String parseString(String s, int[] pos) {
    consume(s, pos, '"');
    StringBuilder sb = new StringBuilder();
    while (pos[0] < s.length()) {
        char c = s.charAt(pos[0]++);
        if (c == '"') return sb.toString();
        if (c == '\\' && pos[0] < s.length()) {
            char next = s.charAt(pos[0]++);
            switch (next) {
                case 'n' -> sb.append('\n');
                case 't' -> sb.append('\t');
                case 'u' -> { /* 4-hex Unicode escape logic */ }
                // ... other sequences
            }
        } else sb.append(c);
    }
    return sb.toString();
}
```

### 2. Drop Zone from Y Coordinate

The drop position (above / into / below) is determined entirely by where the cursor sits within the target cell's height. Items split 50/50; folders split into three zones.

```java
// ExplorerPanel.java
private DropPosition positionFor(TreeCell<TreeNode> cell, DragEvent event) {
    double h = cell.getHeight();
    double y = event.getY();
    boolean isFolder = cell.getTreeItem().getValue().isFolder();
    boolean isRoot   = cell.getTreeItem().getParent() == null;

    if (isRoot)    return DropPosition.INTO;  // nothing above or below root
    if (!isFolder) return y < h / 2 ? DropPosition.ABOVE : DropPosition.BELOW;
    if (y < h * 0.25) return DropPosition.ABOVE;
    if (y > h * 0.75) return DropPosition.BELOW;
    return DropPosition.INTO;
}
```

### 3. Cycle-Safe Drop Validation

Before accepting any drop, `isValidDrop()` prevents three illegal states: moving the root, dropping a node onto itself, and dropping a folder into its own subtree (which would create a cycle).

```java
// ExplorerPanel.java
static boolean isValidDrop(TreeItem<TreeNode> dragged,
                            TreeItem<TreeNode> target,
                            DropPosition pos) {
    if (dragged.getParent() == null || dragged == target) return false;
    if (pos == DropPosition.INTO && !target.getValue().isFolder()) return false;
    if (dragged.getValue().containsInSubtree(target.getValue())) return false;
    return true;
}

// TreeNode.java — recursive subtree membership check
public boolean containsInSubtree(TreeNode other) {
    if (other == this) return true;
    for (TreeNode child : getChildren())
        if (child.containsInSubtree(other)) return true;
    return false;
}
```

### 4. Fade Animation on Status Label

`FadeTransition` interpolates the label's `opacity` from `1.0` to `0.0`. This is a direct application of the animation and interpolation concepts from Session 2 — at each timeline tick, `opacity = 1.0 - (elapsed / duration)`.

```java
// PropertyEditorPanel.java
public void setStatus(String message, boolean error) {
    statusLabel.setText(message);
    statusLabel.getStyleClass().removeAll("saved-label", "error-label");
    statusLabel.getStyleClass().add(error ? "error-label" : "saved-label");
    statusLabel.setOpacity(1.0);

    FadeTransition fade = new FadeTransition(Duration.seconds(2.5), statusLabel);
    fade.setFromValue(1.0);
    fade.setToValue(0.0);
    fade.setDelay(Duration.seconds(0.6));
    fade.play();
}
```

### 5. SVG Icon Drawing — No Image Files

Folder and file icons are constructed from SVG path data at runtime. The fill colour is not hard-coded — it comes from `.icon-folder { -fx-fill: #D4895C; }` in the active CSS theme, so icons change colour when the user switches themes with no Java-side logic.

```java
// ExplorerPanel.java
private static Node createIcon(boolean folder, boolean open) {
    SVGPath path = new SVGPath();
    if (folder) {
        // Folder body with a tab; Q = quadratic Bézier for rounded corners
        path.setContent("M0 2 Q0 0 2 0 L5.5 0 L7 2 L12 2 Q14 2 14 4 L14 10 Q14 12 12 12 L2 12 Q0 12 0 10 Z");
        path.getStyleClass().add(open ? "icon-folder-open" : "icon-folder");
    } else {
        // Document page with a folded top-right corner
        path.setContent("M1 0 L8 0 L12 4 L12 12 Q12 13 11 13 L1 13 Q0 13 0 12 L0 1 Q0 0 1 0 Z");
        path.getStyleClass().add("icon-file");
    }
    return path;
}
```

---

## File-by-File Reference

### `Main.java` — Plain Launcher

```java
public class Main {
    public static void main(String[] args) {
        App.main(args);
    }
}
```

**Why it exists:** When an IDE runs a class directly (not through Maven), it loads it without the JavaFX `--module-path` flags. `App extends Application` — a JavaFX class — which triggers the "JavaFX runtime components are missing" error in that scenario. A plain non-JavaFX `Main` class that delegates to `App.main()` sidesteps this in some IDE configurations. The authoritative run path is always `mvn clean javafx:run`.

---

### `App.java` — Window and Theme Bootstrap

Extends `javafx.application.Application`. `start(Stage)`:
1. Constructs `MainController` (loads the tree, builds the three panels).
2. Constructs `ThemeManager` (reads the saved theme preference).
3. Builds the top bar: app title label + spacer + theme toggle button.
4. Creates the `Scene` (1180 × 720 px) and calls `ThemeManager.attach(scene)`, which applies the initial stylesheet.
5. Registers `Ctrl+T` as a scene-level accelerator that fires the theme button.
6. Sets minimum window size (900 × 520) and shows the stage.

---

### `TreeNode.java` — Data Model

| Field | Type | Purpose |
|:------|:-----|:--------|
| `id` | `String` (UUID) | Stable identity across renames; used as the `Dragboard` payload |
| `name` | `String` | Displayed in the tree and the name field |
| `isFolder` | `boolean` | Folders accept children; items do not |
| `children` | `List<TreeNode>` | Insertion-ordered child list |
| `properties` | `LinkedHashMap<String,String>` | Insertion-ordered key-value pairs |

Key methods:
- `addChild(int index, TreeNode)` — inserts at position, clamped to valid range. Used by drag-and-drop and duplicate.
- `containsInSubtree(TreeNode)` — recursive pre-order search. Used by drag-and-drop validation.
- `countNodes()` — recursive count used by the delete confirmation dialog.

Both `children` and `properties` have null guards in their getters to handle data deserialised from an older version that lacked those fields.

---

### `PropertyEntry.java` — Observable Table Row

Wraps one key-value pair as JavaFX `StringProperty` fields. `TableView` binds to `keyProperty()` and `valueProperty()` via cell value factories. When the user commits an in-cell edit, the `onEditCommit` handler calls `setKey()` or `setValue()` — no additional `refresh()` call is needed because the `TableView` already observes the properties directly.

---

### `ExplorerPanel.java` — Left Panel

A `VBox` containing: title label → search HBox → toolbar HBox → `TreeView<TreeNode>`.

**Cell factory** creates a custom `TreeCell<TreeNode>` that:
- Renders the node name and an SVG icon (folder open/closed or file page).
- Manages an expand/collapse listener on the current `TreeItem` to refresh the icon when the arrow is clicked. The listener reference is stored in an array so it can be removed from the old `TreeItem` when the cell is recycled — without this, one orphaned listener accumulates per recycle cycle, leaking both the listener and the cell it closes over.
- Drives the full drag-and-drop event chain.

**Callbacks exposed to the controller** (the panel never mutates the model):
- `setOnAdd(Consumer<Boolean>)` — `true` = folder, `false` = item
- `setOnRename(Runnable)`
- `setOnDelete(Runnable)`
- `setOnDuplicate(Runnable)`
- `setOnMove(MoveHandler)` — custom functional interface: `void move(TreeNode, TreeNode, DropPosition)`

---

### `PropertyEditorPanel.java` — Centre Panel

A `VBox` containing: title → name HBox → hint label (visible only for folders) → `TableView<PropertyEntry>` → add-row HBox → save HBox.

The `loading` boolean prevents `fireEdited()` from firing during programmatic population via `show()`. The `TableView` uses `CONSTRAINED_RESIZE_POLICY` so both columns fill available width without a horizontal scrollbar.

`setStatus(message, isError)` applies either `saved-label` (green) or `error-label` (red) CSS class and plays the `FadeTransition` described above.

---

### `JsonPreviewPanel.java` — Right Panel

A `VBox` containing: header HBox (title + Import / Export / Copy) → read-only `TextArea`.

`setWrapText(false)` is intentional — wrapping breaks the visual indentation of the long UUID `"id"` lines.

The Copy button uses `PauseTransition` (not a background thread) to restore its label after two seconds. The text area gets the `json-area` CSS class, which renders green monospace text in dark mode.

---

### `MainController.java` — Controller

Holds the single `TreeNode rootNode` that is the source of truth. All structural operations happen here.

| Method | What it does |
|:-------|:-------------|
| `buildUI()` | Creates the `SplitPane`, adds the three panels, sets divider positions (30% / 70%) |
| `wireEvents()` | Connects selection-change listener and all view callbacks |
| `showNode(TreeNode)` | Populates editor and preview for the given node |
| `applyEditsToNode()` | Reads editor state → writes to `current` → refreshes tree label → refreshes preview → autoSave |
| `addNode(boolean)` | Shows `TextInputDialog`, creates `TreeNode`, updates both data and `TreeItem` list |
| `renameNode()` | Shows `TextInputDialog`, updates name, refreshes `TreeView` |
| `deleteNode()` | Shows `Alert.CONFIRMATION` with child count, removes from parent model and `TreeItem` list |
| `duplicateNode()` | Deep-copies with `deepCopy()`, inserts after source, updates `TreeItem` list |
| `moveNode(...)` | Removes dragged from old parent (data + items), inserts at new position |
| `exportJson()` | Opens `FileChooser`, writes `JsonFormatter.format(current)` to file |
| `importJson()` | Opens `FileChooser`, reads file, parses with `JsonParser`, shows choice dialog, applies |
| `autoSave()` | Calls `PersistenceUtil.save(rootNode)`; shows error status if it returns `false` |
| `deepCopy(TreeNode)` | Recursively copies a subtree; each copy gets a new UUID |

---

### `JsonFormatter.java` — Tree → JSON

A `final` utility class (no instances). `format(TreeNode, int level)` builds indented JSON via `StringBuilder`:

```
{
  "id": "...",
  "name": "...",
  "isFolder": true,
  "properties": {
    "key": "value"
  },
  "children": [
    { ... }
  ]
}
```

Indentation: `"  ".repeat(level)` for object braces, `level + 1` for fields, `level + 2` for child objects. The `escape()` method handles `\`, `"`, `\b`, `\f`, `\n`, `\r`, `\t`.

---

### `JsonParser.java` — JSON → Tree

Grammar handled:
```
value   → object | array | string | 'true' | 'false' | 'null' | number
object  → '{' (string ':' value (',' string ':' value)*)? '}'
array   → '[' (value (',' value)*)? ']'
```

`pos[0]` advances through every `consume`, `skipWhitespace`, and character-read call. Error handling is permissive: invalid hex in `\uXXXX` falls through to a literal; tokens that can't be parsed as `Long` or `Double` are returned as raw strings.

`mapToTreeNode()` handles two formats:
1. **TreeApp format** — presence of `"children"` key → recurse into child maps with full fidelity.
2. **Generic JSON** — no `"children"` key → object values become child folders, arrays become list-folder nodes, primitives become properties of the parent.

---

### `PersistenceUtil.java` — Save / Load

File path: `System.getProperty("user.home") + File.separator + "tree_data.ser"`.

`save()` wraps `ObjectOutputStream` in a try-with-resources and returns `true`/`false`. `load()` checks file existence, attempts `readObject()`, and falls back to `createDefaultTree()` on any exception.

`createDefaultTree()` builds a five-level Acme Tech Ltd tree using private helpers (`folder()`, `item()`, `node()`, `add()`). It was designed to exercise every feature: empty folders (drag-and-drop practice), two nodes with the same name (search testing), values with backslashes and quotes (JSON escape testing), and four levels of nesting.

---

### `ThemeManager.java` — CSS Switcher

The `Theme` enum (`DARK`, `LIGHT`) holds the classpath resource path of its stylesheet. `url()` resolves via `Class.getResource()` and returns an external-form URL that `scene.getStylesheets()` accepts.

`Preferences.userNodeForPackage(ThemeManager.class)` maps to a unique OS-level preference node. `toggle()` flips the enum, writes the new value, and calls `apply()` — which clears the stylesheet list and adds the new URL. JavaFX applies the change on the next scene pulse.

---

### `dark-theme.css` / `light-theme.css` — Visual Design

Both files define identical class names. Only the colour values differ.

Dark theme — Navy Terracotta:
```css
-app-panel:   #1E2840;
-app-accent:  #B8734F;   /* terracotta */
-app-text:    #FAF7F2;
-app-green:   #6BAF92;
-app-red:     #C0504A;
```

Drop-indicator classes (applied by drag-and-drop logic, removed on drag end):
```css
.tree-cell.drop-into  { -fx-border-color: -app-drop; -fx-border-width: 1; }
.tree-cell.drop-above { -fx-border-color: -app-drop transparent transparent transparent; -fx-border-width: 2 0 0 0; }
.tree-cell.drop-below { -fx-border-color: transparent transparent -app-drop transparent; -fx-border-width: 0 0 2 0; }
```

JSON preview monospace green text:
```css
.json-area {
    -fx-text-fill: -app-green;
    -fx-font-family: "Consolas", "Monospaced", monospace;
    -fx-font-size: 12px;
}
```

---

← [Setup and Run Guide](Setup-and-Run-Guide) | [Concepts from Class](Concepts-from-Class) →
