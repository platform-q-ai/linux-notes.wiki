# Linux Notes — Target Architecture

**Status:** planned target architecture (not implemented). This page describes how the application is intended to be structured. Nothing here claims that code, tests, or CMake enforcement already exist.

**Product:** a faithful, **local-only** Apple Notes–style experience on Linux, built with **C++ / Qt / QML**. Three panes (folders, note list, editor), rich notes, checklists, attachments, search, autosave, and data-loss safety. No accounts, no cloud, no network-service dependencies. Original branding and assets only (no proprietary Apple assets).

Exact Apple Notes reference version and detailed feature parity are **open decisions**. This page is architecture, not a feature backlog, and does not reduce the product to plain-text CRUD.

---

## 1. Why this shape

The hard parts of a notes app — content model, folder organization, revision/dirty ordering for autosave, search semantics, storage error translation — should stay valuable regardless of UI toolkit or local store. Clean layering is used for that practical reason:

- **Domain and application are pure standard C++** (no Qt types, no SQL, no filesystem/network I/O).
- **Frameworks and I/O live at the edge** as replaceable adapters.
- **Dependencies point inward** (`#include` / link direction).
- **Ports exist only where a second implementation is real** (e.g. in-memory fake vs SQLite store, test clock, test filesystem). No speculative cloud-sync ports.
- **One composition root** wires everything; no service locator.

Non-goals: plugin systems, generic “engines”, util/manager grab-bags, imagined backends.

---

## 2. Compile-time dependencies vs runtime flow

Compile-time dependency arrows (`-->`) point **inward**. Runtime calls (`..calls..>`) cross the same seams after the composition root has bound interfaces to adapters.

```
 COMPILE-TIME (--> inward only)
 ┌─────────────────────────────────────────────┐
 │ presentation (notes::ui)                    │
 │  QML  -->  ViewModels / QAbstractListModels │
 │              -->  application use cases     │
 │                     -->  domain             │
 └─────────────────────────────────────────────┘
          adapters implement app ports
          (SqliteNoteStore, StdFsAttachmentStore, …)
          composition root (main / AppFactory)
          names all concretes; owns the graph

 RUNTIME save-note (one pass)
   QML editor ..calls..> EditorViewModel
   ViewModel  ..calls..> SaveNoteUseCase
   Use case   ..calls..> NoteWriter port
   port       ..bound..> SqliteNoteStore (worker thread)
   Result     ..queued..> main thread → models → QML
```

**Clarify three different relations:**

| Relation | Meaning |
|----------|---------|
| **Compile dependency** | Who may `#include` / link whom (matrix below). |
| **Runtime call** | Who invokes whom after wiring (use case → port → adapter). |
| **Ownership** | Who `delete`s / `unique_ptr`s whom (composition root owns adapters & use cases; QML engine owns QML objects; view-models own child list models). |

Application code never depends on test fakes. Fakes live in test-only targets and implement the same ports production adapters implement.


## 3. Layers

### 3.1 Domain (`notes::domain`)

Pure value types and invariants. No Qt, SQL, or I/O.

Representative types:

- `Note` — id, folder id, timestamps, pinned, revision, `NoteContent`
- `NoteContent` — ordered blocks: text paragraphs (inline spans), checklist blocks, attachment refs
- `ChecklistItem` — done flag + text; toggle returns a new content value
- `Folder` — id, name, parent, ordering
- `Attachment` — metadata/ref; **bytes live in the filesystem adapter**, not in the aggregate

Invariants (illustrative): content validated on construction; checklist indices in range; attachment refs non-empty; revision monotonic per note identity once assigned by application.

### 3.2 Application (`notes::app`)

Use cases orchestrate domain rules and ports. Still pure standard C++.

Representative use cases: `SaveNoteUseCase`, `LoadNoteUseCase`, `ListNotesUseCase`, `SearchNotesUseCase`, `ToggleChecklistItemUseCase`, folder create/rename/move equivalents.

**Ports are narrow and consumer-owned** (defined under `app/ports/`, shaped by callers, not by adapters):

| Port | Responsibility |
|------|----------------|
| `NoteReader` | `load(NoteId)`, `list(FolderId)` → summaries |
| `NoteWriter` | `save(Note)`, `remove(NoteId)` |
| `FolderLister` | folder tree/list reads |
| `Clock` | `now()` for stamps (testable) |
| `AttachmentStore` | `put` / `get` attachment bytes |

Rejected: one fat `NoteRepository` / `NotesService` that forces read-only callers to compile against write methods.

Application-level `Result` kinds (machine-meaningful, UI-agnostic):

`NotFound`, `ValidationFailed`, `StorageFailure`, `RevisionConflict`.

Human-readable strings are produced **only** in presentation.


### 3.3 Adapters

