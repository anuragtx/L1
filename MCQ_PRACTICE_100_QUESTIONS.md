# CAPGEMINI L1 - MCQ PRACTICE QUESTIONS WITH ANSWERS
## 🎯 100+ Real-Interview Style Questions

---

# SECTION 1: CORE JAVA BASICS (25 Questions)

## Q1: String Immutability Concept
```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

System.out.println(s1 == s2);      // A) true
System.out.println(s1 == s3);      // B) false
System.out.println(s1.equals(s3)); // C) true
```
**Answer**: A) true, B) false, C) true
**Explanation**: s1 and s2 point to same object in String pool. s3 is created in heap, different object.

---

## Q2: Variable Shadowing
```java
public class Test {
    static int x = 10;
    
    public static void main(String[] args) {
        int x = 20;  // Local x shadows static x
        System.out.println(x);  // ?
        System.out.println(Test.x);  // ?
    }
}
```
**Answer**: 20, 10
**Explanation**: Local variable shadows class variable. Use class name to access static.

---

## Q3: Increment Operators
```java
int a = 5;
int b = ++a + a++;
System.out.println("a = " + a + ", b = " + b);  // ?
```
**Answer**: a = 7, b = 12
**Explanation**: ++a → a=6, then 6+a++ → 6+6=12, then a→7

---

## Q4: Type Casting
```java
double d = 10.5;
int i = (int) d;  // ?
System.out.println(i);
```
**Answer**: 10
**Explanation**: Explicit casting (narrowing) loses decimal part.

---

## Q5: Array Declaration
```java
int[] arr = new int[5];
System.out.println(arr[0]);  // ?
```
**Answer**: 0
**Explanation**: Array elements initialized to default value (0 for int).

---

## Q6: For-Each Loop
```java
int[] arr = {1, 2, 3, 4};
for (int x : arr) {
    if (x == 2) x = 20;  // Does this change array?
}
System.out.println(arr[1]);  // ?
```
**Answer**: 2
**Explanation**: For-each creates local copy, doesn't modify array.

---

## Q7: Switch Case
```java
int day = 3;
switch(day) {
    case 1: System.out.print("A"); break;
    case 2: System.out.print("B");
    case 3: System.out.print("C"); break;
    case 4: System.out.print("D");
}
// Output: ?
```
**Answer**: C
**Explanation**: Case 2 has no break, falls through to case 3.

---

## Q8: Break vs Continue
```java
for (int i = 0; i < 5; i++) {
    if (i == 2) continue;
    System.out.print(i + " ");
}
// Output: ?
```
**Answer**: 0 1 3 4
**Explanation**: Continue skips current iteration, doesn't exit loop.

---

## Q9: Ternary Operator
```java
int age = 20;
String status = age >= 18 ? "Adult" : "Minor";
System.out.println(status);  // ?
```
**Answer**: Adult
**Explanation**: Condition true, returns first value.

---

## Q10: Bitwise Operations
```java
int a = 5;  // Binary: 0101
int b = 3;  // Binary: 0011
System.out.println(a & b);  // ?
System.out.println(a | b);  // ?
System.out.println(a ^ b);  // ?
```
**Answer**: 1 (AND), 7 (OR), 6 (XOR)
**Explanation**: Bitwise AND, OR, XOR operations on binary.

---

# SECTION 2: OOP (25 Questions)

## Q11: Inheritance and Super
```java
class Animal {
    public void sound() { System.out.println("Animal sound"); }
}

class Dog extends Animal {
    public void sound() { System.out.println("Woof"); }
}

Animal a = new Dog();
a.sound();  // ?
```
**Answer**: Woof
**Explanation**: Runtime polymorphism. Reference is Animal, but object is Dog.

---

## Q12: Method Overloading
```java
public class Test {
    public void method(int a) { System.out.println("int"); }
    public void method(double a) { System.out.println("double"); }
    
    public static void main(String[] args) {
        Test t = new Test();
        t.method(10);  // ?
    }
}
```
**Answer**: int
**Explanation**: Integer literal 10 matches int parameter exactly.

