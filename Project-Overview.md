# Project Overview

← [Home](Home) | [Features and How They Work](Features-and-How-They-Work) →

---

## What Grove Is

Grove is a desktop application that lets you build, browse, and edit tree-structured data. You create folders and items, give each one a name and any number of custom properties (like key-value pairs), move things around by dragging, search through everything instantly, and see any part of the tree as JSON at any time. Every change is saved automatically — there is no Save button to forget.

The name Grove comes from what the app represents: a small, organised collection of trees. It is clean, it says what it is without being literal, and it sounds like something you would actually put on a CV.

---

## Where the Idea Came From

**Session 9 — the moment it clicked**

In Session 9, the professor walked through each group's project assignment. When he got to Group 7, he described it like this:

> *"Think of the left panel in Windows File Explorer. Each node in the tree is an object, clicking one opens it for editing, and the entire state is saved to disk so nothing is lost between sessions."*

That one sentence changed everything. The file explorer panel on the left of every Windows window is something the group had used every day for years — but nobody had ever thought of it as a tree data structure, or thought about what it would take to build one from scratch. The moment it was framed that way, it became concrete, familiar, and buildable.

**Session 11 — the concept became a plan**

By Session 11, the group had decided on the structure and the approach. The plan: a local-first JavaFX desktop app with a navigable tree on the left, a property editor in the centre, and a JSON view on the right. Everything would save automatically to disk using Java serialisation. The three-level hierarchy (Workspace → Project → Task) was the original design, later simplified to the current Folder / Item model to keep the scope manageable.

**Session 12 — first working version**

Session 12 was the first lab day. Using Claude as a scaffolding tool, the group built and tested the first working version live in class, showed it to the faculty, got approval, and committed it to GitHub. The faculty's approval after seeing a real demo was more valuable than any written specification — it confirmed the project was heading in the right direction before the team invested more time building on top of it.

**Sessions 13 onwards — making it feel like a real product**

Session 13 was planning: dark mode, drag-and-drop, and a UI redesign. The goal was to push Grove past "technically correct" into something that felt like it was made with intention — the kind of difference discussed in that same session between AI-generated interfaces and human-refined ones.

---

## What Grove Does (Plain English)

| What you do | What happens |
|:------------|:-------------|
| Click a node in the Explorer | Its name and properties open in the centre panel for editing |
| Type in the search bar | The tree filters in real time, showing only matching nodes |
| Drag a node onto a folder | It moves inside that folder |
| Drag to the edge of a row | It moves above or below that row |
| Click Export in the JSON panel | The selected node saves to a `.json` file |
| Click Import | Load a `.json` file and add it to the tree |
| Press `Ctrl+T` | The theme switches between dark and light |
| Close and reopen the app | Everything is exactly where you left it |

---

## What Grove Is Not

Grove is not a database. It is not a file manager. It does not sync to the cloud or work across multiple devices. It is a single-user desktop tool for organising structured data locally — which is exactly what the project brief asked for, and exactly what it delivers.

---

## How It Fits the Course

CSC360 uses Project-Based Learning — the group project is not a side task, it is the main thread. Grove touches almost every topic the course covers on the graphics and UI side:

- **JavaFX controls and layout** (Sessions 10, 12, 13) — the entire interface
- **2D geometric objects** (Sessions 1–3) — the SVG path icons drawn in the tree
- **Animation and interpolation** (Session 1, applied in Session 12) — the splash screen entry/exit, status label fade, copy button feedback
- **Event handling** (Session 10) — drag-and-drop, mouse events, the scene graph event model
- **CSS and colour** (Sessions 10, 13) — the light and dark themes, the colour palette
- **Recursive algorithms** (Sessions 6, 9) — tree search, cycle detection in drag-and-drop, deep copy
- **Project structure and Maven** (Sessions 4, 6, 7) — the build system and file organisation

The full mapping to course sessions is on the [Concepts from Class](Concepts-from-Class) page.

---

← [Home](Home) | [Features and How They Work](Features-and-How-They-Work) →
