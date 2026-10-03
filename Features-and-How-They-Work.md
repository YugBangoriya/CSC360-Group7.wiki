# Features and How They Work

← [Project Overview](Project-Overview) | [Technical Architecture](Technical-Architecture) →

---

## Tree Explorer

`ExplorerPanel` hosts a `TreeView<TreeNode>`. The mapping from the data model (`List<TreeNode>` children) to the JavaFX `TreeItem<TreeNode>` hierarchy is rebuilt whenever the data or the search query changes via `buildTreeItem()` and `buildFilteredTreeItem()`.

### Search / Filter

When the user types in the search bar, `buildFilteredTreeItem()` walks the data tree recursively. A node is included in the filtered result if:
- its name contains the query (case-insensitive), **or**
- any of its property keys or values contains the query, **or**
- at least one of its children would be included (so the path to a match is always visible).

Matched nodes and all their ancestors are auto-expanded. The raw data tree is never modified — filtering only changes which `TreeItem`s are attached to the `TreeView`.

### Right-click Context Menu

The context menu is wired at construction time and refreshed in `setOnShowing` so that disabled states (Delete is disabled for the root) are recalculated for the node currently under the cursor. A secondary-button `mousePressed` handler ensures right-click selects the row before the menu appears — without this, the menu would act on the previously selected node.

---

## Property Editor

`PropertyEditorPanel` wraps a `TableView<PropertyEntry>` with two editable `TextFieldTableCell` columns. `PropertyEntry` uses JavaFX `StringProperty` fields so the table can bind directly to them and receive edit-commit events without an extra listener.

### Live Editing Without Data Loss

A `loading` boolean guards the name field's text listener. When the controller calls `show()` to populate the panel, `loading = true` so programmatic field writes don't trigger `fireEdited()`. The moment the user types, `loading` is `false` and every keystroke calls `applyEditsToNode()` in the controller, pushing the change into the `TreeNode` immediately. Switching to another node never loses unsaved work.

### Duplicate-Key Prevention

`keyExists()` scans the `ObservableList<PropertyEntry>` before accepting a new key or a key rename. The row being edited is excluded from the scan so a no-op rename is allowed.

### Status Label Animation

`setStatus()` creates a `FadeTransition` on the label each time it is called — jumps to full opacity, waits 0.6 s, fades out over 2.5 s. This gives the user clear confirmation without a persistent message cluttering the panel. See [Concepts from Class → Animation](Concepts-from-Class#animation-and-interpolation--session-2) for the course connection.

---

## JSON Preview

`JsonPreviewPanel` is a read-only `TextArea` with three action buttons in its header. `setJson()` replaces the text area content; the controller calls it every time a different node is selected or any edit is applied.

### Copy with Animated Confirmation

The Copy button replaces its own label with `"Copied! ✓"` and adds the `button-green` CSS class, then uses a `PauseTransition` to restore both after two seconds. No `Thread.sleep`, no background thread — pure JavaFX animation timer.

### Export

A `FileChooser` dialog lets the user pick a save location. The initial filename is the node's name with illegal filesystem characters replaced by `_`. Content is produced by `JsonFormatter.format(node)` and written with a `FileWriter` in UTF-8.

### Import

A `FileChooser` picks a `.json` file. The content is read with `Files.readString()`, passed to `JsonParser.parse()`, and then a three-button `Alert` asks whether to replace the entire tree or insert the imported node as a child of the currently selected folder.

---

## Drag and Drop

Implemented via JavaFX's `Dragboard` API on each `TreeCell<TreeNode>`.

**Protocol:**

1. `onDragDetected` — the dragged cell puts the node's UUID into the `Dragboard` with a custom `DataFormat`. The `TreeItem` reference is also stored in `ExplorerPanel.draggedItem` because live object references can't travel through the `Dragboard`.
2. `onDragOver` — computes `DropPosition` from cursor Y relative to cell height, validates with `isValidDrop()`, accepts `TransferMode.MOVE`, applies a CSS drop-indicator class.
3. `onDragDropped` — calls the `onMove` callback with dragged node, target node, and position.
4. `onDragDone` — clears `draggedItem` and removes drop-indicator CSS.

**Drop zone calculation:**

```
Items  : top half  → ABOVE   |  bottom half → BELOW
Folders: top 25%  → ABOVE   |  middle 50%  → INTO  |  bottom 25% → BELOW
Root   : always INTO (nothing can go above or below the root)
```

**Cycle prevention:**

```java
static boolean isValidDrop(TreeItem<TreeNode> dragged,
                            TreeItem<TreeNode> target,
                            DropPosition pos) {
    if (dragged.getParent() == null || dragged == target) return false;
    if (pos == DropPosition.INTO && !target.getValue().isFolder()) return false;
    if (dragged.getValue().containsInSubtree(target.getValue())) return false;
    return true;
}
```

`containsInSubtree()` is a recursive pre-order walk. If the dragged folder already contains the target, the drop would create a cycle and is rejected.

---

## Theme System

`ThemeManager` stores the current `Theme` enum value (`DARK` or `LIGHT`) in `java.util.prefs.Preferences` — the platform's native preference store (Registry on Windows, `~/Library/Preferences` on macOS, `~/.java/.userPrefs` on Linux). On startup, the saved key is read back, defaulting to `DARK` if missing.

`toggle()` flips the enum, writes the new value to Preferences, and calls `apply()` — which clears the `Scene`'s stylesheet list and adds the new CSS URL. JavaFX applies the change on the next scene pulse. No restart, no flicker.

Both CSS files define the exact same class names. Swapping the stylesheet is the entire implementation of "switching theme"; no component needs to know which theme is active.

---

## Persistence

`PersistenceUtil` serialises the root `TreeNode` to `~/tree_data.ser` using `ObjectOutputStream`. `TreeNode implements Serializable` with `serialVersionUID = 1L`.

- `save()` returns `boolean` so the controller can surface a UI error if the write fails.
- `load()` falls back to `createDefaultTree()` if the file doesn't exist or can't be deserialised.

> **Note:** `tree_data.ser` is not human-readable. Deleting it resets the app to the built-in default tree (Acme Tech Ltd). This is a documented limitation — a future version could switch to JSON persistence using the project's own `JsonFormatter` / `JsonParser` pair.

---

## JSON Formatter

`JsonFormatter.format(TreeNode)` produces pretty-printed JSON via recursive `StringBuilder` construction. Indentation is two spaces per level. The `escape()` helper handles all six JSON string escape sequences plus `\r`, `\b`, `\f`, `\t`. No external library is used.

---

## JSON Parser

`JsonParser.parse(String)` is a zero-dependency recursive descent parser with a single mutable cursor (`int[] pos`) passed by reference. It handles the full JSON value grammar: objects, arrays, strings (including all Unicode `\uXXXX` escapes), booleans, `null`, integers, and floats.

After parsing into a `Map<String, Object>` / `List<Object>` structure, `mapToTreeNode()` converts it to a `TreeNode` tree. It recognises the app's own exported format (keys: `id`, `name`, `isFolder`, `properties`, `children`) and handles **generic JSON** as a fallback: object values become child folders, array values become list-folder nodes, and primitives become properties of the parent.

---

← [Project Overview](Project-Overview) | [Technical Architecture](Technical-Architecture) →
