# Top 100 Most Important Questions - Quick Revision Guide

## Instructions
- These 100 questions represent the most frequently asked topics in Capgemini EA-L1
- Practice these for last-minute revision
- Each question has a detailed answer
- Target: 10 questions × 10 minutes = 100 minutes

---

## Section 1: Core Java (30 Questions)

### Q1: String Immutability
```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

System.out.println(s1 == s2);   // ?
System.out.println(s1 == s3);   // ?
System.out.println(s1.equals(s3)); // ?
```
**Answer**: true, false, true  
**Explanation**: s1 and s2 point to same String pool object, s3 is new object in heap

---

### Q2: ArrayList vs LinkedList
```java
a) Searching: ArrayList faster (O(1)) vs LinkedList (O(n))
b) Insertion: LinkedList faster (O(1)) vs ArrayList (O(n))
c) Implementation: ArrayList uses array, LinkedList uses nodes
d) All of above
```
**Answer**: D

---

### Q3: Exception Hierarchy
```java
try {
    int[] arr = new int[5];
    System.out.println(arr[10]);  // ?
} catch (IndexOutOfBoundsException e) {
    System.out.println("Caught");
}
```
**Answer**: "Caught" printed (unchecked exception)

---

### Q4: Polymorphism - Method Overriding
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
**Answer**: "Woof" (Runtime polymorphism - method resolves at runtime based on object type)

---

### Q5: Collections - equals and hashCode
```java
HashSet<String> set = new HashSet<>();
set.add("Java");
set.add("Java");
System.out.println(set.size());  // ?
```
**Answer**: 1 (equals() returns true for same string, hashCode same, so duplicate not added)

---

### Q6: Streams - Intermediate vs Terminal
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
list.stream()
    .filter(n -> n > 2)  // Intermediate
    .map(n -> n * 2)     // Intermediate
    .forEach(System.out::println);  // Terminal
```
**Answer**: Prints: 6 8 10 (intermediate operations lazy until terminal)

---

### Q7: Garbage Collection
```java
Object obj = new Object();
obj = null;
System.gc();  // Suggests GC
```
**Answer**: obj eligible for garbage collection

---

### Q8: Synchronized vs Concurrent Collections
```java
List<String> syncList = Collections.synchronizedList(new ArrayList<>());
List<String> concurrentList = new CopyOnWriteArrayList<>();
```
**Answer**: Concurrent collections thread-safe without locking entire collection

---

### Q9: Generics - Type Erasure
```java
List<String> list = new ArrayList<String>();
// At runtime, becomes List without type info
// Type erasure removes generics at runtime
```
**Answer**: Generics for compile-time type checking only

---

### Q10: Try-with-Resources
```java
try (BufferedReader br = new BufferedReader(new FileReader("file.txt"))) {
    String line = br.readLine();
} // Automatically closes br (AutoCloseable)
```
**Answer**: Resource automatically closed (equivalent to finally block)

---

### Q11: Abstract Class vs Interface
```java
Abstract Class:
- Can have fields (any access modifier)
- Can have methods (any access modifier)
- Constructor
- is-a relationship

Interface:
- Only constants (public static final)
- Only abstract methods (public)
- No constructor
- Implements-a capability
```
**Answer**: Different contracts and purposes

---

### Q12: Comparable vs Comparator
```java
Comparable: compareTo() - natural ordering, in class
Comparator: compare() - custom ordering, separate class
```
**Answer**: Different approaches to sorting

---

### Q13: Static Variables
```java
class Counter {
    static int count = 0;
    Counter() { count++; }
}

Counter c1 = new Counter();
Counter c2 = new Counter();
System.out.println(Counter.count);  // ?
```
**Answer**: 2 (static shared by all instances)

---

### Q14: Method Overloading Resolution
```java
void method(int x) { ... }
void method(long x) { ... }
void method(Integer x) { ... }

method(10);  // ?
```
**Answer**: Calls method(int x) (most specific match)

---

### Q15: Encapsulation
```java
public class User {
    private String password;  // Hidden from outside
    
    public void setPassword(String pass) {
        if (pass.length() >= 8) this.password = pass;
    }
}
```
**Answer**: Encapsulation hides and protects data

---

### Q16: Lambda Expression
```java
@FunctionalInterface
interface Calculate {
    int calculate(int a, int b);
}

