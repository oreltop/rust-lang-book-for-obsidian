# The Rust Programming Language - Map of Content

#rust #programming #book #moc

## 📚 Book Overview
- [[title-page]] - The Rust Programming Language
- [[foreword]] - Foreword
- [[ch00-00-introduction]] - Introduction

## 🚀 Getting Started

### Getting Started
- [[ch01-00-getting-started]] - Getting Started
  - [[ch01-01-installation]] - Installation
  - [[ch01-02-hello-world]] - Hello, World!
  - [[ch01-03-hello-cargo]] - Hello, Cargo!

- [[ch02-00-guessing-game-tutorial]] - Programming a Guessing Game

- [[ch03-00-common-programming-concepts]] - Common Programming Concepts
  - [[ch03-01-variables-and-mutability]] - Variables and Mutability
  - [[ch03-02-data-types]] - Data Types
  - [[ch03-03-how-functions-work]] - Functions
  - [[ch03-04-comments]] - Comments
  - [[ch03-05-control-flow]] - Control Flow

- [[ch04-00-understanding-ownership]] - Understanding Ownership
  - [[ch04-01-what-is-ownership]] - What is Ownership?
  - [[ch04-02-references-and-borrowing]] - References and Borrowing
  - [[ch04-03-slices]] - The Slice Type

- [[ch05-00-structs]] - Using Structs to Structure Related Data
  - [[ch05-01-defining-structs]] - Defining and Instantiating Structs
  - [[ch05-02-example-structs]] - An Example Program Using Structs
  - [[ch05-03-method-syntax]] - Methods

- [[ch06-00-enums]] - Enums and Pattern Matching
  - [[ch06-01-defining-an-enum]] - Defining an Enum
  - [[ch06-02-match]] - The `match` Control Flow Construct
  - [[ch06-03-if-let]] - Concise Control Flow with `if let` and `let else`

## 📖 Basic Rust Literacy

- [[ch07-00-managing-growing-projects-with-packages-crates-and-modules]] - Packages, Crates, and Modules
  - [[ch07-01-packages-and-crates]] - Packages and Crates
  - [[ch07-02-defining-modules-to-control-scope-and-privacy]] - Control Scope and Privacy with Modules
  - [[ch07-03-paths-for-referring-to-an-item-in-the-module-tree]] - Paths for Referring to an Item in the Module Tree
  - [[ch07-04-bringing-paths-into-scope-with-the-use-keyword]] - Bringing Paths Into Scope with the `use` Keyword
  - [[ch07-05-separating-modules-into-different-files]] - Separating Modules into Different Files

- [[ch08-00-common-collections]] - Common Collections
  - [[ch08-01-vectors]] - Storing Lists of Values with Vectors
  - [[ch08-02-strings]] - Storing UTF-8 Encoded Text with Strings
  - [[ch08-03-hash-maps]] - Storing Keys with Associated Values in Hash Maps

- [[ch09-00-error-handling]] - Error Handling
  - [[ch09-01-unrecoverable-errors-with-panic]] - Unrecoverable Errors with `panic!`
  - [[ch09-02-recoverable-errors-with-result]] - Recoverable Errors with `Result`
  - [[ch09-03-to-panic-or-not-to-panic]] - To `panic!` or Not to `panic!`

- [[ch10-00-generics]] - Generic Types, Traits, and Lifetimes
  - [[ch10-01-syntax]] - Generic Data Types
  - [[ch10-02-traits]] - Defining Shared Behavior with Traits
  - [[ch10-03-lifetime-syntax]] - Validating References with Lifetimes

- [[ch11-00-testing]] - Writing Automated Tests
  - [[ch11-01-writing-tests]] - How to Write Tests
  - [[ch11-02-running-tests]] - Controlling How Tests Are Run
  - [[ch11-03-test-organization]] - Test Organization

- [[ch12-00-an-io-project]] - An I/O Project: Building a Command Line Program
  - [[ch12-01-accepting-command-line-arguments]] - Accepting Command Line Arguments
  - [[ch12-02-reading-a-file]] - Reading a File
  - [[ch12-03-improving-error-handling-and-modularity]] - Refactoring to Improve Modularity and Error Handling
  - [[ch12-04-testing-the-librarys-functionality]] - Adding Functionality with Test Driven Development
  - [[ch12-05-working-with-environment-variables]] - Working with Environment Variables
  - [[ch12-06-writing-to-stderr-instead-of-stdout]] - Redirecting Errors to Standard Error

## 🧠 Thinking in Rust

- [[ch13-00-functional-features]] - Functional Language Features: Iterators and Closures
  - [[ch13-01-closures]] - Closures
  - [[ch13-02-iterators]] - Processing a Series of Items with Iterators
  - [[ch13-03-improving-our-io-project]] - Improving Our I/O Project
  - [[ch13-04-performance]] - Performance in Loops vs. Iterators

