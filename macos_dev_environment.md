# macOS Development Environment Setup & Workflow

**Audience**: You're new to macOS development. This explains the entire toolchain, conventions, and how to iterate.

**Goal**: Understand the development environment, how to build/run code, and optimize iteration speed.

---

## Part 1: The Toolchain Overview

### What You Need

macOS development requires:

1. **Xcode** - IDE (only choice, provided by Apple)
2. **Swift** - Language (included with Xcode)
3. **SwiftUI** - UI framework (included with Xcode)
4. **Git** - Version control (included with Xcode)
5. **macOS SDK** - System frameworks (included with Xcode)

**Total download**: ~15GB. One-time setup.

### Installation

**Install Xcode**:
1. App Store → Search "Xcode"
2. Click "Install" (or already installed on your Mac)
3. Wait 15-30 minutes
4. Open Terminal: `xcode-select --install` (installs command-line tools)

**Verify installation**:
```bash
swift --version
# Swift version 5.9.x (or newer)

xcodebuild -version
# Xcode 15.x (or newer)
```

---

## Part 2: Xcode Fundamentals

### What is Xcode?

Xcode = Apple's IDE (Integrated Development Environment)

**Includes**:
- Code editor
- Project navigator
- Build system
- Debugger
- UI designer (Interface Builder)
- Simulators
- Documentation viewer

**Alternative**: VS Code with Swift extensions (lightweight, but less integrated)

**For NoteKit**: Use Xcode. It's purpose-built for macOS, and SwiftUI integration is best here.

### Xcode Window Layout

```
┌─────────────────────────────────────────────────────────┐
│ Xcode Menu (File, Edit, View, Product, Window, Help)    │
├──────────┬──────────────────────────┬──────────────────┤
│ Project  │ Code Editor              │ Inspector Panel  │
│ Navigator│ (center - where you code)│ (right side)     │
│ (left)   │                          │                  │
│          │                          │                  │
│          │ Build output, console    │                  │
│          │ (bottom, toggleable)     │                  │
└──────────┴──────────────────────────┴──────────────────┘
```

**Key panels** (toggle with buttons on right side):

| Icon | Panel | Purpose |
|------|-------|---------|
| 📄 | Project Navigator | See files, folders, targets |
| 🔍 | Search Navigator | Find text across project |
| ⚠️ | Issue Navigator | Build errors, warnings |
| 🔵 | Debug Navigator | Breakpoints, variables during debugging |
| ▶️ | Breakpoints Navigator | Manage breakpoints |
| 📦 | Test Navigator | Unit tests |
| 📋 | Inspector | File properties, build settings |

---

## Part 3: Creating a SwiftUI Project

### Option A: Xcode GUI (Recommended for Learning)

1. **Open Xcode** (Applications → Xcode, or `open /Applications/Xcode.app`)
2. **File → New → Project** (or Cmd+Shift+N)
3. **Select template**:
   - Choose "macOS" tab
   - Select "App" template (not "Command Line Tool")
   - Click "Next"

4. **Configure project**:
   - **Product Name**: `NoteKit`
   - **Team**: None (personal project)
   - **Organization Identifier**: `com.personal` (or your domain)
   - **Language**: Swift
   - **User Interface**: SwiftUI (important!)
   - Click "Next"

5. **Choose location**: `/Volumes/Shuttle/projects/notekit/` (your working drive)
6. **Create**

### Option B: Command Line (Faster)

```bash
cd /Volumes/Shuttle/projects/notekit

# Create Swift package
swift package init --type executable --name NoteKit

# Or use xcodebuild
xcodebuild -project NoteKit.xcodeproj -scheme NoteKit -configuration Debug
```

### Project Structure (After Creation)

```
NoteKit/
├── NoteKit.xcodeproj/          # Project file (Xcode's config)
│   ├── project.pbxproj         # Don't edit manually
│   ├── xcshareddata/
│   └── xcuserdata/             # User-specific settings
├── NoteKit/                    # Source code folder
│   ├── NoteKitApp.swift        # @main entry point
│   ├── ContentView.swift       # Main UI view
│   └── Assets.xcassets/        # Images, icons
├── NoteKitTests/               # Unit tests
├── .gitignore
└── README.md
```

