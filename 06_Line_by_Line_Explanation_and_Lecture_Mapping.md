# Explanation of the Four Problems — Specification by Specification and Lecture Mapping

## Original request
Explain, one problem at a time, which part of which lecture is used in each line of code. Also explain briefly what each specification asks for.

---

# Problem 1 — Vehicle Service Center

**Main concept:** Lecture 10 — Abstraction (Interface).

### Specification 1: Create two interfaces
```java
interface ServiceA {
    void basicService();
}

interface ServiceB {
    void advancedService();
}
```
An interface declares methods that implementing classes must provide. `ServiceA` declares basic servicing; `ServiceB` declares advanced servicing.

**Lecture:** 10 — Interface.

### Specification 2: Both Car and Bike implement both interfaces
```java
class Car implements ServiceA, ServiceB {
```
`implements` connects a class to an interface. A class can implement multiple interfaces, separated by commas.

```java
class Bike implements ServiceA, ServiceB {
```
Bike also promises to implement both methods.

**Lecture:** 10 — Implementing multiple interfaces.

### Specification 3: Provide the service behavior
```java
public void basicService() {
    System.out.println("Car: Basic servicing - Oil change");
}

public void advancedService() {
    System.out.println("Car: Advanced servicing - Engine tuning");
}
```
These methods provide the implementations declared by the interfaces. The Bike class contains its own implementations as well.

**Lecture:** 10 — Interface method implementation.

### Specification 4: Create objects
```java
Car c = new Car();
Bike b = new Bike();
```
`new` creates objects. `c` and `b` are reference variables used to access those objects.

**Concept:** Basic Java classes and objects.

### Specification 5: Call both service methods
```java
c.basicService();
c.advancedService();

b.basicService();
b.advancedService();
```
These statements call both methods on each object. Each object uses its class's implementation.

**Lecture:** 10 — Interface implementation and method calls.

---

# Problem 2 — E-commerce Payment Processor

**Main concepts:** Basic Java classes, objects, methods, and passing an object as a method parameter. This problem does not directly test a major topic from the four lectures.

### Specification 1: Create Logger
```java
class Logger {
    void writeLog(String message) {
        System.out.println("Transaction Log: " + message);
    }
}
```
`Logger` is a class. Its `writeLog()` method accepts a String and prints the transaction details.

### Specification 2: Create PaymentProcessor
```java
class PaymentProcessor {
```
This class handles payment processing.

### Specification 3: Use Logger only inside a method
```java
void processPayment(Logger logger, String transaction) {
    logger.writeLog(transaction);
}
```
- `processPayment()` is a method.
- `Logger logger` is an object parameter.
- `String transaction` receives the transaction message.
- `logger.writeLog(transaction)` calls the Logger object's method.
- Logger is not declared as an instance field in PaymentProcessor.

### Specification 4: Pass a newly created Logger object
```java
PaymentProcessor p = new PaymentProcessor();

p.processPayment(new Logger(), "Payment successful: $500");
```
The first statement creates a PaymentProcessor object. In the method call, `new Logger()` creates a Logger object and passes it directly to the method. It is used there rather than stored as a PaymentProcessor field.

**Concept:** Passing an object as a method argument and temporary object use.

---

# Problem 3 — DIU Campus Security & Access Control System

**Main concepts:** Lecture 10 — Abstract Class and Interface; Lecture 8 — Inheritance and `super`.

### Specification 1: Create a common notification interface
```java
interface Notification {
    void sendNotification(String message);
}
```
The interface declares the notification method that implementing classes must provide.

**Lecture:** 10 — Interface.

### Specification 2: Create an abstract class
```java
abstract class CampusUser implements Notification {
```
`CampusUser` is abstract and implements the Notification interface. It represents common features of campus users.

**Lecture:** 10 — Abstract class and interface.

### Specification 3: Store common information
```java
String name;
int id;

CampusUser(String name, int id) {
    this.name = name;
    this.id = id;
}
```
The name and ID are shared by Students and Teachers. The constructor initializes them. `this.name` refers to the object's instance variable; `name` is the parameter.

**Lecture:** 10 — Abstract classes can have variables and constructors.

### Specification 4: Declare an abstract access method
```java
abstract void accessDigitalCampus();
```
This method has no body. Each concrete child class must provide its own implementation.

**Lecture:** 10 — Abstract methods.

### Specification 5: Implement the notification method
```java
public void sendNotification(String message) {
    System.out.println(name + " received: " + message);
}
```
This is a concrete method with a body. It implements the interface method and provides common notification behavior to both user types.

**Lecture:** 10 — Concrete methods and interface implementation.

