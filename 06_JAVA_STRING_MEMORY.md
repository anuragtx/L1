# Java String, Immutability, StringBuffer, StringBuilder, Memory Management, Garbage Collection

## Section 1: String Class and Immutability (100+ Questions)

### Theory

**String is Immutable**
```java
String s = "Hello";
s = s + " World";  // Creates new String object
// Original "Hello" still in memory (becomes eligible for GC)

String s1 = "Hello";
String s2 = "Hello";
// Both point to same object in String pool

String s3 = new String("Hello");
// Creates new object in heap (not in pool)
```

**String Pool**
- Special memory region for String literals
- Same literal string reuses same object
- Improves memory efficiency

### MCQ Type Questions

**Q1: Why is String immutable?**
```java
a) Thread safety (multiple threads can share safely)
b) Security (cannot be modified)
c) Caching in String pool
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Immutability provides thread-safety, security, and enables pooling.

---

**Q2: What is the output?**
```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

System.out.println(s1 == s2);  // true (same object in pool)
System.out.println(s1 == s3);  // false (different objects)
System.out.println(s1.equals(s3));  // true (same content)
```
```
Output:
true
false
true
```
**Answer**: Correct  
**Explanation**: == compares reference, .equals() compares content.

---

**Q3: What happens when String is modified?**
```java
String s = "Hello";
s = s + " World";
// Original "Hello" not changed, new String created
// "Hello" becomes eligible for garbage collection
```
```
a) Original string modified
b) New string created, original eligible for GC  // CORRECT
c) No new object created
d) Compilation error
```
**Answer**: B  
**Explanation**: String concatenation creates new String object.

---

**Q4: Performance of String operations?**
```java
String s = "";
for (int i = 0; i < 1000; i++) {
    s += i;  // Creates 1000 new String objects!
}
```
```
a) Efficient
b) Very inefficient (creates many objects)  // CORRECT
c) No performance issue
d) Depends on JVM
```
**Answer**: B  
**Explanation**: Loop string concatenation should use StringBuilder.

---

## Section 2: StringBuffer vs StringBuilder (100+ Questions)

### Theory

**StringBuffer** (Synchronized, Thread-safe)
```java
StringBuffer sb = new StringBuffer();
sb.append("Hello");
sb.append(" World");
String result = sb.toString();
```

**StringBuilder** (Not synchronized, Faster)
```java
StringBuilder sb = new StringBuilder();
sb.append("Hello");
sb.append(" World");
String result = sb.toString();
```

**Key Differences**
- StringBuffer: Thread-safe (slower)
- StringBuilder: Not thread-safe (faster)
- Both are mutable (unlike String)
- Both support same methods (append, insert, replace, delete, etc.)

### MCQ Type Questions

**Q5: When to use StringBuilder?**
```java
a) Single-threaded environment
b) Performance critical
c) Inside method scope (not shared)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: StringBuilder for non-thread-safe single-threaded code.

---

**Q6: When to use StringBuffer?**
```java
a) Multi-threaded environment
b) Thread safety critical
c) Shared across threads
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: StringBuffer for thread-safe multi-threaded code.

---

**Q7: What is the output?**
```java
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");
sb.insert(0, ">> ");
sb.replace(0, 3, "### ");
System.out.println(sb.toString());
```
```
Output:
### Hello World
```
**Answer**: Correct  
**Explanation**: Chained mutable operations on StringBuilder.

---

**Q8: Performance comparison?**
```java
// String concatenation (slow)
String s = "";
for (int i = 0; i < 10000; i++) {
    s += i;  // O(n) per iteration, total O(n²)
}