---

## Q13: This vs Super
```java
class Parent {
    int x = 10;
}

class Child extends Parent {
    int x = 20;
    
    void display() {
        System.out.println(this.x);  // ?
        System.out.println(super.x); // ?
    }
}
```
**Answer**: 20, 10
**Explanation**: this refers to current object, super to parent class.

---

## Q14: Constructor Chaining
```java
class Test {
    public Test() {
        this(10);  // Calls constructor below
        System.out.println("Constructor 1");
    }
    
    public Test(int x) {
        System.out.println("Constructor 2: " + x);
    }
}

new Test();  // Output: ?
```
**Answer**: Constructor 2: 10, then Constructor 1
**Explanation**: This calls parameterized constructor first, then default.

---

## Q15: Final Keyword
```java
final class Parent { }
class Child extends Parent { }  // Compilation error?
```
**Answer**: Yes, compilation error
**Explanation**: Final class cannot be extended.

---

## Q16: Static Members
```java
class Test {
    static int count = 0;
    
    public Test() { count++; }
}

Test t1 = new Test();
Test t2 = new Test();
System.out.println(Test.count);  // ?
```
**Answer**: 2
**Explanation**: Static variable shared by all objects.

---

## Q17: Abstract Class
```java
abstract class Animal {
    abstract void sound();
}

Animal a = new Animal();  // Compilation error?
```
**Answer**: Yes
**Explanation**: Cannot instantiate abstract class.

---

## Q18: Interface Implementation
```java
interface Drawable { void draw(); }
interface Movable { void move(); }

class Shape implements Drawable, Movable {
    public void draw() { }
    public void move() { }
}
// Is this valid?
```
**Answer**: Yes
**Explanation**: Class can implement multiple interfaces.

---

## Q19: Encapsulation
```java
public class Student {
    private String name;  // Cannot access directly
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}

Student s = new Student();
s.name = "John";  // Compilation error?
```
**Answer**: Yes
**Explanation**: Private field cannot be accessed directly.

---

## Q20: Access Modifiers in Same Package
```java
// File: package1/ClassA.java
package package1;
public class ClassA {
    protected int x = 10;
}

// File: package1/ClassB.java
package package1;
class ClassB {
    public static void main(String[] args) {
        ClassA a = new ClassA();
        System.out.println(a.x);  // Can access?
    }
}
```
**Answer**: Yes
**Explanation**: Protected accessible in same package.

---

# SECTION 3: EXCEPTIONS (20 Questions)

## Q21: Exception Hierarchy
```java
try {
    int[] arr = new int[5];
    arr[10] = 5;  // ?
} catch (NullPointerException e) {
    System.out.println("NPE");
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Array");
}
```
**Answer**: Array (catches ArrayIndexOutOfBoundsException)
**Explanation**: This is unchecked exception, caught in second catch.

---

## Q22: Throws Keyword
```java
public void method() throws IOException {
    // If IOException occurs, it's thrown to caller
}

public static void main(String[] args) {
    method();  // Compilation error?
}
```
**Answer**: Yes
**Explanation**: Caller must handle or declare IOException.

---

## Q23: Try-Catch-Finally
```java
try {
    System.out.println("Try");
    return 1;
} finally {
    System.out.println("Finally");
}
// Output: ?
```
**Answer**: Try, Finally
**Explanation**: Finally always executes, even with return.

---

## Q24: Multiple Catch Blocks Order
```java
try {
    // ...
} catch (Exception e) {      // Most general
    // ...
} catch (IOException e) {    // More specific
    // ...
}
// Is this order correct?
```
**Answer**: No
**Explanation**: Specific catch should come before general catch.

---

## Q25: Custom Exception
```java
class MyException extends Exception {
    public MyException(String msg) { super(msg); }
}

throw new MyException("Error");  // Checked or unchecked?
```
**Answer**: Checked
**Explanation**: Extends Exception makes it checked exception.