- `notes::adapters::db::SqliteNoteStore` — implements `NoteReader` + `NoteWriter`
- `notes::adapters::fs::StdFsAttachmentStore` — implements `AttachmentStore`
- System clock adapter implements `Clock`
- Test fakes: `notes::fakes::InMemoryNoteStore`, temp-fs attachment store, fixed clock

Adapters may use Qt SQL, SQLite, or `std::filesystem`. They include **inward** port headers to implement them. They do not own the port definitions.

**Durability (store/fs adapters, not domain):**

- **Default note store: SQLite.** Note body/metadata durability is **not** “temp-file rename of note files.” It is adapter-owned single-writer work: transactional commit (e.g. `BEGIN IMMEDIATE`), revision compare-and-swap on the base revision, and engine durability settings as proposed (WAL / synchronous pragma — open exact pins). Optional **database-file** backup generations are adapter maintenance, not a domain algorithm.
- **Attachment bytes only** use same-directory temp + `fsync` + atomic rename (and optional short file backup rotation). That FS recipe must not be misread as the whole note-save story.
- Stale-base saves rejected as `RevisionConflict`; fake and real stores both honor CAS semantics.
- Domain/application never implement rename/txn algorithms; they see ports and `Result` kinds only.

### 3.4 Presentation (`notes::ui`)

Qt-specific seam only:

- **View-models** — `QObject` + `Q_PROPERTY` + intent methods; delegate 1:1 into use cases; hold dirty flags and debounce scheduling for autosave.
- **List models** — `QAbstractListModel` per surface (folders, notes, checklist rows, attachments, search hits); read-side snapshots, not owners of source of truth.
- **QML** — views/components under `src/ui/qml/`: render and emit intent; may own pure presentation state (scroll, pane sizes, highlights). May format for display. Must not call storage, own domain aggregates, or import adapters.

No generic model-manager base beyond `QObject` / `QAbstractListModel`.

### 3.5 Composition root

Single executable entry (`main.cpp` + small `AppFactory`):

1. Resolve XDG paths and config at process start.
2. Construct adapters, then use cases (inject ports by reference / root-owned `unique_ptr`).
3. Construct view-models/list models; expose to QML engine.
4. Hook `aboutToQuit` to flush dirty notes.

No service locator, no global registry, no ambient context bag.


## 4. Dependency matrix (allowed / forbidden)

Rows depend on columns. Normative for `#include` / link review.

| from \ to        | domain | application | adapters | presentation | composition root |
|------------------|--------|-------------|----------|--------------|------------------|
| domain           | —      | forbidden   | forbidden| forbidden    | forbidden        |
| application      | allowed| —           | forbidden| forbidden    | forbidden        |
| adapters         | allowed| allowed (ports) | —    | forbidden    | forbidden        |
| presentation     | allowed| allowed     | forbidden (see ports via app) | — | forbidden |
| composition root | allowed| allowed     | allowed  | allowed      | —                |

Explicit forbidden edges:

- domain → application (domain does not know use cases)
- application / adapters → presentation (no Qt headers inward)
- presentation → concrete adapters (view-models never name `SqliteNoteStore`)
- application → concrete adapter types or test fakes
- anyone → composition root headers as a library dependency

Adapters may use Qt/SQL because they sit outside the ports they implement. The composition root may name every concrete type because it is the outermost detail.

## 5. Naming, namespaces, CMake targets (proposed)

| role | namespace | path | CMake target |
|------|----------|------|--------------|
| domain | `notes::domain` | `src/domain/` | `notes_domain` |
| application + ports | `notes::app` | `src/app/`, `src/app/ports/` | `notes_app` |
| DB adapter | `notes::adapters::db` | `src/adapters/db/` | `notes_adapters_db` |
| FS adapter | `notes::adapters::fs` | `src/adapters/fs/` | `notes_adapters_fs` |
| presentation | `notes::ui` | `src/ui/` | `notes_ui` |
| QML module | (Qt QML) | `src/ui/qml/` | part of `notes_ui` |
| test fakes | `notes::fakes` | `src/fakes/` | `notes_fakes` (tests only) |
| executable | `notes::` | `src/main.cpp`, `app_factory.*` | `notes` |
| tests | `notes::tests` | `tests/…` | `test_notes_*` |

Filesystem mirrors namespaces (`note_writer.hpp` → `notes::app::NoteWriter`). Use-case files are verb-first (`save_note_use_case.*`). Presentation types use Qt idiom: `*ViewModel`, `*ListModel`.

**Honesty:** target names do **not** enforce architecture by themselves. CMake `PUBLIC`/`PRIVATE` edges make violations visible only if the graph is maintained and checked in review/CI. That enforcement is proposed future practice, not an existing guarantee.


## 6. Annotated tree (representative files)

