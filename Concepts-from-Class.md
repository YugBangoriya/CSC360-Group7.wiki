# Concepts from Class

← [Code Walkthrough](Code-Walkthrough) | [Home](Home) →

---

## Master Mapping Table

Every project component mapped to a CSC360 lecture session. Where the GitHub reflection journals log working on a concept, the connection is called out explicitly in the section below.

| Project Component | Session(s) | Topic (from course outline) | Reading |
|:------------------|:-----------|:----------------------------|:--------|
| `SVGPath` icons in `ExplorerPanel.createIcon()` | 1 – 3 | 2D Geometric Objects and Coordinate Systems | FK Ch. 2.2 – 2.6 |
| Drop-zone Y-coordinate math in `positionFor()` | 1 – 3 | 2D Graphics — coordinate arithmetic | FK Ch. 2 |
| `FadeTransition` on the status label | 2 | Animation and Interpolation | FK Ch. 2.7 – 2.12 |
| `PauseTransition` on the Copy button | 2 | Animation and Interpolation | FK Ch. 2.7 – 2.12 |
| Programmatic `VBox`, `HBox`, `SplitPane`, `Priority.ALWAYS` layout | 3 | Programming Using Java 2D / JavaFX | FK Ch. 2 |
| `buildTreeItem()`, `buildFilteredTreeItem()` | 4 – 6 | Recursive algorithmic thinking (mirrors midpoint algorithm structure) | FK Ch. 3.2 – 3.9 |
| `containsInSubtree()`, `countNodes()`, `deepCopy()` | 4 – 6 | Recursive algorithms | FK Ch. 3 |
| `JsonParser` — recursive descent with `int[] pos` cursor | 4 – 6 | Algorithm design | FK Ch. 3 |
| CSS colour variables and `derive()` hover states | 8 – 10 | Areas, Text and Colours; Grey Images; Colour Models | FK Ch. 4.1 – 4.8 |
| Dark / light palette (contrast ratios, RGB values) | 10 | Colour Models | FK Ch. 4.5 – 4.8 |
| SVG fill colour driven by active CSS theme | 10 | Colour Models | FK Ch. 4.8 |
| `TreeView`, `TableView`, `TextFieldTableCell`, `ContextMenu` | 12 – 13 | JavaFX FXML; Custom Components and Dynamic Layouts | JV Ch. 3 |
| `ExplorerPanel`, `PropertyEditorPanel`, `JsonPreviewPanel` as custom components | 13 | Custom Components | JV Ch. 3 |
| `SplitPane` with three resizable panels | 13 | Dynamic Layouts | JV Ch. 3 |
| `Dragboard`, `TransferMode.MOVE`, full drag event chain | 13 | Interactive Custom Components | JV Ch. 3 |
| `FadeTransition`, `PauseTransition`, `Duration` API | 13 | JavaFX Controls — animation | JV Ch. 3 |

---

## Animation and Interpolation — Session 2

**Course reference:** FK Ch. 2.7 – 2.12  
**Reflection journal connection:** Session 2 logs cover animation primitives and the interpolation formula `value = start + t × (end − start)` where `t ∈ [0, 1]`.

Session 2 introduces animation in 2D graphics as a mathematical process: at each discrete time step, an interpolated value is computed between a start and end state. JavaFX's `FadeTransition` implements exactly this — it interpolates the `opacity` property of a node over a given duration on the JavaFX Animation Timer.

The project uses this in two places:

**Status label in `PropertyEditorPanel`:**

```java
FadeTransition fade = new FadeTransition(Duration.seconds(2.5), statusLabel);
fade.setFromValue(1.0);
fade.setToValue(0.0);
fade.setDelay(Duration.seconds(0.6));
fade.play();
```

At each animation frame: `opacity = 1.0 − (elapsed / 2500ms)`. The label is fully opaque when it appears, holds for 0.6 s, then fades to invisible. This is linear interpolation of the opacity property — FK Ch. 2.7 expressed in JavaFX API calls.

**Copy button confirmation in `JsonPreviewPanel`:**

```java
PauseTransition pause = new PauseTransition(Duration.seconds(2));
pause.setOnFinished(e -> {
    copyBtn.setText("Copy");
    copyBtn.getStyleClass().remove("button-green");
});
pause.play();
```

`PauseTransition` is the degenerate case — zero interpolation, a single discontinuous state change after a fixed delay. Still runs on the Animation Timer, so the UI thread is never blocked.

---

## JavaFX Custom Components and Dynamic Layouts — Session 13

**Course reference:** JV Ch. 3  
**Reflection journal connection:** Session 13 logs cover building composite JavaFX components by extending layout containers, wiring event callbacks between components, and using `SplitPane` for resizable multi-panel layouts.

Session 13 (Dynamic Layouts and Custom Components) is the most directly relevant lecture in the course. The project builds three composite custom components by extending standard JavaFX containers:

