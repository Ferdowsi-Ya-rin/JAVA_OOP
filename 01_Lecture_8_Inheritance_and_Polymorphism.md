# Java Quiz Preparation — Lecture 8: Inheritance and Polymorphism

## Original request
Explain the lecture in a beginner-friendly, detailed, coding-focused way for a Java quiz. Cover what each concept is, why it is used, how it works, syntax, complete code, important-line explanations, output, common mistakes, and quiz practice. Clearly separate what to memorize from what to understand.

## 1. Inheritance

### What it is
Inheritance is an OOP feature in which one class acquires the properties and behaviors of another class. The existing class is the **parent/superclass/base class**. The class that inherits is the **child/subclass/derived class**.

### Why it is used
- Reuse common variables and methods.
- Avoid writing the same code repeatedly.
- Organize related classes using a parent-child relationship.

### Syntax
```java
class Child extends Parent {
    // additional variables and methods
}
```
`extends` is the keyword used when one class inherits another class. Inheritance represents an **IS-A** relationship.

### Complete example
```java
class Vehicle {
    void run() {
        System.out.println("Vehicle is running");
    }
}

class Bike extends Vehicle {
    void display() {
        System.out.println("This is a bike");
    }
}

public class Main {
    public static void main(String[] args) {
        Bike b = new Bike();
        b.run();
        b.display();
    }
}
```

### Output
```text
Vehicle is running
This is a bike
```

`Bike` inherits `run()` from `Vehicle`, so the Bike object can call both its inherited method and its own method.

## 2. Types of inheritance commonly discussed

- **Single:** one child inherits from one parent.
- **Multilevel:** a class inherits from a child class, forming a chain.
- **Hierarchical:** multiple child classes inherit from the same parent.
- Java does not support multiple inheritance through classes (one class cannot `extend` two classes). Multiple interfaces can be implemented instead.

## 3. Method overriding

### What it is
A child class provides its own implementation of a method already defined in its parent class.

### Why it is used
The child class may need behavior that is more specific than the parent's behavior.

### Example
```java
class Vehicle {
    void run() {
        System.out.println("Vehicle is running");
    }
}

class Bike extends Vehicle {
    @Override
    void run() {
        System.out.println("Bike is running safely");
    }
}

public class Main {
    public static void main(String[] args) {
        Bike b = new Bike();
        b.run();
    }
}
```

### Output
```text
Bike is running safely
```

### Important rules
- The method name must be the same.
- The parameter list must be the same.
- There must be an inheritance relationship.
- The child method supplies the implementation used for the child object.

## 4. The `super` keyword

`super` refers to the immediate parent class. It is commonly used to access a parent variable, call a parent method, or call a parent constructor.

### Parent variable or method
```java
class Animal {
    String name = "Animal";

    void display() {
        System.out.println("Parent method");
    }
}

class Dog extends Animal {
    String name = "Dog";

    void show() {
        System.out.println(super.name);
        super.display();
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.show();
    }
}
```

### Output
```text
Animal
Parent method
```

### Parent constructor
```java
class Person {
    Person(String name) {
        System.out.println("Name: " + name);
    }
}

class Student extends Person {
    Student(String name) {
        super(name);
        System.out.println("Student constructor");
    }
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student("Rahim");
    }
}
```

Output:
```text
Name: Rahim
Student constructor
```

`super(...)` calls the parent constructor and must be the first statement in the child constructor.

## 5. Polymorphism

Polymorphism means “many forms”: the same method name or parent reference can behave in different ways depending on the situation.

### Compile-time polymorphism: method overloading
Multiple methods have the same name but different parameter lists.

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculator c = new Calculator();
        System.out.println(c.add(2, 3));
        System.out.println(c.add(2.5, 3.5));
        System.out.println(c.add(1, 2, 3));
    }
}
```

Output:
```text
5
6.0
6
```

The compiler selects the method based on the arguments. Changing only the return type is not enough to overload a method.

### Runtime polymorphism: method overriding
A parent reference can refer to a child object. The overridden method that runs is selected at runtime.

```java
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("Cat meows");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Cat();
        a.sound();
    }
}
```

Output:
```text
Cat meows
```

## 6. Common mistakes
- Using `extends` for an interface implementation instead of `implements`.
- Trying to inherit from two classes.
- Overloading methods with only different return types.
- Changing the parameter list unintentionally when trying to override.
- Forgetting that a child constructor can call the parent constructor with `super(...)`.

## 7. Memorize vs understand

**Memorize**
- `extends` means class inheritance.
- `super` refers to the parent class.
- Overloading: same method name, different parameters.
- Overriding: child redefines a parent method with the same signature.

**Understand**
- Why inheritance reduces repeated code.
- Why the child object can call inherited methods.
- Why an overridden method can behave differently for a child object.
- How compile-time overloading differs from runtime overriding.

## 8. Quick practice
1. Create a `Person` parent class and a `Student` child class.
2. Override a `display()` method in the child.
3. Create two `add()` methods with different parameter lists.
4. Use `super` to call a parent constructor.
