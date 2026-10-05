# Concepts from Class

← [Code Walkthrough](Code-Walkthrough) | [Home](Home) →

---

This page maps every major component in Grove to the CSC360 session where its underlying concept was taught. The goal is to show that the project was built out of the course material — not alongside it.

---

## Master Mapping Table

| Grove Component | Session(s) | Course Topic |
|:----------------|:-----------|:-------------|
| SVG path icons in the Explorer | 1 – 3 | 2D geometric objects, vector paths, coordinate systems |
| Drop-zone Y-coordinate math in drag-and-drop | 1 – 4 | Coordinate arithmetic, pixel geometry |
| Splash screen entry / exit animations | 1, 9 | Animation and interpolation, FadeTransition, ScaleTransition |
| Programmatic JavaFX layout (VBox, HBox, SplitPane) | 3, 10 | Programming with Java 2D / JavaFX, dynamic layouts |
| Maven build system and `pom.xml` | 4, 6, 7 | Project structure, dependency management, build lifecycle |
| OOP and inheritance (`extends VBox`) | 5 | Classes, subclasses, anonymous classes |
| Recursive tree walk (search, cycle check, deep copy) | 6, 9 | Trees as recursive structures; recursive algorithm design |
| Hand-written JSON parser (recursive descent) | 6, 7, 11 | Recursive algorithms, Java build artifacts, SVG-as-XML parallel |
| CSS colour palette and `derive()` hover states | 8 – 10 | Areas, text, colour models, grey-scale intensity |
| SVG icon colour driven by active CSS theme | 10 | Colour models, CSS-controlled rendering |
| JavaFX controls (TreeView, TableView, ContextMenu) | 12 – 13 | JavaFX FXML, custom components, dynamic layouts |
| Light / dark theme toggle and CSS swap | 10, 13 | CSS layouts, dynamic styling |
| Drag-and-drop event chain (Dragboard API) | 8, 10 | Mouse events, JavaFX scene graph event model |
| MVC architecture | 1, 5 | UI design patterns, OOP, inheritance |
| Auto-save with Java serialisation | 9, 11 | Persistence requirement from project brief, file I/O |

---

## TreeView and Hierarchical Data — Sessions 6, 9

**Course topic:** Recursive structures; the course drawing roadmap (squares → triangles → trees)

Session 6 introduced the idea that trees are algorithmically distinct from simpler shapes because their structure is recursive and branching. The professor laid out a three-stage drawing complexity roadmap — square, triangle, then tree — framing trees as the natural endpoint of the graphics curriculum precisely because they require recursive thinking to construct and traverse.

Session 9 is when Group 7's project brief was formalised. The professor described the requirement as a tree of editable objects with persistent state — and framed it concretely by comparing it to the left panel of Windows File Explorer. That description made the abstract data structure immediately recognisable as something familiar and worth building.

**In Grove:** `TreeNode` is a recursive data structure — each node can contain children, each of which can contain children, with no fixed depth limit. The `TreeView` in `ExplorerPanel` renders this hierarchy visually, and `buildTreeItem()` rebuilds the visual tree from the data model whenever anything changes.

---

## Drag and Drop — Sessions 8, 10

**Course topic:** Mouse event handling in JavaFX; the JavaFX scene graph event model

Session 8 introduced mouse listener functions for interactive JavaFX programs — specifically, how click, drag, and release events are captured and translated into visual output in real time. The session showed that `onDragDetected`, `onDragOver`, and `onDragDropped` are distinct phases of the same user gesture, each requiring its own handler.

Session 10 covered how events travel through the JavaFX scene graph in two phases: **capturing** (from root down to the target node) and **bubbling** (from the target node back up to the root). Event filters intercept on the way down; event handlers respond on the way up. Understanding which phase to register on is critical in a complex nested UI like Grove's tree, where multiple components overlap.

**In Grove:** Drag-and-drop uses all four event handlers on each `TreeCell`. The drop zone (above / into / below) is calculated from the cursor's Y position within the target cell's height. Cycle prevention uses `containsInSubtree()` — a recursive walk that rejects any drop that would make a folder a descendant of its own subtree.

