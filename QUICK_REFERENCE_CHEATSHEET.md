# CAPGEMINI L1 - QUICK REFERENCE CHEAT SHEET
## 🚀 One-Page Reference for All Topics

---

# 📌 CORE JAVA QUICK REFERENCE

## Variables & Data Types
```
byte(-128 to 127) | short(-32k to 32k) | int(-2B to 2B) | long(very large)
float(32-bit) | double(64-bit - default) | boolean(true/false) | char(A-Z)
```

## String Concept
- **Immutable**: Cannot change after creation
- **Pool**: Single copy for duplicate literals
- **s1 = "Hello"; s2 = "Hello"; → s1 == s2 ✓ (same pool)**
- **s3 = new String("Hello"); → s1 == s3 ✗ (different object)**

## Key Operators
```
++ --          (increment/decrement)
+ - * / %      (arithmetic)
> < == !=      (comparison)
&& || !        (logical)
& | ^          (bitwise)
condition ? trueVal : falseVal  (ternary)
```

## Loops
```
for(int i=0; i<5; i++)    // Known count
while(condition)           // Unknown count
do { } while(condition)   // At least once
for(int x : array)         // For-each
```

---

# 🏗️ OOP QUICK REFERENCE

## Class Components
```java
class Name {
    int var;               // Instance variable
    static int count;      // Class variable (shared)
    
    public Name() { }      // Default constructor
    public Name(int x) { } // Parameterized
    
    public void method() { }  // Instance method
    public static void statMethod() { }  // Static method
}
```

## Inheritance & Polymorphism
```
IS-A relationship:     class Child extends Parent { }
HAS-A relationship:    class Parent { Child child; }

Polymorphism:
- Overloading:   Same name, different params (compile-time)
- Overriding:    Same name, same params (runtime)

Animal a = new Dog();  // Reference is Animal, object is Dog
a.sound();            // Calls Dog's sound() → Polymorphism
```

## Access Modifiers
```
public          → Everywhere
protected       → Same package + subclasses
default (none)  → Same package only
private         → Same class only
```

## Abstract & Interface
```
abstract class:  - Can have concrete methods
interface:       - Only abstract methods (till Java 7)
                 - Can implement multiple interfaces
                 - Cannot implement abstract class
```

---

# ❌ EXCEPTIONS QUICK REFERENCE

## Hierarchy
```
Throwable
├─ Error (Don't catch)
│  ├─ OutOfMemoryError
│  └─ StackOverflowError
└─ Exception
   ├─ Checked (must handle)
   │  ├─ IOException
   │  ├─ SQLException
   │  └─ (Must try-catch or declare throws)
   └─ Unchecked (optional)
      ├─ NullPointerException
      ├─ ArrayIndexOutOfBoundsException
      ├─ ArithmeticException
      └─ ClassCastException
```

## Try-Catch-Finally
```java
try {
    // Code that might fail
} catch (SpecificException e) {
    // Handle specific first
} catch (GeneralException e) {
    // Handle general last
} finally {
    // Always executes (cleanup)
}
```

## Custom Exception
```java
class MyException extends Exception { }  // Checked
class MyException extends RuntimeException { }  // Unchecked

throw new MyException("message");
```

---

# 📦 COLLECTIONS QUICK REFERENCE

## Collection Hierarchy
```
Collection
├─ List (Ordered, allows duplicates, indexed)
│  ├─ ArrayList (Fast read O(1), slow write)
│  ├─ LinkedList (Slow read O(n), fast write)
│  └─ Vector (Synchronized, legacy)
├─ Set (Unordered, no duplicates)
│  ├─ HashSet (Unordered, O(1))
│  ├─ LinkedHashSet (Insertion order, O(1))
│  └─ TreeSet (Sorted, O(log n))
├─ Queue (FIFO)
│  ├─ LinkedList
│  └─ PriorityQueue (Priority-based)
└─ Map (Key-Value)
   ├─ HashMap (Unordered, O(1))
   ├─ LinkedHashMap (Insertion order)
   ├─ TreeMap (Sorted by key)
   ├─ Hashtable (Synchronized, legacy)
   └─ ConcurrentHashMap (Thread-safe)
```

## Collections Operations
```java
List<String> list = new ArrayList<>();
list.add("Item");           // Add
list.remove(0);             // Remove by index
list.contains("Item");      // Check existence
list.get(0);                // Get element
list.size();                // Size
Collections.sort(list);     // Sort
Iterator<String> it = list.iterator();
while(it.hasNext()) { it.next(); }

// For each
for(String s : list) { }

// Stream
list.stream().filter(s -> s.length() > 5).forEach(System.out::println);
```

## Map Operations
```java
Map<String, Integer> map = new HashMap<>();
map.put("key", 100);        // Put
map.get("key");             // Get
map.containsKey("key");     // Check key
map.containsValue(100);     // Check value
map.remove("key");          // Remove

// Iterate
for(Map.Entry<String, Integer> e : map.entrySet()) { }
for(String key : map.keySet()) { }
for(Integer val : map.values()) { }
```

