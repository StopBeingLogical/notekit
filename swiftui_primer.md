# SwiftUI Primer for macOS

**Audience**: You understand Swift basics. You're building macOS native UIs.

**Goal**: Explain SwiftUI's declarative paradigm and how it differs from imperative UI construction.

---

## Part 1: Declarative vs Imperative UI

### The Old Way (Imperative - AppKit)

```swift
// AppKit: tell the computer HOW to build the UI
let button = NSButton(frame: NSRect(x: 100, y: 50, width: 80, height: 30))
button.title = "Click Me"
button.target = self
button.action = #selector(buttonClicked)
button.bezelStyle = .rounded

let label = NSTextField(frame: NSRect(x: 100, y: 90, width: 200, height: 20))
label.stringValue = "Status: idle"
label.isEditable = false

window.contentView?.addSubview(button)
window.contentView?.addSubview(label)
```

**Problem**: 
- Imperative (step-by-step instructions)
- Manual layout management
- State is scattered across UI components
- Hard to reason about "what should the screen look like?"

### The New Way (Declarative - SwiftUI)

```swift
// SwiftUI: describe WHAT the UI should look like
@main
struct ContentView: View {
    @State var status = "idle"
    
    var body: some View {
        VStack(spacing: 20) {
            Button("Click Me") {
                status = "clicked"
            }
            
            Text("Status: \(status)")
        }
    }
}
```

**Advantage**:
- Declarative (describe the desired state)
- Automatic layout
- State is centralized (`@State`)
- Clear relationship between data and UI

---

## Part 2: Core SwiftUI Concepts

### Views (Building Blocks)

```swift
// View = a piece of UI
// Everything in SwiftUI is a View

// Text view
Text("Hello, World!")

// Button view
Button("Click me") {
    print("Clicked!")
}

// TextField (text input)
TextField("Enter name", text: $name)

// Image view
Image(systemName: "star.fill")

// Custom view (just a struct)
struct MyCustomView: View {
    var body: some View {
        Text("Custom content")
    }
}
```

### Layout Containers

```swift
// VStack: vertical arrangement
VStack(spacing: 10) {
    Text("Top")
    Text("Middle")
    Text("Bottom")
}

// HStack: horizontal arrangement
HStack(spacing: 10) {
    Text("Left")
    Text("Right")
}

// ZStack: layered (like z-index)
ZStack {
    Color.blue  // background
    Text("Foreground")
}

// Nesting (combine them)
VStack {
    HStack {
        Text("Name:")
        TextField("", text: $name)
    }
    HStack {
        Text("Age:")
        TextField("", text: $age)
    }
}
```

### State Management

```swift
// @State: local view state (like a variable inside your view)
struct Counter: View {
    @State var count = 0
    
    var body: some View {
        VStack {
            Text("Count: \(count)")
            Button("Increment") {
                count += 1  // Automatically updates UI when state changes
            }
        }
    }
}

// When count changes, SwiftUI automatically re-renders the view
// You don't manually update UI elements
```

### Two-Way Binding ($)

```swift
// TextField needs to bind to state (two-way)
struct InputExample: View {
    @State var name = ""
    
    var body: some View {
        VStack {
            TextField("Enter name", text: $name)  // $ = binding
            Text("You entered: \(name)")
        }
    }
}

// When user types, $name updates the state
// When state changes, TextField updates
```

### Modifiers (Styling & Behavior)

```swift
// Modifiers chain to customize views
Text("Hello")
    .font(.title)
    .foregroundColor(.blue)
    .padding(20)
    .background(Color.gray)
    .cornerRadius(10)

// Same as:
Text("Hello")
    .font(.title)
    .foregroundColor(.blue)
    .padding(20)
    .background(Color.gray.cornerRadius(10))

// Modifiers return new Views (functional style)
// Order matters! Some modifiers affect what comes after

// Button with modifiers
Button("Click") {
    print("Clicked")
}
.font(.headline)
.foregroundColor(.white)
.padding()
.background(Color.blue)
.cornerRadius(8)
```

### Conditional Views

```swift
// if/else in body
struct LoginView: View {
    @State var isLoggedIn = false
    
    var body: some View {
        if isLoggedIn {
            Text("Welcome!")
        } else {
            Button("Login") {
                isLoggedIn = true
            }
        }
    }
}

// switch statement
var body: some View {
    switch status {
    case .editing:
        EditView()
    case .saving:
        ProgressView()
    case .saved:
        Text("Saved!")
    }
}
```