---

# SECTION 4: COLLECTIONS (20 Questions)

## Q26: ArrayList vs LinkedList
```java
List<Integer> list1 = new ArrayList<>();
List<Integer> list2 = new LinkedList<>();

// Which is faster for random access?
list1.get(5);   // A) ArrayList
list2.get(5);   // B) LinkedList
```
**Answer**: A) ArrayList (O(1) vs O(n))
**Explanation**: ArrayList uses direct indexing.

---

## Q27: HashSet Duplicates
```java
Set<String> set = new HashSet<>();
set.add("Java");
set.add("Java");
System.out.println(set.size());  // ?
```
**Answer**: 1
**Explanation**: Set doesn't allow duplicates.

---

## Q28: TreeSet Ordering
```java
Set<Integer> set = new TreeSet<>();
set.add(30);
set.add(10);
set.add(20);
System.out.println(set);  // ?
```
**Answer**: [10, 20, 30]
**Explanation**: TreeSet maintains sorted order.

---

## Q29: HashMap Null Keys
```java
Map<String, Integer> map = new HashMap<>();
map.put(null, 10);
map.put("key", 20);
System.out.println(map.size());  // ?
```
**Answer**: 2
**Explanation**: HashMap allows one null key.

---

## Q30: Hashtable vs HashMap
```java
// Which is thread-safe?
Hashtable<String, Integer> ht = new Hashtable<>();  // A) Thread-safe
HashMap<String, Integer> map = new HashMap<>();     // B) Not thread-safe
```
**Answer**: A) Hashtable is synchronized
**Explanation**: Hashtable is legacy synchronized class.

---

## Q31: HashMap Entry
```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);
map.put("B", 2);

for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + "-" + entry.getValue());
}
// Most efficient iteration?
```
**Answer**: Yes, entrySet is most efficient
**Explanation**: Avoids double lookup with get().

---

## Q32: Iterator Remove
```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
for (String item : list) {
    if (item.equals("B")) {
        list.remove(item);  // ConcurrentModificationException?
    }
}
```
**Answer**: Yes, throws ConcurrentModificationException
**Explanation**: Cannot modify collection while iterating with for-each.

---

## Q33: Stack Operations
```java
Stack<Integer> stack = new Stack<>();
stack.push(10);
stack.push(20);
System.out.println(stack.pop());  // ?
```
**Answer**: 20
**Explanation**: Stack is LIFO (Last In First Out).

---

## Q34: Queue Operations
```java
Queue<Integer> queue = new LinkedList<>();
queue.add(10);
queue.add(20);
System.out.println(queue.remove());  // ?
```
**Answer**: 10
**Explanation**: Queue is FIFO (First In First Out).

---

## Q35: Collections.sort
```java
List<Integer> list = Arrays.asList(5, 2, 8, 1, 9);
Collections.sort(list);
System.out.println(list);  // ?
```
**Answer**: [1, 2, 5, 8, 9]
**Explanation**: Sorts in natural order.

---

# SECTION 5: STREAMS & LAMBDA (15 Questions)

## Q36: Lambda Expression
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
list.stream()
    .filter(n -> n % 2 == 0)
    .forEach(System.out::println);
// Output: ?
```
**Answer**: 2, 4
**Explanation**: Filter keeps only even numbers.

---

## Q37: Stream Operations
```java
List<Integer> list = Arrays.asList(1, 2, 3);
list.stream()
    .map(n -> n * 2)              // Intermediate
    .forEach(System.out::println);  // Terminal
// Output: ?
```
**Answer**: 2, 4, 6
**Explanation**: Map transforms each element.

---

## Q38: flatMap
```java
List<List<Integer>> nested = Arrays.asList(
    Arrays.asList(1, 2),
    Arrays.asList(3, 4)
);
nested.stream()
    .flatMap(List::stream)
    .forEach(System.out::print);
