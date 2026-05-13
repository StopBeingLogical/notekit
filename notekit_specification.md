# NoteKit Formal Specification

**Project**: NoteKit  
**Version**: 1.0 (MVP)  
**Platform**: macOS (native, SwiftUI)  
**Language**: Swift  
**Date**: February 14, 2026

---

## 1. Executive Summary

NoteKit is a native macOS note-taking and organization tool that replicates OneNote's organizational metaphor (Notebooks → Sections → Pages) using local, portable zip-based storage. It serves as the structured knowledge repository and organization layer for captured information.

**Core Value**: Clean, distraction-free markdown editor organized by domain, with searchability and integration points for other tools in your automation ecosystem (Concierge, Castellan).

---

## 2. Purpose & Vision

### Problem Statement

OneNote's organizational structure is familiar, but:
- OneNote is bloated, slow, and unnecessary for markdown-based notes
- Current workflow lacks a clean interface for organizing structured knowledge
- Need a tool that can integrate with Concierge's task queue (appending captured info to pages)
- Markdown is the right format for longevity and portability

### Solution

NoteKit provides:
- Clean, native macOS interface
- OneNote-like organizational hierarchy (Notebooks → Sections → Pages)
- Markdown storage in portable zip files
- Search across all notebooks
- Integration points for Concierge and Castellan
- Optional standalone markdown editor mode
- ZFS-style versioning (keep snapshots, auto-purge oldest)

### Target User

Bobby (self, 1 user). Personal knowledge organization system. Not for collaboration.

---

## 3. Functional Requirements

### 3.1 Notebook Management

**REQ-NB-01**: User can create a new notebook
- Input: Notebook name
- Output: New notebook.zip file in `~/Library/Application Support/NoteKit/notebooks/`
- Auto-create metadata.json and notebook-structure.json
- Default: empty (no sections or pages)

**REQ-NB-02**: User can open/close notebooks
- Multiple notebooks can be open concurrently
- Open notebooks appear as tabs in the main window
- Switching tabs shows the notebook's section/page structure
- State persists across app restarts (remember open notebooks)

**REQ-NB-03**: User can rename a notebook
- Rename the .zip file
- Rename the internal notebook name in metadata.json

**REQ-NB-04**: User can delete a notebook
- Confirmation dialog (prevent accidents)
- Deletes the notebook.zip file
- Closes any open tabs for that notebook

**REQ-NB-05**: User can load arbitrary markdown files as "editor tabs"
- File → Open → select .md file
- File appears as a tab alongside notebooks
- Context-sensitive: indicate it's a loose file (not in notebook structure)
- Can edit and save back to original location

**REQ-NB-06**: User can import a markdown file into a notebook
- Right-click on section → Import File
- Choose .md file from disk
- Ask: "Create new page or append to existing page?"
  - New page: name the page, import content
  - Append: select target page, append with clear delimiter
- Confirmation before importing

**REQ-NB-07**: User can export a page to disk
- Right-click page → Export to Markdown
- Choose location, save as .md file

### 3.2 Section Management

**REQ-SEC-01**: User can create sections within a notebook
- Sections are folders in the notebook zip structure
- Input: Section name
- Auto-create section.json metadata
- Section appears in outline view

**REQ-SEC-02**: User can rename sections
- In-place edit or dialog
- Updates section.json and folder name

**REQ-SEC-03**: User can delete sections
- Confirmation dialog
- Removes entire section folder (and all pages in it)

**REQ-SEC-04**: User can reorder sections
- Drag-and-drop in outline, or
- Right-click → Move Up/Move Down
- Updates notebook-structure.json

### 3.3 Page Management