### Lists & Loops

```swift
// ForEach: render multiple views
struct NoteList: View {
    let notes = ["Note 1", "Note 2", "Note 3"]
    
    var body: some View {
        VStack {
            ForEach(notes, id: \.self) { note in
                Text(note)
            }
        }
    }
}

// List: SwiftUI's table view (for scrolling lists)
struct NoteList: View {
    let notes = ["Note 1", "Note 2", "Note 3"]
    
    var body: some View {
        List {
            ForEach(notes, id: \.self) { note in
                Text(note)
            }
        }
    }
}

// List with actions
struct EditableList: View {
    @State var notes = ["Note 1", "Note 2"]
    
    var body: some View {
        List {
            ForEach(notes, id: \.self) { note in
                Text(note)
            }
            .onDelete(perform: deleteNote)
        }
    }
    
    func deleteNote(at offsets: IndexSet) {
        notes.remove(atOffsets: offsets)
    }
}
```

---

## Part 3: Building a Simple App

```swift
import SwiftUI

// MARK: - Data Model
struct Note {
    let id = UUID()
    var title: String
    var content: String
}

// MARK: - Main App
@main
struct NoteKitApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}

// MARK: - Content View
struct ContentView: View {
    @State var notes: [Note] = []
    @State var selectedNote: Note?
    
    var body: some View {
        HStack {
            // Sidebar: List of notes
            VStack {
                Text("Notes")
                    .font(.headline)
                
                List(notes, id: \.id, selection: $selectedNote) { note in
                    Text(note.title)
                }
                
                Button("+ New Note") {
                    let newNote = Note(title: "Untitled", content: "")
                    notes.append(newNote)
                    selectedNote = newNote
                }
                .padding()
            }
            
            // Editor: Edit selected note
            if let selected = selectedNote {
                VStack {
                    TextField("Title", text: Binding(
                        get: { selected.title },
                        set: { newValue in
                            if let index = notes.firstIndex(where: { $0.id == selected.id }) {
                                notes[index].title = newValue
                            }
                        }
                    ))
                    .font(.headline)
                    
                    TextEditor(text: Binding(
                        get: { selected.content },
                        set: { newValue in
                            if let index = notes.firstIndex(where: { $0.id == selected.id }) {
                                notes[index].content = newValue
                            }
                        }
                    ))
                    
                    HStack {
                        Button("Save") {
                            // Save to zip
                        }
                        Button("Delete") {
                            notes.removeAll { $0.id == selected.id }
                            selectedNote = nil
                        }
                    }
                    .padding()
                }
                .padding()
            } else {
                VStack {
                    Text("Select a note to edit")
                        .foregroundColor(.gray)
                }
            }
        }
    }
}
```

---

## Part 4: State Management Patterns

### Simple State (@State)

```swift
struct SimpleCounter: View {
    @State var count = 0
    
    var body: some View {
        Button("Count: \(count)") {
            count += 1
        }
    }
}
// Use for: simple UI state (toggles, counts, text input)
```

### Shared State (@ObservedObject / @StateObject)

```swift
class NotebookManager: ObservableObject {
    @Published var notebooks: [Notebook] = []
    
    func addNotebook(_ notebook: Notebook) {
        notebooks.append(notebook)
    }
}

struct ContentView: View {
    @StateObject var manager = NotebookManager()  // Own the object
    
    var body: some View {
        List($manager.notebooks) { $notebook in
            TextField("Name", text: $notebook.name)
        }
    }
}
// Use for: complex state, multiple views need access
```

### Environment (Global State)

```swift
@main
struct NoteKitApp: App {
    @StateObject var appState = AppState()
    
    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(appState)  // Pass to all child views
        }
    }
}

struct ContentView: View {
    @EnvironmentObject var appState: AppState
    
    var body: some View {
        Text("User: \(appState.currentUser)")
    }
}
// Use for: truly global state (settings, current user, theme)
```

---

## Part 5: macOS-Specific SwiftUI

### Window & Scene

```swift
@main
struct NoteKitApp: App {
    var body: some Scene {
        WindowGroup("NoteKit") {  // Window title
            ContentView()
        }
        .windowStyle(.hiddenTitleBar)  // Remove title bar
        .windowResizability(.contentMinSize(width: 400, height: 300))
    }
}
```

### Menu & Commands

