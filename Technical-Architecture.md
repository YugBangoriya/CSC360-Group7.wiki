# Technical Architecture

← [Features and How They Work](Features-and-How-They-Work) | [Setup and Run Guide](Setup-and-Run-Guide) →

---

## The Big Picture

Grove is split into three layers that never overlap:

- **Data (Model)** — the actual tree of nodes. It knows nothing about buttons, panels, or colours. It just holds names, properties, and children.
- **Visuals (View)** — the three panels the user sees. They draw things on screen and report what the user did, but they never change the data themselves.
- **Logic (Controller)** — the bridge. It receives actions from the view, updates the data, saves to disk, and tells the view what to redraw.

This pattern is called MVC (Model-View-Controller). It keeps each layer focused on one job, which makes the code easier to understand and change.

---

## Tech Stack

| Layer | Technology | Why |
|:------|:-----------|:----|
| Language | Java 17 | Course requirement; stable long-term support |
| UI Framework | JavaFX 21 | Modern Java UI toolkit; covered in Sessions 10–13 |
| Build tool | Apache Maven 3.x + `javafx-maven-plugin` 0.0.8 | Dependency management covered in Sessions 4, 6, 7 |
| Styling | CSS (no FXML) | All layout is programmatic Java, not Scene Builder |
| Persistence | Java Object Serialisation | Simple, no external library needed |
| JSON | Hand-written formatter + recursive descent parser | Applied learning from recursive algorithm sessions |
| Theme preference | `java.util.prefs.Preferences` | Platform-native; no config file to manage |

Only one external dependency is declared: `javafx-controls`. It transitively pulls `javafx-base` and `javafx-graphics`. No other third-party library is used anywhere.

---

## File and Folder Structure

```
CSC360-Group7/
├── pom.xml                            ← Maven build config
├── README.md
├── docs/
│   ├── sample-data/acme-tech.json     ← 25-node sample tree for import testing
│   └── screenshots/                   ← dark, light, search, copy-feedback
└── src/main/
    ├── Main.java                      ← plain launcher (sidesteps IDE module-path issue)
    ├── App.java                       ← window, top bar, theme button, Ctrl+T shortcut
    ├── SplashScreen.java              ← startup animation screen
    ├── controller/
    │   └── MainController.java        ← every data mutation lives here
    ├── model/
    │   ├── TreeNode.java              ← one node: id, name, folder flag, children, properties
    │   └── PropertyEntry.java         ← one row of the property table (observable fields)
    ├── view/
    │   ├── ExplorerPanel.java         ← left: TreeView, search, toolbar, D&D, context menu
    │   ├── PropertyEditorPanel.java   ← centre: name field + editable key-value TableView
    │   └── JsonPreviewPanel.java      ← right: JSON display + Copy / Export / Import
    ├── util/
    │   ├── PersistenceUtil.java       ← save/load ~/tree_data.ser; default tree factory
    │   ├── JsonFormatter.java         ← TreeNode → pretty-printed JSON string
    │   ├── JsonParser.java            ← JSON string → TreeNode tree (recursive descent)
    │   └── ThemeManager.java          ← CSS swap + platform preference storage
    └── resources/styles/
        ├── dark-theme.css             ← Navy Terracotta palette
        └── light-theme.css            ← Warm Sand palette
```

---

## MVC Layer Diagram

```mermaid
graph TD
    subgraph Entry
        MA[Main.java]
        AP[App.java]
        SS[SplashScreen.java]
    end

    subgraph Controller
        MC[MainController]
    end

    subgraph View
        EP[ExplorerPanel]
        PEP[PropertyEditorPanel]
        JPP[JsonPreviewPanel]
    end

    subgraph Model
        TN[TreeNode]
        PE[PropertyEntry]
    end

    subgraph Util
        JF[JsonFormatter]
        JP[JsonParser]
        PU[PersistenceUtil]
        TM[ThemeManager]
    end

    MA --> AP
    AP --> SS
    SS -- "onComplete callback" --> AP
    AP --> MC
    AP --> TM

    MC --> EP
    MC --> PEP
    MC --> JPP
    MC --> TN
    MC --> PU
    MC --> JF
    MC --> JP

    EP -- "callbacks: onAdd, onRename,\nonDelete, onDuplicate, onMove" --> MC
    PEP -- "callbacks: onEdited, onSave" --> MC
    JPP -- "callbacks: onExport, onImport" --> MC

    TN -- "children / properties" --> TN
    PU -- "load / save" --> TN
    JF -- "format(TreeNode)" --> JPP
    JP -- "parse(String)" --> TN
    TM -- "attach(Scene)" --> AP
```

**Key rule:** the View panels never touch the data directly. They call callbacks. The Controller receives every callback, does whatever the data needs, and tells the view what to update.

---

## Data Flow — When You Edit a Node

```mermaid
sequenceDiagram
    actor You
    participant PEP as PropertyEditorPanel
    participant MC as MainController
    participant TN as TreeNode
    participant PU as PersistenceUtil
    participant JPP as JsonPreviewPanel

    You->>PEP: type in name field or property table
    PEP->>MC: fireEdited() → onEdited callback
    MC->>PEP: reads current name + properties
    MC->>TN: setName() / setProperties()
    MC->>PU: save(rootNode) → writes ~/tree_data.ser
    MC->>JPP: setJson(JsonFormatter.format(current))
    JPP-->>You: JSON preview updates live
```

---

## Data Flow — When You Drag and Drop

```mermaid
sequenceDiagram
    actor You
    participant Cell as TreeCell (source)
    participant DB as Dragboard
    participant Target as TreeCell (target)
    participant EP as ExplorerPanel
    participant MC as MainController

    You->>Cell: starts drag
    Cell->>DB: stores node UUID
    Cell->>EP: stores draggedItem reference

    You->>Target: hovers
    Target->>EP: positionFor() → ABOVE / INTO / BELOW
    Target->>EP: isValidDrop() → true / false
    Target-->>You: shows drop indicator (CSS class)

    You->>Target: releases
    Target->>MC: onMove(dragged, target, position)
    MC->>MC: removes from old parent, inserts at new position
    MC->>EP: mirrors change in TreeItem hierarchy
    MC->>MC: autoSave()
```

---

## Startup Flow

```mermaid
sequenceDiagram
    participant Main
    participant App
    participant SS as SplashScreen
    participant MC as MainController

    Main->>App: launch()
    App->>SS: new SplashScreen(callback).show()
    SS-->>SS: animateIn() — fade + scale entry
    SS-->>SS: Timeline fills progress bar over 3s
    SS-->>SS: animateOut() — fade exit
    SS->>App: onComplete callback fires
    App->>MC: new MainController()
    App-->>App: builds window, shows Stage
```

---

← [Features and How They Work](Features-and-How-They-Work) | [Setup and Run Guide](Setup-and-Run-Guide) →
