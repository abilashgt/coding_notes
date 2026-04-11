# Java vs Scala

Java and Scala both run on the JVM and can interoperate with each other, but they are designed with different priorities.

## Core Difference

- **Java** favors clarity, explicitness, and broad maintainability.
- **Scala** favors expressiveness, conciseness, and stronger functional programming support.

## Syntax

- **Java** uses more verbose, straightforward syntax.
- **Scala** is more concise and flexible, but often harder to read for beginners.

| Feature              | Java                                      | Scala                                       |
| -------------------- | ----------------------------------------- | ------------------------------------------- |
| Variable declaration | `int x = 10;`                             | `val x = 10`                                |
| Mutable variable     | `int x = 10; x = 20;`                     | `var x = 10; x = 20`                        |
| Function / method    | `int add(int a, int b) { return a + b; }` | `def add(a: Int, b: Int): Int = a + b`      |
| Class                | `class Person { String name; }`           | `class Person(val name: String)`            |
| Main entry           | `public static void main(String[] args)`  | `def main(args: Array[String]): Unit`       |
| Conditional          | `if (x > 0) { ... } else { ... }`         | `if (x > 0) ... else ...`                   |
| Switch / match       | `switch (x) { case 1: ... }`              | `x match { case 1 => ... }`                 |
| Lambda               | `(x) -> x + 1`                            | `x => x + 1`                                |
| Collection iteration | `for (String s : list) { ... }`           | `for (s <- list) { ... }`                   |
| Data model shortcut  | `record Person(String name, int age) {}`  | `case class Person(name: String, age: Int)` |

## Semantics Comparison

Syntax is about how code looks. Semantics is about what the code means and how it behaves when it runs. Java and Scala can express similar logic, but they encourage different ways of thinking.

| Semantic Area             | Java                                                    | Scala                                                               |
| ------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------- |
| Default style             | Primarily imperative and object-oriented                | Mixes object-oriented and functional programming naturally          |
| Mutability                | Mutable patterns are common                             | Immutability is encouraged with `val` and immutable collections     |
| Expressions vs statements | Many language constructs are statements                 | Most constructs can be used as expressions that return values       |
| Null handling             | `null` is common and must be checked carefully          | Often uses `Option` to represent missing values more safely         |
| Error handling            | Exceptions are the main model                           | Exceptions exist, but `Try`, `Either`, and `Option` are also common |
| Pattern matching          | More limited                                            | Rich pattern matching is a core language feature                    |
| Functions                 | Methods are central; functional support was added later | Functions are first-class and deeply integrated                     |
| Data modeling             | Often requires more explicit class structure            | `case class` gives concise immutable data models                    |
| Side effects              | Side effects are common in ordinary style               | Functional Scala often tries to isolate side effects                |

### Main Semantic Difference

Java usually expresses logic as a sequence of instructions. Scala more often expresses logic as transformations of values. That makes Scala code more declarative, while Java code is often more operational and explicit.

### Example

Java:

```java
if (user != null) {
    return user.getName();
} else {
    return "Unknown";
}
```

Scala:

```scala
user.map(_.name).getOrElse("Unknown")
```

Both express the same idea, but Scala more strongly encourages value transformations and explicit handling of absence instead of direct null checks.

## Data Comparison

Data comparison looks at how Java and Scala represent values, collections, and structured models in everyday code.

| Data Area | Java | Scala |
| --- | --- | --- |
| Integer value | `int x = 10;` | `val x: Int = 10` |
| Mutable value | `int x = 10; x = 20;` | `var x = 10; x = 20` |
| Immutable value | `final int x = 10;` | `val x = 10` |
| List data | `List<Integer> nums = List.of(1, 2, 3);` | `val nums = List(1, 2, 3)` |
| Missing value | `Optional<String> name = Optional.of(\"Ana\");` | `val name = Some(\"Ana\")` |
| Data model | `record Person(String name, int age) {}` | `case class Person(name: String, age: Int)` |
| Equality | `a.equals(b)` | `a == b` |
| Transform collection | `nums.stream().map(n -> n * 2).toList()` | `nums.map(_ * 2)` |

### Code Examples

#### Immutable Data

```java
final int x = 10;
```

```scala
val x = 10
```

#### Collection Data

```java
List<Integer> numbers = List.of(1, 2, 3, 4);
List<Integer> doubled = numbers.stream()
    .map(n -> n * 2)
    .toList();
```

```scala
val numbers = List(1, 2, 3, 4)
val doubled = numbers.map(_ * 2)
```

#### Data Model

```java
record Person(String name, int age) {}
```

```scala
case class Person(name: String, age: Int)
```

Scala data handling is usually more compact and value-oriented, while Java data handling is usually more explicit and structured.

## Control Flow Comparison

Control flow is about how a program decides what to do, when to do it, and in what order execution happens.

