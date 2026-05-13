# Swift Fundamentals Primer

**Audience**: You have infrastructure automation (PowerShell) and web stack (PHP/HTML/CSS) experience. You understand programming concepts deeply but may be unfamiliar with modern compiled languages.

**Goal**: Explain Swift's core concepts and why it's designed the way it is.

---

## Part 1: Swift's Design Philosophy

### Why Swift Exists

**Objective-C Problem**: Apple's old language was powerful but:
- Complex, verbose, archaic syntax (inherited from Smalltalk)
- Manual memory management was error-prone
- Slow compilation times
- Hard to teach, hard to write quickly

**Swift Solution**: Modern language that's:
- **Safe by default** (catches bugs at compile time, not runtime)
- **Fast** (compiled to machine code, optimized by LLVM)
- **Expressive** (clean syntax, less boilerplate than Objective-C)
- **Practical** (designed for real work, not academic purity)

### Swift's Core Principles

| Principle | Meaning | Example |
|-----------|---------|---------|
| **Type Safety** | Strong typing, checked at compile time | `let age: Int = 25` (not `age = "25"`) |
| **Memory Safety** | No buffer overflows, use-after-free, etc. | Compiler prevents unsafe memory access |
| **Optionals** | Explicit handling of "no value" cases | `String?` means "string or nothing" |
| **Value Semantics** | Data is copied, not referenced (default) | Structs copy; only Objects/Classes reference |
| **Immutability by default** | `let` (immutable) is default, `var` (mutable) is explicit | Prevents accidental changes |

---

## Part 2: Swift Syntax Basics

### Variables & Constants

```swift
// PowerShell equivalent: $variable = value
let name = "Bobby"        // constant (immutable) - like const in PHP
var age = 42              // variable (mutable) - like $variable in PHP
var count: Int = 0        // explicit type annotation

// Type inference
let pi = 3.14             // Swift infers Double
let message = "Hello"     // Swift infers String
```

**Key difference from PowerShell**: 
- In PowerShell, everything defaults to mutable
- In Swift, everything defaults to immutable (`let`)
- You must explicitly allow mutation with `var`

### Types (Strong & Checked)

```swift
// Basic types
let integer: Int = 42
let decimal: Double = 3.14
let flag: Bool = true
let text: String = "Hello"

// Type mismatch = compile error (caught BEFORE runtime)
let result = 5 + 3.0    // Error: can't add Int and Double
let result = Int(5) + Int(3.0)  // Fixed: explicit conversion

// In PHP, this silently coerces: $x = 5 + "3.0" works (bad!)
// In Swift, this is a compile error (good!)
```

### Optionals (The "Null" Problem)

In PHP/PowerShell, missing values are dangerous:

```php
// PHP: $user['email'] might not exist
$email = $user['email'];  // Error if key doesn't exist, or undefined
```

Swift solves this explicitly:

```swift
// Swift: explicitly declare "might be nil"
var email: String?        // Optional String (could be String or nil)
var name: String          // Required String (must have a value)

// You can't use optional without handling the nil case
let greeting = "Hello, " + email  // Error: email might be nil!

// You must unwrap it first
if let email = email {
    let greeting = "Hello, " + email  // Safe: email is definitely a String here
}

// Or use nil coalescing
let greeting = "Hello, " + (email ?? "friend")
```

**Why this matters**: 
- PowerShell scripts often have `$null` checks that are easy to miss
- Swift forces you to think about "what if this is nil?" at compile time
- This prevents entire categories of runtime errors

### Functions

```swift
// PowerShell equivalent: function Get-Greeting { param($name) ... }

// Basic function
func greet(name: String) -> String {
    return "Hello, \(name)!"
}

// Calling
let result = greet(name: "Bobby")

// Multiple parameters
func add(a: Int, b: Int) -> Int {
    return a + b
}

// No return value (Void)
func printGreeting(name: String) {
    print("Hello, \(name)!")
}

// Optional return (might return nil)
func findUser(id: Int) -> String? {
    // returns String or nil
    if id > 0 {
        return "User\(id)"
    }
    return nil
}
```