Calculate add = (a, b) -> a + b;
System.out.println(add.calculate(5, 3));  // ?
```
**Answer**: 8 (lambda provides Calculate implementation)

---

### Q17: Method Reference
```java
List<String> list = Arrays.asList("a", "b", "c");
list.forEach(System.out::println);  // Method reference
```
**Answer**: Equivalent to lambda: System.out::println

---

### Q18: Optional - Best Practice
```java
Optional<String> opt = Optional.ofNullable(getValue());
String result = opt.orElse("default");  // Safe
```
**Answer**: Optional prevents NullPointerException

---

### Q19: Stream Collectors
```java
List<String> list = Arrays.asList("a", "b", "c");
String joined = list.stream().collect(Collectors.joining(","));
// Result: "a,b,c"
```
**Answer**: Collectors terminal operation

---

### Q20: Functional Interface Requirements
```java
@FunctionalInterface
interface MyInterface {
    void doSomething();  // Exactly one abstract method
}
```
**Answer**: @FunctionalInterface requires exactly one abstract method

---

## Section 2: Spring Framework (25 Questions)

### Q21: Spring Bean Definition
```java
@Configuration
public class AppConfig {
    @Bean
    public UserService userService() {
        return new UserService();
    }
}
```
**Answer**: UserService becomes Spring bean with name "userService"

---

### Q22: Dependency Injection - Best Practice
```java
// Best: Constructor injection
@Service
public class OrderService {
    private PaymentService paymentService;
    
    @Autowired
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```
**Answer**: Constructor injection - testable, immutable

---

### Q23: Bean Scopes
```java
@Scope("singleton")  // One instance (default)
@Scope("prototype")  // New instance each time
@Scope("request")    // Per HTTP request
```
**Answer**: Different lifecycles

---

### Q24: @Autowired vs @Inject
```java
@Autowired - Spring specific
@Inject - Standard (javax.inject)
```
**Answer**: @Autowired preferred in Spring apps

---

### Q25: ApplicationContext vs BeanFactory
```java
BeanFactory: Basic bean creation/retrieval
ApplicationContext: Enhanced (events, messages, i18n)
```
**Answer**: ApplicationContext recommended

---

### Q26: @Qualifier for Multiple Beans
```java
@Service("card")
public class CreditCardPayment { }

@Service("paypal")
public class PayPalPayment { }

@Autowired
@Qualifier("card")
private PaymentService payment;  // Gets CreditCardPayment
```
**Answer**: Disambiguates when multiple beans exist

---

### Q27: @Primary Annotation
```java
@Component
@Primary
public class DefaultService { }

@Component
public class OtherService { }

@Autowired
private DefaultService service;  // Gets DefaultService
```
**Answer**: @Primary sets default bean

---

### Q28: REST API - @RestController
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    @GetMapping("/{id}")
    public User getUser(@PathVariable int id) { ... }
}
```
**Answer**: REST endpoint returning JSON

---

### Q29: HTTP Methods in Spring
```java
@GetMapping    - Retrieve data (SELECT)
@PostMapping   - Create data (INSERT)
@PutMapping    - Update entire resource
@PatchMapping  - Partial update
@DeleteMapping - Delete data
```
**Answer**: RESTful operations

---

### Q30: ResponseEntity
```java
@GetMapping("/{id}")
public ResponseEntity<User> getUser(@PathVariable int id) {
    User user = findUser(id);
    return user != null ? 
        ResponseEntity.ok(user) : 
        ResponseEntity.notFound().build();
}
```
**Answer**: Control status code + body

---

### Q31: @RequestBody and @ResponseBody
```java
@PostMapping
public User createUser(@RequestBody User user) {
    // @RequestBody converts JSON to User
    return userService.save(user);  // @ResponseBody converts User to JSON
}
```
**Answer**: JSON serialization/deserialization

---

### Q32: Global Exception Handler
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<String> handleNotFound(UserNotFoundException e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(e.getMessage());
    }
}
```
**Answer**: Centralized exception handling

---

### Q33: @PropertySource Configuration
```java
@Configuration
@PropertySource("classpath:application.properties")
public class AppConfig {}
```
**Answer**: Loads external properties

---

### Q34: @Value Injection
```java
@Value("${app.name}")
private String appName;

