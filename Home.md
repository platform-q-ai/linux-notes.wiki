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
- **Ports exist only where a second implementation is real** (e.g. in-memory fake vs SQLite store, test clock, test filesystem). No speculative cloud-sync ports or speculative application “services.”
- **One composition root** wires everything; no service locator.
- **Presentation is an incoming adapter** (Qt/QML driving the app). It lives under top-level `src/presentation/` (`src/presentation/qt/`, `src/presentation/qml/`) for discoverability for at-a-glance discoverability, not because it is an inward core layer.

Non-goals: plugin systems, generic “engines”, util/manager grab-bags, imagined backends, interface-per-class ceremony, one CMake target per use case.

---

## 2. Compile-time dependencies vs runtime flow

Compile-time dependency arrows (`-->`) point **inward**. Runtime calls (`..calls..>`) cross the same seams after the composition root has bound interfaces to adapters.

```
 COMPILE-TIME (--> inward only)
 ┌──────────────────────────────────────────────────────────┐
 │ presentation (notes::presentation) — incoming adapter    │
 │  QML --> ViewModels / models --> use_case_dispatcher     │
 │           --> application use cases --> domain           │
 └──────────────────────────────────────────────────────────┘
          persistence/attachments/system adapters
          implement application port headers only
          desktop composition root (main / composition_root)
          names all concretes; owns the graph + IO strand

 RUNTIME save-note (one pass)
   QML editor ..calls..> EditorViewModel
   ViewModel  ..posts..> UseCaseDispatcher (presentation)
   Dispatcher ..runs on shared IO worker..> SaveNote (sync UC)
   Use case   ..calls..> NoteWriter port (sync)
   port       ..bound..> SqliteNoteStore
   Result     ..queued..> main thread → view-model → models → QML
```

**Clarify three different relations:**

| Relation | Meaning |
|----------|---------|
| **Compile dependency** | Who may `#include` / link whom (matrix below). |
| **Runtime call** | Who invokes whom after wiring (dispatcher → use case → port → adapter). |
| **Ownership** | Who `delete`s / `unique_ptr`s whom (composition root owns adapters, use cases, dispatcher/IO worker; QML engine owns QML objects; view-models own child list models). |

Application code never depends on test fakes. Fakes live under `tests/support/` and implement the same ports production adapters implement.


## 3. Layers

### 3.1 Domain (`notes::domain`)

Pure value types and invariants. No Qt, SQL, or I/O. Organized by aggregate area under `src/domain/` for clarity; namespaces need not mirror every subdirectory literally (e.g. `notes::domain::Note` is fine even if the file lives under `domain/notes/`).

Representative types (paired `.hpp`/`.cpp` beside each other where implementation exists; `.*` means the pair, not a literal extension):

- `Note` — `note_id`, folder id, timestamps, pinned, revision, `NoteContent`
- `NoteContent` — ordered blocks: text paragraphs (inline spans), checklist blocks, attachment refs
- `ChecklistItem` — done flag + text; toggle returns a new content value
- `Folder` — `folder_id`, name, parent, ordering
- `Attachment` — opaque `attachment_id` + metadata/ref; **bytes live in the filesystem adapter**, not in the aggregate

Invariants (illustrative): content validated on construction; checklist indices in range; attachment refs non-empty; revision monotonic per note identity once assigned by application.

### 3.2 Application (`notes::application`)

Use cases orchestrate domain rules and ports. Still pure standard C++. Files live under `src/application/use_cases/…` with **verb-first names and no redundant `_use_case` suffix** (the folder already says use case), e.g. `save_note.*`, `search_notes.*`.

Representative use cases: `CreateNote`, `LoadNote`, `SaveNote`, `SearchNotes`, `ToggleChecklistItem`, `CreateFolder`, `RenameFolder`, `AttachFile`. The annotated tree is **representative, not exhaustive** (e.g. move-folder or list-notes may exist without every file being drawn).

**Ports are narrow and consumer-owned** (defined under `src/application/ports/`, shaped by callers, not by adapters):