---

## Light and Dark Theme — Sessions 10, 13

**Course topic:** CSS layouts in JavaFX; areas, text, and colour

Session 10 covered how JavaFX components respond to CSS stylesheets and how layout containers like `VBox`, `HBox`, and `GridPane` adapt to available space dynamically. It introduced the idea that visual styling — colours, borders, spacing — lives in CSS, not in Java, making it separable and swappable.

Session 13 was the team's ideation session where dark mode and drag-and-drop were identified as the two features that would push Grove from a technically correct submission to something that feels like a mature desktop application. Both features appear in essentially every modern desktop tool (VS Code, Notion, Figma), and the group recognised them as expected defaults rather than extras.

**In Grove:** Both CSS files define identical class names with different colour values. Switching theme is one operation — `scene.getStylesheets()` is cleared and the new stylesheet URL is added. JavaFX applies it on the next render pulse. `ThemeManager` stores the current preference in `java.util.prefs.Preferences`, so it persists across sessions.

---

## Recursive Algorithms — Sessions 6, 9

**Course topic:** Algorithm design; trees as recursive structures

Session 6 introduced trees as the culmination of drawing complexity — not just a visual shape but a structure that requires recursive traversal to build and modify. The session established that working with trees means writing algorithms that call themselves, and that thinking through the base case and recursive case before writing any code is essential.

Session 9 reinforced this by having the class sketch tree hierarchies on paper before writing code — a practice that makes the recursion structure visible before implementation begins.

**In Grove:** Five methods are all recursive tree walks with different purposes:

| Method | Recursion type | Purpose |
|:-------|:--------------|:--------|
| `buildTreeItem()` | Pre-order | Builds the `TreeItem` visual hierarchy from data |
| `buildFilteredTreeItem()` | Post-order | Builds a filtered tree for search results |
| `containsInSubtree()` | Pre-order, early exit | Prevents cycle-forming drops in drag-and-drop |
| `countNodes()` | Post-order accumulation | Produces the child count for delete confirmation |
| `deepCopy()` | Pre-order | Duplicates a subtree with new UUIDs per node |

---

## JSON Parser — Sessions 6, 7, 11

**Course topic:** Recursive algorithms; Java build artifacts and what belongs on Git; SVG as a text-based format

Session 6 established the principle that complex data can be processed recursively — each level of nesting handled by the same function calling itself. Session 7 covered what goes in a repository versus what gets generated: source code belongs on Git, compiled binaries do not. Writing the JSON layer from scratch means it is source code — auditable, versionable, and readable by any team member.

Session 11 introduced SVG as an XML-based vector format: structured data expressed as readable text that can be transmitted, stored, and parsed. Grove's JSON works on the same principle — a tree structure serialised as human-readable text.

**In Grove:** `JsonParser` is a zero-dependency recursive descent parser. A single `int[] pos` cursor tracks position through the input string and is passed by reference into every parse method. `parseObject` calls `parseValue`, which can call `parseObject` again for nested structures — direct application of recursive algorithm design. `JsonFormatter` is the inverse: a recursive `StringBuilder` walk that produces indented JSON without any external library.

---

## SVG Path Icons — Sessions 2, 3

**Course topic:** Raster vs vector graphics; drawing with Java 2D

Session 2 introduced the distinction between raster images (fixed pixel grids that lose quality when scaled) and vector graphics (mathematical shape descriptions that stay sharp at any size). The practical consequence: icons, logos, and UI elements should be vector because they need to render cleanly at any size and on any screen density.

Session 3 was the first hands-on graphics session — writing a Java 2D program to draw shapes using `draw*` methods (outlines) and `fill*` methods (solid fills). This was the first direct encounter with how geometric primitives — lines, rectangles, curves — are specified through coordinates in code.