**REQ-PAGE-01**: User can create pages within sections
- Input: Page name
- Output: {page-name}.md file in section folder
- Auto-create with default markdown header (# {page-name})
- Opens immediately in editor

**REQ-PAGE-02**: User can edit pages
- Full markdown editor (not WYSIWYG)
- Keyboard shortcuts: Cmd+S to save
- Visual indicator: unsaved changes (dot on tab)
- Syntax highlighting for markdown

**REQ-PAGE-03**: User can rename pages
- Right-click page → Rename
- Renames .md file and updates references

**REQ-PAGE-04**: User can delete pages
- Right-click → Delete
- Confirmation dialog
- Removes .md file from notebook

**REQ-PAGE-05**: User can move pages between sections
- Drag-and-drop page to section, or
- Right-click → Move to Section
- Moves .md file to target section folder

**REQ-PAGE-06**: User can view page list for a section
- Outline view shows all pages under a section
- Click to open in editor

### 3.4 Editor

**REQ-EDIT-01**: Markdown editor
- Syntax highlighting (code blocks, headers, bold, italic, links)
- No WYSIWYG rendering (plain text editor)
- Line numbers (optional toggle)
- Word count display

**REQ-EDIT-02**: Save behavior
- Cmd+S to save
- Auto-save on loss of focus (editor loses focus → auto-save)
- Visual indicator on tab: unsaved changes

**REQ-EDIT-03**: Multi-tab editing
- Notebooks and loose .md files as tabs
- Context-sensitive tabs (show indicator if file is outside notebook)
- Close tab button on each tab
- Keyboard: Cmd+W to close current tab

**REQ-EDIT-04**: Basic text operations
- Undo/Redo (Cmd+Z / Cmd+Shift+Z)
- Find/Replace (Cmd+F / Cmd+H)
- Select All (Cmd+A)
- Cut/Copy/Paste (Cmd+X / Cmd+C / Cmd+V)

---

## 4. Integration Requirements

### 4.1 Concierge Integration

**REQ-INT-CONC-01**: Append target for Concierge note task
- Concierge can POST to NoteKit API (or write directly to zip):
  - `{ notebook: "Work", section: "Projects", page: "Project X", content: "...", source: "concierge_task_id" }`
- NoteKit creates new page or appends with header:
  ```
  ## [Appended by Concierge] [timestamp] [task_id]
  {content}
  ```

**REQ-INT-CONC-02**: Confidence-based routing
- If Concierge is confident about target (>80%): direct append
- If uncertain (<80%): queue in approval system, show user targets
- User confirms → NoteKit appends

### 4.2 Castellan Integration (Future)

**REQ-INT-CAST-01**: Castellan output target
- Castellan classifies inbox items → NoteKit pages
- File appends to inbox-processing/inbox dump folder
- Castellan creates page in NoteKit inbox section
- User reviews and confirms

---

## 5. Search Functionality

**REQ-SEARCH-01**: Full-text search
- Cmd+F or menu: Edit → Find
- Search across all open notebooks
- Uses `grep` or `rg` subprocess (search logic)
- Returns results with breadcrumb: `Notebook > Section > Page`
- Shows preview (2-3 lines of context)

**REQ-SEARCH-02**: Search results interface
- List view of results (like VS Code search)
- Click result → Opens page in editor, jumps to location
- If page already open → shifts focus to that tab
- Close search panel (Escape or click X)

**REQ-SEARCH-03**: Search implementation
- Extract notebook zip to temp directory
- Run `grep -r "{query}" temp/`
- Parse output → breadcrumb view
- Clean up temp directory after search

---

## 6. Versioning & Snapshots

**REQ-VER-01**: Snapshot on close
- When notebook is closed: snapshot entire notebook.zip to `.notebook-name/{version}/`
- Timestamp: `v001_2026-02-14_143022`, `v002_2026-02-14_153045`, etc.
- Keep version metadata: timestamp, line count, page count

**REQ-VER-02**: Snapshot on significant changes
- Define "significant" as: >X% diff since last snapshot or >Y minutes since last
- Store diff threshold: maybe 10% of content changed
- Or simpler: user hits Cmd+Shift+S for manual snapshot

**REQ-VER-03**: Auto-purge old snapshots
- Keep last N versions (configurable, default 50)
- When creating new snapshot and count exceeds N: delete oldest

**REQ-VER-04**: Restore from snapshot
- Right-click notebook → Version History
- Show list of snapshots with timestamps
- Select version → "Restore to this version"
- Confirmation dialog (irreversible)
- Creates new snapshot of current state before restoring

**REQ-VER-05**: Storage location
- `~/.notebook-name/` hidden folder for snapshots
- Example: `~/.dev-notes/v001_timestamp/dev-notes.zip`

---

## 7. Non-Functional Requirements

### 7.1 Performance

**REQ-PERF-01**: Responsiveness
- Open notebook: <500ms
- Search across 100 pages: <2s
- Save page: <100ms
- UI remains responsive during file I/O (background threads)

**REQ-PERF-02**: File sizes
- Notebook zip should be <50MB for reasonable use
- Snapshots: keep last 50 versions (user controls purging)

### 7.2 Reliability

**REQ-REL-01**: Data integrity
- Zip files are atomic (write to temp, rename on success)
- No partial writes or corruption
- On app crash: auto-recover last saved state

**REQ-REL-02**: Error handling
- Invalid zip: show error, offer to recover from snapshot
- Disk full: warn user, don't create snapshot
- File locked (by another process): queue operations, retry

### 7.3 User Experience

**REQ-UX-01**: Keyboard shortcuts
- Cmd+N: New notebook
- Cmd+O: Open notebook/file
- Cmd+S: Save current page
- Cmd+Shift+S: Manual snapshot
- Cmd+W: Close current tab
- Cmd+F: Find/Search
- Cmd+H: Find and Replace

**REQ-UX-02**: Visual hierarchy
- Outline view: Notebooks > Sections > Pages
- Current notebook/section/page highlighted
- Tab bar: shows all open notebooks + loose files
- Editor: clean, markdown-focused interface

**REQ-UX-03**: No feature creep (v1)
- Single font (monospace, configurable size)
- Light/Dark mode support (macOS system setting)
- No themes, custom colors, or styling
- No rich text, only markdown
- No cloud sync
- No collaboration
- No mobile/iPad (v1)

---

## 8. Data Model

### 8.1 File Structure

```
notebook-name.zip
├── metadata.json          # Notebook-level metadata
├── notebook-structure.json # Hierarchy definition
└── sections/
    ├── section-1/
    │   ├── section.json
    │   ├── page-1.md
    │   ├── page-2.md
    │   └── page-n.md
    └── section-2/
        ├── section.json
        └── page-1.md

.notebook-name/           # Version snapshots (hidden)
├── v001_2026-02-14_143022/
│   ├── notebook-name.zip
│   ├── metadata.json     # Snapshot metadata
│   └── manifest.json     # Stats: page count, size, lines
├── v002_2026-02-14_153045/
│   └── ...
```

### 8.2 Metadata Format

**metadata.json** (notebook level):
```json
{
  "name": "Dev Notes",
  "created": "2026-02-14T14:30:00Z",
  "modified": "2026-02-14T15:30:00Z",
  "version": "1.0",
  "sectionCount": 3,
  "pageCount": 12
}
```

**section.json** (per section):
```json
{
  "name": "Architecture",
  "created": "2026-02-14T14:35:00Z",
  "pageCount": 4,
  "pages": [
    "design-patterns.md",
    "system-overview.md"
  ]
}
```

**notebook-structure.json** (hierarchy):
```json
{
  "sections": [
    {
      "id": "arch",
      "name": "Architecture",
      "pages": ["design-patterns.md", "system-overview.md"]
    },
    {
      "id": "impl",
      "name": "Implementation",
      "pages": ["api-design.md", "database-schema.md"]
    }
  ]
}
```

**Page**: Just a `.md` file with markdown content. No metadata needed (filename is the name).

### 8.3 Storage Location

- Notebooks: `~/Library/Application Support/NoteKit/notebooks/`
- Snapshots: `~/.notebook-name/` (hidden folders)
- Preferences: `~/Library/Preferences/com.personal.notekit.plist`

---

## 9. Acceptance Criteria

### 9.1 MVP (Minimum Viable Product)

**Sprint 1: Core Data Model & File I/O**
- [ ] Create notebook (.zip with metadata.json, notebook-structure.json)
- [ ] Open notebook (read from zip, load structure)
- [ ] Create sections (add folder to zip, update structure)
- [ ] Create pages (add .md file to section, update structure)
- [ ] Save and close notebook (write zip file, clean up)
- [ ] Load arbitrary .md file and display in editor

**Sprint 2: UI (SwiftUI)**
- [ ] Window: tab bar for open notebooks
- [ ] Sidebar: outline view (Notebooks > Sections > Pages)
- [ ] Main editor: syntax-highlighted markdown editor
- [ ] Status bar: page title, word count, unsaved indicator
- [ ] Menu bar: File, Edit, View menus

**Sprint 3: Editing & Page Ops**
- [ ] Edit pages (keyboard input, syntax highlighting)
- [ ] Save pages (Cmd+S, auto-save on blur)
- [ ] Rename pages/sections/notebooks
- [ ] Delete pages/sections (with confirmation)
- [ ] Move pages between sections
- [ ] Page preview in outline (?)

**Sprint 4: Search & Navigation**
- [ ] Search UI (find bar, results list)
- [ ] Subprocess grep/rg against notebook zip
- [ ] Display results with breadcrumb
- [ ] Click result → open page and jump to location

**Sprint 5: Versioning**
- [ ] Snapshot on close (create version folder with .zip + metadata)
- [ ] Manual snapshot (Cmd+Shift+S)
- [ ] Auto-purge old snapshots (keep last 50)
- [ ] Version history view (list snapshots)
- [ ] Restore from snapshot (with confirmation)

### 9.2 Post-MVP (v1.1+)

- [ ] Concierge integration (API endpoint or direct file write)
- [ ] Auto-save on significant changes
- [ ] Diff-based snapshots (track what changed)
- [ ] iPad version (SwiftUI cross-platform)
- [ ] App Store publishing
- [ ] Full-text index (faster search)
- [ ] Custom snippet templates
- [ ] Markdown rendering preview mode (toggle)
- [ ] Castellan integration (inbox organization)

---

## 10. Technical Architecture

### 10.1 Swift Frameworks

- **SwiftUI**: UI framework (views, navigation, state)
- **Foundation**: File I/O, URL handling, JSON encoding
- **Archive** (Swift package): Zip file handling
- **Combine**: Reactive state management (if needed)

### 10.2 Code Structure

```
NoteKit/
├── NoteKitApp.swift                 # @main entry point
├── Models/
│   ├── Notebook.swift               # Notebook struct
│   ├── Section.swift                # Section struct
│   ├── Page.swift                   # Page struct
│   └── AppState.swift               # Global app state
├── Views/
│   ├── ContentView.swift             # Main window
│   ├── SidebarView.swift             # Outline view
│   ├── EditorView.swift              # Editor tab
│   ├── SearchView.swift              # Search UI
│   └── VersionHistoryView.swift      # Snapshot list
├── Services/
│   ├── NotebookManager.swift         # Zip I/O, create/open/save
│   ├── SearchService.swift           # grep subprocess, result parsing
│   ├── VersioningService.swift       # Snapshots, restoration
│   └── FileService.swift             # General file ops
├── Utilities/
│   ├── Constants.swift               # Paths, defaults
│   ├── Extensions.swift              # String, URL helpers
│   └── Helpers.swift                 # General utilities
└── Resources/
    └── Localizable.strings            # User-facing strings
```

### 10.3 Key Workflows

**Open Notebook**:
1. User selects notebook.zip
2. NotebookManager reads zip → deserialize JSON structures
3. Load into AppState (Notebook, Sections, Pages)
4. SwiftUI renders outline and empty editor
5. Cache zip path and state

**Save Page**:
1. User hits Cmd+S in editor
2. Editor captures text from TextEditor view
3. NotebookManager writes updated .md file to zip
4. Re-serialize notebook-structure.json
5. Write zip to disk (atomic: temp → rename)
6. Clear unsaved indicator

**Search**:
1. User enters query in find bar
2. SearchService extracts notebook zip to temp
3. Subprocess: `grep -r "{query}" temp/`
4. Parse output: map file path → notebook/section/page
5. Show results list with previews
6. User clicks result
7. Open page tab, jump to location, clean up temp

**Snapshot on Close**:
1. User closes notebook tab
2. VersioningService captures current notebook.zip
3. Create `~/.notebook-name/v{N}_{timestamp}/notebook-name.zip`
4. Write manifest (timestamp, stats)
5. Count snapshots, delete oldest if > 50
6. Remove notebook from AppState

---

## 11. Out of Scope (v1)

- Cloud sync (Dropbox, iCloud, etc.)
- Collaboration / multi-user
- Mobile / iPad version (v1)
- Rich text formatting (markdown only)
- Templates or snippets
- Themes or custom UI styling
- Password protection / encryption
- Markdown preview rendering
- Git integration
- API server (local process only, no network)
- Tagging / cross-notebook links
- Backlinks / graph view

---

## 12. Success Criteria

**Project is successful when:**
1. Can create, open, save notebooks with sections and pages
2. Can edit markdown in clean, distraction-free editor
3. Can search across all notebooks with usable results
4. Can version and restore from snapshots
5. Can integrate with Concierge (append to pages)
6. Can use as general markdown editor (loose files)
7. No crashes or data loss after 100+ edits
8. Meets performance targets (open <500ms, search <2s)
9. Code is clean, documented, and ready for expansion

---

## Appendix A: Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Cmd+N | New Notebook |
| Cmd+O | Open Notebook / File |
| Cmd+S | Save Current Page |
| Cmd+Shift+S | Manual Snapshot |
| Cmd+W | Close Current Tab |
| Cmd+F | Find / Search |
| Cmd+H | Find & Replace |
| Cmd+Z | Undo |
| Cmd+Shift+Z | Redo |
| Cmd+A | Select All |
| Cmd+X | Cut |
| Cmd+C | Copy |
| Cmd+V | Paste |
| Escape | Close Search Panel |

---

## Appendix B: Glossary

| Term | Definition |
|------|-----------|
| **Notebook** | Top-level container (like OneNote notebook), stored as .zip file |
| **Section** | Folder within notebook (like OneNote section) |
| **Page** | Markdown file within section (like OneNote page) |
| **Snapshot** | Versioned copy of entire notebook.zip with timestamp |
| **Metadata** | JSON files storing structure and timestamps |
| **Tab** | Open editor for notebook or loose .md file |
| **Append** | Add content to existing page (from Concierge) |

---

## Appendix C: Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-02-14 | Initial specification, MVP scope |