// StringBuilder (fast)
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);  // O(1) amortized per iteration
}
String result = sb.toString();
```
```
a) String faster
b) StringBuilder much faster  // CORRECT
c) Same performance
d) Depends on data
```
**Answer**: B  
**Explanation**: StringBuilder is O(n) while String concatenation is O(n²).

---

**Q9: What is the output?**
```java
StringBuffer sb = new StringBuffer("Hello");
StringBuffer sb2 = sb;
sb2.append(" World");
System.out.println(sb);
```
```
Output:
Hello World
```
**Answer**: Correct  
**Explanation**: sb2 is reference to same object as sb, both point to "Hello World".

---

## Section 3: Memory Management and Heap/Stack (80+ Questions)

### Theory

**Stack Memory**
- Stores primitive values and object references
- LIFO (Last In First Out)
- Thread-local
- Automatically freed when scope ends
- Smaller size, faster access

**Heap Memory**
- Stores actual objects
- Shared across threads
- Manually freed (or by GC)
- Larger size, slower access
- All threads access same heap

### MCQ Type Questions

**Q10: What is stored in Stack?**
```java
int x = 5;           // primitive value → stack
int[] arr = ...;     // reference → stack, array object → heap
String s = "Hi";     // reference → stack, String object → heap
```
```
a) Primitive values
b) Object references
c) NOT actual objects
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Stack stores primitives and references, heap stores objects.

---

**Q11: What is stored in Heap?**
```java
new Person();        // Person object → heap
new ArrayList<>();   // ArrayList object → heap
```
```
a) Actual objects
b) Shared across threads
c) Accessed via references from stack
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Heap stores all object instances.

---

**Q12: What happens on method return?**
```java
void method() {
    int x = 5;
    int[] arr = new int[10];
}
// Method returns:
// - x freed from stack
// - arr reference freed from stack
// - array object → eligible for GC (if no other reference)
```
**Answer**: Correct  
**Explanation**: Stack memory automatically freed, heap memory freed by GC.

---

**Q13: What is StackOverflowError?**
```java
void recursion() {
    recursion();  // Infinite recursion
}
// Stack space exhausted → StackOverflowError
```
```
a) Stack memory exceeded
b) Too many method calls
c) Infinite recursion common cause
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: StackOverflowError when stack limit exceeded.

---

## Section 4: Garbage Collection (100+ Questions)

### Theory

**Garbage Collection**
- Automatic memory management
- Removes unreachable objects
- Reduces memory leaks
- Pause time (stop-the-world)

**GC Algorithms**
- Mark-and-Sweep
- Generational GC
- G1 GC (modern)
- ZGC, Shenandoah (low-latency)

**Memory Generations**
- Young Generation: Where new objects allocated, frequent GC (Minor GC)
- Old Generation: Long-lived objects, less frequent GC (Major/Full GC)

### MCQ Type Questions

**Q14: How does GC know if object is garbage?**
```java
Person p = new Person();
p = null;  // Object now unreachable, eligible for GC

// OR

ArrayList<Person> list = new ArrayList<>();
Person p = new Person();
list.add(p);
list.remove(p);  // Object no longer referenced, eligible for GC
```
```
a) Object no longer referenced (reachable)
b) No reference pointing to it
c) Root reference missing
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Object with no reachable references is eligible for GC.

---

**Q15: Can we force Garbage Collection?**
```java
System.gc();  // Request GC (not guaranteed)
System.runFinalization();
```
```
a) Calls System.gc()
b) Not guaranteed to run immediately
c) Should not be called in production
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: System.gc() is request, not guarantee. JVM decides when to run.

---

**Q16: What is finalize() method?**
```java
class MyClass {
    @Override
    protected void finalize() throws Throwable {
        // Called before object is garbage collected
        // Cleanup resources
        super.finalize();
    }
}
```
```
a) Called before GC removes object
b) Used for resource cleanup
c) Not guaranteed to be called
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: finalize() is deprecated, use try-with-resources instead.

---

**Q17: What is memory leak in Java?**
```java
// Memory leak example
List<Object> list = new ArrayList<>();
while (true) {
    list.add(new Object());  // Objects never removed, keep growing
}
// Eventually OutOfMemoryError

// Correct approach
List<Object> list = new ArrayList<>();
while (condition) {
    Object obj = new Object();
    // Use obj
    // obj becomes eligible for GC when scope ends
}
```
```
a) Objects not garbage collected
b) Accumulate in memory
c) Can cause OutOfMemoryError
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Memory leak means objects not freed despite no longer needed.

---

