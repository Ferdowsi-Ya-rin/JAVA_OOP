# Java Quiz — Four Programming Problems and Solutions

## Original request
Answer the four Java programming problems according to the four DIU lectures: Lecture 8 (Inheritance and Polymorphism), Lecture 10 (Abstraction), Lecture 12 (ArrayList), and Lecture 13 (Exception Handling). Keep the answers focused on the requirements.

---

## Problem 1 — Vehicle Service Center

A Vehicle Service Center needs two interfaces: `ServiceA` with `basicService()` and `ServiceB` with `advancedService()`. Both `Car` and `Bike` must implement both interfaces. Create one object of each class and call both service methods.

### Solution
```java
interface ServiceA {
    void basicService();
}

interface ServiceB {
    void advancedService();
}

class Car implements ServiceA, ServiceB {

    public void basicService() {
        System.out.println("Car: Basic servicing - Oil change");
    }

    public void advancedService() {
        System.out.println("Car: Advanced servicing - Engine tuning");
    }
}

class Bike implements ServiceA, ServiceB {

    public void basicService() {
        System.out.println("Bike: Basic servicing - Oil change");
    }

    public void advancedService() {
        System.out.println("Bike: Advanced servicing - Engine tuning");
    }
}

public class Main {
    public static void main(String[] args) {

        Car c = new Car();
        Bike b = new Bike();

        c.basicService();
        c.advancedService();

        b.basicService();
        b.advancedService();
    }
}
```

### Output
```text
Car: Basic servicing - Oil change
Car: Advanced servicing - Engine tuning
Bike: Basic servicing - Oil change
Bike: Advanced servicing - Engine tuning
```

---

## Problem 2 — E-commerce Payment Processor

`PaymentProcessor` needs to use a `Logger` briefly inside a method. It must not store Logger as a field. A Logger object is passed in, used to write the transaction log, and not retained.

### Solution
```java
class Logger {

    void writeLog(String message) {
        System.out.println("Transaction Log: " + message);
    }
}

class PaymentProcessor {

    void processPayment(Logger logger, String transaction) {
        logger.writeLog(transaction);
    }
}

public class Main {
    public static void main(String[] args) {

        PaymentProcessor p = new PaymentProcessor();

        p.processPayment(new Logger(), "Payment successful: $500");
    }
}
```

### Output
```text
Transaction Log: Payment successful: $500
```

---

## Problem 3 — DIU Campus Security & Access Control System

Students and Teachers access the Digital Campus differently. All users receive alerts through a common notification mechanism. Use an interface, an abstract class, and concrete classes.

### Solution
```java
interface Notification {
    void sendNotification(String message);
}

abstract class CampusUser implements Notification {

    String name;
    int id;

    CampusUser(String name, int id) {
        this.name = name;
        this.id = id;
    }

    abstract void accessDigitalCampus();

    public void sendNotification(String message) {
        System.out.println(name + " received: " + message);
    }
}

class Student extends CampusUser {

    Student(String name, int id) {
        super(name, id);
    }

    void accessDigitalCampus() {
        System.out.println("Student " + name + " accesses student portal.");
    }
}

class Teacher extends CampusUser {

    Teacher(String name, int id) {
        super(name, id);
    }

    void accessDigitalCampus() {
        System.out.println("Teacher " + name + " accesses teacher portal.");
    }
}

public class Main {
    public static void main(String[] args) {

        Student s = new Student("Rahim", 101);
        Teacher t = new Teacher("Karim", 201);

        s.accessDigitalCampus();
        t.accessDigitalCampus();

        s.sendNotification("Your class starts at 10 AM.");
        t.sendNotification("Your salary notice is available.");
    }
}
```

### Output
```text
Student Rahim accesses student portal.
Teacher Karim accesses teacher portal.
Rahim received: Your class starts at 10 AM.
Karim received: Your salary notice is available.
```

---

## Problem 4 — Arithmetic Calculator

Create a `Calculator` class with private `num1` and `num2`, getter/setter methods, arithmetic methods, and exception handling for division by zero. The `User` class contains `main()` and has an association with `Calculator`.

### Solution
```java
class Calculator {

    private double num1;
    private double num2;

    public void setNum1(double num1) {
        this.num1 = num1;
    }

    public void setNum2(double num2) {
        this.num2 = num2;
    }

    public double getNum1() {
        return num1;
    }

    public double getNum2() {
        return num2;
    }

    public double add() {
        return num1 + num2;
    }

    public double subtract() {
        return num1 - num2;
    }

    public double multiply() {
        return num1 * num2;
    }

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
}

public class User {
    public static void main(String[] args) {

        Calculator c = new Calculator();

        c.setNum1(20);
        c.setNum2(5);

        System.out.println("Addition: " + c.add());
        System.out.println("Subtraction: " + c.subtract());
        System.out.println("Multiplication: " + c.multiply());
        System.out.println("Division: " + c.divide());
    }
}
```

### Output
```text
Addition: 25.0
Subtraction: 15.0
Multiplication: 100.0
Division: 4.0
```
