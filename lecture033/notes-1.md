# Java Strings Part 2: Comprehensive Notes
## Constructors | String Methods | intern() | StringBuilder vs StringBuffer | Capacity & Internals

---

## Table of Contents
1. [Recap: Literal vs new, Immutability](#1-recap-literal-vs-new-immutability)
2. [String Constructors](#2-string-constructors)
3. [Length and Emptiness: length, isEmpty, isBlank](#3-length-and-emptiness)
4. [Character Access: charAt](#4-character-access-charat)
5. [Comparison: equals, ==, compareTo and friends](#5-comparison)
6. [Searching Methods](#6-searching-methods)
7. [Extraction and Transformation Methods](#7-extraction-and-transformation-methods)
8. [split() and join()](#8-split-and-join)
9. [String.format() and formatted()](#9-stringformat)
10. [intern() Revisited](#10-intern-revisited)
11. [Why We Need Mutable Strings](#11-why-we-need-mutable-strings)
12. [StringBuilder: API and Usage](#12-stringbuilder-api-and-usage)
13. [Capacity Management: How the Internal Array Grows](#13-capacity-management)
14. [StringBuffer and Thread Safety](#14-stringbuffer-and-thread-safety)
15. [StringBuilder vs StringBuffer vs String](#15-stringbuilder-vs-stringbuffer-vs-string)
16. [Key Rules & Common Mistakes](#16-key-rules--common-mistakes)
17. [Quick Revision Cheatsheet](#17-quick-revision-cheatsheet)

---

## 1. Recap: Literal vs new, Immutability

```java
String a = "hello";              // String Pool (reused)
String b = "hello";              // same pooled object as a
String c = new String("hello");  // new object on the heap

a == b          // true   (same reference)
a == c          // false  (different objects)
a.equals(c)     // true   (same content)
```

- Strings are **immutable**: no method changes the original. Every
  "modifying" method returns a **new** String.
- **Always use the returned value:** `s = s.trim();`

---

## 2. String Constructors

| Constructor | Example | Result |
|-------------|---------|--------|
| `String()` | `new String()` | `""` (empty) |
| `String(String)` | `new String("hi")` | copy of `"hi"` (new heap object) |
| `String(char[])` | `new String(chars)` | from all chars |
| `String(char[], offset, count)` | `new String(chars, 1, 3)` | part of the array |
| `String(byte[])` | `new String(bytes)` | decoded with platform default charset |
| `String(byte[], Charset)` | `new String(bytes, UTF_8)` | decoded with the given charset |
| `String(StringBuilder)` | `new String(sb)` | content of the builder |
| `String(StringBuffer)` | `new String(sbf)` | content of the buffer |

```java
import java.nio.charset.StandardCharsets;

char[] chars = {'h','e','l','l','o'};
String s1 = new String(chars);          // "hello"
String s2 = new String(chars, 1, 3);    // "ell"  (offset 1, count 3)

byte[] bytes = {72, 101, 108, 108, 111};
String s3 = new String(bytes);          // "Hello"

// Round trip with an explicit charset (recommended)
byte[] utf8 = "नमस्ते".getBytes(StandardCharsets.UTF_8);   // 18 bytes (3 per char)
String back = new String(utf8, StandardCharsets.UTF_8);   // "नमस्ते"

StringBuilder sb = new StringBuilder("builder");
String s4 = new String(sb);             // "builder"
String s5 = sb.toString();              // same result, more common
```

### Notes
- Always pass a **charset** when converting bytes to text. The default can
  differ between machines (in Java 18+ the default is UTF-8).
- `new String(char[])` **copies** the array. Later changes to the array do
  not affect the String.
- Every constructor above creates a **new heap object**, not a pool entry.
- `String.valueOf(char[])`, `String.copyValueOf(char[])` do the same job as the
  `char[]` constructor.

---

## 3. Length and Emptiness

```java
"hello".length();     // 5
"".isEmpty();         // true   (length == 0)
"   ".isEmpty();      // false  (3 spaces)
"   ".isBlank();      // true   (Java 11: empty OR only whitespace)
"\t\n".isBlank();     // true
```

| Method | `""` | `"  "` | `"a"` |
|--------|------|--------|-------|
| `isEmpty()` | true | false | false |
| `isBlank()` (11+) | true | true | false |

- `length()` is a **method** for String (`s.length()`), a **field** for arrays
  (`arr.length`), and a **method** `size()` for collections. A very common mix-up.
- For user input validation, prefer `isBlank()`.
- Both throw `NullPointerException` if the String is `null`.

---

## 4. Character Access: charAt

```java
String s = "Java";
s.charAt(0);        // 'J'
s.charAt(3);        // 'a'
s.charAt(4);        // StringIndexOutOfBoundsException
```

- Index range is `0` to `length() - 1`.
- Last character: `s.charAt(s.length() - 1)`.
- Iterate:

```java
for (int i = 0; i < s.length(); i++) {
    System.out.println(s.charAt(i));
}
for (char c : s.toCharArray()) { }     // copies the array
```

- `charAt` returns a UTF-16 code unit. Emoji and some rare characters take
  **two** `char`s (a surrogate pair). Use `codePointAt()` when you need
  real code points.

---

## 5. Comparison

### 5.1 equals vs ==

```java
String a = "java";
String b = new String("java");
a == b;             // false (references)
a.equals(b);        // true  (content)
```

### 5.2 Related methods

| Method | Purpose | Example |
|--------|---------|---------|
| `equals(Object)` | exact content | `"a".equals("A")` false |
| `equalsIgnoreCase(String)` | ignore case | `"a".equalsIgnoreCase("A")` true |
| `compareTo(String)` | lexicographic order | `"apple".compareTo("banana")` is `-1` |
| `compareToIgnoreCase(String)` | order ignoring case | |
| `contentEquals(CharSequence)` | compare with StringBuilder etc. | |

### compareTo rules
Returns:
- **negative** if this < other
- **0** if equal
- **positive** if this > other

How it is computed:
1. Find the first position where characters differ and return
   `thisChar - otherChar`.
2. If one string is a prefix of the other, return the **length difference**.

```java
"apple".compareTo("banana");     // 'a' - 'b' = -1
"b".compareTo("a");              //  1
"apple".compareTo("apple pie");  // 5 - 9 = -4
"a".compareTo("a");              //  0
```

Do not rely on the **exact** number, only on its sign.

### 5.3 Null-safe comparison

```java
String input = null;
// input.equals("x");                   // NullPointerException
"x".equals(input);                      // false
java.util.Objects.equals(input, "x");   // false
```

---

## 6. Searching Methods

| Method | Meaning | Example |
|--------|---------|---------|
| `indexOf(ch)` / `indexOf(str)` | first position, or `-1` | `"hello".indexOf('l')` is 2 |
| `indexOf(x, fromIndex)` | search starting at index | `"hello".indexOf('l', 3)` is 3 |
| `lastIndexOf(x)` | last position, or `-1` | `"hello".lastIndexOf('l')` is 3 |
| `contains(CharSequence)` | substring present? | `"hello".contains("ell")` true |
| `startsWith(prefix)` | begins with | `"hello".startsWith("he")` true |
| `startsWith(prefix, offset)` | begins with at offset | `"hello".startsWith("ll", 2)` true |
| `endsWith(suffix)` | ends with | `"hello".endsWith("lo")` true |
| `matches(regex)` | whole string matches regex | `"123".matches("\\d+")` true |

```java
String path = "report.final.pdf";
int dot = path.lastIndexOf('.');            // 12
String ext = path.substring(dot + 1);       // "pdf"

if (path.indexOf("final") != -1) { }        // old style
if (path.contains("final")) { }             // preferred
```

All searches are **case-sensitive**. For case-insensitive search convert
both sides: `a.toLowerCase().contains(b.toLowerCase())`.

---

## 7. Extraction and Transformation Methods

### 7.1 substring

```java
String s = "hello";
s.substring(1);        // "ello"   (from index 1 to end)
s.substring(1, 3);     // "el"     (begin INCLUSIVE, end EXCLUSIVE)
s.substring(5);        // ""       (allowed: begin == length)
s.substring(6);        // StringIndexOutOfBoundsException
```

Rule: length of `substring(b, e)` is `e - b`. Since Java 7u6, `substring`
**copies** the characters (no memory leak through a shared big array).

### 7.2 Case

```java
"Hello".toUpperCase();    // "HELLO"
"Hello".toLowerCase();    // "hello"
```
For locale-sensitive cases (like Turkish dotless i) pass a `Locale`.

### 7.3 trim vs strip

| Method | Removes |
|--------|---------|
| `trim()` | characters with code **<= U+0020** (space, tab, newline...) |
| `strip()` (11+) | all **Unicode whitespace** (`Character.isWhitespace`) |
| `stripLeading()` / `stripTrailing()` (11+) | only the start / end |

```java
"  hi  ".trim();               // "hi"
"\u2003 hi \u2003".trim();     // unchanged edges (em space is > U+0020)
"\u2003 hi \u2003".strip();    // "hi"
```
Prefer `strip()` in new code.

### 7.4 repeat (Java 11)

```java
"ab".repeat(3);       // "ababab"
"-".repeat(20);       // handy for console separators
"x".repeat(0);        // ""
// negative count -> IllegalArgumentException
```

### 7.5 replace family

| Method | Pattern type | Replaces |
|--------|--------------|----------|
| `replace(char, char)` | literal char | all |
| `replace(CharSequence, CharSequence)` | **literal text** | all |
| `replaceAll(regex, repl)` | **regex** | all matches |
| `replaceFirst(regex, repl)` | **regex** | first match |

```java
"banana".replace('a', 'o');             // "bonono"
"a.b.c".replace(".", "-");              // "a-b-c"      (literal dot)
"a.b.c".replaceAll(".", "-");           // "-----"      (regex: dot = any char!)
"a1b22c".replaceAll("[0-9]+", "#");     // "a#b#c"
"banana".replaceFirst("a", "A");        // "bAnana"
```

Common bug: using `replaceAll` with a literal like `"."` or `"|"`.
Use `replace` for literals.

### 7.6 Other useful ones

| Method | Example |
|--------|---------|
| `concat(str)` | `"a".concat("b")` is `"ab"` |
| `toCharArray()` | `"hi".toCharArray()` is `{'h','i'}` |
| `chars()` | `"hello".chars().filter(c -> c=='l').count()` is 2 |
| `lines()` (11) | stream of lines |
| `String.valueOf(x)` | any type to String |
| `strip` / `isBlank` / `repeat` | Java 11 additions |

---

## 8. split and join

### 8.1 split(regex)

```java
"a,b,c".split(",");              // ["a", "b", "c"]
"one  two   three".split("\\s+");// ["one", "two", "three"]
"2024-12-15".split("-");         // ["2024", "12", "15"]
```

The argument is a **regular expression**. Special characters
(`. | * + ? ( ) [ ] { } ^ $ \`) must be escaped.

```java
"a.b.c".split("\\.");      // ["a","b","c"]
"a.b.c".split(".");        // []  (every char is a delimiter; all empty strings dropped)
"a|b".split("\\|");        // ["a","b"]
"a|b".split("|");          // ["a","|","b"]  (empty regex alternative: splits every char)
```

### Empty strings in the result

```java
"a,b,,c,,".split(",");         // ["a","b","","c"]          trailing empties REMOVED
"a,b,,c,,".split(",", -1);     // ["a","b","","c","",""]    keep everything
" a b".split(" ");             // ["", "a", "b"]            leading empty is KEPT
"".split(",");                 // [""]                      length 1, not 0
"a,b,c".split(",", 2);         // ["a", "b,c"]              limit = max parts
```

### 8.2 String.join

```java
String.join(", ", "a", "b", "c");                     // "a, b, c"
String.join("-", List.of("x", "y", "z"));             // "x-y-z"
```

`join` and `split` are roughly inverse operations.

---

## 9. String.format

```java
String.format("Name: %s, Age: %d, GPA: %.2f", "Rohit", 21, 9.256);
// "Name: Rohit, Age: 21, GPA: 9.26"
```

| Specifier | Meaning | Example | Output |
|-----------|---------|---------|--------|
| `%s` | String | `%s` | text |
| `%d` | integer | `%d` | `42` |
| `%f` / `%.2f` | decimal | `%.2f` of 3.14159 | `3.14` |
| `%c` | char | `%c` | `A` |
| `%b` | boolean | `%b` | `true` |
| `%x` | hex | `%x` of 255 | `ff` |
| `%n` | newline (portable) | | |
| `%%` | literal percent | | |

Flags and width:

```java
String.format("%5d",    42);        // "   42"  (width 5, right aligned)
String.format("%-5d|",  42);        // "42   |"  (left aligned)
String.format("%05d",   42);        // "00042"   (zero padded)
String.format("%,d",    1234567);   // "1,234,567"
String.format("%-10s|", "Java");    // "Java      |"
"%d items".formatted(5);            // "5 items" (Java 15)
```

A wrong specifier throws at runtime (`%d` with a String gives
`IllegalFormatConversionException`).

---

## 10. intern() Revisited

```java
String a = "hello";                 // pool
String b = new String("hello");     // heap
a == b;                             // false
a == b.intern();                    // true
```

- `intern()` returns the **pool's** reference for that content, adding it if
  missing.
- The original heap object `b` is **not** moved or changed.
- Use rarely: e.g. millions of repeated values loaded at runtime.

---

## 11. Why We Need Mutable Strings

Because `String` is immutable, repeated modification creates many objects:

```java
String s = "";
for (int i = 0; i < 5; i++) s += i;    // 5 new Strings, each copying the previous
```

Java provides **mutable** character sequences:

| Class | Since | Thread-safe |
|-------|-------|-------------|
| `StringBuffer` | 1.0 | Yes (synchronized) |
| `StringBuilder` | 1.5 | No |

Both extend `AbstractStringBuilder` and have the **same API**.

---

## 12. StringBuilder: API and Usage

### Creating

```java
StringBuilder a = new StringBuilder();          // empty, capacity 16
StringBuilder b = new StringBuilder(100);       // empty, capacity 100
StringBuilder c = new StringBuilder("hello");   // content "hello", capacity 21
```

### Main methods (all modify the **same** object and return `this`, allowing chaining)

| Method | Example | Result |
|--------|---------|--------|
| `append(x)` | `sb.append("ab").append(1)` | adds at end (overloaded for all types) |
| `insert(i, x)` | `sb.insert(0, "Hi ")` | inserts at index |
| `delete(start, end)` | `sb.delete(1, 3)` | removes `[start, end)` |
| `deleteCharAt(i)` | `sb.deleteCharAt(0)` | removes one char |
| `replace(start, end, str)` | `sb.replace(0, 2, "XY")` | replaces `[start, end)` |
| `reverse()` | `sb.reverse()` | reverses in place |
| `setCharAt(i, ch)` | `sb.setCharAt(0, 'J')` | changes one char |
| `setLength(n)` | `sb.setLength(0)` | truncate or pad with `\0`; `0` clears |
| `charAt(i)` | `sb.charAt(0)` | read |
| `indexOf(str)` | `sb.indexOf("lo")` | search |
| `substring(b, e)` | `sb.substring(1,3)` | returns a **String** |
| `length()` | | number of chars |
| `capacity()` | | size of internal buffer |
| `toString()` | | creates a **new String** copy |

```java
StringBuilder sb = new StringBuilder("hello");
sb.append(" world");          // hello world
sb.insert(0, ">> ");          // >> hello world
sb.replace(3, 8, "HELLO");    // >> HELLO world
sb.deleteCharAt(sb.length() - 1);   // >> HELLO worl
sb.reverse();                 // lrow OLLEH >>
String result = sb.toString();
```

### Chaining

```java
String csv = new StringBuilder()
    .append("id").append(',')
    .append("name").append(',')
    .append("age")
    .toString();                          // "id,name,age"
```

### Important gotchas
- `StringBuilder` does **not** override `equals()` or `hashCode()`.
  `sb1.equals(sb2)` compares **references**.
  Compare content with `sb1.toString().equals(sb2.toString())` or
  `sb1.compareTo(sb2)` (Java 11) or `str.contentEquals(sb)`.
- `sb.toString()` copies the content, so later changes to `sb` do not change
  that String.
- Do **not** use a StringBuilder as a HashMap key.
- `insert(0, ...)` and `deleteCharAt(0)` are **O(n)**: they shift all
  characters.

---

## 13. Capacity Management

### 13.1 Two different numbers

| | Meaning |
|--|---------|
| `length()` | how many characters are **stored** |
| `capacity()` | how many characters the internal array **can hold** before growing |

`length() <= capacity()` always.

### 13.2 Internal structure (Java 9+)

```java
abstract class AbstractStringBuilder {
    byte[] value;   // internal buffer (1 byte/char for LATIN1, 2 for UTF16)
    byte coder;     // same coder idea as String
    int count;      // number of chars actually used  -> length()
}
```
`capacity()` is `value.length >> coder` (in characters).

### 13.3 Initial capacity

| Constructor | Capacity |
|-------------|----------|
| `new StringBuilder()` | **16** |
| `new StringBuilder(n)` | **n** |
| `new StringBuilder("hello")` | `"hello".length() + 16` = **21** |

### 13.4 Growth rule

When `append` or `insert` needs more room than the current capacity, a
**new, larger array** is allocated and old content is copied:

```
newCapacity = oldCapacity * 2 + 2
(if that is still too small for the data, use the exact size required)
```

```java
StringBuilder sb = new StringBuilder();
System.out.println(sb.capacity());        // 16

sb.append("12345678901234567");           // 17 chars > 16
System.out.println(sb.capacity());        // 34   (16*2 + 2)

sb.append("x".repeat(18));                // length now 35 > 34
System.out.println(sb.capacity());        // 70   (34*2 + 2)

sb.append("y".repeat(100));               // needs 135 > 70*2+2 = 142? no, 135 <= 142
System.out.println(sb.capacity());        // 142  (70*2 + 2)
```

(When one append needs more than `old*2+2`, capacity becomes exactly the
required size.)

### Diagram

```
capacity 16:  [h e l l o . . . . . . . . . . .]   length 5

append 17 chars total -> not enough room:
   1. allocate new array of size 16*2+2 = 34
   2. copy old content into it
   3. old array becomes garbage
capacity 34:  [................................]
```

### 13.5 Why double? (amortized cost)
Growing by a constant amount would copy data often. Growing by a
**multiple** makes the number of copies small, so appends are
**amortized O(1)**. The same idea is used by `ArrayList` (which grows by
about 1.5x).

### 13.6 Other capacity methods

```java
sb.ensureCapacity(1000);   // grow now if capacity < 1000
                           // new cap = max(1000, old*2+2)
sb.trimToSize();           // shrink capacity down to length
```

### 13.7 Practical tip
If you roughly know the final size, pre-size the builder to avoid repeated
resizing:

```java
StringBuilder sb = new StringBuilder(10_000);
```

---

## 14. StringBuffer and Thread Safety

`StringBuffer` has the same methods as `StringBuilder`, but its public
methods are `synchronized`:

```java
public synchronized StringBuffer append(String str) { ... }
```

Only **one thread at a time** can run a synchronized method on the same
object.

### Why StringBuilder is not safe
`append` is several steps: check capacity, maybe grow, copy characters,
update `count`. If two threads interleave, you can get **lost updates**,
wrong length, garbled content, or even `ArrayIndexOutOfBoundsException`.

```java
StringBuilder sb  = new StringBuilder();
StringBuffer  sbf = new StringBuffer();

Runnable task1 = () -> { for (int i = 0; i < 100_000; i++) sb.append('a'); };
Runnable task2 = () -> { for (int i = 0; i < 100_000; i++) sbf.append('a'); };

// Run each with 2 threads, join them, then print length()
// StringBuffer: always 200000
// StringBuilder: often LESS than 200000 (or an exception) -- unpredictable
```

### Important nuance
`StringBuffer` makes **each individual call** atomic, not a **sequence** of calls:

```java
// NOT safe even with StringBuffer: check-then-act
if (sbf.length() == 0) {
    sbf.append("first");     // another thread may append in between
}
```
Compound operations still need external locking.

### Modern practice
- Most StringBuilders are **local variables**, used by one thread only.
  No synchronization needed, so `StringBuilder` is the default choice.
- If a builder must be shared, usually better to lock explicitly around a
  whole logical operation (`synchronized (lock) { ... }`) with a
  `StringBuilder`, or avoid sharing: build per-thread and combine, or use
  immutable `String`s and thread-safe structures.
- `StringBuffer` is a legacy class and rarely needed in new code.

---

## 15. StringBuilder vs StringBuffer vs String

| Feature | `String` | `StringBuilder` | `StringBuffer` |
|---------|----------|-----------------|----------------|
| Mutable | No | Yes | Yes |
| Thread-safe | Yes (immutable) | No | Yes (synchronized methods) |
| Speed (many edits) | Slowest | **Fastest** | Slower (lock overhead) |
| Since | 1.0 | 1.5 | 1.0 |
| `equals()` compares content | Yes | **No** (reference) | **No** (reference) |
| Use as HashMap key | Yes | No | No |
| In String pool | literals yes | No | No |
| Typical use | fixed text | building text in one thread | legacy / shared builder |

### Choosing

```
Text never/rarely changes?               -> String
Building text in a loop, one thread?     -> StringBuilder   (default)
Shared across threads, simple appends?   -> StringBuffer (or lock + StringBuilder)
```

---

## 16. Key Rules & Common Mistakes

```java
// 1. Ignoring the returned value
String s = " hi ";
s.trim();                      // nothing happens to s
s = s.trim();                  // correct

// 2. == on strings
new String("a") == "a";        // false -> use equals()

// 3. split with an unescaped special character
"a.b".split(".");              // [] 
"a.b".split("\\.");            // ["a","b"]

// 4. replaceAll with a literal that is a regex symbol
"a.b".replaceAll(".", "-");    // "---"
"a.b".replace(".", "-");       // "a-b"

// 5. substring end index is exclusive
"hello".substring(1, 3);       // "el", not "ell"

// 6. Index out of range
"abc".charAt(3);               // StringIndexOutOfBoundsException

// 7. NullPointerException
String n = null;
// n.length();                 // NPE
"x".equals(n);                 // safe

// 8. Comparing StringBuilders with equals
new StringBuilder("a").equals(new StringBuilder("a"));   // false!
"a".contentEquals(new StringBuilder("a"));               // true

// 9. String += in loops
// use StringBuilder

// 10. Forgetting that trailing empty strings are removed by split
"a,b,,".split(",").length;     // 2
"a,b,,".split(",", -1).length; // 4

// 11. Assuming StringBuffer makes compound operations safe
// it only makes single method calls safe

// 12. Reusing a builder without clearing
sb.setLength(0);               // clear it (keeps capacity)
```

---

## 17. Quick Revision Cheatsheet

```
CONSTRUCTORS
──────────────────────────────────────────────────────────────
 new String() | (String) | (char[]) | (char[],off,count)
 (byte[],Charset) | (StringBuilder) | (StringBuffer)
 literal -> pool; every constructor call -> new heap object

BASIC
──────────────────────────────────────────────────────────────
 length() | isEmpty() (len==0) | isBlank() (Java 11: only whitespace)
 charAt(i): 0..len-1, else StringIndexOutOfBoundsException

COMPARE
──────────────────────────────────────────────────────────────
 == reference | equals content | equalsIgnoreCase
 compareTo: <0, 0, >0 (char diff, else length diff)
 "lit".equals(x) is null-safe

SEARCH
──────────────────────────────────────────────────────────────
 indexOf / lastIndexOf (-1 if absent) | contains
 startsWith / endsWith | matches(regex)

TRANSFORM (all return NEW strings)
──────────────────────────────────────────────────────────────
 substring(b,e) end exclusive | toUpperCase/LowerCase
 trim (<= space) | strip (Unicode, Java 11) | repeat(n)
 replace (literal) | replaceAll / replaceFirst (regex)
 split(regex[,limit]): trailing empties removed; limit -1 keeps all
 String.join(delim, ...) | String.format / formatted

FORMAT
──────────────────────────────────────────────────────────────
 %s %d %.2f %c %b %x %n | %5d width | %-5d left | %05d zero | %,d

BUILDERS
──────────────────────────────────────────────────────────────
 StringBuilder: mutable, fast, NOT thread-safe
 StringBuffer : mutable, synchronized (each call), slower
 API: append insert delete deleteCharAt replace reverse setCharAt
      setLength length capacity ensureCapacity trimToSize toString
 equals() NOT overridden (reference comparison)

CAPACITY
──────────────────────────────────────────────────────────────
 default 16 | (n) -> n | ("str") -> str.length() + 16
 grow: newCap = oldCap*2 + 2 (or exact need if larger)
 amortized O(1) append | pre-size when size is known
 length() = chars used | capacity() = buffer size

CHOOSE
──────────────────────────────────────────────────────────────
 fixed text -> String | loops/one thread -> StringBuilder
 shared + simple appends -> StringBuffer (legacy) or explicit lock
```

---

*End of Notes*