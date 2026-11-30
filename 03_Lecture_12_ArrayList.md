# Java Quiz Preparation — Lecture 12: ArrayList

## Original request
Explain the lecture in a beginner-friendly, detailed, coding-focused way for a Java quiz. Cover what each concept is, why it is used, how it works, syntax, complete code, important-line explanations, output, common mistakes, and quiz practice. Clearly separate what to memorize from what to understand.

## 1. What is an ArrayList?

An `ArrayList` is a resizable array provided by Java's `java.util` package. Unlike a normal array, its size can grow or shrink when elements are added or removed.

### Why use it?
- Add and remove elements without manually creating a new array.
- Store a collection of values.
- Access elements using an index.

## 2. Import and create an ArrayList

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> cars = new ArrayList<>();

        cars.add("Volvo");
        cars.add("BMW");
        cars.add("Ford");
        cars.add("Mazda");

        System.out.println(cars);
    }
}
```

Output:
```text
[Volvo, BMW, Ford, Mazda]
```

Important lines:
- `import java.util.ArrayList;` imports the class.
- `ArrayList<String>` declares an ArrayList that stores String values.
- `new ArrayList<>()` creates the object.
- `add()` inserts an element.
- Printing the list displays its elements.

## 3. Generics and wrapper classes

The type inside angle brackets specifies what kind of values the ArrayList stores.

```java
ArrayList<String> names = new ArrayList<>();
ArrayList<Integer> numbers = new ArrayList<>();
ArrayList<Double> prices = new ArrayList<>();
```

Use wrapper types such as `Integer` and `Double`, not primitive types such as `int` and `double`, as the generic type.

## 4. Important ArrayList methods

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> numbers = new ArrayList<>();

        numbers.add(10);             // add an element
        numbers.add(20);
        numbers.add(30);

        System.out.println(numbers.get(0)); // get element at index 0

        numbers.set(1, 25);           // replace element at index 1
        numbers.remove(0);            // remove element at index 0

        System.out.println(numbers.size()); // number of elements
        System.out.println(numbers);

        numbers.clear();              // remove all elements
        System.out.println(numbers);
    }
}
```

Output:
```text
10
2
[25, 30]
[]
```

### Methods to know
- `add(value)` — adds an element.
- `get(index)` — retrieves an element.
- `set(index, value)` — replaces an element.
- `remove(index)` — removes an element by index.
- `size()` — returns the number of elements.
- `clear()` — removes all elements.

When removing from an `ArrayList<Integer>`, `remove(0)` means remove the element at index 0. To remove a particular Integer value, use the appropriate object form, for example `numbers.remove(Integer.valueOf(20))`.

## 5. Loop through an ArrayList

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> cars = new ArrayList<>();

        cars.add("Volvo");
        cars.add("BMW");
        cars.add("Ford");

        for (int i = 0; i < cars.size(); i++) {
            System.out.println(cars.get(i));
        }

        for (String car : cars) {
            System.out.println(car);
        }
    }
}
```

The first loop uses an index. The enhanced for-each loop visits each element directly.

## 6. Sorting an ArrayList

```java
import java.util.ArrayList;
import java.util.Collections;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> numbers = new ArrayList<>();

        numbers.add(30);
        numbers.add(10);
        numbers.add(20);

        Collections.sort(numbers);

        System.out.println(numbers);
    }
}
```

Output:
```text
[10, 20, 30]
```

`Collections` must be imported separately. `Collections.sort(numbers)` sorts the list in ascending order.

## 7. ArrayList of objects

An ArrayList can store objects created from a class.

```java
import java.util.ArrayList;

class Person {
    String name;
    int age;

    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    void display() {
        System.out.println(name + " " + age);
    }
}

public class Main {
    public static void main(String[] args) {
        ArrayList<Person> people = new ArrayList<>();

        people.add(new Person("Rahim", 20));
        people.add(new Person("Karim", 22));

        for (Person p : people) {
            p.display();
        }
    }
}
```

Output:
```text
Rahim 20
Karim 22
```

`ArrayList<Person>` stores Person objects. Each `new Person(...)` creates an object, which is added to the list. The for-each loop retrieves each object and calls its `display()` method.

## 8. Common mistakes
- Forgetting `import java.util.ArrayList;`.
- Using primitive types such as `int` inside the generic brackets instead of `Integer`.
- Using an index that does not exist.
- Confusing `size()` with an array's `length`.
- Forgetting `import java.util.Collections;` when sorting.
- Confusing removal by index with removal by value.

## 9. Memorize vs understand

**Memorize**
```java
ArrayList<Integer> numbers = new ArrayList<>();
numbers.add(10);
numbers.get(0);
numbers.set(0, 20);
numbers.remove(0);
numbers.size();
numbers.clear();
Collections.sort(numbers);
```

**Understand**
- Why ArrayList is resizable.
- How indexes work.
- How a loop visits every element.
- How an ArrayList can store objects, not just Strings or numbers.

## 10. Quick practice
1. Create an ArrayList of five integers and print it.
2. Change the second element using `set()`.
3. Remove the first element.
4. Print the list's size.
5. Sort the list.
6. Create an ArrayList of Student objects and display each student's details.
