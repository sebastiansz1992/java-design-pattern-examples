# Design Patterns in Java 🎯

A comprehensive collection of **23 Gang of Four (GoF) Design Patterns** implemented in Java, demonstrating best practices in object-oriented design and software architecture.

## 📋 Table of Contents

- [Overview](#overview)
- [Design Patterns Classification](#design-patterns-classification)
- [Creational Patterns](#creational-patterns)
- [Structural Patterns](#structural-patterns)
- [Behavioral Patterns](#behavioral-patterns)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Contributing](#contributing)

## 🎯 Overview

This repository contains practical implementations of the classic design patterns from the "Gang of Four" book, each with clear examples and real-world use cases. Design patterns are reusable solutions to common problems in software design and help create more maintainable, flexible, and robust code.

## 📚 Design Patterns Classification

### 🏭 Creational Patterns
Patterns that deal with object creation mechanisms, trying to create objects in a manner suitable to the situation.

| Pattern | Description | Use Case |
|---------|-------------|----------|
| [**Abstract Factory**](./abstract-factory-pattern/) | Creates families of related objects | Creating different types of computers (Laptop, SmartTV, Phone) |
| [**Factory Method**](./computer-factory/) | Creates objects without specifying exact classes | Computer manufacturing system |
| [**Singleton**](./singleton/) | Ensures a class has only one instance | Logger service management |
| [**Prototype**](./prototype-pattern/) | Creates objects by cloning existing instances | Robot component duplication |
| [**Object Pool**](./object-pool/) | Manages a pool of reusable objects | Robot resource management |

### 🏗️ Structural Patterns
Patterns that deal with object composition, creating relationships between objects to form larger structures.

| Pattern | Description | Use Case |
|---------|-------------|----------|
| [**Adapter**](./adapter_pattern/) | Allows incompatible interfaces to work together | Legacy bank account system integration |
| [**Bridge**](./bridge_pattern/) | Separates abstraction from implementation | Bag colors and types separation |
| [**Composite**](./composite_pattern/) | Composes objects into tree structures | Worker hierarchy management |
| [**Decorator**](./decorator_pattern/) | Adds behavior to objects dynamically | Car feature enhancement |
| [**Facade**](./facade/) | Provides simplified interface to complex subsystem | Computer system management |
| [**Filter/Criteria**](./filter_pattern/) | Filters objects based on criteria | Product filtering system |
| [**Flyweight**](./flyweight_pattern/) | Minimizes memory usage by sharing data | Product inventory management |
| [**Proxy**](./proxy_pattern/) | Provides placeholder/surrogate for another object | File download service control |

### 🎭 Behavioral Patterns
Patterns that focus on communication between objects and the assignment of responsibilities.

| Pattern | Description | Use Case |
|---------|-------------|----------|
| [**Chain of Responsibility**](./COR_code/) | Passes requests along a chain of handlers | Authentication and authorization |
| [**Command**](./command_pattern/) | Encapsulates requests as objects | Report generation system |
| [**Interpreter**](./interpreter_code/) | Defines grammar for language interpretation | Expression evaluation |
| [**Iterator**](./iterator_pattern/) | Provides sequential access to elements | Employee directory navigation |
| [**Mediator**](./mediator_pattern/) | Defines object interaction through mediator | Chat system communication |
| [**Memento**](./memento_pattern/) | Captures and restores object state | State backup and restoration |
| [**Observer**](./observer_pattern/) | Notifies multiple objects about state changes | Product state monitoring |
| [**State**](./state_pattern/) | Changes object behavior based on internal state | Product availability states |
| [**Strategy**](./strategy_pattern/) | Defines family of algorithms and makes them interchangeable | Mathematical operations |
| [**Template Method**](./template_method_pattern/) | Defines skeleton of algorithm in base class | Computer assembly process |
| [**Visitor**](./visitor_pattern/) | Adds operations to objects without changing them | Vehicle parts processing |

## 🚀 Getting Started

### Prerequisites

- Java JDK 8 or higher
- Any Java IDE (IntelliJ IDEA, Eclipse, VS Code)
- Basic understanding of Object-Oriented Programming

### Installation

1. Clone the repository:
```bash
git clone https://github.com/your-username/design-patterns-java.git
cd design-patterns-java
```

2. Open the project in your preferred IDE

3. Navigate to any pattern directory and run the `App.java` file

## 📁 Project Structure

```
Design Patterns in Java/
├── README.md
├── abstract-factory-pattern/          # Abstract Factory Pattern
├── adapter_pattern/                 # Adapter Pattern
├── bridge_pattern/                  # Bridge Pattern
├── command_pattern/                 # Command Pattern
├── Composite_pattern/               # Composite Pattern
├── computer-factory/                 # Factory Method Pattern
├── COR_code/                        # Chain of Responsibility
├── decorator_pattern/               # Decorator Pattern
├── facade/                          # Facade Pattern
├── filter_pattern/                  # Filter/Criteria Pattern
├── flyweight_pattern/               # Flyweight Pattern
├── interpreter_code/                # Interpreter Pattern
├── iterator_pattern/                # Iterator Pattern
├── mediator_pattern/                # Mediator Pattern
├── memento_pattern/                 # Memento Pattern
├── object-pool/                      # Object Pool Pattern
├── observer_pattern/                # Observer Pattern
├── prototype-pattern/                # Prototype Pattern
├── proxy_pattern/                   # Proxy Pattern
├── singleton/                       # Singleton Pattern
├── state_pattern/                   # State Pattern
├── strategy_pattern/                # Strategy Pattern
├── template_method_pattern/         # Template Method Pattern
└── visitor_pattern/                 # Visitor Pattern
```

## ▶️ How to Run

Each pattern directory contains an `App.java` file that demonstrates the pattern usage:

1. **Navigate to a pattern directory:**
```bash
cd AbstractFactoryPattern
```

2. **Compile and run:**
```bash
javac *.java
java App
```

3. **Or use your IDE:**
   - Open the `App.java` file
   - Right-click and select "Run"

## 🎯 Pattern Examples

### Creational Pattern Example - Singleton
```java
public class SingletonLogger {
    private static SingletonLogger instance;
    
    private SingletonLogger() {}
    
    public static SingletonLogger getInstance() {
        if (instance == null) {
            instance = new SingletonLogger();
        }
        return instance;
    }
}
```

### Structural Pattern Example - Adapter
```java
public class BankAccountAdapter implements BankAccountInfo {
    private LegacyBankAccount legacyAccount;
    private PersonalInfoDB personalInfo;
    
    public BankAccountAdapter(LegacyBankAccount legacy, PersonalInfoDB info) {
        this.legacyAccount = legacy;
        this.personalInfo = info;
    }
    
    @Override
    public String getEmail() {
        return personalInfo.getEmail();
    }
}
```

### Behavioral Pattern Example - Observer
```java
public class ProductSubject extends Subject {
    private String state;
    
    public void setState(String state) {
        this.state = state;
        notifyAllObservers();
    }
}
```

## 🧪 Testing

Each pattern includes:
- **Main class (`App.java`)** - Demonstrates pattern usage
- **Core pattern classes** - Implementation of pattern components
- **Example domain objects** - Real-world context examples

## 🏗️ Design Principles Applied

- **Single Responsibility Principle (SRP)**
- **Open/Closed Principle (OCP)**
- **Liskov Substitution Principle (LSP)**
- **Interface Segregation Principle (ISP)**
- **Dependency Inversion Principle (DIP)**

## 📖 Learning Resources

- [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) - Gang of Four
- [Head First Design Patterns](https://www.oreilly.com/library/view/head-first-design/0596007124/)
- [Refactoring Guru - Design Patterns](https://refactoring.guru/design-patterns)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Gang of Four for the original Design Patterns book
- Java community for continuous inspiration
- Contributors and pattern enthusiasts

---

**Happy Coding! 🚀**

> "Design patterns are not about patterns, they are about communication" - Grady Booch