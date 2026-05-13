# NoteKit Breakpoint Guide

**Purpose**: When you hit an unfamiliar Swift/SwiftUI/Xcode concept during coding, look it up here first before diving into documentation.

**Format**: Concept → What it is → Why you'd use it → Simple example

---

## Swift Concepts

### Optional (?)

**What**: A type that can be either a value or `nil` (nothing).

**Why**: Forces you to handle the "no value" case explicitly. Prevents nil-pointer crashes.

**Example**:
```swift
var maybeEmail: String?        // Can be String or nil
var requiredEmail: String      // Must always have a value

// You MUST check before using
if let email = maybeEmail {
    print(email)  // Safe: email is definitely a String here
}
```

**In NoteKit**: Notebook might not be open, so `selectedNotebook: Notebook?`

---

### Struct vs Class

**What**: Two ways to define data types.
- **Struct**: Copied (value type)
- **Class**: Shared reference (reference type)

**Why**: Structs prevent bugs from unexpected shared state. Classes let you share state intentionally.

**Example**:
```swift
// Struct: copied
struct Person {
    var name: String
}
var p1 = Person(name: "Alice")
var p2 = p1
p2.name = "Bob"
print(p1.name)  // Still "Alice"

// Class: shared
class Person {
    var name: String
    init(name: String) { self.name = name }
}
var p1 = Person(name: "Alice")
var p2 = p1
p2.name = "Bob"
print(p1.name)  // "Bob" (same object!)
```

**In NoteKit**: Pages are Structs (immutable by default). AppState is a Class (shared across views).

---

### @State

**What**: Marks a variable as "this affects the UI; when it changes, re-render".

**Why**: SwiftUI doesn't auto-watch variables. You must declare which ones matter.

**Example**:
```swift
struct Counter: View {
    @State var count = 0  // SwiftUI watches count
    
    var body: some View {
        Button("Count: \(count)") {
            count += 1  // Changes count -> re-renders view
        }
    }
}
```

**In NoteKit**: `@State var selectedNotebook`, `@State var searchQuery`

---

### Binding ($)

**What**: A two-way connection between a UI element and a variable.

**Why**: TextField needs to update the variable as user types, and vice versa.

**Example**:
```swift
@State var name = ""

TextField("Name", text: $name)  // $ creates binding
// User types -> name updates -> TextField shows new text
```

**In NoteKit**: Text editor binds to page content, search field binds to query

---

### Enum

**What**: Type-safe set of choices.

**Why**: Prevents invalid states. Compiler checks all cases are handled.

**Example**:
```swift
enum NotebookError {
    case fileNotFound
    case invalidFormat
    case zipCorrupted
}

func openNotebook() throws -> Notebook {
    guard fileExists else {
        throw NotebookError.fileNotFound
    }
    // ...
}
```

**In NoteKit**: Error handling for zip operations

---

### Extension

**What**: Add methods to existing types without subclassing.

**Why**: Cleaner code. Add helper methods to String, URL, etc.

**Example**:
```swift
extension String {
    var asFileName: String {
        return self.replacingOccurrences(of: " ", with: "-").lowercased()
    }
}

let title = "My Page"
print(title.asFileName)  // "my-page"
```

**In NoteKit**: Extend URL for notebook paths, String for validation

---

### do/try/catch

**What**: Structured error handling.

**Why**: Explicitly declare where errors might happen and handle them.

**Example**:
```swift
do {
    let notebook = try NotebookManager.open(at: path)
    // Use notebook
} catch NotebookError.fileNotFound {
    print("File not found")
} catch {
    print("Other error: \(error)")
}
```

**In NoteKit**: File I/O, zip operations, JSON parsing

---

### Codable

**What**: Automatically encode/decode types to/from JSON.

**Why**: Serialize your structs to JSON (for metadata.json) with one line.

