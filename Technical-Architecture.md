# Technical Architecture

← [Features and How They Work](Features-and-How-They-Work) | [Setup and Run Guide](Setup-and-Run-Guide) →

---

## Tech Stack

| Layer | Technology |
|:------|:-----------|
| Language | Java 17 |
| UI Framework | JavaFX 21 (`javafx-controls`) |
| Build | Apache Maven 3.x + `javafx-maven-plugin` 0.0.8 |
| Styling | Plain CSS (no FXML; all layout is programmatic Java) |
| Persistence | Java Object Serialisation (`tree_data.ser` in `~/`) |
| JSON | Hand-written formatter + recursive descent parser |
| Theme preference | `java.util.prefs.Preferences` (platform-native) |

Only `javafx-controls` is declared as a Maven dependency — it transitively pulls `javafx-base` and `javafx-graphics`. No other third-party library is used anywhere in the project.

---

## File and Folder Structure

```
CSC360-Group7/
├── pom.xml
├── README.md
├── docs/
│   ├── screenshots/
│   │   ├── shot_dark.png
│   │   ├── shot_light.png
│   │   ├── shot_search.png
│   │   └── shot_copy_feedback.png
│   └── sample-data/
│       └── acme-tech.json          ← exportable copy of the default tree
└── src/main/
    ├── java/com/treeapp/
    │   ├── Main.java               ← plain launcher (avoids IDE module-path error)
    │   ├── App.java                ← JavaFX Application; builds the window
    │   ├── controller/
    │   │   └── MainController.java ← all data mutations; wires the three panels
    │   ├── model/
    │   │   ├── TreeNode.java       ← data node: id, name, isFolder, children, properties
    │   │   └── PropertyEntry.java  ← one property-table row (JavaFX StringProperty fields)
    │   ├── view/
    │   │   ├── ExplorerPanel.java       ← left panel: TreeView, search, toolbar, D&D, context menu
    │   │   ├── PropertyEditorPanel.java ← centre panel: name field + editable TableView
    │   │   └── JsonPreviewPanel.java    ← right panel: read-only TextArea + Copy/Export/Import
    │   └── util/
    │       ├── JsonFormatter.java   ← TreeNode → pretty JSON string (recursive)
    │       ├── JsonParser.java      ← JSON string → TreeNode tree (recursive descent)
    │       ├── PersistenceUtil.java ← save/load ~/tree_data.ser; default tree factory
    │       └── ThemeManager.java    ← CSS stylesheet swap + Preferences persistence
    └── resources/
        └── styles/
            ├── dark-theme.css       ← Navy Terracotta palette
            └── light-theme.css      ← Warm Sand palette
```

---

## MVC Layer Diagram

```mermaid
graph TD
    subgraph Entry
        MA[Main.java]
        AP[App.java]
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
    AP --> MC
    AP --> TM

    MC --> EP
    MC --> PEP
    MC --> JPP
    MC --> TN
    MC --> PU
    MC --> JF
    MC --> JP

    EP -- "onAdd / onRename / onDelete\nonDuplicate / onMove callbacks" --> MC
    PEP -- "onEdited / onSave callbacks" --> MC
    JPP -- "onExport / onImport callbacks" --> MC

    TN -- "read" --> MC
    TN -- "children / properties" --> TN

    PU -- "load / save" --> TN
    JF -- "format(TreeNode)" --> JPP
    JP -- "parse(String)" --> TN
    TM -- "attach(Scene)" --> AP
```

**Key design rule:** the View panels only draw things and report user actions. Every change to `TreeNode` data happens exclusively in `MainController`. This is a strict MVC separation — no panel mutates the model directly.

---

## Data Flow — User Edit Cycle

```mermaid
sequenceDiagram
    actor User
    participant PEP as PropertyEditorPanel
    participant MC as MainController
    participant TN as TreeNode (model)
    participant PU as PersistenceUtil
    participant JPP as JsonPreviewPanel

    User->>PEP: types in name field or property table
    PEP->>MC: fireEdited() → onEdited callback
    MC->>PEP: getNodeName() + getEntries()
    MC->>TN: setName() / setProperties()
    MC->>PU: save(rootNode) → writes ~/tree_data.ser
    MC->>JPP: setJson(JsonFormatter.format(current))
    JPP-->>User: JSON preview updates live
```

---

## Data Flow — Drag and Drop

```mermaid
sequenceDiagram
    actor User
    participant Cell as TreeCell (source)
    participant DB as Dragboard
    participant TargetCell as TreeCell (target)
    participant EP as ExplorerPanel
    participant MC as MainController

    User->>Cell: starts drag
    Cell->>DB: puts node UUID
    Cell->>EP: sets draggedItem reference

    User->>TargetCell: hovers over cell
    TargetCell->>EP: positionFor() → DropPosition
    TargetCell->>EP: isValidDrop() → boolean
    TargetCell-->>User: shows drop indicator (CSS class)

    User->>TargetCell: releases drag
    TargetCell->>MC: onMove(dragged, target, position)
    MC->>MC: removes from old parent; inserts at new position
    MC->>EP: mirrors change in TreeItem hierarchy
    MC->>MC: autoSave()
```

---

## Module Relationships

```mermaid
graph LR
    Main --> App
    App --> MainController
    App --> ThemeManager

    MainController --> ExplorerPanel
    MainController --> PropertyEditorPanel
    MainController --> JsonPreviewPanel
    MainController --> PersistenceUtil
    MainController --> JsonFormatter
    MainController --> JsonParser

    ExplorerPanel --> TreeNode
    PropertyEditorPanel --> PropertyEntry
    JsonPreviewPanel --> JsonFormatter

    PersistenceUtil --> TreeNode
    JsonFormatter --> TreeNode
    JsonParser --> TreeNode

    PropertyEntry -.->|"JavaFX StringProperty binding"| PropertyEditorPanel
```

---

← [Features and How They Work](Features-and-How-They-Work) | [Setup and Run Guide](Setup-and-Run-Guide) →