```
ExplorerPanel        extends VBox
PropertyEditorPanel  extends VBox
JsonPreviewPanel     extends VBox
```

Each component:
- Encapsulates all its internal wiring (event handlers, cell factories, listeners)
- Exposes a clean public API of setters and callback registrations
- Knows nothing about the other two panels or the model

`MainController` wires them together — exactly the separation-of-concerns pattern the session teaches for scalable JavaFX application design.

The three panels sit in a `SplitPane` with programmatic divider positions:

```java
SplitPane split = new SplitPane(explorerPanel, propertyPanel, jsonPanel);
split.setDividerPositions(0.30, 0.65);
```

The user can drag the dividers freely; `Priority.ALWAYS` on the `TreeView` and `TextArea` ensures those components absorb available space when the window is resized.

The `Dragboard` drag-and-drop API, `ContextMenu`, and inline-editable `TableView` covered in Session 13 all appear verbatim in the project. The cell value factory pattern for `TextFieldTableCell` is taken directly from the JV Ch. 3 examples:

```java
keyCol.setCellValueFactory(data -> data.getValue().keyProperty());
keyCol.setCellFactory(TextFieldTableCell.forTableColumn());
keyCol.setOnEditCommit(e -> {
    // validate → update → notify controller
});
```

---

## SVG Path Geometry — Sessions 1 – 3

**Course reference:** FK Ch. 2.2 – 2.6, FK Ch. 3.2 – 3.9  
**Reflection journal connection:** Sessions 1 – 3 logs cover 2D coordinate systems, Bézier curves, and the midpoint algorithm — the building blocks of all path-based drawing.

Sessions 1 – 3 build up 2D coordinate geometry from first principles: Cartesian points, line segments, parametric curves, and the quadratic Bézier. The `createIcon()` method in `ExplorerPanel` uses `SVGPath` — the JavaFX representation of an SVG path — with hand-constructed path data that applies these same primitives:

**Folder icon path breakdown:**

```
M0 2       → move to (0, 2)
Q0 0 2 0   → quadratic Bézier: control (0,0), end (2,0)  ← rounded corner
L5.5 0     → line to (5.5, 0)
L7 2       → line to (7, 2)    ← the folder "tab"
L12 2      → line to (12, 2)
Q14 2 14 4 → quadratic Bézier: control (14,2), end (14,4) ← top-right corner
L14 10     → line to (14, 10)
Q14 12 12 12 → rounded bottom-right
L2 12      → line to (2, 12)
Q0 12 0 10 → rounded bottom-left
Z          → close path
```

The `Q` (quadratic Bézier) commands are the same curve type studied in FK Ch. 3.7 – 3.9 (Drawing Arbitrary Curves). The coordinates are in a local 14×12 viewport — the same concept as the normalised device coordinates covered in Session 1.

The fill colour is not hard-coded in Java. It comes from CSS:

```css
/* dark-theme.css */
.icon-folder      { -fx-fill: #D4895C; }   /* terracotta */
.icon-folder-open { -fx-fill: #C07840; }   /* darker terracotta */
.icon-file        { -fx-fill: #8BA7C7; }   /* muted blue */
```

Switching themes swaps the stylesheet — the icon colour changes with zero Java-side logic. This is the CSS equivalent of the colour-model parameterisation discussed in Sessions 8 – 10.

---

## Colour Models — Sessions 8 – 10

**Course reference:** FK Ch. 4.1 – 4.8  
**Reflection journal connection:** Sessions 8 – 10 logs cover grey-scale intensity, RGB colour models, buffered images, and colour transformation operations.

Sessions 8 – 10 introduce colour as a structured, parameterised system rather than a set of arbitrary choices. FK Ch. 4.5 covers grey images and intensity scaling; Ch. 4.8 introduces colour models (RGB, HSB, and derived colours).

The project's CSS theme system is a direct application of this thinking:

**Every colour is expressed as a named RGB value in the theme root:**

```css
/* dark-theme.css */
.root {
    -app-bg:      #18202F;  /* deep navy — low intensity */
    -app-panel:   #1E2840;  /* slightly lighter navy */
    -app-accent:  #B8734F;  /* terracotta — warm hue, mid intensity */
    -app-text:    #FAF7F2;  /* near-white — high intensity */
    -app-green:   #6BAF92;  /* muted teal-green */
    -app-red:     #C0504A;  /* desaturated red */
    -app-drop:    #5A9BD5;  /* drag indicator blue */
}
```

**Derived colours for interactive states** mirror FK Ch. 4.6's linear intensity scaling:

```css
.button-green:hover {
    -fx-background-color: derive(-app-green, 20%);  /* 20% lighter */
}
.button-green:pressed {
    -fx-background-color: derive(-app-green, -10%); /* 10% darker */
}
```