- [[ch14-00-more-about-cargo]] - More about Cargo and Crates.io
  - [[ch14-01-release-profiles]] - Customizing Builds with Release Profiles
  - [[ch14-02-publishing-to-crates-io]] - Publishing a Crate to Crates.io
  - [[ch14-03-cargo-workspaces]] - Cargo Workspaces
  - [[ch14-04-installing-binaries]] - Installing Binaries with `cargo install`
  - [[ch14-05-extending-cargo]] - Extending Cargo with Custom Commands

- [[ch15-00-smart-pointers]] - Smart Pointers
  - [[ch15-01-box]] - Using `Box<T>` to Point to Data on the Heap
  - [[ch15-02-deref]] - Treating Smart Pointers Like Regular References
  - [[ch15-03-drop]] - Running Code on Cleanup with the `Drop` Trait
  - [[ch15-04-rc]] - `Rc<T>`, the Reference Counted Smart Pointer
  - [[ch15-05-interior-mutability]] - `RefCell<T>` and the Interior Mutability Pattern
  - [[ch15-06-reference-cycles]] - Reference Cycles Can Leak Memory

- [[ch16-00-concurrency]] - Fearless Concurrency
  - [[ch16-01-threads]] - Using Threads to Run Code Simultaneously
  - [[ch16-02-message-passing]] - Transfer Data Between Threads with Message Passing
  - [[ch16-03-shared-state]] - Shared-State Concurrency
  - [[ch16-04-extensible-concurrency-sync-and-send]] - Extensible Concurrency with `Send` and `Sync`

- [[ch17-00-async-await]] - Fundamentals of Asynchronous Programming: Async, Await, Futures, and Streams
  - [[ch17-01-futures-and-syntax]] - Futures and the Async Syntax
  - [[ch17-02-concurrency-with-async]] - Applying Concurrency with Async
  - [[ch17-03-more-futures]] - Working With Any Number of Futures
  - [[ch17-04-streams]] - Streams: Futures in Sequence
  - [[ch17-05-traits-for-async]] - A Closer Look at the Traits for Async
  - [[ch17-06-futures-tasks-threads]] - Futures, Tasks, and Threads

- [[ch18-00-oop]] - Object Oriented Programming Features
  - [[ch18-01-what-is-oo]] - Characteristics of Object-Oriented Languages
  - [[ch18-02-trait-objects]] - Using Trait Objects to Abstract over Shared Behavior
  - [[ch18-03-oo-design-patterns]] - Implementing an Object-Oriented Design Pattern

## 🔬 Advanced Topics

- [[ch19-00-patterns]] - Patterns and Matching
  - [[ch19-01-all-the-places-for-patterns]] - All the Places Patterns Can Be Used
  - [[ch19-02-refutability]] - Refutability: Whether a Pattern Might Fail to Match
  - [[ch19-03-pattern-syntax]] - Pattern Syntax

- [[ch20-00-advanced-features]] - Advanced Features
  - [[ch20-01-unsafe-rust]] - Unsafe Rust
  - [[ch20-02-advanced-traits]] - Advanced Traits
  - [[ch20-03-advanced-types]] - Advanced Types
  - [[ch20-04-advanced-functions-and-closures]] - Advanced Functions and Closures
  - [[ch20-05-macros]] - Macros

- [[ch21-00-final-project-a-web-server]] - Final Project: Building a Multithreaded Web Server
  - [[ch21-01-single-threaded]] - Building a Single-Threaded Web Server
  - [[ch21-02-multithreaded]] - From Single-Threaded to Multithreaded Server
  - [[ch21-03-graceful-shutdown-and-cleanup]] - Graceful Shutdown and Cleanup

## 📋 Appendix

- [[appendix-00]] - Appendix
  - [[appendix-01-keywords]] - A - Keywords
  - [[appendix-02-operators]] - B - Operators and Symbols
  - [[appendix-03-derivable-traits]] - C - Derivable Traits
  - [[appendix-04-useful-development-tools]] - D - Useful Development Tools
  - [[appendix-05-editions]] - E - Editions
  - [[appendix-06-translation]] - F - Translations of the Book
  - [[appendix-07-nightly-rust]] - G - How Rust is Made and "Nightly Rust"

## 🏷️ Tags by Topic

### Core Concepts
#ownership #borrowing #lifetimes #memory-management

### Data Structures
#structs #enums #collections #vectors #strings #hash-maps

### Control Flow
#pattern-matching #match #if-let #loops #functions

### Advanced Features
#generics #traits #smart-pointers #concurrency #async #macros #unsafe

### Project Management
#cargo #crates #modules #packages #testing

### Error Handling
#panic #result #error-handling

---
*This Map of Content provides a comprehensive overview of The Rust Programming Language book structure. Use the links above to navigate to specific chapters and topics.*