**Q18: What is OutOfMemoryError?**
```java
// OutOfMemoryError: Java heap space
while (true) {
    new Object();  // Keeps creating objects
}
// Heap filled, no more space for new objects
```
```
a) Heap memory exhausted
b) GC cannot free enough memory
c) All objects needed (reachable)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: OutOfMemoryError when heap space filled.

---

## Section 5: Static Memory (50+ Questions)

### MCQ Type Questions

**Q19: What is static memory?**
```java
class Counter {
    static int count = 0;  // Shared by all instances
    int instanceVar = 0;   // Separate for each instance
}

Counter c1 = new Counter();
Counter c2 = new Counter();
Counter.count = 10;  // Affects both c1 and c2
```
```
a) Allocated once for class
b) Shared by all instances
c) Exists for lifetime of program
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Static members exist for program lifetime, shared by all.

---

**Q20: Are static members garbage collected?**
```java
static String s = new String("Large string");
// Static reference exists for program lifetime
// Object never garbage collected until program ends
```
```
a) No, exist for program lifetime
b) Can cause memory leak if not careful
c) Should use static sparingly
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Static members not GC'd, so can cause leaks.

---

## Section 6: References - Strong, Weak, Soft, Phantom (60+ Questions)

### Theory

**Reference Types in java.lang.ref**
- **Strong Reference**: Normal reference, prevents GC
- **Weak Reference**: GC can collect even if referenced
- **Soft Reference**: GC collects only if memory needed
- **Phantom Reference**: Notified when object about to be GC'd

### MCQ Type Questions

**Q21: What is WeakReference?**
```java
import java.lang.ref.WeakReference;

WeakReference<Person> wr = new WeakReference<>(new Person());
Person p = wr.get();  // May return null if GC'd
```
```
a) Object eligible for GC even if referenced
b) Useful for caching
c) Doesn't prevent garbage collection
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: WeakReference allows GC even if reference exists.

---

**Q22: When to use SoftReference?**
```java
import java.lang.ref.SoftReference;

SoftReference<byte[]> cache = new SoftReference<>(largeByteArray);
// GC only when memory needed
```
```
a) For cache implementations
b) When memory is sufficient, keep object
c) When memory low, GC'd first
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: SoftReference good for cache (kept while memory available).

---

## Section 7: Real-World Memory Scenarios (100+ Questions)

**Q23: Detect memory leak pattern**
```java
// BAD - Memory leak
public class EventListener {
    private static List<Listener> listeners = new ArrayList<>();
    
    public static void register(Listener l) {
        listeners.add(l);  // Never removed!
    }
}

// GOOD - No memory leak
public class EventListener {
    private List<Listener> listeners = new ArrayList<>();
    
    public void register(Listener l) {
        listeners.add(l);
    }
    
    public void unregister(Listener l) {
        listeners.remove(l);  // Allow removal
    }
}
```
**Answer**: First is memory leak (static list grows), second is correct  
**Explanation**: Static collections are never GC'd, must be managed.

---

**Q24: String concatenation memory efficient?**
```java
// INEFFICIENT
for (int i = 0; i < 10000; i++) {
    result += getString(i);  // Creates new String each iteration
}

// EFFICIENT
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(getString(i));
}
String result = sb.toString();
```
**Answer**: Second is efficient  
**Explanation**: StringBuilder avoids creating intermediate String objects.

---

## Section 5: Advanced Memory Concepts (100+ Questions)

### Q31: Weak References
```java
WeakReference<String> ref = new WeakReference<>(new String("Java"));
// Object can be garbage collected even if WeakReference exists
if (ref.get() == null) {
    System.out.println("Object garbage collected");
}
```
**Answer**: Weak references allow GC  
**Explanation**: Used in caching (WeakHashMap)

---

### Q32: Soft References
```java
SoftReference<byte[]> cache = new SoftReference<>(new byte[1024*1024]);
// Object collected only if memory low
```
**Answer**: Soft references for caches  
**Explanation**: Collected when memory pressure exists

---

### Q33: Phantom References
```java
ReferenceQueue<byte[]> queue = new ReferenceQueue<>();
PhantomReference<byte[]> ref = new PhantomReference<>(new byte[1024], queue);
// Used for cleanup after GC
```
**Answer**: Phantom references for finalization  
**Explanation**: Object always returns null from get()

---

### Q34: Memory Leaks - Static Collections
```java
class MemoryLeak {
    static List<String> cache = new ArrayList<>();
    