```
src/
├── domain/
│   ├── note.hpp                 # aggregate: id, folder, revision, timestamps, content
│   ├── note_content.hpp         # blocks: text / checklist / attachment ref
│   ├── checklist.hpp
│   ├── attachment.hpp           # metadata only; bytes outward
│   └── folder.hpp
├── app/
│   ├── ports/
│   │   ├── note_reader.hpp
│   │   ├── note_writer.hpp
│   │   ├── folder_lister.hpp
│   │   ├── clock.hpp
│   │   └── attachment_store.hpp
│   ├── save_note_use_case.hpp/.cpp
│   ├── search_notes_use_case.hpp
│   └── toggle_checklist_item_use_case.hpp
├── adapters/
│   ├── db/sqlite_note_store.*   # NoteReader + NoteWriter
│   └── fs/std_fs_attachment_store.*
├── fakes/                       # test-only target
│   └── in_memory_note_store.*
├── ui/
│   ├── folder_tree_view_model.*
│   ├── note_list_view_model.*
│   ├── note_list_model.*        # QAbstractListModel
│   ├── editor_view_model.*      # dirty + debounce
│   └── qml/
│       ├── Main.qml
│       ├── FolderPane.qml
│       ├── NoteListPane.qml
│       ├── EditorPane.qml
│       └── components/          # dumb visuals: props in, signals out
├── app_factory.hpp/.cpp         # composition root helpers
└── main.cpp
tests/
├── domain/
├── app/                         # use cases + InMemoryNoteStore + fixed Clock
├── adapters/test_note_store_contract.cpp  # same suite vs fake + real
└── ui/                          # QtTest + fakes (no SQL in UI tests)
```

## 7. SOLID mapped to files and behavior

**S — Single responsibility.**
`SaveNoteUseCase` changes when save policy changes; `SqliteNoteStore` when persistence changes; `NoteContent` when the content model changes; `EditorViewModel` when UI dirty/debounce policy changes. No `NoteManager` collapsing those reasons.

**O — Open/closed.**
A new local store backend is a new adapter implementing the same ports; `notes_app` stays closed. Wiring changes only in the composition root.

**L — Liskov substitution.**
`InMemoryNoteStore` and `SqliteNoteStore` both run one behavioral contract suite (save/load/remove, error kinds including `RevisionConflict`, revision invariants). A fake that succeeds where production must fail is an LSP break caught in the fake before it weakens use-case tests.

**I — Interface segregation.**
Callers depend on `NoteReader` / `NoteWriter` / `FolderLister` / `Clock` / `AttachmentStore` as needed — not a fat repository. Read-only UI paths never compile against `save`/`remove`.

**D — Dependency inversion.**
Ports live in `app/ports/`, owned by consumers. Adapters include inward to implement them. High-level policy does not depend on SQLite or Qt; both depend on abstractions owned by policy. Composition root performs the binding.

**Rejected patterns:** service locator; grab-bag `utils`/`managers`; ports for imaginary cloud sync; application depending on test fakes.


## 8. Save-note flow (concrete)

1. **QML** — user edits; editor binds to `EditorViewModel` properties; no storage calls.
2. **Presentation** — view-model marks dirty; debounce (~2 s idle / ~10 s max, tunable open UX); calls `SaveNoteUseCase` (synchronous API).
3. **Application** — validates `NoteContent`; stamps **revision + modified-at** via injected `Clock`; builds `Note`; calls `NoteWriter::save`.
4. **Adapter** — on storage worker: map domain → rows/files; commit note metadata (SQLite semantics); attachment bytes via fs rules; reject stale base revision → `RevisionConflict`.
5. **Return path** — completion queued to main thread; view-model clears dirty on success; list models emit `dataChanged`; QML updates badges.
6. **Failure** — `StorageFailure` / `ValidationFailed` / `RevisionConflict` stay machine kinds until presentation maps to localized text; note remains dirty; retry offered. **No silent data loss.**
7. **Conflict policy** — keep both copies (new current, prior rotated to backup); one-line UI notice.
8. **Shutdown** — `aboutToQuit` flushes pending dirty notes synchronously (root-owned hookup).

**Revision concurrency ordering (coherent end-to-end):**

- Domain holds the revision field as data; does not assign it during edits.
- Application assigns monotonic revision + timestamps at save.
- Adapter enforces base-revision match; surfaces `RevisionConflict`.
- Presentation schedules saves and tracks dirty; never invents revision numbers.
- Single-process assumption; multi-instance locking is out of scope (open).

## 9. Threading and lifetime at the Qt seam