| Port | Responsibility |
|------|----------------|
| `NoteReader` | `load(NoteId)`, `list(FolderId)` → summaries |
| `NoteWriter` | `save(Note)`, `remove(NoteId)` |
| `NoteSearcher` | search query execution surface; **query semantics owned by application**; index/FTS details owned by the adapter |
| `FolderReader` | folder tree/list/load reads |
| `FolderWriter` | folder mutations (create/rename/… as needed by use cases) |
| `Clock` | `now()` for stamps (testable) |
| `AttachmentStore` | `put` / `get` attachment bytes by opaque id |

Rejected: one fat `NoteRepository` / `NotesService` that forces read-only callers to compile against write methods; interface-per-class on every entity; speculative cloud ports.

Application-level `Result` / error kinds (declared with application code, e.g. `src/application/result.hpp`): machine-meaningful, UI-agnostic — `NotFound`, `ValidationFailed`, `StorageFailure`, `RevisionConflict`.

Human-readable strings are produced **only** in presentation.

### 3.3 Adapters (outgoing)

Outgoing adapters implement **application port headers only** (see matrix). They may use SQLite, `std::filesystem`, or OS clocks. They do not own port definitions.

- `notes::adapters::persistence` — `sqlite_note_store.*`, `sqlite_folder_store.*`, `sqlite_note_search.*`, `migrations/`
- `notes::adapters::attachments` — `filesystem_attachment_store.*`
- `notes::adapters::system` — `system_clock.*`, `xdg_storage_paths.*`

Test fakes are **not** production adapters: `tests/support/fakes/in_memory_note_store.*`, `fixed_clock.*` (and peers as needed).

**Durability (store/fs adapters, not domain):**

- **Default note store: SQLite.** Note body/metadata durability is **not** “temp-file rename of note files.” It is adapter-owned single-writer work: **transactional commit** (e.g. `BEGIN IMMEDIATE`), revision compare-and-swap on the base revision, and engine durability settings as proposed (WAL / synchronous pragma — open exact pins). Optional **database-file** backup generations are adapter maintenance, not a domain algorithm.
- **Attachment bytes only** use same-directory temp + `fsync` + atomic rename (and optional short file backup rotation). That FS recipe must not be misread as the whole note-save story. Attachment put/get failure handling stays honest at the adapter/`Result` boundary (partial put must not leave silent orphan metadata without a surfaced `StorageFailure` / compensating path proposed at implementation time).
- Stale-base saves rejected as `RevisionConflict`; fake and real stores both honor CAS semantics.
- Domain/application never implement rename/txn algorithms; they see ports and `Result` kinds only.

### 3.4 Presentation (incoming adapter, `notes::presentation`)

Qt/QML is an **incoming adapter**: it drives use cases from the outside. A top-level `src/presentation/` folder exists so humans find UI code quickly; architecturally it is still an edge, not a peer of domain policy.

- **View-models** (`presentation/qt/view_models/`) — `QObject` + `Q_PROPERTY` + intent methods; hold dirty flags and debounce scheduling for autosave; **do not block the GUI thread** on port I/O.
- **List models** (`presentation/qt/models/`) — `QAbstractListModel` per surface; read-side snapshots, not owners of source of truth.
- **Mapping** (`presentation/qt/mapping/note_content_document_mapper.*`) — **presentation-only** owner of Qt edit-surface / `QTextDocument` (or equivalent) ↔ `NoteContent` or small command DTOs. Use cases accept/return domain values or application DTOs only. **No `QTextDocument` / Qt document types in domain or application.**
- **Execution** (`presentation/qt/execution/use_case_dispatcher.*`) — posts pure synchronous use-case/port work onto **one shared serialized IO worker**, then queues value results back to the main thread (`Qt::QueuedConnection` or equivalent). This is the non-blocking delivery owner. **Adapter-internal off-thread I/O does not secretly make a direct main-thread sync use-case call non-blocking.**
- **QML** (`presentation/qml/`) — `Main.qml`, `panes/` (`FolderPane`, `NoteListPane`, `EditorPane`), `components/`: render and emit intent; may own pure presentation state (scroll, pane sizes, highlights). May format for display. Must not call storage, own domain aggregates, run business rules, or import outgoing adapters.

Presentation **may** use domain value types for mapping/display. It **must not** bypass use cases for timestamps, revision assignment, or persistence.

No generic model-manager base beyond `QObject` / `QAbstractListModel`.

### 3.5 Composition root (`src/desktop/`)

