# Project Overview

← [Home](Home) | [Features and How They Work](Features-and-How-They-Work) →

---

## Purpose

The Tree Object Editor was built as the Group 7 course project for **CSC360 — Computer Graphics and Digital Image Processing** at Ahmedabad University (Monsoon 2026). The task specification was:

> *Write a JavaFX program with a tree of objects, with support for editing each object.*

The deliverable is a full-featured desktop application that satisfies this through:

- A visual tree explorer with search, drag-and-drop, and a right-click context menu
- A live property editor (key-value table with inline editing)
- A real-time JSON preview of any selected subtree, with import/export to disk
- A persistent dark/light theme system
- Auto-save after every structural change

---

## Scope

| In scope | Out of scope |
|:---------|:-------------|
| JavaFX 21 desktop UI | Web or mobile deployment |
| CRUD on tree nodes (folders and items) | Undo / redo history |
| Key-value properties per node | Binary or image node data |
| JSON export / import | Network sync or cloud storage |
| Dark and light themes | User authentication |
| Java serialisation persistence | SQL / database backend |

---

## How It Fits the Course

CSC360 runs on Project-Based Learning. Sessions 12–14 of the course outline cover **JavaFX** (FXML, controls, custom components, dynamic layouts) using *Pro JavaFX 8*, Chapter 3. The project applies every JavaFX construct from those sessions — custom component composition, the `TreeView` control, CSS theming, animations, drag-and-drop — and extends them with a hand-written JSON parser, a recursive tree data model, and a full MVC architecture.

Earlier sessions also connect directly:

- **Sessions 1–3** (2D geometric objects, coordinate systems) → SVG path icons and drop-zone coordinate math
- **Session 2** (animation and interpolation) → `FadeTransition` and `PauseTransition` for UI feedback
- **Sessions 4–6** (line and curve algorithms, recursive thinking) → recursive tree-walk methods
- **Sessions 8–10** (areas, text, colour models) → CSS theming and colour palette design

Full mappings are on the [Concepts from Class](Concepts-from-Class) page.

---

← [Home](Home) | [Features and How They Work](Features-and-How-They-Work) →