**Example**:
```swift
struct Notebook: Codable {
    let name: String
    let created: Date
}

// Encode to JSON
let encoder = JSONEncoder()
let data = try encoder.encode(notebook)

// Decode from JSON
let decoder = JSONDecoder()
let notebook = try decoder.decode(Notebook.self, from: jsonData)
```

**In NoteKit**: Encode Notebook, Section metadata to JSON

---

### Process (Subprocess)

**What**: Run external commands (like grep) from Swift code.

**Why**: Avoid reimplementing grep; just shell out.

**Example**:
```swift
import Foundation

let process = Process()
process.executableURL = URL(fileURLWithPath: "/usr/bin/grep")
process.arguments = ["-r", "query", "/path/to/search"]

let pipe = Pipe()
process.standardOutput = pipe
try process.run()

let data = pipe.fileHandleForReading.readDataToEndOfFile()
let output = String(data: data, encoding: .utf8)
```

**In NoteKit**: Search uses grep subprocess

---

## SwiftUI Concepts

### View

**What**: Everything visible is a View. Your UI is built from Views.

**Why**: Hierarchical composition. Stack views together.

**Example**:
```swift
struct MyApp: View {  // MyApp IS a View
    var body: some View {
        VStack {
            Text("Hello")  // Text is a View
            Button("Click") { }  // Button is a View
        }
    }
}
```

**In NoteKit**: ContentView, EditorView, SidebarView all inherit View

---

### VStack, HStack, ZStack

**What**: Layout containers.
- **VStack**: Stack vertically (top to bottom)
- **HStack**: Stack horizontally (left to right)
- **ZStack**: Layer (back to front)

**Why**: Organize UI elements.

**Example**:
```swift
VStack {
    Text("Top")
    HStack {
        Text("Left")
        Text("Right")
    }
    Text("Bottom")
}
```

**In NoteKit**: Main window = VStack of (TabBar, HStack of (Sidebar, Editor))

---

### @ObservedObject / @StateObject

**What**: Watch a complex object for changes.

**Why**: When data model changes, UI updates automatically.

**Example**:
```swift
class NotebookManager: ObservableObject {
    @Published var notebooks: [Notebook] = []
    
    func add(_ nb: Notebook) {
        notebooks.append(nb)  // Change triggers UI update
    }
}

struct ContentView: View {
    @StateObject var manager = NotebookManager()
    
    var body: some View {
        List(manager.notebooks) { nb in
            Text(nb.name)  // Auto-updates when notebooks change
        }
    }
}
```

**In NoteKit**: AppState uses @Published for reactive updates

---

### modifier

**What**: Chained function that customizes a view.

**Why**: Clean syntax for styling and behavior.

**Example**:
```swift
Text("Hello")
    .font(.title)
    .foregroundColor(.blue)
    .padding(20)
    .background(Color.gray)
    .cornerRadius(10)
```

**In NoteKit**: Style buttons, text fields, containers

---

### .onAppear

**What**: Closure that runs when view appears.

**Why**: Initialize data, fetch from disk, etc.

**Example**:
```swift
Text("Hello")
    .onAppear {
        print("View appeared!")
        loadData()
    }
```

**In NoteKit**: Load notebook list when sidebar appears

---

### .onChange

**What**: Watch a variable; run closure when it changes.

**Why**: React to state changes (e.g., search query changed → re-search).

**Example**:
```swift
@State var query = ""

SearchField(text: $query)
    .onChange(of: query) { newValue in
        performSearch(newValue)
    }
```

**In NoteKit**: Search query changes → run grep

---

### ForEach

**What**: Render multiple views from an array.

**Why**: Display list of pages, sections, etc.

**Example**:
```swift
ForEach(notebooks, id: \.id) { notebook in
    Text(notebook.name)
}
```

**In NoteKit**: List all sections, pages, search results

---

### List

**What**: SwiftUI's table/list view (scrollable).

**Why**: Display large lists efficiently.