@Value("#{systemProperties['user.name']}")
private String systemUser;
```
**Answer**: Injects properties and SpEL

---

### Q35: Spring Data JPA
```java
public interface UserRepository extends JpaRepository<User, Integer> {
    User findByEmail(String email);
    List<User> findByAgeGreaterThan(int age);
}
```
**Answer**: Custom query methods auto-generated

---

### Q36: Lazy Loading vs Eager Loading
```java
@OneToMany(fetch = FetchType.LAZY)   // Load on access
@OneToMany(fetch = FetchType.EAGER)  // Load immediately
```
**Answer**: Performance consideration

---

### Q37: CascadeType in Relationships
```java
@OneToMany(cascade = CascadeType.ALL)
private List<Post> posts;
// Saving user also saves all posts
```
**Answer**: Propagates operations to related entities

---

### Q38: @Transactional
```java
@Transactional
public void transferMoney(int from, int to, double amount) {
    // Auto rollback on exception
}
```
**Answer**: Declarative transaction management

---

### Q39: Spring Boot Application Properties
```properties
server.port=8080
server.servlet.context-path=/api
spring.datasource.url=jdbc:mysql://localhost:3306/db
spring.jpa.hibernate.ddl-auto=update
```
**Answer**: Configuration without code

---

### Q40: @SpringBootApplication
```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```
**Answer**: Combines @Configuration, @ComponentScan, @EnableAutoConfiguration

---

### Q41: Actuator Endpoints
```
/actuator/health - Application health
/actuator/metrics - Application metrics
/actuator/env - Environment properties
```
**Answer**: Built-in monitoring

---

### Q42: Spring Boot Starters
```
spring-boot-starter-web - Web development
spring-boot-starter-data-jpa - Database access
spring-boot-starter-security - Security
```
**Answer**: Pre-configured dependencies

---

### Q43: Validation in Spring
```java
@RestController
public class UserController {
    @PostMapping
    public ResponseEntity<?> createUser(@Valid @RequestBody User user) {
        // user validated with @NotBlank, @Email, etc.
    }
}
```
**Answer**: @Valid triggers bean validation

---

### Q44: CORS Configuration
```java
@CrossOrigin(origins = "http://localhost:3000")
@GetMapping("/users")
public List<User> getAllUsers() { }
```
**Answer**: Enables cross-origin requests

---

### Q45: Spring Boot Profiles
```
application.properties - Default
application-dev.properties - Dev profile
application-prod.properties - Prod profile

@Profile("dev")
@Component
public class DevService { }
```
**Answer**: Environment-specific configuration

---

## Section 3: Database (20 Questions)

### Q46: JDBC Connection Steps
```
1. Load Driver: Class.forName("com.mysql.jdbc.Driver")
2. Get Connection: DriverManager.getConnection(url, user, pass)
3. Create Statement: connection.createStatement()
4. Execute Query: statement.executeQuery(sql)
5. Process ResultSet: while(rs.next()) { ... }
6. Close Resources
```
**Answer**: JDBC workflow

---

### Q47: PreparedStatement vs Statement
```java
PreparedStatement ps = conn.prepareStatement("SELECT * FROM users WHERE id=?");
ps.setInt(1, 5);
// Prevents SQL Injection
// Reusable with different parameters
```
**Answer**: PreparedStatement safer and faster

---

### Q48: SQL Injection Prevention
```java
// Unsafe
String sql = "SELECT * FROM users WHERE id = " + id;

// Safe
PreparedStatement ps = conn.prepareStatement("SELECT * FROM users WHERE id = ?");
ps.setInt(1, id);
```
**Answer**: Always use PreparedStatement

---

### Q49: JOIN Types
```
INNER JOIN: Common rows
LEFT JOIN: All left + matching right
RIGHT JOIN: Matching left + all right
FULL OUTER JOIN: All rows from both
CROSS JOIN: Cartesian product
```
**Answer**: Different join operations

---

### Q50: SQL GROUP BY HAVING
```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000
```
**Answer**: GROUP BY groups, HAVING filters groups

---

### Q51: SQL Subquery Types
```sql
Scalar: Returns single value
  SELECT * FROM employees WHERE salary > (SELECT AVG(salary) FROM employees)

Correlated: Runs for each outer row
  SELECT * FROM e1 WHERE salary > (SELECT AVG(salary) FROM employees WHERE id=e1.id)
```
**Answer**: Different subquery patterns

---

### Q52: Normalization (1NF, 2NF, 3NF)
```
1NF: No repeating groups
2NF: 1NF + No partial dependencies
3NF: 2NF + No transitive dependencies
```
**Answer**: Database design principles

---

### Q53: Primary Key vs Unique
```
PRIMARY KEY:
- Uniquely identifies row
- Not null
- Only one per table
- Clustered index