---

## Part 4: Xcode Project Structure & Conventions

### Swift Package vs Xcode Project

**Swift Package**:
- Pure Swift (no UI designer)
- Portable, simpler
- Good for libraries

**Xcode Project** (.xcodeproj):
- Full integration with SwiftUI designer
- Can use Interface Builder
- Better for macOS/iOS apps
- What Xcode creates by default

**For NoteKit**: Use Xcode Project (already set up with GUI when you create from template).

### Code Organization Conventions

**macOS Swift Convention** (used industry-wide):

```
NoteKit/
├── NoteKit/                    # Main source folder
│   ├── NoteKitApp.swift        # @main entry point
│   ├── Views/
│   │   ├── ContentView.swift   # Main window view
│   │   ├── SidebarView.swift
│   │   ├── EditorView.swift
│   │   └── SearchView.swift
│   ├── Models/
│   │   ├── Notebook.swift
│   │   ├── Section.swift
│   │   ├── Page.swift
│   │   └── AppState.swift
│   ├── Services/
│   │   ├── NotebookManager.swift
│   │   ├── SearchService.swift
│   │   ├── VersioningService.swift
│   │   └── FileService.swift
│   ├── Utilities/
│   │   ├── Constants.swift
│   │   ├── Extensions.swift
│   │   └── Helpers.swift
│   └── Assets.xcassets/
│       └── (images, colors, icons)
└── NoteKitTests/
    └── (unit tests)
```

