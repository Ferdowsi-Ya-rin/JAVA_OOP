# Java Quiz Preparation — Lecture 13: Exception Handling

## Original request
Explain the lecture in a beginner-friendly, detailed, coding-focused way for a Java quiz. Cover what each concept is, why it is used, how it works, syntax, complete code, important-line explanations, output, common mistakes, and quiz practice. Clearly separate what to memorize from what to understand.

## 1. What is an exception?

An exception is an unwanted event or problem that occurs while a program is running and interrupts its normal flow. Exception handling allows a program to respond to such problems instead of ending unexpectedly.

## 2. Error vs Exception

- An **Error** represents a serious problem that applications generally are not expected to handle.
- An **Exception** represents a condition that a program may be able to handle.

Both belong to Java's `Throwable` hierarchy.

## 3. Checked and unchecked exceptions

- **Checked exceptions** are checked by the compiler. A method must handle them or declare them with `throws`.
- **Unchecked exceptions** occur at runtime and are not required to be declared or caught by the compiler.
- Errors are separate from ordinary exceptions.

Common unchecked exceptions:
- `ArithmeticException` — for example, integer division by zero.
- `NullPointerException` — using a reference whose value is `null`.
- `NumberFormatException` — converting an invalid numeric String.
- `ArrayIndexOutOfBoundsException` — accessing an invalid array index.

## 4. try-catch

### Syntax
```java
try {
    // code that may cause an exception
}
catch (ExceptionType e) {
    // handle the exception
}
```

### Example
```java
public class Main {
    public static void main(String[] args) {
        try {
            int result = 10 / 0;
            System.out.println(result);
        }
        catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        }

        System.out.println("Program continues");
    }
}
```

Output:
```text
Cannot divide by zero
Program continues
```

The risky statement is placed in `try`. When the exception occurs, normal execution of the try block stops and the matching catch block executes. The program then continues after the try-catch structure.

## 5. Multiple catch blocks

A try block can be followed by multiple catch blocks.

```java
public class Main {
    public static void main(String[] args) {
        try {
            int[] numbers = {10, 20, 30};
            System.out.println(numbers[5]);
        }
        catch (ArithmeticException e) {
            System.out.println("Arithmetic problem");
        }
        catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Invalid array index");
        }
        catch (Exception e) {
            System.out.println("Other exception");
        }
    }
}
```

Output:
```text
Invalid array index
```

Only the first matching catch block executes. Put more specific exception types before a general `Exception` catch block.

## 6. finally

The `finally` block normally executes after the try-catch structure, whether an exception occurs or not. It is often used for cleanup.

```java
public class Main {
    public static void main(String[] args) {
        try {
            int result = 10 / 2;
            System.out.println(result);
        }
        catch (ArithmeticException e) {
            System.out.println("Arithmetic error");
        }
        finally {
            System.out.println("Finally block executed");
        }
    }
}
```

Output:
```text
5
Finally block executed
```

A `finally` block may not execute if the JVM terminates abruptly, for example through `System.exit()`.

## 7. throw keyword

`throw` is used to explicitly throw an exception object.

```java
public class Main {
    public static void main(String[] args) {
        int age = 15;

        try {
            if (age < 18) {
                throw new ArithmeticException("Not eligible");
            }

            System.out.println("Eligible");
        }
        catch (ArithmeticException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

Output:
```text
Not eligible
```

`throw new ArithmeticException(...)` creates and throws an exception. The catch block handles it.

## 8. throws keyword

`throws` appears in a method declaration. It declares that the method may pass an exception to the caller.

```java
import java.io.IOException;

class Test {
    void readFile() throws IOException {
        throw new IOException("File problem");
    }
}

public class Main {
    public static void main(String[] args) {
        Test t = new Test();

        try {
            t.readFile();
        }
        catch (IOException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

Output:
```text
File problem
```

Difference:
- `throw` actually throws an exception object.
- `throws` declares possible exceptions in a method signature.

## 9. Exception propagation

Exception propagation means an exception travels back through the method-call chain until a method handles it. If no method handles it, the program terminates with an uncaught exception.

## 10. Exception handling rules in method overriding

For checked exceptions:
- If the parent method does not declare a checked exception, the overriding child method cannot introduce a new or broader checked exception.
- If the parent method declares a checked exception, the child may declare the same or a narrower checked exception, or no checked exception.
- Unchecked exceptions are not restricted by these checked-exception rules.

## 11. Three coding practice examples

### Example A: Division with try-catch
```java
public class Main {
    public static void main(String[] args) {
        int a = 10;
        int b = 0;

        try {
            System.out.println(a / b);
        }
        catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        }
    }
}
```

### Example B: Invalid array index and multiple catch
```java
public class Main {
    public static void main(String[] args) {
        try {
            int[] arr = {10, 20, 30};
            System.out.println(arr[5]);
        }
        catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Invalid index");
        }
        catch (Exception e) {
            System.out.println("Something went wrong");
        }
        finally {
            System.out.println("Program finished");
        }
    }
}
```

### Example C: Throw an exception for invalid marks
```java
public class Main {
    public static void main(String[] args) {
        int marks = 120;

        try {
            if (marks > 100 || marks < 0) {
                throw new ArithmeticException("Invalid marks");
            }

            System.out.println("Valid marks");
        }
        catch (ArithmeticException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

## 12. Common mistakes
- Writing risky code outside the try block.
- Catching a general `Exception` before a more specific exception.
- Confusing `throw` and `throws`.
- Forgetting that `throw` needs an exception object.
- Assuming `finally` executes even after every possible kind of JVM termination.
- Forgetting to handle or declare checked exceptions.

## 13. Memorize vs understand

**Memorize**
- `try`, `catch`, `finally`, `throw`, `throws`.
- `throw` throws an exception; `throws` declares it.
- Common exception names and what causes them.
- Specific catch blocks should come before a general catch block.

**Understand**
- How execution moves from try to catch.
- Why exception handling allows a program to continue.
- How exceptions propagate through method calls.
- Why a checked exception must be handled or declared.

## 14. Quick practice
1. Handle division by zero using `try-catch`.
2. Handle an invalid array index.
3. Use two catch blocks for two different exception types.
4. Print a message from `finally`.
5. Use `throw` when marks are outside 0–100.
6. Write a method that declares `throws IOException`.