**Example**:
```swift
List {
    ForEach(pages, id: \.id) { page in
        Text(page.name)
    }
    .onDelete(perform: deletePage)
}
```

**In NoteKit**: Sidebar shows sections/pages in List; Search results in List

---

### TextEditor

**What**: Multi-line text input with word wrapping.

**Why**: For editing page content (unlike TextField which is single-line).

**Example**:
```swift
@State var content = ""

TextEditor(text: $content)
    .font(.system(.body, design: .monospaced))
    .lineLimit(nil)
```

**In NoteKit**: Main markdown editor uses TextEditor

---

### @EnvironmentObject

**What**: Inject global state into all views without passing it through every level.

**Why**: Access AppState from any view.

**Example**:
```swift
@main
struct NoteKitApp: App {
    @StateObject var appState = AppState()
    
    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(appState)
        }
    }
}

struct DeepNestedView: View {
    @EnvironmentObject var appState: AppState  // Access it here
}
```

**In NoteKit**: AppState (open notebooks, selected page) via EnvironmentObject

---

## Xcode Concepts

### Build & Run

**What**: Compile code and launch app.

**How**:
- Press Cmd+R (or click Play button)
- Wait for build
- App launches in window or simulator

**If it doesn't work**:
- Check "Build Phases" tab
- Check console for error messages
- Try Cmd+Shift+K (clean build folder)

---

### Breakpoints

**What**: Pause execution at a line to inspect variables.

**How**:
- Click on line number (blue arrow appears)
- Run app (Cmd+R)
- When execution hits line, app pauses
- Inspect variables in debug panel

**In NoteKit**: Debug zip loading, state changes

---

### Debug Console

**What**: Print statements appear here.

**How**:
```swift
print("Value: \(someVar)")  // Appears in Debug Console
```

**Shortcut**: Cmd+Shift+Y to toggle Debug Console

---

### Schemes

**What**: Different build configurations (Debug, Release, etc.).

**How**: Product > Scheme > Select "Debug" or "Release"

**In NoteKit**: Use Debug for development, Release for performance testing

---

### Assets Catalog

**What**: Where you store images, colors, icons.

**How**:
- Xcode left sidebar → Assets.xcassets
- Drag image files in
- Reference in code: `Image("imageName")`

**In NoteKit**: App icon, maybe toolbar icons

---

### Package Dependencies

**What**: External libraries (like Archive for zip handling).

**How**:
- File → Add Packages
- Paste GitHub URL
- Select version
- Click "Add to Project"

**In NoteKit**: Add Archive package for zip support

---

## File & Data Concepts

### FileManager

**What**: Interact with filesystem (read, write, delete files).

**Why**: Manage notebook files, snapshots, etc.

**Example**:
```swift
import Foundation

let fm = FileManager.default

// Create directory
try fm.createDirectory(at: url, withIntermediateDirectories: true)

// Check if file exists
if fm.fileExists(atPath: path) {
    // ...
}

// Delete file
try fm.removeItem(at: url)

// List files
let files = try fm.contentsOfDirectory(at: url, includingPropertiesForKeys: nil)
```

**In NoteKit**: Create notebook folders, delete snapshots

---

### URL

**What**: File path representation (cleaner than strings).

**Why**: Type-safe, works across platforms, handles special characters.

**Example**:
```swift
let appSupportURL = FileManager.default.urls(for: .applicationSupportDirectory, in: .userDomainMask)[0]
let notebooksFolder = appSupportURL.appendingPathComponent("NoteKit/notebooks")

// Check if exists
if FileManager.default.fileExists(atPath: notebooksFolder.path) {
    // ...
}
```

**In NoteKit**: All file paths use URL

---

### JSON Encoding/Decoding

**What**: Convert objects ↔ JSON (for metadata.json).

**Why**: Store structured data.