- **Main-thread affinity:** QML, all view-models, all `QAbstractListModel`s — hard rule.
- **Off-thread I/O:** inside adapters only (dedicated worker or equivalent). Application use-case interfaces stay synchronous; asynchrony is an adapter→presentation detail. Any async boundary lives **outside** `notes_app` (prefer adapter-owned worker so application stays free of Qt).
- **Hop back:** `Qt::QueuedConnection` (or equivalent) onto the main thread before mutating models.
- **Lifetime:** root owns adapters/use cases; view-models use `QPointer`/queued slots so late completions no-op if UI died; adapters never hold raw presentation pointers; no raw `this` captures across threads.
- **Error translation once:** OS/store typed errors → application `Result` kinds → presentation strings.

## 10. Autosave and data-loss safety

- Dirty state lives in **one** place: editor view-model (QML only displays).
- Debounce in presentation; ordering stamps in application; durability in adapters.
- Failures leave the note dirty; user-visible error; no clearing dirty on failed write.
- Bounded backups where applicable; not event sourcing / CRDT (overdesign for local single-user).


## 11. XDG, attachments, packaging (edges only)

Proposed layout (outer adapters + composition root only):

| Kind | Location |
|------|----------|
| Notes DB + backups | `$XDG_DATA_HOME/<app>/` (default `~/.local/share/<app>/`) |
| Attachments | `<data>/attachments/…` (content-addressed vs note-scoped ids: open) |
| Config (pane sizes, last selection) | `$XDG_CONFIG_HOME/<app>/` |
| Caches (thumbnails, optional search index) | `$XDG_CACHE_HOME/<app>/` (deletable) |

Inward layers never receive absolute OS paths as a design dependency: the root resolves roots at startup and hands directory handles/roots to adapters. Packaging (distro package / AppImage / Flatpak) affects install paths and QML asset deployment only — open at the outer edge.

## 12. Testing strategy (proposed, not existing)

| Layer | How |
|-------|-----|
| Domain | Pure C++ tests; no Qt event loop |
| Application | Use cases + `InMemoryNoteStore` + fixed `Clock` |
| Ports / adapters | **One contract suite** run against fake **and** real store (LSP) |
| Presentation | QtTest; view-models/list models against the **same** fakes; no SQL |
| System | Optional manual/UI checks; still local-only |

Rules:

- Fake and real adapters implement the **same** port contracts.
- Application targets do **not** link `notes_fakes`; only tests do.
- No network in any test.
- Framework choice (Catch2 vs GTest, etc.) is open; do not treat a name as decided.

## 13. CMake boundary enforcement (proposed)

Illustrative link graph:

```
notes_domain          # links nothing external of note
notes_app             # → notes_domain only
notes_adapters_db     # → notes_app (+ SQLite/QtSql)
notes_adapters_fs     # → notes_app (+ filesystem)
notes_ui              # → notes_app (+ Qt/QML); never SQL
notes                 # executable: wires all
notes_fakes           # tests only
test_notes_*          # per-area executables
```

CI/review would fail illegal edges (e.g. `notes_domain` linking Qt). **Names alone enforce nothing**; maintaining `PRIVATE`/`PUBLIC` edges and checks is future work. This page does not claim those checks exist.

## 14. Technology proposals (unless later specified)

| Topic | Proposal | Notes |
|-------|----------|--------|
| Language | Modern C++ (e.g. C++20) | Open exact standard |
| UI | Qt 6 + QML | Version pin open |
| Store | SQLite for note metadata | Per-note files+index alternative open |
| Build | CMake | Presets/open |
| Tests | Catch2 or GTest + QtTest for UI | Open |
| Platform | Linux desktop | XDG |


## 15. Open decisions (concise)

1. Apple Notes reference version and detailed parity (tables, drawing, scanning, locking, etc.).
2. Exact SQLite durability pins (WAL/synchronous/backup cadence). Per-note-files store is not the default target (ports would still allow a future adapter).
3. Checklist representation details inside the editor pipeline.
4. Attachment naming: content-addressed vs note-scoped ids.
5. Autosave debounce / max-latency numbers (UX).
6. Exact C++/Qt/CMake/test-framework pins.
7. Packaging (distro / AppImage / Flatpak) at the outer edge.
8. Worker model: one shared IO queue vs per-adapter (proposal: one shared).
9. Multi-instance access to one data dir — **out of scope** for now (no invented lock port).

## 16. What this page is not

- Not a claim that the tree, tests, or CMake graph already exist or compile.
- Not an approved exhaustive feature backlog.
- Not guidance to copy proprietary Apple assets or branding.
- Not an endorsement by any architecture personality or school.
- Not a link hub to other wiki pages that do not exist yet (this Home is standalone).

---

*Planning artifacts and cross-checks used to assemble this page lived outside the source and wiki repositories. Two planner drafts were cross-checked in parallel; the coordinator reconciled port shape, naming, QML location, durability, and revision ordering before publish.*