UNIQUE:
- Unique values
- Can be null
- Multiple per table
```
**Answer**: Different constraints

---

### Q54: Indexes Performance
```
SELECT * FROM users WHERE id = 5;  // Fast (indexed)
SELECT * FROM users WHERE name LIKE '%John%';  // Slow (table scan)
```
**Answer**: Indexes for WHERE, JOIN, ORDER BY

---

### Q55: Connection Pooling
```java
HikariDataSource ds = new HikariDataSource();
ds.setMaximumPoolSize(10);
// Reuses connections, improves performance
```
**Answer**: Pool connections to reduce overhead

---

### Q56: Foreign Key
```sql
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```
**Answer**: Referential integrity

---

### Q57: Aggregate Functions
```sql
COUNT() - Number of rows
SUM() - Total
AVG() - Average
MAX() - Maximum value
MIN() - Minimum value
```
**Answer**: SQL aggregation

---

### Q58: DISTINCT and LIMIT
```sql
SELECT DISTINCT city FROM customers;  // No duplicates
SELECT * FROM customers LIMIT 10;  // First 10 rows
```
**Answer**: Query modifiers

---

### Q59: ORDER BY
```sql
SELECT * FROM products 
ORDER BY price ASC;   // Ascending
ORDER BY price DESC;  // Descending
ORDER BY category, price;  // Multiple columns
```
**Answer**: Sorting results

---

### Q60: Data Types
```
INT - Integer
VARCHAR(50) - String up to 50 chars
DECIMAL(10,2) - 10 digits, 2 decimals
DATE - Date (YYYY-MM-DD)
TIMESTAMP - Date and time
BOOLEAN - True/False
```
**Answer**: Common data types

---

### Q61: INSERT, UPDATE, DELETE
```sql
INSERT INTO users VALUES (1, 'John', 'john@example.com');
UPDATE users SET name = 'Jane' WHERE id = 1;
DELETE FROM users WHERE id = 1;
```
**Answer**: Data manipulation

---

### Q62: WHERE Conditions
```sql
WHERE age BETWEEN 18 AND 65
WHERE name LIKE 'J%'
WHERE department IN ('HR', 'IT', 'Finance')
WHERE salary > 50000 AND department = 'IT'
```
**Answer**: Filtering conditions

---

### Q63: SET Operations
```sql
UNION - Combines unique rows
UNION ALL - Combines all rows
INTERSECT - Common rows
EXCEPT/MINUS - First set minus second
```
**Answer**: Set operations

---

### Q64: Transactions (ACID)
```
Atomicity - All or nothing
Consistency - Valid state to valid state
Isolation - Concurrent transactions isolated
Durability - Persisted after commit
```
**Answer**: Transaction properties

---

### Q65: NULL Handling
```sql
WHERE column IS NULL
WHERE column IS NOT NULL
COALESCE(column, default)
IFNULL(column, default)
```
**Answer**: Handling null values

---

## Section 4: Testing (10 Questions)

### Q66: @Test and Assertions
```java
@Test
public void testCalculatorAdd() {
    Calculator calc = new Calculator();
    int result = calc.add(2, 3);
    assertEquals(5, result);  // Assert expected = actual
}
```
**Answer**: Basic unit test

---

### Q67: @Before and @After
```java
@Before
public void setUp() {
    // Runs before each test
    calculator = new Calculator();
}

@After
public void tearDown() {
    // Runs after each test
    calculator = null;
}
```
**Answer**: Test setup/cleanup

---

### Q68: assertThrows
```java
@Test
public void testDivisionByZero() {
    Calculator calc = new Calculator();
    assertThrows(ArithmeticException.class, () -> calc.divide(10, 0));
}
```
**Answer**: Test exception throwing

---

### Q69: Mocking with Mockito
```java
@Test
public void testOrderService() {
    PaymentService paymentMock = mock(PaymentService.class);
    when(paymentMock.charge(100)).thenReturn(true);
    
    OrderService orderService = new OrderService(paymentMock);
    assertTrue(orderService.processOrder(100));
    verify(paymentMock).charge(100);  // Verify called
}
```
**Answer**: Isolated testing

---

### Q70: Parameterized Tests
```java
@ParameterizedTest
@ValueSource(ints = { 1, 2, 3, 4, 5 })
public void testEvenNumbers(int number) {
    assertTrue(number > 0);
}
```
**Answer**: Multiple test cases

---

### Q71: Code Coverage
```
Line Coverage - How many lines executed
Branch Coverage - How many if/else branches
Method Coverage - How many methods executed
```
**Answer**: Coverage metrics

---

### Q72: AAA Pattern
```java
@Test
public void testUserCreation() {
    // Arrange
    User user = new User("John", "john@example.com");
    
    // Act
    userService.save(user);
    User saved = userService.findByEmail("john@example.com");
    
    // Assert
    assertNotNull(saved);
    assertEquals("John", saved.getName());
}
```
**Answer**: Test structure

---

### Q73: Test Naming Convention
```
testMethodName_Scenario_Expected()

