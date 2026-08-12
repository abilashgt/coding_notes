# Go vs C vs Java Syntax Comparison

This note compares the core syntax of Go, C, and Java, with the emphasis on how Go keeps the language compact and readable.

## Big Picture

Go is closer to C than Java in its surface syntax, but it removes a lot of low-level ceremony and adds a few modern conveniences.

- Go: C-like layout with cleaner declarations, built-in concurrency, and fewer special cases.
- C: minimal, procedural, manual, and very close to the machine.
- Java: verbose, class-oriented, brace-heavy, and object-centric.

## Quick Comparison

| Feature | Go | C | Java |
| --- | --- | --- | --- |
| Program structure | Package + functions + optional types | Functions and globals | Classes and methods |
| Entry point | `func main()` | `int main(void)` | `public static void main(String[] args)` |
| Variable declaration | `x := 10` or `var x int = 10` | `int x = 10;` | `int x = 10;` |
| Type syntax | Type after name in many declarations | Type before name | Type before name in declarations |
| Functions | Free functions and methods on types | Free functions | Methods usually inside classes |
| Inheritance | No class inheritance | No | Yes |
| Interfaces | Structural interfaces | No built-in interface system | Explicit, class-based |
| Error handling | Multiple return values, often `error` | Return codes | Exceptions |
| Memory management | Garbage collected | Manual | Garbage collected |
| Generics | Yes | No | Yes |

## Hello World

### Go

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, world")
}
```

### C

```c
#include <stdio.h>

int main(void) {
    printf("Hello, world\n");
    return 0;
}
```

### Java

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, world");
    }
}
```

## Declarations

Go is designed to make common declarations short and easy to read.

### Variables

Go:

```go
count := 5
name := "go"
```

Go also supports explicit typing:

```go
var count int = 5
var name string = "go"
```

C:

```c
int count = 5;
char *name = "go";
```

Java:

```java
int count = 5;
String name = "go";
```

### Constants

Go:

```go
const max = 10
```

C:

```c
#define MAX 10
const int max = 10;
```

Java:

```java
final int max = 10;
```

## Functions

Go uses a simple function declaration style and allows multiple return values.

Go:

```go
func add(a int, b int) int {
    return a + b
}
```

C:

```c
int add(int a, int b) {
    return a + b;
}
```

Java:

```java
int add(int a, int b) {
    return a + b;
}
```

Multiple returns in Go:

```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}
```

This is one of the most useful syntax differences in Go. Instead of throwing exceptions, Go usually returns an `error` value explicitly.

## Control Flow

### If

Go:

```go
if x > 0 {
    fmt.Println("positive")
}
```

C:

```c
if (x > 0) {
    printf("positive\n");
}
```

Java:

```java
if (x > 0) {
    System.out.println("positive");
}
```

Go removes parentheses around conditions, which makes conditionals shorter.

### For

Go:

```go
for i := 0; i < 3; i++ {
    fmt.Println(i)
}
```

C:

```c
for (int i = 0; i < 3; i++) {
    printf("%d\n", i);
}
```

Java:

```java
for (int i = 0; i < 3; i++) {
    System.out.println(i);
}
```

Go also uses `for` for while-style loops:

```go
for x < 10 {
    x++
}
```

And infinite loops:

```go
for {
    // loop forever
}
```

## Data Structures

### Arrays and Slices

Go:

```go
nums := []int{1, 2, 3}
```

C:

```c
int nums[] = {1, 2, 3};
```

Java:

```java
int[] nums = {1, 2, 3};
```

Go slices are a major part of the language. They are more flexible than arrays and are the default choice for most sequence work.

### Maps

Go:

```go
ages := map[string]int{
    "alice": 30,
    "bob":   25,
}
```

C:

```c
// no built-in map type
```

Java:

```java
Map<String, Integer> ages = new HashMap<>();
```

## Types and Methods

Go uses types plus methods attached to receiver types:

```go
type Person struct {
    Name string
}

func (p Person) Greet() string {
    return "Hi, " + p.Name
}
```

This is a key Go design choice:

- No classes
- No inheritance tree
- Methods are attached to named types
- Behavior is often expressed through interfaces instead of base classes

C has structs, but no methods in the language itself.

```c
typedef struct {
    const char *name;
} Person;
```

Java is class-based, so methods belong to classes.

```java
class Person {
    String name;

    Person(String name) {
        this.name = name;
    }

    String greet() {
        return "Hi, " + name;
    }
}
```

## Interfaces

Go interfaces are implicitly satisfied.

Go:

```go
type Greeter interface {
    Greet() string
}
```

A type implements the interface automatically if it has the required method:

```go
type Person struct {
    Name string
}

func (p Person) Greet() string {
    return "Hi, " + p.Name
}
```

No `implements` keyword is needed. This keeps code decoupled and makes small interfaces very common.

C:

```c
// no built-in interface system
```

Java:

```java
interface Greeter {
    String greet();
}
```

## Error Handling

Go favors explicit error handling instead of exceptions.

Go:

```go
value, err := riskyCall()
if err != nil {
    return err
}
```

C:

```c
if (risky_call() != 0) {
    fprintf(stderr, "error\n");
}
```

Java:

```java
try {
    riskyCall();
} catch (Exception e) {
    System.out.println(e.getMessage());
}
```

This is one of the most important syntax patterns in Go. It looks simple, but it strongly shapes how Go code is written.

## Syntax Style

Go syntax is intentionally conservative:

- Curly braces are required
- Semicolons are usually omitted
- Parentheses are often omitted in control flow
- Indentation is conventional, but formatting is standardized by `gofmt`
- Declarations are short, especially with `:=`

Example:

```go
if err != nil {
    return err
}
```

The result is code that tends to be easier to scan than Java and less ceremony-heavy than C.

## What Stands Out in Go

If you are comparing the three languages primarily for syntax, Go’s main advantages are:

1. Short, readable declarations
2. Simpler function and method syntax
3. Built-in support for slices, maps, and concurrency primitives
4. Interfaces without explicit inheritance wiring
5. Explicit, idiomatic error handling

## Summary

Go keeps enough of C’s directness to feel lightweight, but removes much of the boilerplate that makes Java verbose and C repetitive. The syntax is especially strong for:

- Small, clear functions
- Simple data structures
- Interface-driven design
- Explicit error handling

If Go is about readable systems code and C is about low-level control, Java sits on the other side with structured verbosity and a heavier class-oriented style.