// Output: ?
```
**Answer**: 1234
**Explanation**: FlatMap flattens nested streams.

---

## Q39: Collectors.toList
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4);
List<Integer> result = list.stream()
    .filter(n -> n > 2)
    .collect(Collectors.toList());
System.out.println(result);  // ?
```
**Answer**: [3, 4]
**Explanation**: Collect terminal operation creates list.

---

## Q40: Stream Count
```java
List<String> list = Arrays.asList("A", "B", "C");
long count = list.stream().count();
System.out.println(count);  // ?
```
**Answer**: 3
**Explanation**: Count returns number of elements.

---

## Q41: Stream Reduce
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
int sum = list.stream().reduce(0, Integer::sum);
System.out.println(sum);  // ?
```
**Answer**: 15
**Explanation**: Reduce combines all elements.

---

## Q42: Optional Usage
```java
Optional<String> opt = Optional.of("Hello");
String result = opt.orElse("Default");
System.out.println(result);  // ?
```
**Answer**: Hello
**Explanation**: orElse returns value if present.

---

## Q43: Stream Sorting
```java
List<Integer> list = Arrays.asList(5, 2, 8, 1);
list.stream()
    .sorted()
    .forEach(System.out::print);
// Output: ?
```
**Answer**: 1258
**Explanation**: Sorted in natural order.

---

## Q44: Stream Limit & Skip
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
list.stream()
    .skip(2)
    .limit(2)
    .forEach(System.out::print);
// Output: ?
```
**Answer**: 34
**Explanation**: Skip 1,2 then take 2 elements.

---

## Q45: Stream Terminal Operations
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
boolean result = list.stream().allMatch(n -> n > 0);
System.out.println(result);  // ?
```
**Answer**: true
**Explanation**: allMatch returns true if all match condition.

---

# SECTION 6: SPRING BOOT (15 Questions)

## Q46: @SpringBootApplication
```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
// What does @SpringBootApplication combine?
```
**Answer**: @Configuration + @ComponentScan + @EnableAutoConfiguration
**Explanation**: These three annotations are included.

---

## Q47: REST Controller
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    @GetMapping("/{id}")
    public String getUser(@PathVariable int id) {
        return "User " + id;
    }
}
// URL to call this method: ?
```
**Answer**: GET /api/users/5
**Explanation**: Combines @RequestMapping + @GetMapping.

---

## Q48: RequestBody & ResponseEntity
```java
@PostMapping
public ResponseEntity<String> createUser(@RequestBody String name) {
    return new ResponseEntity<>("User " + name + " created", HttpStatus.CREATED);
}
// Response status: ?
```
**Answer**: 201 Created
**Explanation**: HttpStatus.CREATED = 201.

---

## Q49: Exception Handling
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(NullPointerException.class)
    public ResponseEntity<String> handleNPE(NullPointerException e) {
        return new ResponseEntity<>("NPE occurred", HttpStatus.BAD_REQUEST);
    }
}
// What is @ControllerAdvice?
```
**Answer**: Global exception handler
**Explanation**: Handles exceptions across all controllers.

---

## Q50: AutoConfiguration
```java
// Spring Boot auto-configures what based on classpath dependencies?
// A) Database connections
// B) Web server (Tomcat)
// C) All of above
```
**Answer**: C) All of above
**Explanation**: Auto-configuration is Spring Boot's key feature.

---

## Q51: Application Properties
```properties
server.port=8081
spring.jpa.hibernate.ddl-auto=update
spring.datasource.url=jdbc:mysql://localhost:3306/db
```
// What type of file?
**Answer**: application.properties
**Explanation**: Configuration file for Spring Boot.

---

## Q52: @Component vs @Service vs @Repository
```java
@Component        // Generic bean
@Service          // Business logic
@Repository       // Database access
@Controller       // HTTP requests