### Specification 6: Create Student
```java
class Student extends CampusUser {
    Student(String name, int id) {
        super(name, id);
    }

    void accessDigitalCampus() {
        System.out.println("Student " + name + " accesses student portal.");
    }
}
```
- `extends` makes Student inherit from CampusUser.
- `super(name, id)` calls the parent constructor.
- `accessDigitalCampus()` implements the abstract method for Students.

**Lecture:** 8 — Inheritance and `super`; Lecture 10 — Implementing abstract methods.

### Specification 7: Create Teacher
```java
class Teacher extends CampusUser {
    Teacher(String name, int id) {
        super(name, id);
    }

    void accessDigitalCampus() {
        System.out.println("Teacher " + name + " accesses teacher portal.");
    }
}
```
Teacher also inherits the common user data and initializes it through `super`. It provides its own access behavior.

**Lecture:** 8 — Inheritance and `super`; Lecture 10 — Abstract method implementation.

### Specification 8: Create objects and call methods
```java
Student s = new Student("Rahim", 101);
Teacher t = new Teacher("Karim", 201);

s.accessDigitalCampus();
t.accessDigitalCampus();

s.sendNotification("Your class starts at 10 AM.");
t.sendNotification("Your salary notice is available.");
```
The first two statements create objects. The next two call each class's own access method. The final two call the common notification method inherited through CampusUser.

**Lecture:** 8 — Inheritance; Lecture 10 — Abstract class and interface.

---

# Problem 4 — Arithmetic Calculator

**Main concepts:** Encapsulation and association (basic OOP), plus Lecture 13 — Exception Handling.

### Specification 1: Private instance variables
```java
class Calculator {
    private double num1;
    private double num2;
```
The variables store two numbers. `private` prevents direct access from another class. `double` allows decimal values.

**Concept:** Encapsulation.

### Specification 2: Getter and setter methods
```java
public void setNum1(double num1) {
    this.num1 = num1;
}

public void setNum2(double num2) {
    this.num2 = num2;
}
```
Setters modify private variables. `this.num1` means the instance variable; the parameter `num1` is the incoming value.

```java
public double getNum1() {
    return num1;
}

public double getNum2() {
    return num2;
}
```
Getters return the private values to the caller.

**Concept:** Encapsulation through private fields, getters, and setters.

### Specification 3: Arithmetic methods
```java
public double add() {
    return num1 + num2;
}

public double subtract() {
    return num1 - num2;
}

public double multiply() {
    return num1 * num2;
}
```
Each method calculates an operation and returns the result.

**Concept:** Methods and return values.

### Specification 4: Division and exception handling
```java
public double divide() {
    try {
        if (num2 == 0) {
            throw new ArithmeticException("Cannot divide by zero");
        }

        return num1 / num2;
    }
    catch (ArithmeticException e) {
        System.out.println(e.getMessage());
        return 0.0;
    }
}
```
- `try` contains code that may cause an exception.
- The `if` checks whether the divisor is zero.
- `throw` explicitly throws an exception.
- `ArithmeticException` represents the arithmetic problem.
- `catch` handles the exception.
- `e.getMessage()` displays its message.
- `return 0.0` returns a fallback value so the method completes.

**Lecture:** 13 — `try`, `catch`, `throw`, and `ArithmeticException`.

### Specification 5: Create the User class and main method
```java
public class User {
    public static void main(String[] args) {
```
`User` is a separate class. `main()` is the program's entry point.

### Specification 6: Create a Calculator object
```java
Calculator c = new Calculator();
```
Creates a Calculator object. `c` is its reference variable.

**Concept:** Object creation and association between classes through object use.

### Specification 7: Set the values
```java
c.setNum1(20);
c.setNum2(5);
```
Calls the setter methods to modify the private variables without accessing them directly.

**Concept:** Encapsulation.

### Specification 8: Display all results
```java
System.out.println("Addition: " + c.add());
System.out.println("Subtraction: " + c.subtract());
System.out.println("Multiplication: " + c.multiply());
System.out.println("Division: " + c.divide());
```
Each statement calls a method and prints its returned result.

**Concept:** Method calls and return values; Lecture 13 is used in the division method for exception handling.

---

## Quick lecture-to-question map

| Problem | Main concepts | Lecture |
|---|---|---|
| 1 — Vehicle Service Center | Interfaces and implementing multiple interfaces | Lecture 10 |
| 2 — Payment Processor | Classes, objects, methods, object parameter | Basic Java OOP; not directly covered by the four lectures |
| 3 — Campus Security | Abstract class, interface, inheritance, `super` | Lectures 8 and 10 |
| 4 — Calculator | Encapsulation, getters/setters, association, exception handling | Basic Java OOP and Lecture 13 |

Lecture 12 — ArrayList — is not used in these four programming solutions.