**Example**:
```swift
struct Metadata: Codable {
    let name: String
    let created: Date
}

// Encode
let encoder = JSONEncoder()
encoder.outputFormatting = .prettyPrinted
let jsonData = try encoder.encode(metadata)

// Decode
let decoder = JSONDecoder()
let metadata = try decoder.decode(Metadata.self, from: jsonData)
```

**In NoteKit**: Read/write metadata.json, notebook-structure.json

---

### Zip Archives

**What**: Read/write zip files.

**Package**: Use "Archive" Swift package (from GitHub)

**Example**:
```swift
import Archive

// Extract zip
let extractionURL = URL(fileURLWithPath: "/path/to/extract")
try Archive(url: zipURL, accessMode: .read).forEach { entry in
    try extract(entry, to: extractionURL)
}

// Create zip
var archive = try Archive(url: zipURL, accessMode: .create)
try archive.addEntry(with: "path/inside/zip", from: fileURL)
```

**In NoteKit**: Core operation - read/write notebook zips

---

## Debugging Tips

### Print Debugging

```swift
print("Value: \(someVar)")  // Appears in console
print("Page: \(page)")      // Uses description
```

### Guard for Safety

```swift
guard let notebook = selectedNotebook else {
    print("No notebook selected!")
    return
}
// Now you know notebook is not nil
```

### Type Checking

```swift
if let stringValue = someValue as? String {
    print("It's a string: \(stringValue)")
}
```

### State Inspection

In Xcode debug panel, you can inspect:
- Variable values
- Call stack
- Memory usage

Click variables to expand and explore their properties.

---

## Common Errors & Solutions

### Error: "Type 'X' does not conform to protocol 'Decodable'"

**Cause**: Your struct can't be decoded from JSON.

**Solution**:
```swift
// Make sure your struct is Codable
struct Page: Codable {
    let name: String
    let content: String
}
```

---

### Error: "Accessing StateObject's object without being installed on a View"

**Cause**: You're using @StateObject in wrong place.

**Solution**:
```swift
// Use @StateObject in ContentView (owns the object)
// Use @EnvironmentObject in child views (access it)
```

---

### Error: "Cannot assign to property: 'self' is immutable"

**Cause**: You're trying to modify a struct in a non-mutating function.

**Solution**: Add `mutating` keyword
```swift
struct Page {
    var content: String
    
    mutating func addLine(_ line: String) {  // mutating keyword
        content += "\n" + line
    }
}
```

---

### Error: "View redraw performance warning"

**Cause**: View re-rendering too often (expensive views re-rendering unnecessarily).

**Solution**: Extract subviews
```swift
// Bad: whole VStack re-renders when one item changes
var body: some View {
    VStack {
        ForEach(items) { item in
            expensiveView(item)  // All re-render
        }
    }
}

// Good: only changed item re-renders
var body: some View {
    VStack {
        ForEach(items) { item in
            ItemRow(item: item)  // Only this item re-renders
        }
    }
}
```

---

## Resources You'll Need

- **Xcode Documentation**: Press Cmd+Shift+0, search for any Swift/SwiftUI symbol
- **Apple Docs**: https://developer.apple.com/documentation/
- **Swift Package Registry**: https://github.com/apple/swift-package-index (find packages)
- **Stack Overflow**: Search Swift/SwiftUI questions

---

## How to Use This Guide

1. **During coding**: Hit an unfamiliar concept? Search in this guide first.
2. **Quick lookup**: Ctrl+F to find concept name.
3. **Deep dive**: Use the example to understand, then hit Apple Docs if you need more.
4. **Not here?**: Add it! Update this guide as you learn new things.

---

## Appendix: Shortcuts You'll Use Constantly

| Key | Action |
|-----|--------|
| Cmd+B | Build |
| Cmd+R | Build & Run |
| Cmd+K | Clear Console |
| Cmd+Shift+Y | Toggle Debug Console |
| Cmd+Shift+0 | Open Documentation |
| Cmd+Shift+J | Show in Project Navigator |
| Cmd+Option+0 | Inspector Panel |