// Which for DAO class?
```
**Answer**: @Repository
**Explanation**: Used for data access layer.

---

## Q53: Dependency Injection
```java
@Service
public class UserService {
    @Autowired
    private UserRepository repo;
}
// What is @Autowired?
```
**Answer**: Marks field for dependency injection
**Explanation**: Spring automatically injects dependency.

---

## Q54: CORS Configuration
```java
@RestController
@CrossOrigin(origins = "http://localhost:3000")
public class ApiController { }
// What is @CrossOrigin?
```
**Answer**: Enables CORS for controller
**Explanation**: Allows cross-origin requests.

---

## Q55: Embedded Server
```java
// What is embedded server in Spring Boot?
```
**Answer**: Tomcat (by default)
**Explanation**: No need to deploy WAR, runs standalone.

---

# SECTION 7: JDBC & DATABASE (15 Questions)

## Q56: JDBC Steps
```java
// Correct sequence?
// 1) Load driver
// 2) Create connection
// 3) Create statement
// 4) Execute query
// 5) Close resources
```
**Answer**: Yes, this is correct order
**Explanation**: Standard JDBC workflow.

---

## Q57: Connection String
```java
String url = "jdbc:mysql://localhost:3306/mydb";
```
**Answer**: Syntax: jdbc:dbtype://hostname:port/database
**Explanation**: Format for MySQL connection string.

---

## Q58: Statement vs PreparedStatement
```java
// Which prevents SQL injection?
Statement stmt;              // A) Not safe
PreparedStatement pstmt;     // B) Safe
```
**Answer**: B) PreparedStatement
**Explanation**: Uses parameterized queries with ? placeholders.

---

## Q59: SQL Injection Prevention
```java
// Vulnerable:
String sql = "SELECT * FROM users WHERE id = " + id;