**Why this structure**:
- **Views/** - UI components
- **Models/** - Data structures
- **Services/** - Business logic (file I/O, search, etc.)
- **Utilities/** - Helper functions
- **Assets/** - Images, icons, app resources

**Naming conventions**:
- **Files**: PascalCase (NotebookManager.swift, not notebook_manager.swift)
- **Classes/Structs**: PascalCase (Notebook, Section, Page)
- **Variables/Functions**: camelCase (selectedNotebook, createPage())
- **Constants**: camelCase (defaultFontSize, maxNotebooks)
- **Enums**: PascalCase (NotebookError, SearchStatus)

---

## Part 5: Swift Compilation & Build Process

### Is Swift Compiled or Interpreted?

**Swift is Compiled** (not interpreted).

| Aspect | Swift | PHP | PowerShell |
|--------|-------|-----|-----------|
| **Type** | Compiled | Interpreted | Interpreted |
| **Compilation** | To machine code (via LLVM) | Just-in-time at runtime | Just-in-time at runtime |
| **Binary** | .app bundle (executable) | Source code (.php files) | Source code (.ps1 scripts) |
| **Performance** | Fast (native machine code) | Slower (interpreted) | Slower (interpreted) |
| **Distribution** | Send .app file | Send .php source | Send .ps1 source |

### Build Process

```
Source Code (.swift files)
    ↓
Xcode Compiler (LLVM backend)
    ↓
Intermediate Representation (IR)
    ↓
Machine Code (.o object files)
    ↓
Linker (links libraries)
    ↓
Executable Binary
    ↓
Packaged as .app Bundle
    ↓
Run on macOS
```

**Key insight**: When you change code → recompile → can run immediately (no interpreter overhead).

### Build Targets & Schemes

**Target**: What you're building (your app).

**Scheme**: How to build it (Debug vs Release configuration).

**In Xcode**:
- **Product → Scheme → Edit Scheme** (configure Debug/Release)
- **Debug**: Includes symbols, slower, can debug
- **Release**: Optimized, faster, smaller, no debug symbols

---

## Part 6: Iteration Workflow (The Core Dev Loop)

### The Development Cycle

```
1. Edit code
   ↓
2. Build (Cmd+B)
   ↓
3. Run (Cmd+R) OR Build & Run
   ↓
4. Test manually
   ↓
5. Fix bugs / Add features
   ↓
Repeat
```

### Building & Running

**Option A: One Command**
```
Cmd+R  →  Builds + Runs app
```

**Option B: Separate**
```
Cmd+B  →  Build only (check for errors, don't run)
Cmd+Shift+R  →  Run without building (only if already built)
```

**Build time**: 
- First build: 30-60 seconds (full compilation)
- Incremental builds (after small changes): 2-5 seconds
- Apple's LLVM is fast

### Debugging During Run

When you press Cmd+R:

1. Xcode builds your code
2. Launches the app
3. App runs with debug symbols attached
4. Xcode attaches debugger

**While app is running**:
- Set breakpoints (click line number)
- App pauses at breakpoint
- Inspect variables in Debug Console
- Step through code (Step Over, Step Into)
- Continue execution (play button)

**Debug shortcuts**:
- `po variable` (print object in console)
- `p variable` (print value)
- `l` (list current code)

---

## Part 7: SwiftUI Iteration & Preview

### SwiftUI Canvas (Live Preview)

**What**: See UI changes without running full app.

**How to enable**:
1. Open a .swift file with a View struct
2. Right side of editor: **Resume** button (or Editor → Canvas)
3. SwiftUI renders a live preview automatically

**When it updates**:
- You change SwiftUI code → preview updates automatically
- Much faster than running full app

**Example**:
```swift
struct ContentView: View {
    var body: some View {
        VStack {
            Text("Hello")
                .font(.title)
        }
    }
}

#Preview {
    ContentView()
}
```

**Preview renders instantly** (no waiting for full app build).

### Why Previews Matter

| Task | Traditional | With Preview |
|------|-------------|--------------|
| Style a button | Build app (30s) → click button → change code → rebuild | Edit code (instant) → see change in preview |
| Test layout | Build app → run → check layout → change → rebuild | Edit code → preview updates immediately |
| Try colors | Build app → test → change code → rebuild | Edit code → color updates in preview |

**For NoteKit**: Use previews heavily for UI iteration.

---

## Part 8: Xcode Shortcuts (Workflow Essentials)

| Shortcut | Action | Why |
|----------|--------|-----|
| **Cmd+B** | Build project | Check for errors |
| **Cmd+R** | Build & Run | Start app with debugger |
| **Cmd+K** | Clear console | Clean output |
| **Cmd+Shift+Y** | Toggle Debug Console | See print statements |
| **Cmd+Shift+0** | Documentation | Look up API |
| **Cmd+Shift+J** | Show in Project Navigator | Find current file |
| **Cmd+Option+0** | Inspector Panel | View file settings |
| **Cmd+Shift+C** | Create Breakpoint | Pause execution |
| **Cmd+Option+I** | Interface Builder | Design UI visually |
| **Cmd+,** | Preferences | Settings |

---

## Part 9: Interface Builder (Optional UI Designer)

### What is Interface Builder?

Visual UI designer built into Xcode. You can design UIs by dragging elements instead of code.

**For SwiftUI**: You can use it, but most developers write SwiftUI code directly (cleaner, more flexible).

**For NoteKit**: Skip Interface Builder. Code your UI in SwiftUI directly (you have the spec, code is cleaner).

---

## Part 10: Testing & Debugging

### Running Your App

```
Cmd+R  →  Builds & runs app
```

**What happens**:
1. Code compiles
2. App bundle created (.app file)
3. Copied to `/Applications/` (temp location)
4. Launched
5. Debugger attached (you can breakpoint, inspect variables)

### Debugging Features

**Breakpoints**:
```swift
// Click on line number to set breakpoint
let notebook = Notebook(name: "Dev")  // Execution pauses here
```

**Print Debugging**:
```swift
print("Notebook: \(notebook)")  // Appears in Debug Console
```

**Console Commands** (while paused at breakpoint):
```
po notebook                    # Print object
p notebook.name               # Print property
l                             # List code at current point
n                             # Step over (next line)
s                             # Step into (into function)
c                             # Continue execution
```

### Unit Tests

Xcode creates `NoteKitTests/` folder automatically.

**Run tests**: Cmd+U

**Example test**:
```swift
import XCTest

class NotebookTests: XCTestCase {
    func testCreateNotebook() {
        let notebook = Notebook(name: "Test")
        XCTAssertEqual(notebook.name, "Test")
    }
}
```

**For NoteKit v1**: Focus on manual testing. Tests are useful later.

---

## Part 11: Package Dependencies

### Adding External Packages

**What**: Use other people's code (like Archive for zip handling).

**How**:
1. **File → Add Packages** (or Cmd+Shift+A)
2. Paste GitHub URL: `https://github.com/weichsel/ZIPFoundation`
3. Select version (usually "Up to Next Major Version")
4. Click "Add to Project"
5. Select target: NoteKit
6. Click "Add Package"

**Using it**:
```swift
import ZIPFoundation  // At top of file

// Now use the library
try archive.addEntry(...)
```

### Common Packages for NoteKit

| Package | Purpose | URL |
|---------|---------|-----|
| **Archive** | Zip file handling | https://github.com/weichsel/ZIPFoundation |
| **KeychainAccess** | Secure storage | https://github.com/kishikawakatsumi/KeychainAccess |
| **Combine** | Reactive streams | Built-in (Foundation) |

---

## Part 12: Workflow Optimization

### Iteration Loop (Development Cycle)

**Fast iteration** = key to productivity.

**Optimal workflow**:

1. **Edit code** in Xcode
2. **Preview changes** in SwiftUI Canvas (instant feedback)
3. **Cmd+B** to build & check errors
4. **Cmd+R** to run and manually test
5. **Use Cmd+Shift+Y** to see print statements
6. **Set breakpoints** where needed (click line number)
7. **Continue from step 1**

### Time Estimates

| Action | Time |
|--------|------|
| Full build (clean) | 30-60s |
| Incremental build (1 file changed) | 2-5s |
| SwiftUI preview update | <1s |
| App launch with debugger | 5-10s |

### Performance Tips

**Faster iteration**:
- Use SwiftUI previews for UI work (skip running app)
- Build in Debug mode (faster compilation, slower runtime)
- Use incremental builds (don't clean unless necessary)
- Organize code into small files (faster incremental compilation)

**For large builds**:
- Product → Build For → Running (Cmd+B in background)
- Keeps editor responsive while building

---

## Part 13: Source Control Integration

### Git in Xcode

Xcode has built-in Git support.

**Initialize repo**:
```bash
cd /Volumes/Shuttle/projects/notekit
git init
```

**In Xcode**:
1. **Source Control → Repositories** shows Git status
2. **Source Control → Commit...** (Cmd+Option+C)
3. **Source Control → Push** (Cmd+Option+Shift+X)

**For NoteKit**: You'll push to Forgejo (once set up), which mirrors to GitHub.

---

## Part 14: Code Organization Best Practices

### File Organization

**Keep files focused**:
- One View per file (ContentView.swift)
- One Model per file (Notebook.swift, Section.swift)
- Group related utilities (Constants.swift, Extensions.swift)

**Use folders** in Xcode:
- Right-click folder → New File
- Files appear in both Xcode navigator and filesystem

### Naming Files

**Convention**: Match struct/class name

```swift
// File: NotebookManager.swift
class NotebookManager {
    // ...
}

// File: ContentView.swift
struct ContentView: View {
    // ...
}
```

### Code Comments

```swift
// MARK: - Public Methods
func openNotebook() { }

// MARK: - Private Methods
private func readZip() { }

// MARK: - UI
struct ContentView: View { }
```

**Why MARK**: Makes code navigation easier (Cmd+Shift+O shows structure).

---

## Part 15: Common Issues & Solutions

### Issue: "Cannot find module 'Archive'"

**Cause**: Package not installed.

**Solution**:
1. File → Add Packages
2. Add the Archive package
3. Clean build: Cmd+Shift+K then Cmd+B

### Issue: "Build fails with cryptic error"

**Solution**:
1. Look at Issue Navigator (left side, ⚠️ icon)
2. Click on error to see details
3. Most common: missing import, typo, type mismatch

### Issue: "SwiftUI Preview not showing"

**Solution**:
1. Make sure file has a `struct X: View { var body: some View { } }`
2. Add `#Preview { ContentView() }` at bottom of file
3. Click Resume in Canvas panel (right side)

### Issue: "App crashes with 'Fatal error'"

**Solution**:
1. Check console (Cmd+Shift+Y)
2. Look for error message
3. Set breakpoint where it crashes
4. Run with debugger (Cmd+R)
5. Inspect variables in Debug Console

---

## Part 16: Development Setup for NoteKit

### Your Specific Setup

**Location**: `/Volumes/Shuttle/projects/notekit/`

**Git**:
```bash
cd /Volumes/Shuttle/projects/notekit
git init
git config user.name "Bobby"
git config user.email "your@email.com"
```

**Xcode Project**:
1. Create new Xcode project (see Part 3)
2. Save to `/Volumes/Shuttle/projects/notekit/`
3. Language: Swift
4. User Interface: SwiftUI
5. Open in Xcode: File → Open (or `open NoteKit.xcodeproj`)

**Folder structure** (after Xcode creates it):
```
/Volumes/Shuttle/projects/notekit/
├── NoteKit.xcodeproj/
├── NoteKit/
│   ├── NoteKitApp.swift
│   ├── ContentView.swift
│   ├── Assets.xcassets/
│   ├── Views/         (you create these)
│   ├── Models/        (you create these)
│   └── Services/      (you create these)
├── NoteKitTests/
└── .gitignore
```

**First steps**:
1. Create folders (right-click in Project Navigator → New Group)
2. Move ContentView.swift to Views/ folder
3. Create Models/, Services/, Utilities/ folders
4. Start building according to spec

---

## Part 17: Mental Model Summary

### What Happens When You Code in Xcode

```
You edit Swift code
    ↓
Press Cmd+B or Cmd+R
    ↓
Xcode compiles to machine code (LLVM)
    ↓
Creates .app bundle
    ↓
Launches app
    ↓
You test manually / set breakpoints
    ↓
Edit code, repeat
```

### Key Differences from PHP/PowerShell

| Aspect | PHP/PowerShell | Swift |
|--------|---|---|
| **Edit → Run** | Instant (interpreted) | Compile (few seconds) |
| **Iteration** | Change code, reload | Change code, rebuild |
| **Deployment** | Send .php/.ps1 files | Send .app bundle |
| **Speed** | Slower (interpreted) | Faster (compiled) |
| **Errors** | Runtime errors | Compile-time errors (caught early!) |

---

## Part 18: Quick Start Checklist

- [ ] Xcode installed (App Store or direct download)
- [ ] Command-line tools: `xcode-select --install`
- [ ] Verify: `swift --version`
- [ ] Create new macOS app project (File → New → Project)
- [ ] Select "App" template, SwiftUI, save to `/Volumes/Shuttle/projects/notekit/`
- [ ] Understand project structure (see Part 4)
- [ ] Create Models/, Services/, Views/, Utilities/ folders
- [ ] Try Cmd+R (build & run) to see default app launch
- [ ] Set a breakpoint, run, verify it pauses
- [ ] Check SwiftUI preview (right side of editor)
- [ ] Initialize Git: `git init` in project folder

---

## Part 19: Resources

**Apple Official**:
- https://developer.apple.com/xcode/
- https://developer.apple.com/documentation/swiftui/
- https://swift.org/

**Learn by Doing**:
- Build NoteKit according to spec
- Hit errors → use Breakpoint Guide
- Questions → Xcode documentation (Cmd+Shift+0)

**Community**:
- Stack Overflow: Swift, SwiftUI, Xcode tags
- Apple Developer Forums: https://developer.apple.com/forums/

---

## Appendix: File Structure Command Line

If you prefer CLI over Xcode GUI:

```bash
# Create project directory
mkdir -p /Volumes/Shuttle/projects/notekit
cd /Volumes/Shuttle/projects/notekit

# Initialize Swift package
swift package init --type executable --name NoteKit

# Create Xcode project from Swift package
swift package generate-xcodeproj

# Open in Xcode
open NoteKit.xcodeproj

# Build from command line
swift build

# Run from command line
swift run
```

---

## Next Steps

1. **Install Xcode** (if not already installed)
2. **Create NoteKit project** following Part 3
3. **Understand the structure** (Part 4)
4. **Do a test build**: Cmd+B
5. **Run test app**: Cmd+R
6. **Explore SwiftUI preview** (right side)
7. **Read the Breakpoint Guide** when you hit unfamiliar concepts
8. **Begin Sprint 1** (data model)

You're ready to start coding.