---

# 🔄 STREAMS & LAMBDA QUICK REFERENCE

## Functional Interfaces
```
Predicate<T>           → T → boolean
Function<T, R>         → T → R
Consumer<T>            → T → void
Supplier<T>            → () → T
BiFunction<T, U, R>    → (T, U) → R
```

## Lambda Syntax
```java
x -> x + 1                       // Single param, expression
(x, y) -> x + y                  // Multiple params
() -> System.out.println("Hi")   // No params
(x, y) -> { return x + y; }      // With body
```

## Stream Operations
```java
// Creation
Arrays.stream(arr)
list.stream()
Stream.of("A", "B", "C")

// Intermediate (Returns Stream)
.filter(n -> n > 5)
.map(n -> n * 2)
.sorted()
.sorted((a, b) -> b - a)        // Custom sorting
.limit(5)
.skip(3)
.distinct()
.flatMap(List::stream)
.peek(System.out::println)      // For debugging

// Terminal (Returns result)
.forEach(System.out::println)
.collect(Collectors.toList())
.collect(Collectors.toSet())
.collect(Collectors.joining(","))
.collect(Collectors.groupingBy(x -> x.field))
.reduce(0, Integer::sum)        // Combine all
.count()
.min((a, b) -> a - b)
.max((a, b) -> a - b)
.findFirst()
.allMatch(n -> n > 0)
.anyMatch(n -> n > 5)
.noneMatch(n -> n < 0)
```

## Optional
```java
Optional<String> opt = Optional.of("value");
opt.orElse("default");
opt.orElseGet(() -> "generated");
opt.map(String::toUpperCase);
opt.filter(s -> s.length() > 3);
opt.ifPresent(System.out::println);
```

---

# 💾 MEMORY QUICK REFERENCE

## Stack vs Heap
```
STACK                          HEAP
- Stores primitives            - Stores objects
- Stores references            - Dynamic allocation
- Automatic cleanup            - Garbage collected
- Thread-safe                  - Shared
- Limited size                 - Larger
- Fast access                  - Slower access
- LIFO                         - Complex structure
```

## Reference Types
```
Strong:     Object GC if no strong reference
Weak:       Object GC even if weak reference exists
Soft:       Object GC only when memory low
Phantom:    Used for cleanup
```

## String Pool
```
String s1 = "Hello";           // Pool (if not exists, created)
String s2 = "Hello";           // Pool (same reference)
String s3 = new String("Hello"); // Heap (new object)

s1 == s2 → true  (same reference)
s1 == s3 → false (different objects)
s1.equals(s3) → true (same content)
```

## Garbage Collection
```
Mark & Sweep:  Mark used objects, delete unmarked
Generational:  Young objects removed frequently
GC Pause:      Application stops during GC
```

---

# 🎯 SPRING BOOT QUICK REFERENCE

## Key Annotations
```java
@SpringBootApplication       // Main annotation
@RestController             // HTTP endpoints
@GetMapping("/path")        // GET request
@PostMapping("/path")       // POST request
@PutMapping("/path")        // PUT request
@DeleteMapping("/path")     // DELETE request
@PathVariable int id        // URL parameter
@RequestBody Object obj     // Request body
@RequestParam String name   // Query parameter
@Service                    // Business logic
@Repository                 // Database access
@Autowired                  // Dependency injection
@Component                  // Generic bean
@ControllerAdvice           // Global exception handler
@CrossOrigin                // CORS support
@Value("${property.name}")  // Inject property
```

## REST Response
```java
ResponseEntity<String> entity = 
    new ResponseEntity<>("Success", HttpStatus.OK);           // 200
    new ResponseEntity<>("Created", HttpStatus.CREATED);      // 201
    new ResponseEntity<>("Bad Request", HttpStatus.BAD_REQUEST); // 400
    new ResponseEntity<>("Unauthorized", HttpStatus.UNAUTHORIZED); // 401
    new ResponseEntity<>("Forbidden", HttpStatus.FORBIDDEN);   // 403
    new ResponseEntity<>("Not Found", HttpStatus.NOT_FOUND);   // 404
```

---

# 🗄️ JDBC QUICK REFERENCE

## Connection Steps
```java
1. Class.forName("com.mysql.jdbc.Driver");
2. Connection conn = DriverManager.getConnection(url, user, pwd);
3. Statement stmt = conn.createStatement();
4. ResultSet rs = stmt.executeQuery("SELECT ...");
5. while(rs.next()) { rs.getString("col"); }
6. rs.close(); stmt.close(); conn.close();
```