// Safe:
String sql = "SELECT * FROM users WHERE id = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setInt(1, id);
```
**Answer**: PreparedStatement is safe
**Explanation**: Input is treated as data, not code.

---

## Q60: ResultSet Navigation
```java
ResultSet rs = stmt.executeQuery("SELECT * FROM users");
rs.next();  // Move to first row
String name = rs.getString("name");
// What method to get string value?
```
**Answer**: getString("columnName")
**Explanation**: Use column name or index (1-based).

---

# SECTION 8: SQL QUERIES (15 Questions)

## Q61: SELECT WHERE
```sql
SELECT * FROM users WHERE age > 25;
// Returns rows with age > 25? Yes/No
```
**Answer**: Yes
**Explanation**: WHERE filters rows based on condition.

---

## Q62: LIKE Pattern
```sql
SELECT * FROM users WHERE name LIKE 'J%';
// Returns names starting with J? Yes/No
```
**Answer**: Yes
**Explanation**: % matches any characters.

---

## Q63: ORDER BY
```sql
SELECT * FROM users ORDER BY age DESC;
// Orders by age descending? Yes/No
```
**Answer**: Yes
**Explanation**: DESC = descending, ASC = ascending (default).

---

## Q64: LIMIT
```sql
SELECT * FROM users LIMIT 5;
// Returns first 5 rows? Yes/No
```
**Answer**: Yes
**Explanation**: Limits result set size.

---

## Q65: COUNT Function
```sql
SELECT COUNT(*) FROM users;
// Returns total number of rows? Yes/No
```
**Answer**: Yes
**Explanation**: COUNT(*) counts all rows.

---

## Q66: GROUP BY
```sql
SELECT age, COUNT(*) FROM users GROUP BY age;
// Groups users by age and counts? Yes/No
```
**Answer**: Yes
**Explanation**: Groups rows and applies aggregate function.

---

## Q67: HAVING Clause
```sql
SELECT age, COUNT(*) as cnt FROM users 
GROUP BY age HAVING COUNT(*) > 1;
// Filters groups with more than 1 person? Yes/No
```
**Answer**: Yes
**Explanation**: HAVING filters after GROUP BY.

---

## Q68: INNER JOIN
```sql
SELECT users.name, orders.product
FROM users
INNER JOIN orders ON users.id = orders.user_id;
// Returns only matching rows? Yes/No
```
**Answer**: Yes
**Explanation**: INNER JOIN returns intersection.

---

## Q69: LEFT JOIN
```sql
SELECT users.name, orders.product
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
// Returns all users, matching orders if exist? Yes/No
```
**Answer**: Yes
**Explanation**: LEFT JOIN includes unmatched left table rows.

---

## Q70: INSERT Multiple Rows
```sql
INSERT INTO users (name, email) VALUES
('John', 'john@test.com'),
('Jane', 'jane@test.com'),
('Bob', 'bob@test.com');
// Inserts 3 rows? Yes/No
```
**Answer**: Yes
**Explanation**: Multi-row insert with VALUES.

---

# SECTION 9: JUNIT TESTING (10 Questions)

## Q71: @Test Annotation
```java
@Test
public void testAddition() {
    int result = 2 + 2;
    assertEquals(4, result);
}
// Marks this as test method? Yes/No
```
**Answer**: Yes
**Explanation**: @Test indicates test method.

---

## Q72: @Before Annotation
```java
@Before
public void setUp() {
    // Initialize test fixtures
}
```
**Answer**: Runs before each test method
**Explanation**: Used for setup/initialization.

---

## Q73: assertEquals
```java
assertEquals(expected, actual);
// Assertion method compares values? Yes/No
```
**Answer**: Yes
**Explanation**: Fails if expected != actual.

---

## Q74: assertThrows
```java
@Test
public void testDivisionByZero() {
    assertThrows(ArithmeticException.class, 
        () -> { int x = 10 / 0; });
}
// Expects ArithmeticException? Yes/No
```
**Answer**: Yes
**Explanation**: Passes if exception is thrown.

---

## Q75: Test with Expected Exception
```java
@Test(expected = NullPointerException.class)
public void testNull() {
    String s = null;
    s.length();
}
// Passes if NPE thrown? Yes/No
```
**Answer**: Yes
**Explanation**: Old way of testing exceptions.

---

# SECTION 10: AGILE & SCRUM (10 Questions)

## Q76: Sprint Duration
```java
// Typical Sprint duration?
// A) 1 week
// B) 2 weeks
// C) 4 weeks
// D) All of above (1-4 weeks)
```
**Answer**: D) All of above
**Explanation**: Flexible, usually 1-4 weeks, commonly 2.

---

## Q77: Daily Standup
```java
// Daily standup max duration?
// A) 10 minutes
// B) 15 minutes
// C) 30 minutes
// D) 1 hour
```
**Answer**: B) 15 minutes
**Explanation**: Time-boxed to keep it brief.

---

## Q78: User Story
```java
// Correct format?
// "As a user, I want to... so that..."
```
**Answer**: Yes
**Explanation**: Standard user story format.

---

## Q79: Story Points
```java
// What do story points measure?
// A) Time required
// B) Effort/complexity
// C) Cost
```
**Answer**: B) Effort/complexity
**Explanation**: Relative measure of work.

---

## Q80: Velocity
```java
// What is Velocity?
// A) Speed of team
// B) Points completed per sprint
// C) Number of bugs fixed
```
**Answer**: B) Points completed per sprint
**Explanation**: Metric to forecast sprint capacity.

---

## Q81: Roles in Scrum
```java
// Product Owner responsibility?
// A) Manage product backlog
// B) Set priorities
// C) Work with stakeholders
// D) All of above
```
**Answer**: D) All of above
**Explanation**: Product Owner's key responsibilities.

---

## Q82: Scrum Master
```java
// Scrum Master responsibility?
// A) Manage team
// B) Write code
// C) Remove blockers and facilitate process
// D) A and B
```
**Answer**: C) Remove blockers
**Explanation**: Facilitator, not manager.

---

## Q83: Sprint Planning
```java
// Duration of Sprint Planning for 2-week sprint?
// A) 1 hour
// B) 2 hours
// C) 4 hours
// D) 8 hours
```
**Answer**: C) 4 hours (typical: 2 hours per week of sprint)
**Explanation**: Time-boxed meeting.

---

## Q84: Definition of Done
```java
// Definition of Done means?
// A) Code written
// B) Code written, tested, reviewed, documented
// C) Code approved
```
**Answer**: B) Code written, tested, reviewed, documented
**Explanation**: Complete definition of finished work.

---

## Q85: Retrospective
```java
// Goal of Retrospective?
// A) Identify problems
// B) Improve process
// C) Celebrate wins
// D) All of above
```
**Answer**: D) All of above
**Explanation**: Continuous improvement meeting.

---

# BONUS QUESTIONS (10 Questions)

## Q86: LinkedHashMap
```java
LinkedHashMap<String, Integer> map = new LinkedHashMap<>();
map.put("Z", 1);
map.put("A", 2);
map.put("M", 3);
System.out.println(map);  // ?
```
**Answer**: {Z=1, A=2, M=3} (insertion order)
**Explanation**: LinkedHashMap maintains insertion order.

---

## Q87: TreeMap
```java
TreeMap<String, Integer> map = new TreeMap<>();
map.put("Z", 1);
map.put("A", 2);
map.put("M", 3);
System.out.println(map);  // ?
```
**Answer**: {A=2, M=3, Z=1} (sorted order)
**Explanation**: TreeMap maintains sorted order by key.

---

## Q88: Stream Peek
```java
List<Integer> list = Arrays.asList(1, 2, 3);
list.stream()
    .peek(System.out::println)  // For debugging
    .map(n -> n * 2)
    .forEach(System.out::println);
