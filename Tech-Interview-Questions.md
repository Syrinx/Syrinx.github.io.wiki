> I'm sticking with short, to-the-point answers here. When asking these questions I'm looking for the candidate to confidently be able to talk about to topic while hitting on the correct answer. Also, an "I don't know" every now and then isn't a bad thing. No on knows everything and saying they'll have to look it up instead of BS'ing through an answer can be a sign of experience.

# Swift and iOS

### What is Dynamic Type?

Dynamic Type is a way of allowing the user to adjust their preferred size for all fonts in all apps. SwiftUI defaults to using it for everything.

### What's the difference between a Set and an Array?

Sets can't contain duplicates and are unordered so lookups are much faster. Unordered lookup speed is especially important when dealing with large datasets.

### What's the difference between a Dictionary and an Array?

Arrays are accessed by index. Dictionaries are accessed by custom keys, usually strings.

### What's the difference between a class and a struct in Swift?

Structs are value types. Classes are reference types and allow for inheritance.

### When should you use a reference type over a value type?

When your instance requires multiple owners.

### Explain the delegate pattern.

Delegation allows one object to act in place of another. For example, a controller can act as a data source for a table.

### What is the difference between a synchronous and an asynchronous task?

Synchronous tasks pause execution until they complete. Asynchronous run in the background and notify you when they complete.

### What's the difference between a process and a thread?

A process is a separate program with its own memory. Threads share memory and can be bundled inside a process.