# Java Generics Part 2: Wildcards & Type Erasure
## Invariance | ? | ? extends | ? super | PECS | T vs ? | Type Erasure | Restrictions

---

## Table of Contents
1. [Running Example: Animal, Dog, Cat](#1-running-example-animal-dog-cat)
2. [Arrays are Covariant, Generics are Invariant](#2-arrays-are-covariant-generics-are-invariant)
3. [Why Generics Must Be Invariant](#3-why-generics-must-be-invariant)
4. [The Problem Invariance Creates](#4-the-problem-invariance-creates)
5. [Unbounded Wildcard `?`](#5-unbounded-wildcard-)
6. [Upper Bounded Wildcard `? extends T` (Covariance)](#6-upper-bounded-wildcard--extends-t-covariance)
7. [Lower Bounded Wildcard `? super T` (Contravariance)](#7-lower-bounded-wildcard--super-t-contravariance)
8. [Wildcard Subtyping Map](#8-wildcard-subtyping-map)
9. [PECS: Producer Extends, Consumer Super](#9-pecs-producer-extends-consumer-super)
10. [Type Parameter `T` vs Wildcard `?`](#10-type-parameter-t-vs-wildcard-)
11. [Wildcard Capture](#11-wildcard-capture)
12. [Type Erasure in Depth](#12-type-erasure-in-depth)
13. [Consequences of Erasure](#13-consequences-of-erasure)
14. [Why Primitives Are Not Supported](#14-why-primitives-are-not-supported)
15. [Key Rules & Common Mistakes](#15-key-rules--common-mistakes)
16. [Quick Revision Cheatsheet](#16-quick-revision-cheatsheet)

---

## 1. Running Example: Animal, Dog, Cat

```java
class Animal { void eat() { System.out.println(getClass().getSimpleName() + " eats"); } }
class Dog extends Animal { void bark() { System.out.println("Woof"); } }
class Cat extends Animal { void meow() { System.out.println("Meow"); } }
class Puppy extends Dog { }
```

```
        Object
          |
        Animal
        /    \
      Dog    Cat
       |
     Puppy
```

Used throughout: `Dog` IS-A `Animal`. The question this lecture answers:
**does `List<Dog>` IS-A `List<Animal>`?**

---

## 2. Arrays are Covariant, Generics are Invariant

### Terminology

| Term | Meaning | Example |
|------|---------|---------|
| **Covariant** | if `Dog <: Animal` then `X<Dog> <: X<Animal>` | arrays |
| **Contravariant** | if `Dog <: Animal` then `X<Animal> <: X<Dog>` | `? super` usage |
| **Invariant** | no relationship between `X<Dog>` and `X<Animal>` | generics |

(`<:` means "is a subtype of".)

### Arrays: covariant (and unsafe at runtime)

```java
Animal[] animals = new Dog[2];     // compiles: Dog[] is an Animal[]
animals[0] = new Dog();            // fine
animals[1] = new Cat();            // compiles! runtime: ArrayStoreException
```

The compiler sees an `Animal[]`, so adding a `Cat` looks legal. The JVM knows
the real array is a `Dog[]` and checks every store at **runtime**.

### Generics: invariant (safe at compile time)

```java
List<Dog> dogs = new ArrayList<>();
List<Animal> animals = dogs;       // COMPILE ERROR
```

| | Arrays | Generics |
|--|--------|----------|
| Variance | covariant | invariant |
| Error caught | runtime (`ArrayStoreException`) | compile time |
| Type known at runtime | yes (reified) | no (erased) |

Java 1.0 had no generics, so arrays were made covariant to allow methods
like `sort(Object[])`. Generics came later and chose safety.

---

## 3. Why Generics Must Be Invariant

Suppose `List<Dog>` **were** a `List<Animal>`:

```java
List<Dog> dogs = new ArrayList<>();
List<Animal> animals = dogs;       // pretend this is allowed
animals.add(new Cat());            // legal for List<Animal>
Dog d = dogs.get(0);               // a Cat is in a list of Dogs -> ClassCastException
```

The same object is reachable through two references. A write through the
"wide" view breaks the "narrow" view. Invariance blocks this at the root.

**Core principle:** a container that you can both read from and write to
cannot be safely covariant.

---

## 4. The Problem Invariance Creates

```java
static void feedAll(List<Animal> animals) {
    for (Animal a : animals) a.eat();
}

List<Dog> dogs = new ArrayList<>();
feedAll(dogs);                     // COMPILE ERROR
```

`feedAll` only **reads**, so it is perfectly safe for dogs, yet it is rejected.
We need a way to say "a list of Animal **or any subtype**". That is a wildcard.

---

## 5. Unbounded Wildcard `?`

`List<?>` means "a list of **some unknown type**".

```java
List<?> list = new ArrayList<String>();   // also OK: List<Integer>, List<Dog> ...
```

### Reading
Every element is at least an `Object`:

```java
Object o = list.get(0);                   // OK
// String s = list.get(0);                // COMPILE ERROR (type unknown)
```

### Writing
Nothing can be added, because the exact type is unknown:

```java
// list.add("hi");     // COMPILE ERROR (it might be a List<Integer>)
// list.add(10);       // COMPILE ERROR
list.add(null);        // OK: null belongs to every type
```

### Operations that still work
Methods whose parameters are not the element type:

```java
list.size(); list.isEmpty(); list.clear();
list.contains("x");     // contains(Object)
list.remove("x");       // remove(Object)
for (Object o : list) { }
```

### `List<?>` vs `List<Object>` vs raw `List`

| | `List<?>` | `List<Object>` | `List` (raw) |
|--|-----------|----------------|--------------|
| Accepts `List<String>` argument | Yes | **No** (invariance) | Yes |
| Can add elements | only `null` | any object | any object (unchecked) |
| Type safe | Yes | Yes | **No** |

### Typical use

```java
static void printAll(List<?> list) {
    for (Object o : list) System.out.println(o);
}
static int countNulls(Collection<?> c) { int n = 0; for (Object o : c) if (o == null) n++; return n; }
```

Use `?` when the code works with the list **independent of the element type**
(printing, size, clearing, reversing via helper).

`List<?>` is also a **reifiable** type, so `obj instanceof List<?>` compiles
(see section 13).

---

## 6. Upper Bounded Wildcard `? extends T` (Covariance)

`List<? extends Animal>` = "a list of `Animal` **or any subtype**".

```java
List<? extends Animal> list;
list = new ArrayList<Animal>();    // OK
list = new ArrayList<Dog>();       // OK
list = new ArrayList<Cat>();       // OK
// list = new ArrayList<Object>(); // COMPILE ERROR (Object is not an Animal)
```

### Reading: allowed (as `Animal`)

```java
Animal a = list.get(0);            // every possibility is at least an Animal
for (Animal x : list) x.eat();
// Dog d = list.get(0);            // COMPILE ERROR (might be a Cat)
```

### Writing: not allowed (except `null`)

```java
// list.add(new Dog());    // COMPILE ERROR
// list.add(new Animal()); // COMPILE ERROR
list.add(null);            // only null
```

**Why?** The compiler only knows "some subtype of Animal". It could be
`List<Cat>`; adding a `Dog` would pollute it. Since it cannot prove which, it
forbids **all** writes.

### Fixing the earlier problem

```java
static void feedAll(List<? extends Animal> animals) {
    for (Animal a : animals) a.eat();
}
feedAll(new ArrayList<Dog>());     // OK
feedAll(new ArrayList<Cat>());     // OK
feedAll(new ArrayList<Animal>());  // OK
```

### Mental model: a **producer**
A `List<? extends Animal>` **produces** Animals for you. You take things out;
you do not put things in. This is **covariance**.

### Works for numbers too

```java
static double sum(List<? extends Number> list) {
    double t = 0;
    for (Number n : list) t += n.doubleValue();
    return t;
}
sum(List.of(1, 2, 3));      // List<Integer>
sum(List.of(1.5, 2.5));     // List<Double>
```

---

## 7. Lower Bounded Wildcard `? super T` (Contravariance)

`List<? super Dog>` = "a list of `Dog` **or any supertype of Dog**".

```java
List<? super Dog> list;
list = new ArrayList<Dog>();       // OK
list = new ArrayList<Animal>();    // OK
list = new ArrayList<Object>();    // OK
// list = new ArrayList<Cat>();    // COMPILE ERROR (Cat is not a supertype of Dog)
// list = new ArrayList<Puppy>();  // COMPILE ERROR (subtype, not supertype)
```

### Writing: allowed (`Dog` and its subtypes)

```java
list.add(new Dog());               // OK: fits List<Dog>, List<Animal>, List<Object>
list.add(new Puppy());             // OK: a Puppy is a Dog
// list.add(new Animal());         // COMPILE ERROR (might be a List<Dog>)
// list.add(new Cat());            // COMPILE ERROR
```

Whatever the real type is (`Dog`, `Animal` or `Object`), a `Dog` fits.

### Reading: only as `Object`

```java
Object o = list.get(0);            // OK
// Dog d = list.get(0);            // COMPILE ERROR (could be a List<Object>)
```

### Mental model: a **consumer**
A `List<? super Dog>` **consumes** Dogs. You put things in; what you get
back is only an `Object`. This is **contravariance**.

### Typical use

```java
static void adoptPuppies(List<? super Puppy> shelter, int n) {
    for (int i = 0; i < n; i++) shelter.add(new Puppy());
}
adoptPuppies(new ArrayList<Puppy>(),  2);
adoptPuppies(new ArrayList<Dog>(),    2);
adoptPuppies(new ArrayList<Animal>(), 2);
adoptPuppies(new ArrayList<Object>(), 2);
```

---

## 8. Wildcard Subtyping Map

```
 List<Dog>  <:  List<? extends Dog>  <:  List<? extends Animal>  <:  List<? extends Object> = List<?>

 List<Animal> <: List<? super Dog>   (also List<Dog>, List<Object>)
 List<Object> <: List<? super Animal> <: List<? super Dog> <: List<? super Puppy>
```

### Read / write summary

| Declaration | Can read as | Can add |
|-------------|-------------|---------|
| `List<Animal>` (exact) | `Animal` | `Animal` and subtypes |
| `List<?>` | `Object` | only `null` |
| `List<? extends Animal>` | `Animal` | only `null` |
| `List<? super Dog>` | `Object` | `Dog` and subtypes |

### Which arguments each accepts

| Parameter type | `List<Puppy>` | `List<Dog>` | `List<Animal>` | `List<Object>` | `List<Cat>` |
|----------------|:-:|:-:|:-:|:-:|:-:|
| `List<?>` | Y | Y | Y | Y | Y |
| `List<? extends Dog>` | Y | Y | N | N | N |
| `List<? extends Animal>` | Y | Y | Y | N | Y |
| `List<? super Dog>` | N | Y | Y | Y | N |
| `List<Dog>` | N | Y | N | N | N |

---

## 9. PECS: Producer Extends, Consumer Super

> **PECS:** if a parameter **produces** values for you to read, use
> `? extends`. If it **consumes** values you write, use `? super`.

| Role of the collection in your method | Wildcard |
|---------------------------------------|----------|
| You only **read** from it | `? extends T` |
| You only **write** to it | `? super T` |
| You do **both** | no wildcard: exact `List<T>` |

### The JDK example: `Collections.copy`

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src)
```

- `src` **produces** `T`s: `? extends T`
- `dest` **consumes** `T`s: `? super T`

```java
List<Dog> dogs = List.of(new Dog(), new Dog());
List<Animal> shelter = new ArrayList<>(List.of(new Animal(), new Animal()));
Collections.copy(shelter, dogs);       // Dogs flow into an Animal list
```

(`Collections.copy` requires `dest` to be at least as long as `src`; a
hand-written `copyAll` that calls `add` avoids that.)

```java
static <T> void copyAll(List<? super T> dest, List<? extends T> src) {
    for (T item : src) dest.add(item);
}
```

### Another classic: `Collection.addAll`

```java
boolean addAll(Collection<? extends E> c);   // reads from c, writes into this
```

### Comparator / Comparable idiom

```java
static <T extends Comparable<? super T>> T max(List<T> list) { ... }
```

Why `? super T`? Suppose `Animal implements Comparable<Animal>` and
`Dog extends Animal`. For `List<Dog>`, `T = Dog`, but `Dog` is a
`Comparable<Animal>`, **not** `Comparable<Dog>`.
`<T extends Comparable<T>>` rejects it; `Comparable<? super T>` accepts it,
because `Comparable<Animal>` is a `Comparable<? super Dog>`. A comparable
**consumes** `T`s (it takes them as arguments), so `super` is right.

---

## 10. Type Parameter `T` vs Wildcard `?`

Both express "some type". Choose by **what you need**.

### Rule 1: type appears once -> prefer wildcard

```java
static void feedAll(List<? extends Animal> list)       // good, simple
static <T extends Animal> void feedAll(List<T> list)   // works, but T is never reused
```

### Rule 2: type must be **related** across parameters/return -> use `T`

```java
static <T> void copyAll(List<T> dest, List<T> src)     // both must share T
static <T extends Animal> T first(List<T> list)        // returns exactly T
static <T> void swap(List<T> list, int i, int j)       // reads and writes as T
```

With a wildcard you only get the bound back:

```java
static Animal firstW(List<? extends Animal> l) { return l.get(0); }
Dog d = first(dogs);          // T = Dog, no cast
Animal a = firstW(dogs);      // only Animal
```

### Rule 3: you declare a **class/method type parameter** with `T`, you use a **wildcard** at the *use site*

```java
class Box<T> { }                       // declaration: T only
void f(Box<? extends Number> b) { }    // use: wildcard
// class Box<?> { }                    // COMPILE ERROR
```

### Differences

| | `T` | `?` |
|--|-----|-----|
| Name usable in the body | Yes | No |
| Can write (`list.add(t)`) | Yes | No (except null) |
| Upper bound | `<T extends X>` | `? extends X` |
| Lower bound | **Not allowed** (`<T super X>` is illegal) | `? super X` |
| Multiple bounds | `<T extends A & B>` | one bound only |
| Can be a return type | `T` | the bound/`Object` |

---

## 11. Wildcard Capture

The compiler can internally "capture" `?` as a fresh unnamed type.

```java
static void swap(List<?> list, int i, int j) {
    // Object t = list.get(i);
    // list.set(i, list.get(j));   // COMPILE ERROR: cannot put an Object into "?"
}
```

Fix with a generic **helper** so the captured type gets a name:

```java
static void swap(List<?> list, int i, int j) { swapHelper(list, i, j); }

private static <T> void swapHelper(List<T> list, int i, int j) {
    T tmp = list.get(i);
    list.set(i, list.get(j));
    list.set(j, tmp);
}
```

The wildcard call `swapHelper(list, ...)` infers `T = capture of ?`. Callers
enjoy the simple signature; the body enjoys a named type.

---

## 12. Type Erasure in Depth

Generics exist **only at compile time**. After checking, `javac` erases the
type information. The JVM runs ordinary, non-generic bytecode.

### Erasure rules

| Source | Erased to |
|--------|-----------|
| `T` (unbounded) | `Object` |
| `T extends Animal` | `Animal` |
| `T extends Number & Comparable<T>` | `Number` (first bound; cast to `Comparable` inserted where needed) |
| `List<String>`, `List<? extends X>`, `List<?>` | `List` |
| `E[]` with `E extends Foo` | `Foo[]` |

### Step by step

```java
// 1. Source
class Box<T extends Animal> {
    private T value;
    T get() { return value; }
}
Box<Dog> b = new Box<>();
Dog d = b.get();

// 2. After erasure (conceptually)
class Box {
    private Animal value;
    Animal get() { return value; }
}
Box b = new Box();
Dog d = (Dog) b.get();      // cast inserted by the compiler
```

The compiler (1) checks types, (2) erases, (3) **inserts casts** at use
sites, and (4) generates **bridge methods** where needed.

### Bridge methods

```java
class Animal implements Comparable<Animal> {
    public int compareTo(Animal o) { return 0; }
}
```

After erasure the interface method is `compareTo(Object)`. To keep
overriding working, the compiler adds:

```java
// synthetic bridge method
public int compareTo(Object o) { return compareTo((Animal) o); }
```

### Proof of erasure

```java
List<String>  a = new ArrayList<>();
List<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass());   // true
```

### Why erasure? Backward compatibility
Java 5 had to run millions of pre-generics classes on the existing JVM.
Erasure let old and new code interoperate with no VM change.

### What is *not* completely erased
Generic **declarations** are stored in class-file metadata (the `Signature`
attribute), so reflection can read them (field types, method signatures,
`getGenericSuperclass()`). Frameworks use this ("super type tokens"). What is
lost is the type argument of an **instance** at runtime.

---

## 13. Consequences of Erasure

### 13.1 `instanceof` with parameterized types

```java
Object o = new ArrayList<String>();
// if (o instanceof List<String>) { }   // COMPILE ERROR: runtime cannot tell
if (o instanceof List<?>) { }           // OK: List<?> is reifiable
if (o instanceof List) { }              // OK (raw)
```

A **reifiable** type is one fully available at runtime: primitives, raw
types, non-generic classes, and types whose arguments are all unbounded
wildcards (`List<?>`).

### 13.2 Casting gives only an unchecked warning

```java
List<String> s = (List<String>) obj;    // unchecked warning: cannot verify at runtime
```

### 13.3 Overloading by type argument alone is impossible

```java
// void feed(List<Dog> l) { }
// void feed(List<Cat> l) { }           // COMPILE ERROR: name clash, same erasure
```

Both erase to `feed(List)`.

### 13.4 No generic array creation

```java
// List<String>[] arr = new List<String>[10];    // COMPILE ERROR
List<?>[] ok = new List<?>[10];                  // allowed (reifiable)
```

Why: arrays check stores at runtime, but erasure removes the argument, so
the check could not protect you. Without the ban:

```java
// List<String>[] arr = new List<String>[1];    // pretend legal
// Object[] o = arr;
// o[0] = List.of(1);          // passes ArrayStoreException check (it IS a List)
// String s = arr[0].get(0);   // ClassCastException later
```

Prefer `List<List<String>>`.

### 13.5 Other restrictions

```java
class Box<T> {
    // T x = new T();               // no instantiation (Supplier<T> / Class<T> instead)
    // static T shared;             // no static field of type T
    // class Bad<T> extends Exception { }   // no generic Throwable
}
```

### 13.6 Heap pollution (type safety bypassed through raw types)

```java
List<String> strs = new ArrayList<>();
List raw = strs;                  // unchecked warning
raw.add(100);                     // compiles, runs
String s = strs.get(0);           // ClassCastException here (inserted cast)
```

The crash is far from the real bug. Never ignore **unchecked** warnings.

### 13.7 Reflection can break the rule

```java
List<String> list = new ArrayList<>();
list.getClass().getMethod("add", Object.class).invoke(list, 42);   // succeeds at runtime
```

The JVM does not know about `String`. (Never do this in real code; it
illustrates what erasure means.)

---

## 14. Why Primitives Are Not Supported

```java
// List<int> list;                 // COMPILE ERROR
List<Integer> list;                // wrapper class
```

**Reason:** a type argument is erased to `Object` (or its bound). Primitives
are **not** `Object`s, so they cannot take that place. The compiler would
have no common representation.

Instead Java uses **autoboxing**:

```java
List<Integer> list = new ArrayList<>();
list.add(5);                        // compiler: list.add(Integer.valueOf(5))
int x = list.get(0);                // compiler: list.get(0).intValue()
```

Costs of this design:

| Cost | Detail |
|------|--------|
| Memory | each `Integer` is an object (header + value), plus a reference |
| Speed | boxing/unboxing and cache misses outside -128..127 |
| `null` | unboxing a `null` throws `NullPointerException` |
| Identity | `==` on boxed values compares references |

Workarounds: primitive specializations such as `IntStream`, `int[]`, or
specialized collections in libraries. Primitive generics are being explored
by the JDK team (Project Valhalla), but today's Java still requires boxing.

---

## 15. Key Rules & Common Mistakes

```java
// 1. Expecting List<Dog> to be a List<Animal>
// List<Animal> a = new ArrayList<Dog>();        // invariant -> use ? extends

// 2. Trying to add to a ? extends list
List<? extends Animal> l = new ArrayList<Dog>();
// l.add(new Dog());                              // only null can be added

// 3. Reading a Dog out of a ? super Dog list
List<? super Dog> s = new ArrayList<Animal>();
// Dog d = s.get(0);                              // only Object

// 4. Instantiating a wildcard
// new ArrayList<?>();   new ArrayList<? extends Animal>();   // COMPILE ERROR
List<?> ok = new ArrayList<String>();             // wildcard on the variable is fine

// 5. Lower bound on a type parameter
// <T super Dog> void f(List<T> l) { }            // ILLEGAL; use List<? super Dog>

// 6. List<?> thought to be the same as List<Object>
// List<Object> o = new ArrayList<String>();      // ERROR
List<?> w = new ArrayList<String>();              // OK

// 7. Using ? where the type must be related
// static void copy(List<?> a, List<?> b) { }     // no relationship; use <T> List<T>

// 8. Overloading by type argument
// void f(List<Dog> l) {}  void f(List<Cat> l) {} // same erasure

// 9. instanceof with a type argument
// if (o instanceof List<String>) {}              // use List<?>

// 10. Forgetting the wildcard hides the return type
static Animal first(List<? extends Animal> l) { return l.get(0); }   // loses Dog
static <T extends Animal> T firstT(List<T> l) { return l.get(0); }   // keeps Dog
```

---

## 16. Quick Revision Cheatsheet

```
VARIANCE
──────────────────────────────────────────────────────────────
 Arrays: covariant -> Animal[] a = new Dog[1]  (ArrayStoreException at runtime)
 Generics: INVARIANT -> List<Dog> is NOT List<Animal> (compile error)
 Reason: read+write container cannot be covariant

WILDCARDS
──────────────────────────────────────────────────────────────
 ?                 unknown      read Object      add only null
 ? extends Animal  covariant    read Animal      add only null   (PRODUCER)
 ? super Dog       contravariant read Object     add Dog+subtypes (CONSUMER)
 Accepts: ? extends Animal -> List<Animal|Dog|Cat|Puppy>
          ? super Dog      -> List<Dog|Animal|Object>

PECS
──────────────────────────────────────────────────────────────
 Producer Extends, Consumer Super
 read only -> extends | write only -> super | both -> exact T
 Collections.copy(List<? super T> dest, List<? extends T> src)
 <T extends Comparable<? super T>>  (comparable consumes T)

T vs ?
──────────────────────────────────────────────────────────────
 T: need the name (return it, relate parameters, write as T)
 ?: type used once, no relationship needed (prefer for readability)
 <T super X> is illegal; ? super X is legal
 Capture: List<?> -> private <T> helper(List<T>)

TYPE ERASURE
──────────────────────────────────────────────────────────────
 T -> Object | T extends X -> X | List<anything> -> List
 Compiler checks, erases, inserts casts, adds bridge methods
 List<String>.getClass() == List<Integer>.getClass()

CONSEQUENCES
──────────────────────────────────────────────────────────────
 no instanceof List<String> (List<?> OK) | cast = unchecked warning
 no overload by type argument (same erasure)
 no new List<String>[n] (List<?>[] OK) | no new T() | no static T
 no primitives: type args become Object, primitives are not Objects
   -> use wrappers + autoboxing (cost: memory, speed, null)
 Raw types -> heap pollution -> ClassCastException later
```

---

*End of Notes*