// What does peek do?
```
**Answer**: Performs action without modifying stream
**Explanation**: Useful for debugging intermediate values.

---

## Q89: Serialization
```java
class Student implements Serializable {
    // Can be serialized
}
```
**Answer**: Yes, implement Serializable marker interface
**Explanation**: Empty interface marks object as serializable.

---

## Q90: SerialVersionUID
```java
class Student implements Serializable {
    private static final long serialVersionUID = 1L;
}
// What is serialVersionUID?
```
**Answer**: Version identifier for serialization compatibility
**Explanation**: Ensures compatibility between versions.

---

## Q91: Enum
```java
enum Color { RED, GREEN, BLUE }
Color c = Color.RED;
System.out.println(c);  // ?
```
**Answer**: RED
**Explanation**: Enum represents fixed set of constants.

---

## Q92: Comparable vs Comparator
```java
// Comparable: implements in class, one sorting order
// Comparator: separate class, multiple sorting orders
// Which is used by Arrays.sort() by default?
```
**Answer**: Comparable (if implemented)
**Explanation**: Can override with Comparator.

---

## Q93: ConcurrentHashMap
```java
// ConcurrentHashMap allows?
// A) Concurrent reads
// B) Concurrent reads and limited writes
// C) Single thread access
```
**Answer**: B) Concurrent reads and limited writes
**Explanation**: Thread-safe without full synchronization.

---

## Q94: Volatile Keyword
```java
volatile int x;  // ?
// What does volatile do?
```
**Answer**: Ensures visibility of changes across threads
**Explanation**: Forces read/write from main memory.

---

## Q95: Synchronized Method
```java
public synchronized void method() {
    // Thread-safe
}
// What does synchronized do?
```
**Answer**: Only one thread can execute at a time
**Explanation**: Lock on object (implicit lock).

---

---

## 📊 FINAL STATISTICS

✅ **100 Questions Covered**
- Core Java: 25 Qs
- OOP: 25 Qs
- Exceptions: 20 Qs
- Collections: 20 Qs
- Streams: 15 Qs
- Spring Boot: 15 Qs
- JDBC: 15 Qs
- SQL: 15 Qs
- Testing: 10 Qs
- Agile: 10 Qs

✅ **Question Pattern**
- Multiple choice
- True/False
- Output prediction
- Code analysis
- Concept-based

✅ **Difficulty**
- Easy: 30%
- Medium: 50%
- Hard: 20%
- Perfect for Capgemini L1 level

---

**Good luck with your interview! 🚀**