Single executable entry (`main.cpp` + `composition_root.*`):

1. Resolve XDG paths and config at process start (via system adapter helpers).
2. Construct outgoing adapters, then use cases (inject ports by reference / root-owned `unique_ptr`).
3. Construct `UseCaseDispatcher` + the shared IO worker strand; construct view-models/list models; expose to QML engine.
4. Hook `aboutToQuit` to **flush dirty notes on the same serialized IO strand** as normal saves, then join/stop the worker cleanly.

No service locator, no global registry, no ambient context bag. Root owns lifetimes of adapters, use cases, dispatcher, and worker.


## 4. Dependency matrix (allowed / forbidden)

Rows depend on columns. Normative for `#include` / link review.

| from \ to        | domain | application | adapters | presentation | composition root |
|------------------|--------|-------------|----------|--------------|------------------|
| domain           | —      | forbidden   | forbidden| forbidden    | forbidden        |
| application      | allowed| —           | forbidden| forbidden    | forbidden        |
| adapters         | allowed| **port headers only** | — | forbidden | forbidden |
| presentation     | allowed (values/display) | allowed (use cases + ports as needed) | forbidden | — | forbidden |
| composition root | allowed| allowed     | allowed  | allowed      | —                |

**Adapters → application** means **consume port headers only** (and domain types those ports need). Adapters must not compile against use-case headers. An optional CMake `notes_app_ports` **INTERFACE** target can make that edge honest; **linking a target does not magically hide headers** — include paths and review/CI still matter.

Explicit forbidden edges:

- domain → application (domain does not know use cases)
- application / adapters → presentation (no Qt headers inward)
- presentation → concrete outgoing adapters (view-models never name `SqliteNoteStore`)
- application → concrete adapter types or test fakes
- anyone → composition root headers as a library dependency
- presentation bypass of use cases for revision/timestamp/persistence writes

Adapters may use Qt SQL / SQLite / filesystem because they sit outside the ports they implement. The composition root may name every concrete type because it is the outermost detail.

## 5. Naming, namespaces, CMake targets (proposed)

Human at-a-glance clarity matters. Prefer **~one target per meaningful boundary**, not per folder and not per use case. Namespaces should be consistent; they need **not** rigidly mirror every directory segment.

| role | namespace (proposed) | path | CMake target |
|------|---------------------|------|--------------|
| domain | `notes::domain` | `src/domain/` | `notes_domain` |
| application use cases | `notes::application` | `src/application/use_cases/` | `notes_app` |
| application ports | `notes::application` (ports) | `src/application/ports/` | `notes_app` and/or optional `notes_app_ports` (INTERFACE) |
| application result | `notes::application` | `src/application/result.hpp` | part of `notes_app` / ports |
| SQLite persistence | `notes::adapters::persistence` | `src/adapters/persistence/sqlite/` | `notes_adapters_sqlite` |
| attachments FS | `notes::adapters::attachments` | `src/adapters/attachments/` | `notes_adapters_attachments` |
| system | `notes::adapters::system` | `src/adapters/system/` | `notes_adapters_system` |
| presentation | `notes::presentation` | `src/presentation/` | `notes_presentation` |
| QML module | (Qt QML) | `src/presentation/qml/` | part of `notes_presentation` |
| desktop / exe | `notes::` | `src/desktop/main.cpp`, `composition_root.*` | `notes` |
| test fakes | `notes::testing` / local test ns | `tests/support/fakes/` | test-only (e.g. `notes_test_support`) |
| contracts | `notes::tests` | `tests/contracts/` | `test_notes_*` contract executables |
| tests | `notes::tests` | `tests/…` | `test_notes_*` |

Presentation types use Qt idiom: `*ViewModel`, list `*Model`. Port and use-case type names stay free of framework suffixes.

**Honesty:** target names do **not** enforce architecture by themselves. CMake `PUBLIC`/`PRIVATE`/`INTERFACE` edges make violations visible only if the graph is maintained and checked in review/CI. That enforcement is proposed future practice, not an existing guarantee. Optional `notes_app_ports` improves honesty; it is not a magic header firewall.

## 6. Annotated tree (representative files)

`.*` denotes the usual paired header/source beside each other, not a literal filename character. This tree is a **representative subset** for orientation — not a scaffold mandate and not an exhaustive inventory of every use case or port method.

