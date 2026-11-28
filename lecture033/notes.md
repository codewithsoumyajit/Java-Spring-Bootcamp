# PART 1: COMPREHENSIVE NOTES


# Java Strings: Comprehensive Notes
## Immutability | String Pool | new vs Literal | == vs equals | Internal Structure (byte[], coder, hash)

---

## Table of Contents
1. [What is a String?](#1-what-is-a-string)
2. [Ways to Create a String](#2-ways-to-create-a-string)
3. [Immutability](#3-immutability)
4. [Why Strings Are Immutable](#4-why-strings-are-immutable)
5. [String Pool](#5-string-pool)
6. [The new Operator and String](#6-the-new-operator-and-string)
7. [== vs equals()](#7-vs-equals)
8. [intern()](#8-intern)
9. [Compile-Time Constants and Concatenation](#9-compile-time-constants-and-concatenation)
10. [String vs StringBuilder vs StringBuffer](#10-string-vs-stringbuilder-vs-stringbuffer)
11. [Internal Structure: char[] to byte[] (Java 9+)](#11-internal-structure-char-to-byte-java-9)
12. [Hash Caching](#12-hash-caching)
13. [Commonly Used String Methods](#13-commonly-used-string-methods)
14. [Key Rules & Common Mistakes](#14-key-rules--common-mistakes)
15. [Quick Revision Cheatsheet](#15-quick-revision-cheatsheet)

---

## 1. What is a String?

A **String** is a sequence of characters. In Java it is an **object** of the
class `java.lang.String` (auto-imported), not a primitive.

Conceptually, a String is an **abstraction over a character array**.
Internally it wraps an array and hides it, adding methods like `length()`,
`charAt()`, `substring()` and more.

```java
String name = "Java";
System.out.println(name.length());     // 4
System.out.println(name.charAt(0));    // J
```

### Facts to remember
- `String` is a **final class** (cannot be subclassed).
- It implements `Comparable<String>`, `CharSequence`, `Serializable`.
- It is the only object type that has **special language support**:
  literals (`"abc"`) and the `+` operator.

---

## 2. Ways to Create a String

```java
// 1. String literal (most common) -> uses the String Pool
String a = "hello";

// 2. new keyword -> always creates a NEW object on the heap
String b = new String("hello");

// 3. From a char array
char[] chars = {'h', 'e', 'l', 'l', 'o'};
String c = new String(chars);

// 4. From a byte array (with charset)
byte[] bytes = {104, 101, 108, 108, 111};
String d = new String(bytes, java.nio.charset.StandardCharsets.UTF_8);

// 5. From other types
String e = String.valueOf(42);       // "42"
String f = Integer.toString(42);     // "42"

// 6. Concatenation / StringBuilder / String.format
String g = "he" + "llo";
String h = new StringBuilder("hel").append("lo").toString();
String i = String.format("%s-%d", "id", 7);
```

---

## 3. Immutability

An **immutable** object cannot change after creation. Strings are immutable:
**every "modification" returns a brand new String** and leaves the
original untouched.

```java
String s = "hello";
s.toUpperCase();                 // result thrown away; s is unchanged
System.out.println(s);           // hello

String t = s.toUpperCase();      // new object captured
System.out.println(t);           // HELLO
System.out.println(s);           // hello  (still unchanged)

s = s + " world";                // creates a NEW String and re-points s
```

### What actually happens with `s = s + " world"`

```
BEFORE                         AFTER
s ----> "hello"                s ----> "hello world"   (new object)
                               "hello"  (old object, untouched;
                                         may be garbage collected
                                         if nothing references it)
```

The **reference** `s` changed. The **object** `"hello"` did not.

### Immutability is about the object, not the variable

```java
String s = "A";
s = "B";               // legal: variable re-pointed, no object mutated
final String f = "A";
// f = "B";            // COMPILE ERROR: that is `final` on the variable
```

`final` (variable cannot be re-pointed) and immutable (object cannot
change) are two different things.

---

## 4. Why Strings Are Immutable

| Reason | Explanation |
|--------|-------------|
| **String Pool safety** | Many references share ONE pooled object. If it could change, every holder would be affected. |
| **Hash caching** | `hashCode()` is computed once and stored. It stays valid only if the content never changes. |
| **Safe as HashMap keys** | The hash never changes, so entries are never "lost". |
| **Thread safety** | Immutable objects can be shared by threads with no synchronization. |
| **Security** | Strings carry file paths, URLs, DB credentials and class names. The value cannot be changed after a security check. |
| **Class loading** | Class names are Strings. Mutation would allow loading a different class. |

Example of the security risk if Strings were mutable:

```java
void openFile(String path) {
    checkPermission(path);     // checked "safe.txt"
    // ...another thread changes path to "/etc/passwd" here...
    read(path);                // would read the wrong file
}
```

---

## 5. String Pool

The **String Pool** (String Constant Pool / intern pool) is a special area
inside the **heap** that stores **unique string literals**. Since Java 7 it
lives in the normal heap (earlier it was in PermGen), so unreferenced pooled
strings can be garbage collected.

### How literals work

```java
String s1 = "hello";
String s2 = "hello";
System.out.println(s1 == s2);   // true  (same pooled object)
```

JVM steps for a literal:
1. Look for `"hello"` in the pool.
2. **Found:** return the existing reference.
3. **Not found:** create it in the pool and return its reference.

### Memory diagram

```
STACK                      HEAP
-----                      -----------------------------------
s1 ----+                   |  STRING POOL                    |
       +------------------>|    "hello"                      |
s2 ----+                   |    "world"                      |
                           -----------------------------------
```

Two variables, **one** object. This saves memory when the same text is
used many times.

---

## 6. The new Operator and String

`new String("hello")` **always creates a new object** in the normal heap
area, bypassing the pool for that object.

```java
String s1 = "hello";               // pool
String s2 = new String("hello");   // heap (separate object)
String s3 = new String("hello");   // another heap object

System.out.println(s1 == s2);      // false
System.out.println(s2 == s3);      // false
System.out.println(s1.equals(s2)); // true
```

### Memory diagram

```
STACK            HEAP
-----            ------------------------------------------
s1 ------------> | POOL:  "hello"  <--(literal)           |
s2 ----+         |                                         |
       +-------> | OBJECT A: "hello"  (new String)         |
s3 ------------> | OBJECT B: "hello"  (new String)         |
                 ------------------------------------------
```

### How many objects does `new String("hello")` create?

**Up to two:**
1. The literal `"hello"` in the pool (only if not already there).
2. The new `String` object on the heap.

If `"hello"` was already in the pool, only **one** new object is created.

> Note: `new String("hello")` is almost never needed. It wastes memory.

---

## 7. == vs equals()

| Operator / Method | Compares | For Strings |
|-------------------|----------|-------------|
| `==` | **References** (memory addresses) | Same object? |
| `equals()` | **Content** (overridden in `String`) | Same characters? |

```java
String a = "java";
String b = "java";
String c = new String("java");

System.out.println(a == b);        // true  (both from pool)
System.out.println(a == c);        // false (different objects)
System.out.println(a.equals(c));   // true  (same content)
```

### How String.equals() works (simplified)

```java
public boolean equals(Object anObject) {
    if (this == anObject) return true;               // same reference: fast path
    return (anObject instanceof String aString)
        && coder() == aString.coder()                // same encoding?
        && StringLatin1.equals(value, aString.value) // compare bytes
        ;                                            // (UTF16 uses its own check)
}
```

Steps: same reference? is it a String? same length/encoding? compare
bytes one by one.

### Related comparisons

```java
"apple".equalsIgnoreCase("APPLE");   // true
"apple".compareTo("banana");         // negative (a < b)
"b".compareTo("a");                  // positive
"a".compareTo("a");                  // 0
```

### Null-safe habit

```java
String input = null;
// input.equals("x");        // NullPointerException
"x".equals(input);           // false, safe (literal on the left)
java.util.Objects.equals(input, "x");   // safe both ways
```

---

## 8. intern()

`intern()` returns the **pooled** version of a string.

- If the pool already has an equal string, that pooled reference is returned.
- Otherwise the string is added to the pool and that reference is returned.

```java
String s1 = "hello";                    // pool
String s2 = new String("hello");        // heap

System.out.println(s1 == s2);           // false
System.out.println(s1 == s2.intern());  // true
```

Use it rarely: for example, when millions of duplicate strings (like repeated
country codes) are read at runtime and you want to share one copy.

---

## 9. Compile-Time Constants and Concatenation

### Constant expressions are computed by the compiler

```java
String a = "hel" + "lo";       // compiler folds to "hello"
System.out.println(a == "hello");   // true (pooled literal)

final String x = "hel";        // final + constant initializer
String b = x + "lo";           // still a compile-time constant
System.out.println(b == "hello");   // true
```

### Runtime concatenation creates a new heap object

```java
String x = "hel";              // NOT final
String c = x + "lo";           // computed at runtime
System.out.println(c == "hello");          // false
System.out.println(c.equals("hello"));     // true
System.out.println(c.intern() == "hello"); // true
```

| Expression | Constant? | `== "hello"` |
|------------|-----------|--------------|
| `"hel" + "lo"` | Yes | true |
| `final String x = "hel"; x + "lo"` | Yes | true |
| `String x = "hel"; x + "lo"` | No | false |
| `new String("hello")` | No | false |

### How `+` is compiled
- Java 8 and earlier: `javac` rewrites `a + b` into a `StringBuilder` chain.
- Java 9+: `javac` uses `invokedynamic` (`StringConcatFactory`), which lets the
  JVM pick an efficient strategy.

Either way a **new String** is produced.

---

## 10. String vs StringBuilder vs StringBuffer

| Feature | `String` | `StringBuilder` | `StringBuffer` |
|---------|----------|-----------------|----------------|
| Mutable | No | Yes | Yes |
| Thread-safe | Yes (immutable) | No | Yes (synchronized) |
| Speed for repeated edits | Slow | Fastest | Slower than Builder |
| Since | 1.0 | 1.5 | 1.0 |

### Why `+` in a loop is bad

```java
// BAD: a new String (and copy) every iteration -> O(n^2) work
String s = "";
for (int i = 0; i < 100000; i++) {
    s += i;
}

// GOOD: one growing buffer
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 100000; i++) {
    sb.append(i);
}
String result = sb.toString();
```

Rule: **single concatenation: `+` is fine. Building a string in a loop:
use `StringBuilder`.** (Use `StringBuffer` only when several threads
share the same builder.)

---

## 11. Internal Structure: char[] to byte[] (Java 9+)

### Java 8 and earlier

```java
public final class String {
    private final char[] value;   // 2 bytes per character, always
    private int hash;             // cached hash code
}
```

Every character took **2 bytes**, even plain English text. Most strings in
real applications are English/Latin text, so about half of the memory was
wasted.

### Java 9+ (Compact Strings, JEP 254)

```java
public final class String {
    private final byte[] value;       // bytes, not chars
    private final byte coder;         // 0 = LATIN1, 1 = UTF16
    private int hash;                 // cached hash code
    private boolean hashIsZero;       // (Java 13+) handles real hash == 0
}
```

### The `coder` field

| coder | Constant | Bytes per char | Used when |
|-------|----------|----------------|-----------|
| `0` | `LATIN1` | **1** | all characters fit in Latin-1 (code points 0-255, which includes ASCII) |
| `1` | `UTF16` | **2** | at least one character is outside Latin-1 (Hindi, Chinese, emoji, ...) |

The JVM decides when the String is created. **The whole string** uses one
format.

```java
String eng = "Hello";     // all Latin-1  -> coder 0, value.length = 5
String hin = "नमस्ते";      // non-Latin-1  -> coder 1, value.length = 2 x chars
String mix = "Hi नमस्ते";   // one non-Latin-1 char forces UTF16 for ALL
```

### Memory diagram

```
"Hello"  (LATIN1, coder = 0)
value = [72][101][108][108][111]          -> 5 bytes

"Hi\u0928" (UTF16, coder = 1)
value = [72,0][105,0][40,9]  (2 bytes per char) -> 6 bytes
```

(UTF-16 storage order depends on the platform byte order. The idea is
2 bytes per char.)

### How length() works

```java
public int length() {
    return value.length >> coder;   // LATIN1: bytes/1, UTF16: bytes/2
}
```

### Benefit
For Latin-1 text the character data takes **half the memory** compared with
Java 8. Typical applications see a noticeable drop in heap usage. It is
transparent: your code does not change.

The feature can be turned off with the JVM flag `-XX:-CompactStrings`.

> Note: the lecture describes the 1-byte format as ASCII. Strictly it is
> **Latin-1 (ISO-8859-1)**, which covers 0-255 and includes ASCII.

---

## 12. Hash Caching

`hashCode()` of a String is computed from its characters:

```
hash = s[0]*31^(n-1) + s[1]*31^(n-2) + ... + s[n-1]
```

```java
public int hashCode() {
    int h = hash;
    if (h == 0 && !hashIsZero) {          // not computed yet
        h = isLatin1() ? StringLatin1.hashCode(value)
                       : StringUTF16.hashCode(value);
        if (h == 0) hashIsZero = true;    // legitimately zero
        else        hash = h;             // CACHE it
    }
    return h;
}
```

### Why caching is possible
Because Strings are immutable, the content never changes, so the hash never
changes. It is computed **once** (on first call) and reused.

### Why it matters
`HashMap`/`HashSet` call `hashCode()` on every `put`/`get`. Strings are the
most common keys, so caching avoids recomputing over the whole character
array each time.

```java
Map<String, Integer> map = new HashMap<>();
map.put("apple", 1);   // hashCode() computed and cached here
map.get("apple");      // cached value used, no recomputation
```

### Equal hash does not mean equal strings (collision)

```java
System.out.println("Aa".hashCode());   // 2112
System.out.println("BB".hashCode());   // 2112
System.out.println("Aa".equals("BB")); // false
```

Contract: equal strings **must** have equal hashes. The reverse is not
required.

### Why the `hashIsZero` flag?
Before Java 13 a string whose real hash is `0` was recomputed on every call
because `0` meant "not computed yet". The flag fixes that.

---

## 13. Commonly Used String Methods

| Method | Example | Result |
|--------|---------|--------|
| `length()` | `"java".length()` | 4 |
| `charAt(i)` | `"java".charAt(1)` | `'a'` |
| `substring(b)` / `(b,e)` | `"hello".substring(1,3)` | `"el"` |
| `indexOf` / `lastIndexOf` | `"hello".indexOf('l')` | 2 |
| `contains` | `"hello".contains("ell")` | true |
| `startsWith` / `endsWith` | `"hello".startsWith("he")` | true |
| `toUpperCase` / `toLowerCase` | `"Hi".toUpperCase()` | `"HI"` |
| `trim()` / `strip()` | `"  a ".trim()` | `"a"` |
| `replace` | `"aab".replace('a','x')` | `"xxb"` |
| `split` | `"a,b".split(",")` | `["a","b"]` |
| `isEmpty()` / `isBlank()` | `" ".isBlank()` (Java 11) | true |
| `repeat(n)` (Java 11) | `"ab".repeat(2)` | `"abab"` |
| `join` | `String.join("-", "a","b")` | `"a-b"` |
| `valueOf` | `String.valueOf(5)` | `"5"` |
| `toCharArray()` | `"hi".toCharArray()` | `{'h','i'}` |
| `compareTo` | `"a".compareTo("b")` | negative |
| `format` | `String.format("%05d", 42)` | `"00042"` |

All of these return **new** values. None change the original.

---

## 14. Key Rules & Common Mistakes

```java
// MISTAKE 1: comparing content with ==
String a = new String("hi");
if (a == "hi") { }                 // false
if (a.equals("hi")) { }            // correct

// MISTAKE 2: ignoring the returned String
String s = "hello";
s.toUpperCase();                   // nothing happens to s
s = s.toUpperCase();               // correct

// MISTAKE 3: unnecessary new String
String s2 = new String("hello");   // wasteful
String s3 = "hello";                // prefer literal

// MISTAKE 4: concatenation in a loop
String r = "";
for (int i = 0; i < 100000; i++) r += i;     // slow
// use StringBuilder

// MISTAKE 5: NullPointerException on equals
String in = null;
// in.equals("x");                  // NPE
"x".equals(in);                      // safe

// MISTAKE 6: confusing final with immutable
final String f = "a";
// f = "b";    // illegal because of final, not because of String

// MISTAKE 7: assuming == works after runtime concatenation
String p = "he";
String q = p + "llo";
System.out.println(q == "hello");    // false
System.out.println(q.equals("hello"));// true

// MISTAKE 8: storing passwords in String
// Strings stay in memory (and possibly the pool) until GC; a char[] can be
// wiped after use. Prefer char[] for passwords.
```

---

## 15. Quick Revision Cheatsheet

```
STRING BASICS
──────────────────────────────────────────────────────────────
 java.lang.String; final class; abstraction over a character array
 IMMUTABLE: every "change" creates a new object

CREATION
──────────────────────────────────────────────────────────────
 "hello"            -> String Pool (reused if exists)
 new String("hello")-> new object on heap (up to 2 objects if
                       the literal was not yet pooled)

STRING POOL
──────────────────────────────────────────────────────────────
 Special area inside the HEAP (since Java 7); unique literals
 Pooled strings can be garbage collected when unreferenced
 intern() -> returns the pooled reference

EQUALITY
──────────────────────────────────────────────────────────────
 ==       compares references
 equals() compares content (String overrides Object.equals)
 Use "literal".equals(x) to avoid NPE

CONSTANTS
──────────────────────────────────────────────────────────────
 "a" + "b"                      -> compile-time, pooled
 final String x="a"; x + "b"    -> compile-time, pooled
 String x="a"; x + "b"          -> runtime, new heap object

BUILDERS
──────────────────────────────────────────────────────────────
 StringBuilder: mutable, fast, not thread-safe
 StringBuffer : mutable, synchronized
 Loops: use StringBuilder, not +=

INTERNALS
──────────────────────────────────────────────────────────────
 Java 8: char[] value (2 bytes/char) + int hash
 Java 9+: byte[] value + byte coder + int hash (+ hashIsZero, Java 13)
   coder 0 = LATIN1 (1 byte/char)   coder 1 = UTF16 (2 bytes/char)
   length() = value.length >> coder
   Latin-1 text uses ~50% less memory than Java 8
 hash cached after first hashCode() call (possible due to immutability)
 hash formula: s[0]*31^(n-1) + ... + s[n-1]

WHY IMMUTABLE
──────────────────────────────────────────────────────────────
 pool sharing, hash caching, HashMap key safety, thread safety,
 security, class loading
```

---

*End of Notes*