testCalculatorAdd_PositiveNumbers_ReturnsSum()
testCalculatorAdd_NegativeNumbers_ReturnsSum()
testCalculatorDivide_ByZero_ThrowsException()
```
**Answer**: Clear test names

---

### Q74: Setup Annotations
```java
@BeforeClass
static void setUpClass() {}  // Once before all tests

@Before
void setUp() {}  // Before each test

@AfterClass
static void tearDownClass() {}  // Once after all tests

@After
void tearDown() {}  // After each test
```
**Answer**: Test lifecycle

---

### Q75: Custom Assertions
```java
assertTrue(condition);
assertFalse(condition);
assertNull(object);
assertNotNull(object);
assertEquals(expected, actual);
assertNotEquals(unexpected, actual);
assertArrayEquals(expected, actual);
```
**Answer**: Assertion methods

---

## Section 5: Agile & Scrum (15 Questions)

### Q76: Agile Principles
```
1. Customer satisfaction
2. Welcome changing requirements
3. Deliver frequently
4. Work together daily
5. Trust motivated individuals
6. Face-to-face communication
7. Working software = progress
8. Sustainable pace
9. Technical excellence
10. Simplicity
11. Self-organizing teams
12. Reflect and adjust
```
**Answer**: 12 Agile principles

---

### Q77: Sprint Duration
```
Typical: 2 weeks
Can be: 1, 2, 3, or 4 weeks
Max: 4 weeks
Same throughout project
```
**Answer**: Consistent time-boxed iteration

---

### Q78: Product Owner Role
```
- Maintains product backlog
- Prioritizes features
- Defines requirements
- Accepts/rejects work
- Stakeholder representative
```
**Answer**: PO owns business side

---

### Q79: Scrum Master Role
```
- Facilitates Scrum process
- Removes impediments
- Coaches team
- Not project manager
- Servant leader
```
**Answer**: SM enables team

---

### Q80: User Story Format
```
As a [role]
I want to [feature]
So that [benefit]

Example:
As a customer
I want to search by category
So that I find items quickly
```
**Answer**: User story structure

---

### Q81: Story Points
```
1 point - Very simple
3 points - Simple
5 points - Medium
8 points - Complex
13 points - Very complex
21+ points - Too big (break down)

Fibonacci scale: 1, 2, 3, 5, 8, 13, 21
```
**Answer**: Effort estimation

---

### Q82: Sprint Planning
```
Duration: 2-4 hours (for 2-week sprint)
Participants: PO, Scrum Master, Team
Output: Sprint goal, Sprint backlog
Team commits to work
```
**Answer**: Sprint setup

---

### Q83: Daily Standup
```
Duration: 15 minutes
Questions:
1. What did I do yesterday?
2. What will I do today?
3. What blocks me?

Purpose: Synchronize, identify issues
```
**Answer**: Daily sync meeting

---

### Q84: Sprint Review
```
Duration: 1-2 hours
Demo completed increment
Gather stakeholder feedback
Update product backlog
```
**Answer**: Show working software

---

### Q85: Sprint Retrospective
```
Duration: 1-2 hours
Reflect on process
What went well?
What needs improvement?
Action items for next sprint
```
**Answer**: Continuous improvement

---

### Q86: Definition of Done
```
Code reviewed
Tests written and passing
Code coverage >= 80%
Documentation updated
No open bugs
Deployed to staging
QA tested
Ready for production
```
**Answer**: Acceptance criteria

---

### Q87: Velocity
```
Velocity = Sum of story points completed in sprint