```
src/
├── domain/
│   ├── notes/
│   │   ├── note.*
│   │   ├── note_id.hpp
│   │   ├── note_content.*
│   │   └── checklist.*
│   ├── folders/
│   │   ├── folder.*
│   │   └── folder_id.hpp
│   └── attachments/
│       ├── attachment.*
│       └── attachment_id.hpp          # opaque id
├── application/
│   ├── result.hpp                     # Result / error kinds
│   ├── ports/
│   │   ├── notes/
│   │   │   ├── note_reader.hpp
│   │   │   ├── note_writer.hpp
│   │   │   └── note_searcher.hpp
│   │   ├── folders/
│   │   │   ├── folder_reader.hpp
│   │   │   └── folder_writer.hpp
│   │   ├── attachments/
│   │   │   └── attachment_store.hpp
│   │   └── clock.hpp
│   └── use_cases/
│       ├── notes/
│       │   ├── create_note.*
│       │   ├── load_note.*
│       │   ├── save_note.*
│       │   ├── search_notes.*
│       │   └── toggle_checklist_item.*
│       ├── folders/
│       │   ├── create_folder.*
│       │   └── rename_folder.*
│       └── attachments/
│           └── attach_file.*
├── adapters/
│   ├── persistence/
│   │   └── sqlite/
│   │       ├── sqlite_note_store.*
│   │       ├── sqlite_folder_store.*
│   │       ├── sqlite_note_search.*
│   │       └── migrations/
│   ├── attachments/
│   │   └── filesystem_attachment_store.*
│   └── system/
│       ├── system_clock.*
│       └── xdg_storage_paths.*
├── presentation/                      # src/presentation — incoming adapter (qt + qml)
│   ├── qt/                            # src/presentation/qt
│   │   ├── view_models/
│   │   │   ├── folder_tree_view_model.*
│   │   │   ├── note_list_view_model.*
│   │   │   └── editor_view_model.*
│   │   ├── models/
│   │   │   ├── folder_tree_model.*
│   │   │   └── note_list_model.*
│   │   ├── mapping/
│   │   │   └── note_content_document_mapper.*
│   │   └── execution/
│   │       └── use_case_dispatcher.*
│   └── qml/
│       ├── Main.qml
│       ├── panes/
│       │   ├── FolderPane.qml
│       │   ├── NoteListPane.qml
│       │   └── EditorPane.qml
│       └── components/
└── desktop/
    ├── main.cpp
    └── composition_root.*
tests/
├── domain/
├── application/
│   └── use_cases/                     # UC tests + support fakes + fixed clock
├── adapters/
├── presentation/
├── contracts/
│   └── note_store_contract.*          # same suite vs fake + real
└── support/
    ├── fakes/
    │   └── in_memory_note_store.*
    └── fixed_clock.*
```


## 7. SOLID mapped to files and behavior

**S — Single responsibility.**
`SaveNote` (under `application/use_cases/notes/`) changes when save policy changes; `sqlite_note_store` when persistence changes; `NoteContent` when the content model changes; `EditorViewModel` when UI dirty/debounce policy changes; `note_content_document_mapper` when the Qt document ↔ content mapping changes; `use_case_dispatcher` when delivery/threading policy at the UI edge changes. No `NoteManager` collapsing those reasons.

**O — Open/closed.**
A new local store backend is a new adapter implementing the same ports; `notes_app` stays closed. Wiring changes only in `composition_root`.

**L — Liskov substitution.**
`InMemoryNoteStore` (`tests/support/fakes/`) and `SqliteNoteStore` both run one behavioral contract suite in `tests/contracts/` (save/load/remove, error kinds including `RevisionConflict`, revision invariants). A fake that succeeds where production must fail is an LSP break caught in the fake before it weakens use-case tests.

**I — Interface segregation.**
Callers depend on `NoteReader` / `NoteWriter` / `NoteSearcher` / `FolderReader` / `FolderWriter` / `Clock` / `AttachmentStore` as needed — not a fat repository and not one interface per domain class. Read-only UI paths never compile against `save`/`remove`.