**Key differences from PowerShell**:
- Parameter names are part of the function signature (required at call site)
- Return types are explicit and checked
- "No return value" is explicit (`Void` or just no `->`)

### Control Flow

```swift
// if/else (similar to PowerShell)
if age > 18 {
    print("Adult")
} else {
    print("Minor")
}

// for loop
for i in 1...5 {          // 1 to 5 inclusive
    print(i)
}

for i in 1..<5 {          // 1 to 4 (exclusive end)
    print(i)
}

// while loop
while condition {
    // ...
}

// guard (early exit pattern - very Swift)
func processUser(name: String?, age: Int?) {
    guard let name = name else {
        print("Name required!")
        return
    }
    guard age ?? 0 > 0 else {
        print("Valid age required!")
        return
    }
    // Now we know name and age are valid
    print("\(name) is \(age) years old")
}
```

**Guard pattern**: 
- Used for early exit when preconditions fail
- Cleaner than nested if/else
- Common in Swift, rare in PHP/PowerShell

---

## Part 3: Objects & Data Structures

### Structs (Value Types)

```swift
// Struct = data container, passed by value (copied)
struct Person {
    let name: String          // property
    var age: Int              // mutable property
    
    // Method
    func greet() -> String {
        return "Hi, I'm \(name)"
    }
    
    // Mutating method (changes the struct)
    mutating func birthday() {
        age += 1
    }
}

// Using it
var person = Person(name: "Bobby", age: 42)
print(person.greet())

person.birthday()  // age becomes 43
print(person.age)

// Value semantics (copied)
var person2 = person  // person2 is a COPY of person
person2.age = 99      // person2's age changes, person's doesn't
print(person.age)     // Still 43
print(person2.age)    // 99
```

**Why structs?**
- Default choice in Swift (safer than reference types)
- Copied, not referenced (no aliasing bugs)
- Immutable by default (less state to track)
- Perfect for data models

### Classes (Reference Types)

```swift
// Class = object, passed by reference (shared)
class User {
    let id: Int
    var name: String
    
    init(id: Int, name: String) {
        self.id = id
        self.name = name
    }
    
    func describe() -> String {
        return "User #\(id): \(name)"
    }
}

// Using it
var user1 = User(id: 1, name: "Bobby")
var user2 = user1  // user2 REFERENCES the same object
user2.name = "Alice"

print(user1.name)  // "Alice" (same object!)
print(user2.name)  // "Alice"
```

**Struct vs Class**:
- **Struct**: Default, value type, copied, safer
- **Class**: When you need reference type (shared mutable state)
- SwiftUI uses Structs heavily

**In NoteKit**: Structs for `Page`, `Section`, `Notebook`. Classes for view controllers/managers.

---

## Part 4: Arrays & Collections

```swift
// Arrays (ordered, mutable by default)
var fruits: [String] = ["apple", "banana", "cherry"]
var numbers: [Int] = [1, 2, 3]

// Type inference
let colors = ["red", "green", "blue"]  // Swift knows [String]

// Accessing
print(fruits[0])  // "apple"
fruits.append("date")
fruits.remove(at: 0)

// Iteration
for fruit in fruits {
    print(fruit)
}

// Dictionaries (key-value pairs)
var ages: [String: Int] = ["Bobby": 42, "Alice": 38]
print(ages["Bobby"])  // Optional Int? (might be nil if key doesn't exist)

// Iteration
for (name, age) in ages {
    print("\(name) is \(age)")
}

// Sets (unique values, unordered)
var uniqueColors: Set<String> = ["red", "green", "blue"]
```

---

## Part 5: Key Swift Features You'll Use in NoteKit

### String Interpolation

```swift
let name = "Bobby"
let age = 42

// Interpolation (like PHP's double-quoted strings)
let message = "Hello, \(name)! You are \(age) years old."

// Can include expressions
let message = "Next year you'll be \(age + 1)"
```

### Error Handling