Use for:
- Capacity planning
- Forecasting completion
- Predicting velocity trend
```
**Answer**: Team throughput measure

---

### Q88: Planning Poker
```
1. Present user story
2. Each team member estimates (secretly)
3. Reveal estimates
4. Discuss differences
5. Re-estimate
6. Reach consensus
```
**Answer**: Estimation technique

---

### Q89: Scrum Anti-patterns
```
- Scrum Master as manager
- Sprint backlog never changes
- Ignoring retrospective feedback
- Unrealistic sprint goals
- No Definition of Done
```
**Answer**: Common mistakes

---

### Q90: Kanban vs Scrum
```
Kanban:
- Continuous flow
- No fixed sprints
- Pull model

Scrum:
- Time-boxed sprints
- Sprint commitment
- Push model
```
**Answer**: Different approaches

---

## Section 6: Advanced Topics (15 Questions)

### Q91: Reflection API
```java
Class<?> clazz = Class.forName("com.example.User");
Method[] methods = clazz.getDeclaredMethods();
Field[] fields = clazz.getDeclaredFields();
Constructor<?> constructor = clazz.getConstructor();
Object instance = constructor.newInstance();
```
**Answer**: Runtime class introspection

---

### Q92: Annotation Processing
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Loggable {
    String value() default "";
}

@Loggable("User operation")
public void saveUser(User user) { }
```
**Answer**: Custom annotations

---

### Q93: Serialization
```java
public class User implements Serializable {
    private static final long serialVersionUID = 1L;
    private String name;
    // serialVersionUID prevents version conflicts
}

ObjectOutputStream oos = new ObjectOutputStream(file);
oos.writeObject(user);
```
**Answer**: Object persistence

---

### Q94: Enums
```java
public enum Color {
    RED(255, 0, 0),
    GREEN(0, 255, 0),
    BLUE(0, 0, 255);
    
    Color(int r, int g, int b) { }
}

Color color = Color.RED;
```
**Answer**: Type-safe enumeration

---

### Q95: Generics Bounds
```java
<T extends Number> - Upper bound
<T super Integer> - Lower bound
<?> - Unbounded wildcard
<? extends List> - Bounded wildcard
```
**Answer**: Generic constraints

---

### Q96: Concurrent Collections
```java
CopyOnWriteArrayList - Thread-safe copy-on-write
ConcurrentHashMap - Segment-based locking
Collections.synchronizedList() - Full lock
ConcurrentModificationException prevention
```
**Answer**: Thread-safe collections

---

### Q97: Stream Advanced Operations
```java
list.stream()
    .flatMap(item -> item.getSubItems().stream())  // Flatten nested
    .map(Item::getValue)
    .filter(v -> v > 10)
    .reduce(0, Integer::sum);  // Accumulate
```
**Answer**: Complex stream operations

---

### Q98: Lambda Functional Interfaces
```java
Function<T, R> - Transform
Predicate<T> - Test condition
Consumer<T> - Process without return
Supplier<T> - Supply value
BiFunction<T, U, R> - Two parameters
```
**Answer**: Common functional interfaces

---

### Q99: Try-with-resources Multiple
```java
try (Scanner sc = new Scanner(file);
     BufferedReader br = new BufferedReader(reader)) {
    // Both auto-closed in reverse order
}
```
**Answer**: Multiple resource management

---

### Q100: Performance Optimization Tips
```
1. Use appropriate collections (ArrayList vs LinkedList)
2. Use streams for operations on collections
3. Lazy evaluation with streams
4. Index database queries
5. Use connection pooling
6. Avoid nested loops
7. Cache frequently accessed data
8. Use StringBuilder for string concatenation
9. Avoid boxing/unboxing primitives
10. Profile before optimizing
```
**Answer**: Performance best practices

---

## 🎯 Final Tips

### Most Important Topics for Exam:
1. **Collections** (High frequency)
2. **Streams & Lambda** (Modern Java)
3. **Exception Handling** (Common)
4. **Spring Boot** (Framework focus)
5. **Polymorphism** (OOP core)

### Time Allocation During Exam:
- Read all 60 questions quickly (2 minutes)
- Solve easy questions first (50 questions, 75 minutes)
- Return to difficult (10 questions, 10 minutes)
- Review and verify answers (3 minutes)

### Before Exam:
✅ Sleep well  
✅ Eat breakfast  
✅ Arrive early  
✅ Read instructions carefully  
✅ Manage time wisely  

---

**Good Luck! 🚀 Target Score: 100/100**