```swift
@main
struct NoteKitApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .commands {
            CommandGroup(replacing: .appSettings) {
                Button("Preferences...") {
                    // Open preferences
                }
            }
        }
    }
}
```

### File Operations

```swift
// Open file dialog
struct ContentView: View {
    @State var selectedFile: URL?
    
    var body: some View {
        Button("Open File") {
            let panel = NSOpenPanel()
            panel.allowedFileTypes = ["md", "txt"]
            if panel.runModal() == .OK {
                selectedFile = panel.url
            }
        }
    }
}
```

---

## Part 6: Important SwiftUI Rules

1. **Views are functions of state**
   ```swift
   // Good
   struct Counter: View {
       @State var count = 0
       var body: some View {
           Text("\(count)")  // Whenever count changes, body re-renders
       }
   }
   
   // Bad
   struct Counter: View {
       var count = 0  // Not @State, won't update
       var body: some View {
           Text("\(count)")
       }
   }
   ```

2. **Bindings are two-way**
   ```swift
   // $ creates a binding
   TextField("Name", text: $name)  // User types -> name updates -> UI updates
   ```

3. **State should be owned by parent**
   ```swift
   // Good
   struct Parent: View {
       @State var data = ""
       var body: some View {
           Child(data: $data)  // Pass binding to child
       }
   }
   
   struct Child: View {
       @Binding var data: String  // Receive binding
   }
   
   // Bad: Child has @State data, Parent can't see it
   ```

4. **View body should be pure**
   ```swift
   // Bad: side effects in body
   var body: some View {
       Text("Loading...")
           .onAppear {
               // Don't do complex work here
           }
       // Use .task or manager
   }
   ```

5. **Performance: extract subviews**
   ```swift
   // Bad: SwiftUI re-renders entire list when one item changes
   var body: some View {
       VStack {
           ForEach(items) { item in
               expensiveView(item)
           }
       }
   }
   
   // Good: extract to separate view
   var body: some View {
       VStack {
           ForEach(items) { item in
               ItemRow(item: item)
           }
       }
   }
   ```

---

## Part 7: Mental Model

**SwiftUI Flow**:
1. Define your data (structs, state)
2. Build UI from that data
3. User interacts → State changes
4. State changes → UI automatically re-renders
5. Repeat

**Key insight**: You never manually update UI. You update state, SwiftUI updates UI.

```swift
// You do this:
@State var count = 0
Button("Click") { count += 1 }

// SwiftUI does this:
// - Detects count changed
// - Re-renders view with new count
// - Updates display
```

---

## Part 8: NoteKit-Specific Patterns

### Notebook Tab Interface

```swift
struct NotebookTabs: View {
    @State var openNotebooks: [Notebook] = []
    @State var selectedNotebook: UUID?
    
    var body: some View {
        VStack(spacing: 0) {
            // Tab bar
            HStack {
                ForEach(openNotebooks, id: \.id) { notebook in
                    Button(action: { selectedNotebook = notebook.id }) {
                        Text(notebook.name)
                            .padding(.vertical, 8)
                            .padding(.horizontal, 12)
                            .background(selectedNotebook == notebook.id ? Color.gray : Color.clear)
                    }
                    .buttonStyle(.plain)
                }
                Spacer()
            }
            .padding(.horizontal, 8)
            
            // Content area
            if let selected = openNotebooks.first(where: { $0.id == selectedNotebook }) {
                NotebookEditorView(notebook: selected)
            }
        }
    }
}
```

### Search Results

```swift
struct SearchResults: View {
    let results: [(notebook: String, section: String, page: String, preview: String)]
    
    var body: some View {
        List(results, id: \.page) { result in
            VStack(alignment: .leading, spacing: 4) {
                HStack {
                    Text(result.notebook)
                        .font(.caption)
                        .foregroundColor(.gray)
                    Text(">")
                        .font(.caption)
                    Text(result.section)
                        .font(.caption)
                        .foregroundColor(.gray)
                    Text(">")
                        .font(.caption)
                    Text(result.page)
                        .font(.headline)
                }
                Text(result.preview)
                    .lineLimit(2)
                    .foregroundColor(.secondary)
            }
        }
    }
}
```

---

## Next Steps

1. Read through this and the Swift Fundamentals
2. Study the NoteKit Specification
3. Set up Xcode project (covered in Breakpoint Guide)
4. Build first sprint: data model + file I/O

You're ready to start coding.