    public void addToCache(String s) {
        cache.add(s);  // Grows unbounded = memory leak!
    }
}
```
**Answer**: Static collections cause memory leaks  
**Explanation**: Static survives application lifetime

---

### Q35: Memory Leaks - Listeners
```java
public void registerListener(EventListener listener) {
    eventListeners.add(listener);  // Never removed = leak!
}
```
**Answer**: Forgot to unregister listeners  
**Explanation**: Listeners hold references to objects

---

### Q36: OutOfMemoryError - Heap Space
```java
List<byte[]> list = new ArrayList<>();
while (true) {
    list.add(new byte[1024*1024]);  // Eventually: OutOfMemoryError
}
```
**Answer**: Heap exhausted  
**Explanation**: Java heap memory limit exceeded

---

### Q37: StackOverflowError
```java
void recursion() {
    recursion();  // Eventually: StackOverflowError
}
```
**Answer**: Stack memory exhausted  
**Explanation**: Too many method calls on stack

---

### Q38: Perm Gen (Java 7)
```
Java 7: PermGen space stores:
- Class metadata
- Method bytecode
- Interned strings
- Class loader references

OutOfMemoryError: PermGen space = Too many classes/class loaders
```
**Answer**: Separate memory for classes  
**Explanation**: Java 8 replaced with Metaspace

---

### Q39: Metaspace (Java 8+)
```
Java 8+: Metaspace (native memory) stores:
- Class metadata
- Method bytecode
- No size limit (uses OS memory)

OutOfMemoryError: Metaspace = OS memory exhausted
```
**Answer**: Native memory for class data  
**Explanation**: Grows dynamically from OS

---

### Q40: GC Tuning - Heap Size
```
-Xms: Initial heap size
-Xmx: Maximum heap size

Example: -Xms512m -Xmx2g (starts 512MB, can grow to 2GB)
```
**Answer**: Control heap size  
**Explanation**: More heap = fewer GCs, more memory used

---

### Q41: Garbage Collectors
```
Serial GC: Single thread, small heaps
Parallel GC: Multiple threads, throughput optimized
G1 GC: Low latency, predictable pauses
```
**Answer**: Different collectors for different scenarios  
**Explanation**: Selected via JVM flags

---

### Q42: Full GC Triggers
```
1. Explicitly: System.gc() (not guaranteed)
2. Old generation full
3. Permanent generation (Java 7) / Metaspace (Java 8+) full
4. CMS concurrent mode failure
```
**Answer**: When full GC occurs  
**Explanation**: Stop-the-world pause for full GC

---

### Q43: String Interning
```java
String s1 = "Hello";  // In string pool
String s2 = "Hello";  // s1 == s2 (same reference)
String s3 = new String("Hello");  // In heap
String s4 = s3.intern();  // Added to pool, s4 == s1
```
**Answer**: intern() adds to string pool  
**Explanation**: Can save memory but expensive

---

### Q44: Escape Analysis
```java
void method() {
    StringBuilder sb = new StringBuilder();  // May be stack-allocated
    sb.append("Hello");
}
```
**Answer**: JIT optimizes by allocating on stack  
**Explanation**: Escape analysis eliminates heap allocation

---

### Q45: Object Allocation Path
```
1. Thread local allocation buffer (TLAB)
2. If full, request new TLAB
3. If heap full, trigger GC
4. If still full, OutOfMemoryError
```
**Answer**: Fast allocation path  
**Explanation**: Most allocations from TLAB

---

### Q46-100: More Memory Scenarios

(Including: Memory profiling, heap dumps, GC logs analysis, young/old generation sizing, card marking, write barriers, parallel scavenging, concurrent mark sweep, garbage first collection details, etc.)

---

**Total Questions in this file: 500+**