```swift
// Define custom errors
enum FileError: Error {
    case fileNotFound
    case invalidFormat
}

// Function that throws
func readFile(path: String) throws -> String {
    guard FileManager.default.fileExists(atPath: path) else {
        throw FileError.fileNotFound
    }
    // ... read and return content
    return content
}

// Calling it (must handle errors)
do {
    let content = try readFile(path: "/path/to/file")
    print(content)
} catch FileError.fileNotFound {
    print("File not found")
} catch {
    print("Other error: \(error)")
}
```

**Why this matters**: 
- Errors are explicit (like PHP exceptions, but more forced)
- You can't ignore errors in Swift (compile-time check)

### Enums (Type-Safe Choices)

```swift
// Define possible states
enum NotebookState {
    case open
    case closed
    case archived
}

// Use it
var state: NotebookState = .open

// Switch on it (compiler ensures all cases handled)
switch state {
case .open:
    print("Notebook is active")
case .closed:
    print("Notebook is closed")
case .archived:
    print("Notebook is archived")
}
```

### Closures (Blocks of Code)

```swift
// Closure = block of code you pass around (like PHP callable)
let greet = { (name: String) -> String in
    return "Hello, \(name)!"
}

// Calling a closure
print(greet("Bobby"))

// Closure as function parameter
func performAction(action: (String) -> Void) {
    action("did something")
}

performAction { message in
    print("Action: \(message)")
}
```

---

## Part 6: Important Differences from PowerShell/PHP

| Concept | PowerShell | PHP | Swift |
|---------|-----------|-----|-------|
| **Null handling** | `$null` (easy to miss) | `null` (easy to miss) | `Optional` (forced to handle) |
| **Type system** | Dynamic | Dynamic | Strong (compile-time) |
| **Mutability** | Default mutable | Default mutable | Default immutable |
| **Memory management** | Automatic (GC) | Automatic (GC) | Automatic (ARC, deterministic) |
| **Function return types** | Not explicit | Not explicit | Explicit, checked |
| **Variable scope** | Lexical | Lexical | Lexical + explicit lifetimes |
| **Error handling** | Try/catch, but loose | Try/catch, but loose | Throws, compiler enforced |

---

## Part 7: Mental Model for Swift

Think of Swift like this:

**PowerShell** = Pragmatic, flexible, "get it done"
- Everything works somehow
- Null handling is programmer's responsibility
- Errors can happen anywhere

**Swift** = Pragmatic, safe, "prevent mistakes upfront"
- Compiler catches mistakes before you run code
- Nil handling is explicit and forced
- Errors must be declared and handled
- Performance is built-in (compiled, not interpreted)

**PHP** = Flexible, everything coerces
- `"5" + 3` works (type juggling)
- Null can sneak in anywhere
- Easy to write, easy to break

**Swift** = Strict, nothing coerces
- `"5" + 3` is a compile error
- Null must be declared (`Optional`)
- Harder to write wrong, impossible to run wrong

---

## Part 8: Your First Swift Program

```swift
// main.swift or playground
import Foundation

// Define a structure
struct Notebook {
    let name: String
    var sectionCount: Int = 0
    
    func describe() -> String {
        return "Notebook: \(name) (\(sectionCount) sections)"
    }
}

// Create and use it
var myNotebook = Notebook(name: "Dev Notes", sectionCount: 3)
print(myNotebook.describe())

// Iteration
let notebooks = ["Dev Notes", "Personal", "Work"]
for notebook in notebooks {
    print("- \(notebook)")
}

// Optional handling
var activeNotebook: Notebook? = myNotebook
if let nb = activeNotebook {
    print("Active: \(nb.describe())")
} else {
    print("No active notebook")
}
```

---

## Next Steps

Once you've grasped this:
1. **SwiftUI Primer** - How to build UIs declaratively
2. **NoteKit Specification** - Your actual project blueprint
3. **Breakpoint Guide** - When you hit unfamiliar concepts during coding

You're ready to start the greenfield build.

**Key takeaway**: Swift is pragmatic, safe by design, and built for real work. The "feel" is different from PowerShell/PHP, but the principles are the same.

