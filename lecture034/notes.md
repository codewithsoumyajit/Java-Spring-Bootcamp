# Java Generics: Comprehensive Notes
## Type Safety | Casting | Raw Types | Generic Classes | Generic Methods | Bounded Types | Type Erasure

---

## Table of Contents
1. [What are Generics and Why They Exist](#1-what-are-generics-and-why-they-exist)
2. [Type Safety: Compile Time vs Runtime](#2-type-safety-compile-time-vs-runtime)
3. [Casting: Upcasting and Downcasting](#3-casting-upcasting-and-downcasting)
4. [The Problem with Object-Based Storage](#4-the-problem-with-object-based-storage)
5. [Raw Types and Pre-Generics Collections](#5-raw-types-and-pre-generics-collections)
6. [Generic Classes](#6-generic-classes)
7. [Type Parameter Naming, Diamond, Multiple Parameters](#7-type-parameter-naming-diamond-multiple-parameters)
8. [Generic Methods](#8-generic-methods)
9. [Bounded Type Parameters](#9-bounded-type-parameters)
10. [Type Erasure: How Generics Work Internally](#10-type-erasure-how-generics-work-internally)
11. [Restrictions of Generics](#11-restrictions-of-generics)
12. [Invariance and a Wildcard Preview](#12-invariance-and-a-wildcard-preview)
13. [Key Rules & Common Mistakes](#13-key-rules--common-mistakes)
14. [Quick Revision Cheatsheet](#14-quick-revision-cheatsheet)

---

## 1. What are Generics and Why They Exist

**Generics** (Java 5) let you write classes, interfaces and methods that
work with **any type**, while the **compiler still checks the types**.

You write the logic once, and the caller decides the type:

```java
Box<String>  a = new Box<>("hello");
Box<Integer> b = new Box<>(42);
```

### Three benefits

| Benefit | Meaning |
|---------|---------|
| **Type safety** | Wrong types are rejected at **compile time**, not at runtime |
| **No manual casting** | `String s = list.get(0);` instead of `(String) list.get(0)` |
| **Code reuse** | One class/method serves many types |

---

## 2. Type Safety: Compile Time vs Runtime

| Error found at | Cost |
|----------------|------|
| **Compile time** | Cheap: shown in the IDE, before the program runs |
| **Runtime** | Expensive: may happen in production, for a user |

Generics move a whole category of bugs (`ClassCastException`) from runtime
to compile time.

```java
// Without generics: compiles, crashes later
// With generics: does not even compile
List<String> names = new ArrayList<>();
names.add("Rohit");
// names.add(10);     // COMPILE ERROR
```

---

## 3. Casting: Upcasting and Downcasting

### 3.1 Upcasting (specific to general)
Always safe. Done **implicitly**.

```java
class Animal { }
class Dog extends Animal { void bark() { System.out.println("Woof"); } }

Dog d = new Dog();
Animal a = d;          // upcast, no cast operator needed
Object o = d;          // also an upcast
```

After upcasting, the reference only exposes the **general type's** methods
(`a.bark()` is a compile error), but the object is still a `Dog`.

### 3.2 Downcasting (general to specific)
Needs an **explicit cast**. The compiler trusts you, so the JVM checks
**at runtime**.

```java
Animal a = new Dog();
Dog d = (Dog) a;       // OK: the real object IS a Dog

Animal b = new Animal();
Dog x = (Dog) b;       // compiles, but throws ClassCastException at runtime
```

### 3.3 ClassCastException

```java
Object o = "hello";
Integer i = (Integer) o;    // ClassCastException:
                            // class java.lang.String cannot be cast to class java.lang.Integer
```

The compiler only sees `Object -> Integer` (legal in the hierarchy). It cannot
know that `o` holds a String. So the failure appears **at runtime**.

### 3.4 Safe downcasting with instanceof

```java
Object o = "hello";
if (o instanceof String) {
    String s = (String) o;
    System.out.println(s.length());
}
// Java 16+: if (o instanceof String s) { s.length(); }
```

### Summary

| | Direction | Syntax | Safe? | Checked |
|--|-----------|--------|-------|---------|
| Upcasting | child to parent | implicit | Always | compile time |
| Downcasting | parent to child | `(Child) x` | Not guaranteed | **runtime** |

> Generics exist largely to **remove the need for downcasting**.

---

## 4. The Problem with Object-Based Storage

Before generics, to store "any type" you used `Object`, because
everything is an `Object` (upcasting).

```java
class Box {
    private Object value;
    public void set(Object value) { this.value = value; }
    public Object get()           { return value; }
}
```

### Problem 1: Type information is lost

```java
Box b = new Box();
b.set("hello");

// String s = b.get();           // COMPILE ERROR: Object cannot become String
String s = (String) b.get();     // manual cast needed

// b.get().length();             // COMPILE ERROR: Object has no length()
```

### Problem 2: Wrong type goes in silently

```java
Box b = new Box();
b.set("hello");                  // we MEAN to store numbers
Integer n = (Integer) b.get();   // compiles fine, ClassCastException at RUNTIME
```

### Problem 3: Operations are impossible without casting

```java
Box b = new Box();
b.set(10);
// int r = b.get() + 5;          // COMPILE ERROR: Object + int
int r = (Integer) b.get() + 5;   // cast required
```

### Problem 4: Anything is accepted

```java
b.set(10);
b.set("text");                   // allowed
b.set(new Date());               // allowed
```

The compiler cannot help, because the box accepts **everything**.

### Duplicate-class approach is also bad

```java
class IntegerBox { Integer value; }
class StringBox  { String  value; }
class DoubleBox  { Double  value; }   // endless copies of the same logic
```

Generics solve both: **one class, full type safety**.

---

## 5. Raw Types and Pre-Generics Collections

Before Java 5, collections stored `Object`:

```java
List list = new ArrayList();      // raw type
list.add("Java");
list.add(100);                    // nothing stops this
String s = (String) list.get(1);  // ClassCastException at runtime
```

With generics:

```java
List<String> list = new ArrayList<>();
list.add("Java");
// list.add(100);                 // COMPILE ERROR
String s = list.get(0);           // no cast
```

### What is a raw type?
Using a generic class **without** a type argument (`List` instead of
`List<String>`). It exists only for backward compatibility with pre-Java-5
code. The compiler warns ("unchecked"). **Avoid raw types in new code.**

---

## 6. Generic Classes

Add a **type parameter** in angle brackets after the class name.

```java
class Box<T> {
    private T value;

    public Box(T value)      { this.value = value; }
    public void set(T value) { this.value = value; }
    public T get()           { return value; }
}
```

`T` is a placeholder. When you create the object, you supply the real type:

```java
Box<String> s = new Box<>("hello");
String text = s.get();            // no cast
// s.set(10);                     // COMPILE ERROR

Box<Integer> n = new Box<>(10);
int total = n.get() + 5;          // 15, works directly

Box<Double> d = new Box<>(3.14);
```

The same class now keeps its **type information**, so it is both flexible
and safe.

### Generic interfaces and inheritance

```java
interface Container<T> { void add(T item); T get(int i); }

class MyList<T> implements Container<T> { /* ... */ }        // stays generic
class NameList implements Container<String> { /* ... */ }    // fixes T = String
```

---

## 7. Type Parameter Naming, Diamond, Multiple Parameters

### Naming conventions (single uppercase letters)

| Letter | Meaning |
|--------|---------|
| `T` | Type |
| `E` | Element (collections) |
| `K`, `V` | Key, Value (maps) |
| `N` | Number |
| `R` | Return/Result type |

### Diamond operator `<>` (Java 7)
The compiler infers the type on the right side:

```java
Box<String> b = new Box<String>("x");   // old, repetitive
Box<String> b = new Box<>("x");         // preferred
```

### Multiple type parameters

```java
class Pair<K, V> {
    private final K key;
    private final V value;
    public Pair(K key, V value) { this.key = key; this.value = value; }
    public K getKey()   { return key; }
    public V getValue() { return value; }
}

Pair<String, Integer> p = new Pair<>("age", 21);
String k = p.getKey();     // String
int    v = p.getValue();   // Integer unboxed
```

### Only reference types are allowed

```java
// Box<int> b;                 // COMPILE ERROR
Box<Integer> b = new Box<>(5); // wrapper class; autoboxing converts 5 to Integer
```

This ties back to wrapper classes. Beware of `null` unboxing:
`int x = box.get();` throws `NullPointerException` if the box holds `null`.

---

## 8. Generic Methods

A **generic method** declares its **own** type parameter, placed **before the
return type**. It can live in a normal (non-generic) class.

```java
class Util {
    public static <T> void print(T item) {
        System.out.println(item);
    }

    public static <T> T firstOf(T[] arr) {
        return arr[0];
    }

    public static <T> void swap(T[] arr, int i, int j) {
        T temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

### Calling

```java
Util.print("hello");              // T inferred as String
Util.print(42);                   // T inferred as Integer
Util.<Double>print(3.14);         // explicit type argument (rarely needed)

String[] names = {"A", "B", "C"};
String f = Util.firstOf(names);   // no cast
Util.swap(names, 0, 2);           // [C, B, A]
```

### Syntax breakdown

```
public static  <T>   T     firstOf( T[] arr )
   modifiers  type   return  name    parameters
              param  type
```

### Generic class vs generic method

| | Generic class | Generic method |
|--|---------------|----------------|
| `T` declared on | the class `Box<T>` | the method `<T> void f()` |
| `T` fixed when | the object is created | each time the method is called |
| Scope of `T` | whole class | that method only |
| Static allowed | `T` NOT usable in static members | static generic methods are fine |

```java
class Box<T> {
    // static T x;                       // COMPILE ERROR
    // static void f(T t) { }            // COMPILE ERROR (T belongs to the instance)
    static <U> void g(U u) { }           // OK: own type parameter
}
```

A method may declare **several** type parameters: `static <K, V> void show(K k, V v)`.

---

## 9. Bounded Type Parameters

By default `T` can be **anything**, so inside the class you can call only
`Object` methods. A **bound** restricts `T` and unlocks the bound's methods.

### Upper bound with `extends`

```java
class Calculator<T extends Number> {
    private T value;
    public Calculator(T value) { this.value = value; }

    public double doubled() {
        return value.doubleValue() * 2;     // allowed: T is a Number
    }
}

new Calculator<Integer>(10);     // OK
new Calculator<Double>(2.5);     // OK
// new Calculator<String>("x");  // COMPILE ERROR: String is not a Number
```

Without the bound, `value.doubleValue()` would not compile, because `T` is
only known to be an `Object`.

### Bounded generic method

```java
public static <T extends Number> double sum(List<T> list) {
    double total = 0;
    for (T n : list) total += n.doubleValue();
    return total;
}

sum(List.of(1, 2, 3));          // 6.0
sum(List.of(1.5, 2.5));         // 4.0
// sum(List.of("a", "b"));      // COMPILE ERROR
```

### Bounding with an interface: Comparable

```java
public static <T extends Comparable<T>> T max(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}

max(3, 9);              // 9
max("apple", "pear");   // pear
// max(new Object(), new Object());   // COMPILE ERROR: Object is not Comparable
```

Why the bound? Without it you cannot call `compareTo`, since not every
type is comparable.

### Multiple bounds

```java
class Demo<T extends Number & Comparable<T>> { }
```

Rules:
- Use `&` to combine.
- If one bound is a **class**, it must be **first**; the rest are interfaces.
- Only one class bound is allowed (single inheritance).

### Note on keyword
In bounds, `extends` means **"is a subtype of"** for both classes and
interfaces. There is no `implements` here.

---

## 10. Type Erasure: How Generics Work Internally

Generics are a **compile-time feature**. After checking, the compiler
**erases** the type parameters. The JVM never sees `T`.

### What the compiler does
1. **Checks** all type usage against the type arguments.
2. **Replaces** `T` with `Object` (or with its **bound**, if any).
3. **Inserts casts** where needed.
4. Generates **bridge methods** in a few overriding cases.

```java
// You write
class Box<T> { T value; T get() { return value; } }
Box<String> b = new Box<>();
String s = b.get();

// After erasure (conceptually)
class Box { Object value; Object get() { return value; } }
Box b = new Box();
String s = (String) b.get();     // cast inserted by the compiler
```

With a bound, erasure uses the bound:

```java
class Calc<T extends Number> { T v; }    // erased to:  Number v;
```

### Proof that types vanish at runtime

```java
List<String>  a = new ArrayList<>();
List<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass());   // true
```

### Why erasure? Backward compatibility
Java 5 had to keep working with millions of pre-generics classes and the
same JVM, so generics were added in the **compiler** only.

### Heap pollution: how raw types defeat the check

```java
List<String> strs = new ArrayList<>();
List raw = strs;               // unchecked warning
raw.add(10);                   // compiles; runtime has no idea
String s = strs.get(0);        // ClassCastException HERE (the inserted cast)
```

The failure appears at the **use**, far from the real mistake. This is why
raw types and ignored "unchecked" warnings are dangerous.

---

## 11. Restrictions of Generics

All come from erasure:

```java
class Box<T> {
    // T obj = new T();                 // cannot instantiate T
    // T[] arr = new T[10];             // cannot create generic array
    // static T shared;                 // no static fields of type T
    // if (x instanceof T) { }          // no instanceof with T
    // if (list instanceof List<String>) { }   // no instanceof with parameterized type
}
// Box<int> b;                           // no primitives
// class MyEx<T> extends Exception { }   // generic class cannot extend Throwable
```

Workarounds:

| Need | Use |
|------|-----|
| `new T()` | pass a `Supplier<T>` or a `Class<T>` |
| `T[]` | `List<T>` or `(T[]) new Object[n]` with `@SuppressWarnings("unchecked")` |
| primitive | wrapper class |

Overloading trap: after erasure these clash:

```java
// void f(List<String> l) { }
// void f(List<Integer> l) { }      // COMPILE ERROR: same erasure
```

---

## 12. Invariance and a Wildcard Preview

### Generics are invariant

`Dog` is an `Animal`, but `List<Dog>` is **not** a `List<Animal>`.

```java
List<Dog> dogs = new ArrayList<>();
// List<Animal> animals = dogs;       // COMPILE ERROR
```

Why: if it were allowed, you could do `animals.add(new Cat())` and corrupt
a list that is really full of dogs. (Arrays *are* covariant, which is why
`Animal[] a = new Dog[1]; a[0] = new Cat();` fails only at runtime with
`ArrayStoreException`. Generics choose compile-time safety.)

### Wildcard preview (a separate topic)

| Syntax | Meaning | Typical use |
|--------|---------|-------------|
| `List<?>` | list of unknown type | read as `Object` |
| `List<? extends Number>` | Number or a subtype | **read** (producer) |
| `List<? super Integer>` | Integer or a supertype | **write** (consumer) |

```java
static double sum(List<? extends Number> list) {
    double t = 0;
    for (Number n : list) t += n.doubleValue();
    return t;
}
sum(new ArrayList<Integer>());    // works (T-bound version would also work)
```

Rule of thumb **PECS**: *Producer Extends, Consumer Super.*
(Wildcards are normally taught as their own lecture.)

---

## 13. Key Rules & Common Mistakes

```java
// 1. Raw types
List list = new ArrayList();               // avoid; use List<String>

// 2. Primitive type argument
// Box<int> b;                              // use Box<Integer>

// 3. Calling a method the type may not have
class Bad<T> { T v; double d() { return v.doubleValue(); } }   // COMPILE ERROR
class Good<T extends Number> { T v; double d() { return v.doubleValue(); } }  // OK

// 4. Static member using the class type parameter
class Box<T> { // static T x;                // COMPILE ERROR }

// 5. new T() / new T[n]
// use Supplier<T> or List<T>

// 6. Assuming List<Dog> is a List<Animal>
// it is not; use List<? extends Animal> for read-only access

// 7. Ignoring "unchecked" warnings
// they mark exactly the places where ClassCastException can appear later

// 8. Comparing T values with > or <
// static <T> boolean gt(T a, T b) { return a > b; }     // COMPILE ERROR
static <T extends Comparable<T>> boolean gt(T a, T b) { return a.compareTo(b) > 0; }

// 9. Null unboxing from Box<Integer>
// int x = box.get();        // NPE if the value is null

// 10. Instanceof with parameterized types
// if (obj instanceof List<String>)    // COMPILE ERROR; use List<?>
```

---

## 14. Quick Revision Cheatsheet

```
WHY GENERICS
──────────────────────────────────────────────────────────────
 Type safety at COMPILE time, no manual casts, one class for many types
 Removes most ClassCastException risk

CASTING
──────────────────────────────────────────────────────────────
 Upcast: child -> parent, implicit, always safe
 Downcast: parent -> child, explicit, checked at RUNTIME
 ClassCastException when the real object is not the target type
 Guard with instanceof

OBJECT-BASED BOX (the problem)
──────────────────────────────────────────────────────────────
 Stores Object: loses type info, needs casts, accepts anything,
 wrong type found only at runtime

SYNTAX
──────────────────────────────────────────────────────────────
 class Box<T> { T value; }            Box<String> b = new Box<>("x");
 class Pair<K,V> { }                  Pair<String,Integer> p = ...
 static <T> void print(T x)           Util.print("a");  Util.<String>print("a");
 Only reference types (use wrappers)  Diamond <> infers the type

BOUNDS
──────────────────────────────────────────────────────────────
 <T extends Number>                   unlocks Number methods
 <T extends Comparable<T>>            allows compareTo
 <T extends Number & Comparable<T>>   class bound FIRST, then interfaces
 "extends" in bounds covers classes and interfaces

INTERNALS: TYPE ERASURE
──────────────────────────────────────────────────────────────
 Generics exist only at compile time
 T -> Object (or its bound); compiler inserts casts
 List<String>.getClass() == List<Integer>.getClass()
 Raw types can pollute the heap -> ClassCastException later

RESTRICTIONS (from erasure)
──────────────────────────────────────────────────────────────
 no new T(), no new T[], no static T, no instanceof T / List<String>,
 no primitives, no generic Throwable, no overloads with same erasure

INVARIANCE
──────────────────────────────────────────────────────────────
 List<Dog> is NOT List<Animal>
 ? extends = read (producer), ? super = write (consumer)  [PECS]
```

---

*End of Notes*