## Statement Types
```java
Statement        // Simple queries
PreparedStatement // Safe (prevents SQL injection)
CallableStatement // Stored procedures

// PreparedStatement
String sql = "SELECT * FROM users WHERE id = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setInt(1, 5);
pstmt.executeQuery();
```

---

# 📊 SQL QUICK REFERENCE

## Basic Queries
```sql
SELECT * FROM users;                          -- All rows
SELECT name, age FROM users;                  -- Specific columns
WHERE age > 25                                -- Condition
ORDER BY age DESC;                            -- Sort (DESC/ASC)
LIMIT 10;                                     -- Limit rows

INSERT INTO users VALUES (1, 'John', 25);     -- Insert
UPDATE users SET age = 30 WHERE id = 1;       -- Update
DELETE FROM users WHERE id = 1;               -- Delete
```

## JOINs
```sql
INNER JOIN   -- Only matching rows
LEFT JOIN    -- All left table rows
RIGHT JOIN   -- All right table rows
FULL OUTER   -- All rows from both
CROSS JOIN   -- Cartesian product
```

## Aggregate Functions
```sql
COUNT(*)        -- Count rows
SUM(column)     -- Sum values
AVG(column)     -- Average
MIN(column)     -- Minimum
MAX(column)     -- Maximum
GROUP BY col    -- Group rows
HAVING cnt > 1  -- Filter groups
```

---

# ✅ JUNIT QUICK REFERENCE

## Annotations
```java
@Test                           // Test method
@Before                         // Before each test
@After                          // After each test
@BeforeClass                    // Before all tests (static)
@AfterClass                     // After all tests (static)
@Ignore                         // Skip test
@Test(timeout=1000)             // Timeout
@Test(expected=Exception.class)  // Expected exception
```

## Assertions
```java
assertEquals(expected, actual)
assertNotEquals(not_equal, actual)
assertTrue(condition)
assertFalse(condition)
assertNull(obj)
assertNotNull(obj)
assertSame(obj1, obj2)          // == comparison
assertNotSame(obj1, obj2)
assertThrows(Exception.class, () -> {...})
fail("Message")                 // Force failure
```

---

# 🏃 AGILE & SCRUM QUICK REFERENCE

## Roles
```
Product Owner  - Manages backlog, priorities
Scrum Master   - Removes blockers, facilitates
Dev Team       - Builds product
```

## Artifacts
```
Product Backlog   - All requirements
Sprint Backlog    - Sprint tasks
Increment         - Working product
```

## Ceremonies (4)
```
Sprint Planning   - Plan sprint (2 hrs per week)
Daily Standup     - 15 min sync (3 questions)
Sprint Review     - Demo working product (1 hr per week)
Retrospective     - Improve process (1.5 hrs per week)
```

## Key Concepts
```
Sprint:        1-4 weeks (usually 2) of work
User Story:    "As user, I want... so that..."
Story Points:  Effort estimation (1, 2, 3, 5, 8, 13)
Velocity:      Points completed per sprint
Sprint Goal:   What team aims to achieve
DoD:           Definition of Done
Backlog Refinement: Prepare future sprints
```

---

# 🔑 COMMON MCQ PATTERNS

## String Questions
```
Q: String s1 = "A"; String s2 = "A"; s1 == s2?
A: true (pool)

Q: String s3 = new String("A"); s1 == s3?
A: false (heap)

Q: s1.equals(s3)?
A: true (content comparison)
```

## Collection Questions
```
Q: ArrayList vs LinkedList for access?
A: ArrayList (O(1)) faster

Q: Set allows duplicates?
A: No

Q: TreeSet maintains?
A: Sorted order

Q: HashMap allows null key?
A: Yes, one null key
```

## Stream Questions
```
Q: filter, map, sorted are?
A: Intermediate operations (return Stream)

Q: forEach, collect are?
A: Terminal operations (return result)

Q: Stream can be reused?
A: No, once terminal op, stream closed
```

## Exception Questions
```
Q: NullPointerException is?
A: Unchecked (RuntimeException)

Q: IOException is?
A: Checked (must handle)

Q: Finally always executes?
A: Yes, even with return
```

---

# ⚡ TIPS FOR INTERVIEW

✅ **Do**
- Know String pool concept well
- Understand Collections hierarchy
- Practice lambda syntax
- Remember exception hierarchy
- Memorize SQL JOIN types
- Know stream operations by heart

❌ **Don't**
- Confuse ArrayList and LinkedList performance
- Forget synchronized for thread-safety
- Mix up @RequestBody and @PathVariable
- Forget PreparedStatement for SQL injection
- Confuse Comparable and Comparator

✨ **Key Focus Areas**
1. Core Java (70%) - Know this very well
2. Collections (20%) - Know all types
3. Streams (15%) - Common in interviews
4. Spring Boot (10%) - Basic concepts
5. SQL (5%) - Basic queries

---

**Print this page and keep it handy! 📌**
**Practice questions daily! 💪**
**You've got this! 🚀**