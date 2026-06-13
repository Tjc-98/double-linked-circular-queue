# double-linked-circular-queue

A generic double linked circular queue with front and back insertion and removal in Java.

---

## About

Written in Java, this project implements a generic queue backed by a doubly linked circular list. Elements can be added to the front or back and removed from either end. The queue state is printed after every operation, and an error message is shown when a removal is attempted on an empty queue.

## Usage

Run the program to execute the built-in test cases. The output shows the queue state after each operation in the format `[x],[y],[z]`.

## Getting Started

### Prerequisites

- Java 21 or later
- Maven

### Building

**Unix / Windows**
```
mvn compile
```

### Running

**Unix / Windows**
```
mvn exec:java -Dexec.mainClass="Main"
```

---

MIT License - see [LICENSE](LICENSE)