**D — Dependency inversion.**
Ports live under `application/ports/`, owned by consumers. Outgoing adapters include **inward port headers only** to implement them. High-level policy does not depend on SQLite or Qt; both depend on abstractions owned by policy. Composition root performs the binding. Presentation depends inward on application/domain but remains an edge adapter.

**Rejected patterns:** service locator; grab-bag `utils`/`managers`; ports for imaginary cloud sync; application depending on test fakes; interface-per-class ceremony; separate CMake target per use case; speculative application services.

## 8. Save-note flow (concrete)

1. **QML** — user edits; editor binds to `EditorViewModel` properties; no storage calls; no domain aggregate ownership.
2. **Presentation mapping** — `note_content_document_mapper` translates the Qt edit surface ↔ `NoteContent` (or a small save command DTO). Qt document types stop at this mapper.
3. **Presentation scheduling** — view-model marks dirty; debounce (~2 s idle / ~10 s max, tunable open UX); **posts** save work to `UseCaseDispatcher` (does not call the use case synchronously on the GUI thread).
4. **Dispatcher / IO worker** — on the shared serialized IO strand, run pure `SaveNote` (synchronous API, no Qt types).
5. **Application** — validates `NoteContent`; stamps **revision + modified-at** via injected `Clock`; builds `Note`; calls `NoteWriter::save`. On `RevisionConflict`, **application owns keep-both recovery policy** (orchestrate “new current + preserve prior” using port primitives); adapter only detects CAS failure and performs durable operations it is asked to perform.
6. **Adapter** — map domain → rows/files; **transactional** note metadata commit (SQLite semantics); attachment bytes via fs rules; reject stale base revision → `RevisionConflict`.
7. **Return path** — dispatcher queues a value `Result` to the main thread; view-model clears dirty on success; list models emit `dataChanged`; QML updates badges. Presentation may show a one-line notice after keep-both recovery; it does not invent recovery policy.
8. **Failure** — `StorageFailure` / `ValidationFailed` / `RevisionConflict` stay machine kinds until presentation maps to localized text; note remains dirty unless application policy completed a deliberate recovery path; retry offered when appropriate. **No silent data loss.**
9. **Shutdown** — `aboutToQuit` asks the dispatcher to **flush pending dirty notes on the same IO strand**, then shuts the worker down; root owns lifetime.

**Revision concurrency ordering (coherent end-to-end):**

- Domain holds the revision field as data; does not assign it during edits.
- Application assigns monotonic revision + timestamps at save; owns keep-both policy after conflict.
- Adapter enforces base-revision match (CAS); surfaces `RevisionConflict`; performs durable writes/transactions only.
- Presentation schedules saves, tracks dirty, maps display values; never invents revision numbers; never bypasses use cases for persistence.
- Single-process assumption; multi-instance locking is out of scope (open).

## 9. Threading and lifetime at the Qt seam

- **Main-thread affinity:** QML, all view-models, all `QAbstractListModel`s — hard rule.
- **Use cases and ports stay synchronous and Qt-free.** They must remain callable from a plain worker without a GUI event loop.
- **Non-blocking delivery owner:** `presentation/qt/execution/use_case_dispatcher.*` (wired by `composition_root`). View-models **post** work; they **must not** block the GUI thread waiting on port I/O.
- **One shared serialized IO worker** runs pure use-case + port calls. Prefer this over “each adapter invents its own hidden async API.”
- **Important rejection:** off-thread work **inside** an outgoing adapter does **not** make a direct main-thread `ViewModel → UseCase → Port` synchronous call non-blocking. Without the dispatcher (or equivalent outer delivery), the GUI still blocks on the sync call stack.
- **Hop back:** `Qt::QueuedConnection` (or equivalent) onto the main thread before mutating models; carry values/`Result`, not Qt types from core.
- **Lifetime:** root owns adapters, use cases, dispatcher, and worker; view-models use `QPointer`/queued slots so late completions no-op if UI died; adapters never hold raw presentation pointers; no raw `this` captures across threads.
- **Shutdown flush:** same strand as saves; then join worker.
- **Error translation once:** OS/store typed errors → application `Result` kinds → presentation strings.

## 10. Autosave and data-loss safety

- Dirty state lives in **one** place: editor view-model (QML only displays).
- Debounce in presentation; ordering stamps and conflict recovery policy in application; durability in adapters; delivery via dispatcher.
- Failures leave the note dirty unless a deliberate application recovery path completed; user-visible error; no clearing dirty on failed write.
- Bounded backups where applicable; not event sourcing / CRDT (overdesign for local single-user).