`derive(color, percentage)` is JavaFX CSS's built-in lightness shift — it adjusts the L channel in HSL space, which is the same operation as intensity scaling in FK Ch. 4.6.

**Contrast ratio:** the JSON preview uses green text (`#6BAF92`) on a near-black background (`#18202F`). The relative luminance ratio between these two values is approximately 5.8:1, exceeding the WCAG AA standard of 4.5:1 for normal text — a consequence of applying the colour model principle that maximum readability comes from maximising the luminance difference between foreground and background.

---

## Recursive Algorithms — Sessions 4 – 6

**Course reference:** FK Ch. 3.2 – 3.9 (Midpoint algorithm for lines, circles, arbitrary curves)  
**Reflection journal connection:** Sessions 4 – 6 logs cover the midpoint algorithm as a case study in efficient recursive/iterative algorithm design — deciding at each step which discrete position best approximates a continuous mathematical object.

Sessions 4 – 6 introduce the midpoint algorithm as an example of a recursive decision process: at each step, evaluate a decision criterion and branch accordingly. The project has five recursive tree algorithms that share the same structural pattern:

| Method | File | Recursion type | Purpose |
|:-------|:-----|:--------------|:--------|
| `buildTreeItem()` | `ExplorerPanel` | Pre-order descent | Builds `TreeItem` hierarchy from data model |
| `buildFilteredTreeItem()` | `ExplorerPanel` | Post-order (children first, then include/exclude parent) | Builds filtered tree for search results |
| `containsInSubtree()` | `TreeNode` | Pre-order descent with early exit | Cycle prevention in drag-and-drop validation |
| `countNodes()` | `TreeNode` | Post-order accumulation | Delete confirmation child count |
| `deepCopy()` | `MainController` | Pre-order descent | Duplicate subtree with new UUIDs per node |

**`buildFilteredTreeItem()` — post-order recursive filter:**

```java
private TreeItem<TreeNode> buildFilteredTreeItem(TreeNode node, String query) {
    // First: recurse into children (post-order)
    List<TreeItem<TreeNode>> matchingChildren = new ArrayList<>();
    for (TreeNode child : node.getChildren()) {
        TreeItem<TreeNode> filtered = buildFilteredTreeItem(child, query);
        if (filtered != null) matchingChildren.add(filtered);
    }

    // Then: decide if this node should be included
    boolean nameMatch  = node.getName().toLowerCase().contains(query);
    boolean propMatch  = node.getProperties().entrySet().stream()
                             .anyMatch(e -> e.getKey().toLowerCase().contains(query)
                                        || e.getValue().toLowerCase().contains(query));
    boolean childMatch = !matchingChildren.isEmpty();

    if (!nameMatch && !propMatch && !childMatch) return null; // prune this branch

    TreeItem<TreeNode> item = new TreeItem<>(node);
    item.getChildren().addAll(matchingChildren);
    item.setExpanded(true); // auto-expand matched paths
    return item;
}
```

The decision at each node (include or prune?) mirrors the midpoint algorithm's decision at each pixel step (above or below the ideal line?). Both are examples of a recursive evaluation criterion applied uniformly across a discrete structure.

**`deepCopy()` — pre-order recursive duplication:**

```java
private TreeNode deepCopy(TreeNode source) {
    TreeNode copy = new TreeNode(UUID.randomUUID().toString(),   // new UUID
                                 source.getName(),
                                 source.isFolder());
    copy.getProperties().putAll(source.getProperties());         // shallow-copy properties
    for (TreeNode child : source.getChildren())
        copy.addChild(copy.getChildren().size(), deepCopy(child)); // recurse
    return copy;
}
```

Pre-order: the parent is created before its children are processed, which is necessary because children are added to the parent during the recursion.

---

## JSON Parser Design — Sessions 4 – 6 (Extended)

The `JsonParser` is worth calling out separately because it is the most algorithmically complex component in the project and directly extends the recursive-algorithm thinking from Sessions 4 – 6.

A recursive descent parser processes a grammar by having one method per grammar rule, each calling the others when it encounters a nested construct. This is structurally identical to the recursive tree-walk methods above — a method evaluates its current position and either handles the token or delegates to a specialised sub-method.

```
parseValue()
├── starts with '{' → parseObject()
│   └── values inside → parseValue() (recursion)
├── starts with '[' → parseArray()
│   └── elements inside → parseValue() (recursion)
├── starts with '"' → parseString()
├── 'true' / 'false' / 'null' → return literal
└── digit / '-' → parseNumber()
```

The `int[] pos` cursor is passed by reference into every method. This single design decision — using an array instead of a class — is the key that keeps the parser zero-dependency and the code compact. Each method moves `pos[0]` forward as it consumes characters, and the caller's `pos[0]` is updated automatically because arrays are reference types in Java.

---

← [Code Walkthrough](Code-Walkthrough) | [Home](Home) →