| Control Flow Area | Java | Scala |
| --- | --- | --- |
| `if / else` | `if (score >= 50) { result = "Pass"; } else { result = "Fail"; }` | `val result = if (score >= 50) "Pass" else "Fail"` |
| Multi-branch choice | `switch (day) { case 1 -> "Mon"; default -> "Other"; }` | `day match { case 1 => "Mon"; case _ => "Other" }` |
| Looping | `for (int n : nums) { System.out.println(n); }` | `for (n <- nums) println(n)` |
| Filter while iterating | `for (int n : nums) { if (n % 2 == 0) System.out.println(n); }` | `for (n <- nums if n % 2 == 0) println(n)` |
| While loop | `while (x < 10) { x++; }` | `while (x < 10) { x += 1 }` |
| Exception handling | `try { run(); } catch (Exception e) { handle(); }` | `try { run() } catch { case _: Exception => handle() }` |

### Code Examples

#### Conditional

```java
String label;
if (age >= 18) {
    label = "Adult";
} else {
    label = "Minor";
}
```

```scala
val label = if (age >= 18) "Adult" else "Minor"
```

#### Multi-Branch

```java
String kind = switch (n) {
    case 0 -> "zero";
    case 1 -> "one";
    default -> "many";
};
```

```scala
val kind = n match {
  case 0 => "zero"
  case 1 => "one"
  case _ => "many"
}
```

#### Iteration

```java
for (int n : numbers) {
    if (n % 2 == 0) {
        System.out.println(n);
    }
}
```

```scala
for (n <- numbers if n % 2 == 0) {
  println(n)
}
```

Scala control flow is usually more expression-oriented and compact, while Java control flow is usually more explicit and statement-oriented.

## Abstractions Comparison

Abstractions are the code structures used to organize logic and reuse behavior, such as classes, interfaces, traits, methods, and functions.

| Abstraction Area | Java | Scala |
| --- | --- | --- |
| Class | `class Person { String name; Person(String name) { this.name = name; } }` | `class Person(val name: String)` |
| Interface / trait | `interface Greeter { void greet(); }` | `trait Greeter { def greet(): Unit }` |
| Inheritance | `class Dog extends Animal {}` | `class Dog extends Animal` |
| Implement behavior | `class User implements Greeter { public void greet() { ... } }` | `class User extends Greeter { def greet(): Unit = ... }` |
| Abstract member | `abstract class Shape { abstract double area(); }` | `abstract class Shape { def area: Double }` |
| Function abstraction | `int add(int a, int b) { return a + b; }` | `def add(a: Int, b: Int): Int = a + b` |
| Anonymous function | `(x) -> x + 1` | `x => x + 1` |
| Generic abstraction | `class Box<T> { T value; }` | `class Box[T](val value: T)` |
| Mix in behavior | Often uses interfaces plus separate utility patterns | Traits can be mixed directly into classes |

### Code Examples

#### Class and Constructor

```java
class Person {
    private final String name;

    Person(String name) {
        this.name = name;
    }
}
```

```scala
class Person(val name: String)
```

#### Interface vs Trait

```java
interface Greeter {
    void greet();
}

class User implements Greeter {
    public void greet() {
        System.out.println("Hello");
    }
}
```

```scala
trait Greeter {
  def greet(): Unit
}

class User extends Greeter {
  def greet(): Unit = println("Hello")
}
```

#### Generic Abstraction

```java
class Box<T> {
    T value;

    Box(T value) {
        this.value = value;
    }
}
```

```scala
class Box[T](val value: T)
```

Scala abstractions are usually more compact and composable, while Java abstractions are usually more explicit and familiar to a wider range of developers.

Scala syntax is usually shorter and more expressive, while Java syntax is usually more explicit and uniform.

## Programming Style

- **Java** is primarily object-oriented, with modern support for functional features like lambdas and streams.
- **Scala** combines object-oriented and functional programming as first-class styles.

## Type System

- **Java** has a strong static type system with generics and improving type inference.
- **Scala** has a more advanced type system with better inference, pattern matching, case classes, and more expressive abstractions.

## Boilerplate

- **Java** usually requires more boilerplate for classes, data models, and common patterns.
- **Scala** reduces boilerplate significantly through concise syntax and built-in language features.

## Learning Curve

- **Java** is easier to learn and more predictable for most developers.
- **Scala** has a steeper learning curve because of its syntax, abstractions, and functional concepts.

## Readability and Team Use

- **Java** is often better for large teams that value consistency and easy onboarding.
- **Scala** can be very elegant in skilled hands, but code quality varies more depending on team discipline.

## Ecosystem

- **Java** has a larger ecosystem, more libraries, more jobs, and broader enterprise adoption.
- **Scala** has a smaller but strong ecosystem in areas like data engineering and distributed systems, especially around Spark.

## Performance

- Both usually perform well on the JVM.
- **Java** tends to have more predictable performance and tooling familiarity.
- **Scala** can match Java closely, but some abstractions may add complexity in debugging and tuning.

## When to Choose Java

- You want simpler maintenance.
- Your team has mixed experience levels.
- You need broad hiring compatibility.
- You prefer explicit, conventional code.

## When to Choose Scala

- You want functional programming features on the JVM.
- You value concise and expressive code.
- You are working with Scala-heavy ecosystems like Spark.
- Your team is comfortable with advanced abstractions.

## Short Summary

Java is usually the safer choice for maintainability, onboarding, and ecosystem breadth. Scala is usually the stronger choice for expressive programming and functional design, but it demands a higher skill ceiling from the team.