**In Grove:** The folder and file icons in the Explorer are `SVGPath` nodes with hand-constructed path data using `M` (move to), `L` (line to), `Q` (quadratic Bézier), and `Z` (close path) commands. The quadratic Bézier corners on the folder icon are the same curve type introduced in Sessions 1–3 as shapes whose derivative keeps changing. Crucially, the fill colour is not in the Java code — it reads from `.icon-folder { -fx-fill: ... }` in the active CSS theme, so icon colours change automatically when the theme is toggled.

---

## Splash Screen Animations — Session 1, 9

**Course topic:** Graphics frameworks in Java; animation and interpolation; project brief for Group 6

Session 1 introduced JavaFX as the modern Java graphics framework and established that animations — transitions between states over time — are a core part of interactive graphics. The underlying mathematics is interpolation: at each time step, the animated value is computed as `start + t × (end − start)` where `t ∈ [0, 1]`.

Session 9 described Group 6's project, which was specifically assigned to build a JavaFX splash screen with animation, a logo, and version information. The session defined what a splash screen is for: it sets the user's first impression and gives the application time to finish initialising in the background. Seeing this described in the context of another group's brief made the concept immediately applicable.

**In Grove:** `SplashScreen.java` uses four JavaFX animation classes together:
- `FadeTransition` — opacity 0→1 on entry, 1→0 on exit
- `ScaleTransition` — scale 0.92→1.0 on entry with `EASE_OUT` interpolation
- `ParallelTransition` — runs both entry animations simultaneously
- `Timeline` with `KeyValue` and `EASE_BOTH` — fills the progress bar with a slow-start, fast-middle, slow-end curve

The tree diagram inside the splash is drawn with `Rectangle` and `Line` nodes — 2D geometric primitives from Sessions 1–4, not an image file.

---

## MVC Architecture — Sessions 1, 5

**Course topic:** UI design patterns; OOP, inheritance, subclasses

Session 1 introduced the idea that UI frameworks are built on design patterns — structured approaches to organising code that have emerged from how users actually interact with software. MVC (Model-View-Controller) is one of the foundational UI patterns.

Session 5 reviewed how `extends JPanel` is inheritance in action — the drawing class is a subclass of `JPanel`, inheriting all of its rendering and layout behaviour while overriding only what it needs to customise. The class discussion showed that OOP concepts from previous courses (Introduction to Programming, DSA, Software Engineering) were present in graphics code all along.

**In Grove:** The same inheritance principle scales up to the full MVC structure. `ExplorerPanel`, `PropertyEditorPanel`, and `JsonPreviewPanel` all extend `VBox`, inheriting its layout behaviour while adding their own content and logic. `MainController` holds the single `TreeNode rootNode` that is the source of truth. No view panel ever mutates the data — they only fire callbacks. Every mutation flows through `MainController`, which updates the model, saves to disk, and refreshes the views.

---

## Maven, Project Structure, and Build — Sessions 4, 6, 7

**Course topic:** Project file conventions; Maven and `pom.xml`; Java build artifacts and what belongs on Git

Session 4 introduced the conventions that real software projects follow: a `src/` folder for source code, a `pom.xml` as the build descriptor, and a `.gitignore` that keeps generated files out of version control. The distinction between what defines a project (source, config) and what is produced by building it (bytecode, JARs) was established here.

Session 6 went deeper on Maven — how `pom.xml` acts as a single source of truth for dependencies, build configuration, and output format, making any developer's build environment reproducible from a fresh clone.

Session 7 extended this by showing how Maven orchestrates the full build lifecycle: compile `.java` to `.class` bytecode, run tests, package into a JAR. The rule about what to commit (source, `pom.xml`) versus what to gitignore (`target/`, compiled classes, packaged JARs) was explained in terms of what each file represents.

**In Grove:** The entire build is specified in a single `pom.xml` that declares one dependency (`javafx-controls 21`), the target Java version (`--release 17`), and the `javafx-maven-plugin` main class. Any developer who clones the repository and runs `mvn clean javafx:run` gets an identical environment — no manual JAR downloads, no environment-specific setup. `target/` and `.class` files are gitignored.

---

← [Code Walkthrough](Code-Walkthrough) | [Home](Home) →
