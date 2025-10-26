# Java Design Patterns - Complete Reference List

This document contains the most commonly used and frequently asked design patterns in Java, organized by category for easy reference and implementation.

## Table of Contents
1. [Creational Patterns](#creational-patterns)
2. [Structural Patterns](#structural-patterns)
3. [Behavioral Patterns](#behavioral-patterns)
4. [Concurrency Patterns](#concurrency-patterns)
5. [Architectural Patterns](#architectural-patterns)

---

## Creational Patterns

### 1. Singleton Pattern ⭐⭐⭐⭐⭐
**Most Important & Frequently Asked**
- **Purpose**: Ensure a class has only one instance and provide global access to it
- **Use Cases**: Database connections, logging, configuration management, thread pools
- **Implementation Types**: Eager, Lazy, Thread-safe, Double-checked locking, Enum-based
- **Interview Questions**: Thread safety, memory efficiency, serialization issues

### 2. Factory Pattern ⭐⭐⭐⭐⭐
**Most Important & Frequently Asked**
- **Purpose**: Create objects without specifying their exact classes
- **Use Cases**: UI frameworks, database drivers, payment processors
- **Variations**: Simple Factory, Factory Method, Abstract Factory
- **Interview Questions**: Difference between Factory Method and Abstract Factory

### 3. Builder Pattern ⭐⭐⭐⭐
**Very Important & Frequently Asked**
- **Purpose**: Construct complex objects step by step
- **Use Cases**: Configuration objects, query builders, API clients
- **Benefits**: Readable code, optional parameters, immutable objects
- **Interview Questions**: When to use Builder vs Constructor

### 4. Abstract Factory Pattern ⭐⭐⭐⭐
**Very Important & Frequently Asked**
- **Purpose**: Create families of related objects without specifying concrete classes
- **Use Cases**: UI toolkits, database abstraction layers, cross-platform applications
- **Interview Questions**: Difference from Factory Method, real-world examples

### 5. Prototype Pattern ⭐⭐⭐
**Important**
- **Purpose**: Create objects by cloning existing instances
- **Use Cases**: Object creation is expensive, configuration objects, game development
- **Implementation**: Cloneable interface, deep vs shallow copy
- **Interview Questions**: When to use Prototype vs Factory

---

## Structural Patterns

### 6. Adapter Pattern ⭐⭐⭐⭐⭐
**Most Important & Frequently Asked**
- **Purpose**: Make incompatible interfaces work together
- **Use Cases**: Legacy system integration, third-party libraries, API wrappers
- **Types**: Class adapter, Object adapter
- **Interview Questions**: Real-world examples, difference from Facade

### 7. Decorator Pattern ⭐⭐⭐⭐⭐
**Most Important & Frequently Asked**
- **Purpose**: Add behavior to objects dynamically without altering their structure
- **Use Cases**: Java I/O streams, GUI components, middleware, caching
- **Benefits**: Flexible, follows Open/Closed principle
- **Interview Questions**: Difference from Inheritance, Java I/O example

### 8. Facade Pattern ⭐⭐⭐⭐
**Very Important & Frequently Asked**
- **Purpose**: Provide a simplified interface to a complex subsystem
- **Use Cases**: API design, system integration, legacy code wrapping
- **Benefits**: Reduces complexity, improves maintainability
- **Interview Questions**: Difference from Adapter, real-world examples

### 9. Proxy Pattern ⭐⭐⭐⭐
**Very Important & Frequently Asked**
- **Purpose**: Provide a placeholder or surrogate for another object
- **Use Cases**: Lazy loading, access control, caching, remote objects
- **Types**: Virtual, Remote, Protection, Smart reference
- **Interview Questions**: Difference from Decorator, Spring AOP example

### 10. Composite Pattern ⭐⭐⭐
**Important**
- **Purpose**: Compose objects into tree structures to represent part-whole hierarchies
- **Use Cases**: File systems, GUI components, organizational structures
- **Benefits**: Uniform treatment of individual and composite objects
- **Interview Questions**: Tree structure examples, when to use

### 11. Bridge Pattern ⭐⭐⭐
**Important**
- **Purpose**: Separate abstraction from implementation
- **Use Cases**: Database drivers, GUI frameworks, device drivers
- **Benefits**: Decouples interface and implementation
- **Interview Questions**: Difference from Adapter, real-world examples

### 12. Flyweight Pattern ⭐⭐
**Less Common**
- **Purpose**: Minimize memory usage by sharing intrinsic state
- **Use Cases**: Text editors, game development, caching
- **Benefits**: Memory efficiency, performance optimization
- **Interview Questions**: When to use, memory vs performance trade-offs

---

## Behavioral Patterns

### 13. Observer Pattern ⭐⭐⭐⭐⭐
**Most Important & Frequently Asked**
- **Purpose**: Define one-to-many dependency between objects
- **Use Cases**: Event handling, MVC architecture, reactive programming
- **Java Implementation**: Observer interface, Observable class, JavaBeans
- **Interview Questions**: Difference from Publisher-Subscriber, real-world examples

### 14. Strategy Pattern ⭐⭐⭐⭐⭐
**Most Important & Frequently Asked**
- **Purpose**: Define a family of algorithms and make them interchangeable
- **Use Cases**: Payment processing, sorting algorithms, validation rules
- **Benefits**: Eliminates conditional statements, follows Open/Closed principle
- **Interview Questions**: Difference from State pattern, real-world examples

### 15. Command Pattern ⭐⭐⭐⭐
**Very Important & Frequently Asked**
- **Purpose**: Encapsulate requests as objects
- **Use Cases**: Undo/redo functionality, queuing requests, logging
- **Benefits**: Decouples sender and receiver, supports undo operations
- **Interview Questions**: Real-world examples, difference from Strategy

### 16. Template Method Pattern ⭐⭐⭐⭐
**Very Important & Frequently Asked**
- **Purpose**: Define the skeleton of an algorithm in a method
- **Use Cases**: Framework development, data processing pipelines
- **Benefits**: Code reuse, consistent algorithm structure
- **Interview Questions**: Difference from Strategy, real-world examples

### 17. State Pattern ⭐⭐⭐⭐
**Very Important & Frequently Asked**
- **Purpose**: Allow an object to alter its behavior when its internal state changes
- **Use Cases**: Game development, workflow management, state machines
- **Benefits**: Eliminates conditional statements, easy to add new states
- **Interview Questions**: Difference from Strategy, real-world examples

### 18. Chain of Responsibility Pattern ⭐⭐⭐
**Important**
- **Purpose**: Pass requests along a chain of handlers
- **Use Cases**: Exception handling, request processing, validation chains
- **Benefits**: Decouples sender and receiver, dynamic chain composition
- **Interview Questions**: Real-world examples, difference from Decorator

### 19. Iterator Pattern ⭐⭐⭐
**Important**
- **Purpose**: Provide a way to access elements of a collection sequentially
- **Use Cases**: Java Collections Framework, custom data structures
- **Benefits**: Uniform interface for different collections
- **Interview Questions**: Java Iterator interface, custom iterator implementation

### 20. Mediator Pattern ⭐⭐⭐
**Important**
- **Purpose**: Define how objects interact without referring to each other directly
- **Use Cases**: GUI frameworks, chat applications, workflow management
- **Benefits**: Reduces coupling, centralizes communication logic
- **Interview Questions**: Difference from Observer, real-world examples

### 21. Memento Pattern ⭐⭐
**Less Common**
- **Purpose**: Capture and restore an object's internal state
- **Use Cases**: Undo/redo functionality, checkpoints, snapshots
- **Benefits**: Preserves encapsulation, supports rollback operations
- **Interview Questions**: When to use, difference from Command

### 22. Visitor Pattern ⭐⭐
**Less Common**
- **Purpose**: Define operations to be performed on elements of an object structure
- **Use Cases**: Compiler design, AST processing, report generation
- **Benefits**: Easy to add new operations, follows Open/Closed principle
- **Interview Questions**: When to use, difference from Strategy

---

## Concurrency Patterns

### 23. Producer-Consumer Pattern ⭐⭐⭐⭐
**Very Important & Frequently Asked**
- **Purpose**: Decouple data production from consumption
- **Use Cases**: Message queues, event processing, data pipelines
- **Java Implementation**: BlockingQueue, ExecutorService
- **Interview Questions**: Thread safety, blocking vs non-blocking

### 24. Thread Pool Pattern ⭐⭐⭐⭐
**Very Important & Frequently Asked**
- **Purpose**: Reuse threads to execute multiple tasks
- **Use Cases**: Web servers, database connections, task processing
- **Java Implementation**: ExecutorService, ThreadPoolExecutor
- **Interview Questions**: Thread pool sizing, task queuing

### 25. Double-Checked Locking Pattern ⭐⭐⭐
**Important**
- **Purpose**: Reduce synchronization overhead in lazy initialization
- **Use Cases**: Singleton pattern, expensive object creation
- **Java Implementation**: volatile keyword, synchronized blocks
- **Interview Questions**: Thread safety, memory visibility

---

## Architectural Patterns

### 26. MVC (Model-View-Controller) Pattern ⭐⭐⭐⭐⭐
**Most Important & Frequently Asked**
- **Purpose**: Separate application logic, data, and presentation
- **Use Cases**: Web applications, desktop applications, mobile apps
- **Benefits**: Separation of concerns, maintainability, testability
- **Interview Questions**: Real-world examples, difference from MVP/MVVM

### 27. Repository Pattern ⭐⭐⭐⭐
**Very Important & Frequently Asked**
- **Purpose**: Abstract data access logic
- **Use Cases**: Data persistence, testing, multiple data sources
- **Benefits**: Decouples business logic from data access
- **Interview Questions**: Difference from DAO, real-world examples

### 28. Dependency Injection Pattern ⭐⭐⭐⭐⭐
**Most Important & Frequently Asked**
- **Purpose**: Invert control of object creation and dependencies
- **Use Cases**: Spring Framework, testing, loose coupling
- **Benefits**: Testability, flexibility, loose coupling
- **Interview Questions**: Spring IoC, different injection types

---

## Priority Implementation Order

### Phase 1: Essential Patterns (Must Know)
1. Singleton Pattern
2. Factory Pattern
3. Observer Pattern
4. Strategy Pattern
5. Adapter Pattern
6. Decorator Pattern
7. Command Pattern
8. MVC Pattern
9. Dependency Injection Pattern

### Phase 2: Important Patterns (Should Know)
10. Abstract Factory Pattern
11. Builder Pattern
12. Facade Pattern
13. Proxy Pattern
14. Template Method Pattern
15. State Pattern
16. Producer-Consumer Pattern
17. Thread Pool Pattern
18. Repository Pattern

### Phase 3: Advanced Patterns (Nice to Know)
19. Composite Pattern
20. Bridge Pattern
21. Chain of Responsibility Pattern
22. Iterator Pattern
23. Mediator Pattern
24. Prototype Pattern
25. Memento Pattern
26. Visitor Pattern
27. Flyweight Pattern
28. Double-Checked Locking Pattern

---

## Interview Preparation Tips

### Most Frequently Asked in Interviews:
1. **Singleton Pattern** - Thread safety, memory efficiency
2. **Factory Pattern** - Difference between Factory Method and Abstract Factory
3. **Observer Pattern** - Real-world examples, difference from Publisher-Subscriber
4. **Strategy Pattern** - Difference from State pattern, real-world examples
5. **Adapter Pattern** - Real-world examples, difference from Facade
6. **Decorator Pattern** - Java I/O streams example, difference from Inheritance
7. **Command Pattern** - Undo/redo functionality, difference from Strategy
8. **MVC Pattern** - Real-world examples, difference from MVP/MVVM
9. **Dependency Injection** - Spring IoC, different injection types

### Key Concepts to Master:
- **When to use each pattern**
- **Real-world examples**
- **Pattern relationships and differences**
- **Implementation details and best practices**
- **Thread safety considerations**
- **Performance implications**

---

## Implementation Guidelines

1. **Start with simple examples** for each pattern
2. **Focus on understanding the problem** each pattern solves
3. **Practice with real-world scenarios**
4. **Understand the trade-offs** of each pattern
5. **Learn pattern combinations** and when to use them together
6. **Practice explaining patterns** in interviews

---

*This list covers the most commonly used and frequently asked design patterns in Java interviews and real-world applications. Focus on the patterns marked with ⭐⭐⭐⭐⭐ and ⭐⭐⭐⭐ for maximum impact in interviews and practical applications.*