## 11. XDG, attachments, packaging (edges only)

Proposed layout (system adapter + composition root only):

| Kind | Location |
|------|----------|
| Notes DB + backups | `$XDG_DATA_HOME/<app>/` (default `~/.local/share/<app>/`) |
| Attachments | `<data>/attachments/…` (content-addressed vs note-scoped ids: open; domain still uses opaque `attachment_id`) |
| Config (pane sizes, last selection) | `$XDG_CONFIG_HOME/<app>/` |
| Caches (thumbnails, optional search index) | `$XDG_CACHE_HOME/<app>/` (deletable) |

Inward layers never receive absolute OS paths as a design dependency: the root resolves roots at startup (via `xdg_storage_paths`) and hands directory handles/roots to adapters. Packaging (distro package / AppImage / Flatpak) affects install paths and QML asset deployment only — open at the outer edge.

## 12. Testing strategy (proposed, not existing)

| Layer | How |
|-------|-----|
| Domain | Pure C++ tests under `tests/domain/`; no Qt event loop |
| Application | Use cases under `tests/application/use_cases/` + `tests/support/fakes` + `fixed_clock` |
| Ports / adapters | **One contract suite** in `tests/contracts/` run against fake **and** real store (LSP) |
| Presentation | QtTest under `tests/presentation/`; view-models/list models/mapper/dispatcher against support fakes; no SQL |
| System | Optional manual/UI checks; still local-only |

Rules:

- Fake and real adapters implement the **same** port contracts.
- Production application/adapter targets do **not** link test support/fakes; only tests do. Contracts sit outside production dependencies.
- No network in any test.
- Framework choice (Catch2 vs GTest, etc.) is open; do not treat a name as decided.

## 13. CMake boundary enforcement (proposed)

Illustrative link graph (~one target per meaningful boundary):

```
notes_domain                 # no Qt/SQL
notes_app_ports              # optional INTERFACE — port headers (+ domain as needed)
notes_app                    # use cases → domain (+ ports)
notes_adapters_sqlite        # → port headers only (+ SQLite/QtSql as needed)
notes_adapters_attachments   # → port headers only (+ filesystem)
notes_adapters_system        # → port headers only (+ OS)
notes_presentation           # → notes_app (+ Qt/QML); never SQL; never concrete stores
notes                        # executable desktop: wires all + owns IO strand
notes_test_support           # tests only (fakes, fixed clock)
test_notes_*                 # per-area / contract executables
```

CI/review would fail illegal edges (e.g. `notes_domain` linking Qt, adapters including use-case headers). **Names alone enforce nothing**; maintaining `PRIVATE`/`PUBLIC`/`INTERFACE` edges and checks is future work. This page does not claim those checks exist. Linking `notes_app_ports` does not by itself hide non-port headers.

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
3. Checklist representation details inside the editor pipeline (mapper owns Qt surface; wire format details remain open).
4. Attachment naming: content-addressed vs note-scoped ids (opaque `attachment_id` in domain either way).
5. Autosave debounce / max-latency numbers (UX).
6. Exact C++/Qt/CMake/test-framework pins.
7. Packaging (distro / AppImage / Flatpak) at the outer edge.
8. Worker model: **one shared IO queue via `use_case_dispatcher`** (chosen proposal); per-adapter hidden async APIs rejected as the primary story.
9. Multi-instance access to one data dir — **out of scope** for now (no invented lock port).

## 16. What this page is not

- Not a claim that the tree, tests, or CMake graph already exist or compile.
- Not an approved exhaustive feature backlog.
- Not guidance to copy proprietary Apple assets or branding.
- Not an endorsement by any architecture personality or school.
- Not a link hub to other wiki pages that do not exist yet (this Home is standalone).
- Not a requirement for interface-per-class design or per-use-case build targets.

---

*Planning artifacts and cross-checks used to assemble this page lived outside the source and wiki repositories. Remediation applied an approved folder-tree direction and review seam corrections (delivery dispatcher, editor mapper, ports-only adapters, search/folder ports, conflict policy ownership, test-support layout) while preserving the local-only product intent.*
