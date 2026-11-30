# Java Quiz Preparation — Lecture 10: Abstraction, Abstract Class and Interface

## Original request
Explain the lecture in a beginner-friendly, detailed, coding-focused way for a Java quiz. Cover what each concept is, why it is used, how it works, syntax, complete code, important-line explanations, output, common mistakes, and quiz practice. Clearly separate what to memorize from what to understand.

## 1. Abstraction

### What it is
Abstraction means showing the necessary features while hiding implementation details.

### Why it is used
- Focuses on what an object must do rather than every detail of how it does it.
- Establishes a common structure for related classes.
- Helps organize code and reduce dependency on implementation details.

Java commonly achieves abstraction through **abstract classes** and **interfaces**.

## 2. Abstract class

### What it is
A class declared with the `abstract` keyword. It cannot be instantiated directly. It can contain abstract methods (without a body) and concrete methods (with a body).

### Syntax
```java
abstract class ClassName {
    abstract void methodName();

    void normalMethod() {
        System.out.println("This is a normal method");
    }
}
```

### Example
```java
abstract class Vehicle {
    abstract void move();

    void fuel() {
        System.out.println("Vehicle needs fuel");
    }
}

class Car extends Vehicle {
    @Override
    void move() {
        System.out.println("Car moves on the road");
    }
}

public class Main {
    public static void main(String[] args) {
        Car c = new Car();
        c.move();
        c.fuel();
    }
}
```

Output:
```text
Car moves on the road
Vehicle needs fuel
```

### Explanation
- `abstract class Vehicle` declares an abstract class.
- `abstract void move();` declares a method without a body.
- `void fuel()` is a concrete method because it has a body.
- `Car extends Vehicle` inherits the abstract class.
- `Car` implements `move()`, so it provides the missing behavior.
- An abstract class can have constructors, variables, static methods, final methods, abstract methods, and concrete methods.
- A class with an abstract method must itself be abstract.
- A concrete subclass must implement inherited abstract methods, unless that subclass is also abstract.

## 3. Interface

### What it is
An interface defines a contract: classes that implement it must provide the required method implementations.

### Syntax
```java
interface InterfaceName {
    void methodName();
}

class ClassName implements InterfaceName {
    public void methodName() {
        // implementation
    }
}
```

### Example
```java
interface Drawing {
    void draw();
}

class Line implements Drawing {
    public void draw() {
        System.out.println("Drawing a line");
    }
}

public class Main {
    public static void main(String[] args) {
        Line l = new Line();
        l.draw();
    }
}
```

Output:
```text
Drawing a line
```

The method implementation is `public` because interface methods are public. In the introductory lecture model, interface methods are treated as public abstract methods unless otherwise specified.

## 4. Implementing multiple interfaces

A class can implement more than one interface.

```java
interface ServiceA {
    void basicService();
}

interface ServiceB {
    void advancedService();
}

class Car implements ServiceA, ServiceB {
    public void basicService() {
        System.out.println("Basic car service");
    }

    public void advancedService() {
        System.out.println("Advanced car service");
    }
}

public class Main {
    public static void main(String[] args) {
        Car c = new Car();
        c.basicService();
        c.advancedService();
    }
}
```

Output:
```text
Basic car service
Advanced car service
```

`implements ServiceA, ServiceB` connects the class to both interfaces. The class must implement the methods required by both.

## 5. Abstract class vs interface

| Abstract class | Interface |
|---|---|
| Declared using `abstract class` | Declared using `interface` |
| A class inherits using `extends` | A class connects using `implements` |
| Can have abstract and concrete methods | Defines a method contract; introductory examples use abstract methods |
| Can have constructors and instance variables | No constructors |
| A class can extend only one class | A class can implement multiple interfaces |

## 6. Common mistakes
- Trying to create an object directly from an abstract class.
- Forgetting to implement an abstract method in a concrete subclass.
- Using `extends` instead of `implements` when implementing an interface.
- Forgetting that interface method implementations must be public.
- Forgetting that a class can implement multiple interfaces by separating them with commas.

## 7. Memorize vs understand

**Memorize**
- `abstract class` declares an abstract class.
- `abstract` before a method declares a method without a body.
- `interface` declares an interface.
- `extends` is used for class inheritance.
- `implements` is used to implement an interface.
- A class can implement multiple interfaces.

**Understand**
- Why abstract classes cannot be instantiated.
- Why a concrete subclass must implement abstract methods.
- Why interfaces are useful as common contracts.
- When an abstract class is more suitable than an interface.

## 8. Quick practice
1. Create an abstract `Shape` class with an abstract `area()` method.
2. Create a `Circle` class that extends `Shape`.
3. Create two interfaces and implement both in one class.
4. Write a program that creates an object of a concrete subclass and calls its methods.
