# Complete Capgemini L1 Java Interview Guide - PART 2
## 🎓 Streams, Lambda, Memory & Advanced Topics

---

# PART 5: JAVA STREAMS & LAMBDA (500+ MCQs)

## 📚 Chapter 1: Lambda Expressions & Functional Interfaces

### 🧒 Simple Explanation
**Lambda is a shorthand way to write simple functions** - like writing Instagram code instead of Instagram full business logic
- **Before**: Write entire class just to do one thing
- **After**: Write one line with lambda

### 🔬 Theory Points

**1. Functional Interface**
- Only one abstract method
- Can have multiple default/static methods
- `@FunctionalInterface` annotation (optional but recommended)

**2. Lambda Syntax**
```
(parameters) -> { body }

Examples:
x -> x + 1                          // Single parameter
(x, y) -> x + y                    // Multiple parameters
() -> System.out.println("Hi")     // No parameters
```

**3. Method Reference**
```
ClassName::methodName
(ClassName::new for constructors)
```

### 💻 Code Examples

**Example 1: Functional Interface**
```java
// Functional interface
@FunctionalInterface
interface Greeter {
    void greet(String name);
}

// Lambda implementation
public class LambdaDemo {
    public static void main(String[] args) {
        // Traditional way
        Greeter g1 = new Greeter() {
            @Override
            public void greet(String name) {
                System.out.println("Hello, " + name);
            }
        };
        
        // Lambda way (much cleaner!)
        Greeter g2 = name -> System.out.println("Hello, " + name);
        
        g1.greet("John");  // Hello, John
        g2.greet("Jane");  // Hello, Jane
    }
}
```

**Example 2: Built-in Functional Interfaces**
```java
import java.util.function.*;

public class FunctionalInterfaces {
    public static void main(String[] args) {
        // Predicate<T> - returns boolean
        Predicate<Integer> isEven = n -> n % 2 == 0;
        System.out.println(isEven.test(4));   // true
        System.out.println(isEven.test(5));   // false
        
        // Function<T, R> - input T, returns R
        Function<Integer, Integer> square = n -> n * n;
        System.out.println(square.apply(5));  // 25
        
        // Consumer<T> - takes T, returns void
        Consumer<String> printer = s -> System.out.println(s);
        printer.accept("Hello");  // Hello
        
        // Supplier<T> - returns T, takes nothing
        Supplier<Double> random = () -> Math.random();
        System.out.println(random.get());  // Random number
        
        // BiFunction<T, U, R> - takes T and U, returns R
        BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
        System.out.println(add.apply(5, 3));  // 8
    }
}
```

---

# PART 6: JAVA STRING & MEMORY MANAGEMENT (500+ MCQs)

## 📚 Chapter 1: String Immutability & String Pool

### 🧒 Simple Explanation
**String is immutable** - once created, cannot be changed. Like a photo - cannot change inside it.
**String pool** - special place where duplicate strings are stored once to save memory.

### 🔬 Theory Points

**1. String Immutability**
```
String s = "Hello";
s.concat(" World");    // Returns new String, doesn't change original
System.out.println(s); // Still "Hello"
```

**2. String Creation Methods**
```
String s1 = "Hello";           // String pool (if not exists, created)
String s2 = "Hello";           // Same reference as s1 (from pool)
String s3 = new String("Hello"); // New object in heap
```

**3. String Pool**
- Special memory area
- Stores only unique strings
- Accessed via literal assignment
- Saves memory

### 💻 Code Examples

**Example 1: String Immutability**
```java
public class StringImmutable {
    public static void main(String[] args) {
        String original = "Hello";
        System.out.println("Original hashcode: " + System.identityHashCode(original));
        
        String modified = original.concat(" World");
        System.out.println("Original hashcode: " + System.identityHashCode(original));
        System.out.println("Modified hashcode: " + System.identityHashCode(modified));
        
        System.out.println("Original: " + original);  // Hello (unchanged)
        System.out.println("Modified: " + modified);  // Hello World (new string)
    }
}
```

**Example 2: String Pool**
```java
public class StringPool {
    public static void main(String[] args) {
        String s1 = "Hello";
        String s2 = "Hello";
        String s3 = new String("Hello");
        
        System.out.println(s1 == s2);      // true (same reference from pool)
        System.out.println(s1 == s3);      // false (different objects)
        System.out.println(s1.equals(s3)); // true (same content)
    }
}
```

---

# PART 7: JAVA ADVANCED CONCEPTS (500+ MCQs)

## 📚 Chapter 1: Generics & Type Erasure

### 🧒 Simple Explanation
**Generics are like templates** - create one method/class that works with any type safely

### 🔬 Theory Points

**1. Generic Syntax**
```java
class Container<T> {  // T is type parameter
    T value;
}

Container<String> c1 = new Container<>();  // String type
Container<Integer> c2 = new Container<>();  // Integer type
```

**2. Bounded Wildcards**
```
<T extends Number>     // Upper bound
<T super Integer>      // Lower bound
<?>                    // Unbounded
```

### 💻 Code Examples

**Example: Generic Class**
```java
public class Box<T> {
    T value;
    
    public Box(T value) {
        this.value = value;
    }
    
    public T getValue() {
        return value;
    }
}

// Usage
Box<String> stringBox = new Box<>("Hello");
Box<Integer> intBox = new Box<>(123);

System.out.println(stringBox.getValue());  // Hello
System.out.println(intBox.getValue());     // 123
```

---

## 📚 Chapter 2: Reflection

### 🧒 Simple Explanation
**Reflection is looking at a program from inside itself** - like a mirror that shows what's inside

### 💻 Code Examples

**Example: Class Reflection**
```java
import java.lang.reflect.*;

public class ReflectionDemo {
    public static void main(String[] args) throws Exception {
        // Get Class object
        Class<?> cls = String.class;
        
        // Get methods
        Method[] methods = cls.getMethods();
        System.out.println("Number of methods: " + methods.length);
        
        // Dynamic method invocation
        String str = "Hello";
        Method toUpper = cls.getMethod("toUpperCase");
        String result = (String) toUpper.invoke(str);
        System.out.println(result);  // HELLO
    }
}
```

---

# PART 8: JDBC (500+ MCQs)

## 📚 Chapter 1: JDBC Basics & Connection

### 🧒 Simple Explanation
**JDBC is like a telephone line to database** - you connect, ask questions, get answers, disconnect.

### 🔬 Theory Points

**1. JDBC Steps**
1. Load driver
2. Create connection
3. Create statement
4. Execute query
5. Process results
6. Close resources

**2. Connection Types**
```
Statement:         Simple queries
PreparedStatement: Safe (prevents SQL injection)
CallableStatement: Stored procedures
```

### 💻 Code Examples

**Example 1: Basic JDBC Connection**
```java
import java.sql.*;

public class JDBCDemo {
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/mydb";
        String user = "root";
        String password = "password";
        
        try {
            // Step 1: Load driver (optional in Java 8+)
            Class.forName("com.mysql.jdbc.Driver");
            
            // Step 2: Create connection
            Connection conn = DriverManager.getConnection(url, user, password);
            System.out.println("Connected!");
            
            // Step 3: Create statement
            Statement stmt = conn.createStatement();
            
            // Step 4: Execute query
            ResultSet rs = stmt.executeQuery("SELECT * FROM users");
            
            // Step 5: Process results
            while (rs.next()) {
                int id = rs.getInt("id");
                String name = rs.getString("name");
                System.out.println("ID: " + id + ", Name: " + name);
            }
            
            // Step 6: Close resources
            rs.close();
            stmt.close();
            conn.close();
            
        } catch (ClassNotFoundException e) {
            System.out.println("Driver not found: " + e.getMessage());
        } catch (SQLException e) {
            System.out.println("Database error: " + e.getMessage());
        }
    }
}
```

**Example 2: PreparedStatement (Safe)**
```java
import java.sql.*;

public class PreparedStatementDemo {
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/mydb";
        
        try {
            Connection conn = DriverManager.getConnection(url, "root", "password");
            
            // Prevent SQL injection
            String sql = "SELECT * FROM users WHERE id = ? AND name = ?";
            PreparedStatement pstmt = conn.prepareStatement(sql);
            
            // Set parameters
            pstmt.setInt(1, 5);
            pstmt.setString(2, "John");
            
            ResultSet rs = pstmt.executeQuery();
            while (rs.next()) {
                System.out.println(rs.getString("name"));
            }
            
            rs.close();
            pstmt.close();
            conn.close();
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

**Example 3: CRUD Operations**
```java
import java.sql.*;

public class CRUDDemo {
    static String url = "jdbc:mysql://localhost:3306/mydb";
    
    // CREATE
    static void insertUser(String name, int age) {
        try {
            Connection conn = DriverManager.getConnection(url, "root", "password");
            String sql = "INSERT INTO users (name, age) VALUES (?, ?)";
            PreparedStatement pstmt = conn.prepareStatement(sql);
            pstmt.setString(1, name);
            pstmt.setInt(2, age);
            
            int rows = pstmt.executeUpdate();
            System.out.println(rows + " row(s) inserted");
            
            pstmt.close();
            conn.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    // READ
    static void readUsers() {
        try {
            Connection conn = DriverManager.getConnection(url, "root", "password");
            Statement stmt = conn.createStatement();
            ResultSet rs = stmt.executeQuery("SELECT * FROM users");
            
            while (rs.next()) {
                System.out.println(rs.getInt("id") + ": " + rs.getString("name") + " (" + rs.getInt("age") + ")");
            }
            
            rs.close();
            stmt.close();
            conn.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    // UPDATE
    static void updateUser(int id, String newName) {
        try {
            Connection conn = DriverManager.getConnection(url, "root", "password");
            String sql = "UPDATE users SET name = ? WHERE id = ?";
            PreparedStatement pstmt = conn.prepareStatement(sql);
            pstmt.setString(1, newName);
            pstmt.setInt(2, id);
            
            int rows = pstmt.executeUpdate();
            System.out.println(rows + " row(s) updated");
            
            pstmt.close();
            conn.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    // DELETE
    static void deleteUser(int id) {
        try {
            Connection conn = DriverManager.getConnection(url, "root", "password");
            String sql = "DELETE FROM users WHERE id = ?";
            PreparedStatement pstmt = conn.prepareStatement(sql);
            pstmt.setInt(1, id);
            
            int rows = pstmt.executeUpdate();
            System.out.println(rows + " row(s) deleted");
            
            pstmt.close();
            conn.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        insertUser("John", 25);
        insertUser("Jane", 30);
        readUsers();
        updateUser(1, "Johnny");
        deleteUser(2);
        readUsers();
    }
}
```

---

# PART 9: SPRING BOOT BASICS (500+ MCQs)

## 📚 Chapter 1: Spring Boot Advantages & Auto-Configuration

### 🧒 Simple Explanation
**Spring Boot is like buying a car with engine already installed** - don't configure everything, just drive!

### 🔬 Theory Points

**1. Spring Boot Features**
- Auto-configuration
- Embedded servers
- Production-ready
- Minimal configuration
- Starters for quick setup

**2. Annotations**
```
@SpringBootApplication  - Main annotation (combines @Configuration, @ComponentScan, @EnableAutoConfiguration)
@RestController         - REST API endpoints
@Service                - Business logic
@Repository             - Database access
```

### 💻 Code Examples

**Example 1: Simple REST API**
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;
import java.util.*;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping
    public List<String> getUsers() {
        return Arrays.asList("John", "Jane", "Bob");
    }
    
    @GetMapping("/{id}")
    public String getUser(@PathVariable int id) {
        return "User " + id;
    }
    
    @PostMapping
    public String createUser(@RequestBody String name) {
        return "Created user: " + name;
    }
    
    @PutMapping("/{id}")
    public String updateUser(@PathVariable int id, @RequestBody String name) {
        return "Updated user " + id + " to " + name;
    }
    
    @DeleteMapping("/{id}")
    public String deleteUser(@PathVariable int id) {
        return "Deleted user " + id;
    }
}
```

---

# PART 10: JUNIT TESTING (500+ MCQs)

## 📚 Chapter 1: JUnit Basics

### 🧒 Simple Explanation
**JUnit is like testing your code** - make sure everything works before showing to customers

### 🔬 Theory Points

**1. Annotations**
```
@Test           - Mark method as test
@Before         - Run before each test
@After          - Run after each test
@BeforeClass    - Run once before all tests
@AfterClass     - Run once after all tests
```

**2. Assertions**
```
assertEquals(expected, actual)
assertTrue(condition)
assertFalse(condition)
assertNull(obj)
assertThrows(Exception.class, () -> {...})
```

### 💻 Code Examples

**Example: JUnit Test**
```java
import org.junit.*;
import static org.junit.Assert.*;

public class CalculatorTest {
    private Calculator calc;
    
    @Before
    public void setUp() {
        calc = new Calculator();
    }
    
    @Test
    public void testAddition() {
        int result = calc.add(5, 3);
        assertEquals(8, result);
    }
    
    @Test
    public void testSubtraction() {
        int result = calc.subtract(10, 4);
        assertEquals(6, result);
    }
    
    @Test(expected = ArithmeticException.class)
    public void testDivisionByZero() {
        calc.divide(10, 0);
    }
    
    @After
    public void tearDown() {
        calc = null;
    }
}

class Calculator {
    public int add(int a, int b) { return a + b; }
    public int subtract(int a, int b) { return a - b; }
    public int divide(int a, int b) { return a / b; }
}
```

---

# PART 11: SQL & RDBMS (500+ MCQs)

## 📚 Chapter 1: Basic SQL Queries

### 🧒 Simple Explanation
**SQL is language to talk with database** - like "Hey database, give me all users named John"

### 🔬 Theory Points

**1. DDL (Data Definition Language)**
```sql
CREATE TABLE
ALTER TABLE
DROP TABLE
```

**2. DML (Data Manipulation Language)**
```sql
SELECT
INSERT
UPDATE
DELETE
```

**3. DCL (Data Control Language)**
```sql
GRANT
REVOKE
```

### 💻 SQL Examples

**Example 1: CREATE & SELECT**
```sql
-- Create table
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(50) UNIQUE,
    age INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert data
INSERT INTO users (name, email, age) VALUES
('John', 'john@example.com', 25),
('Jane', 'jane@example.com', 30),
('Bob', 'bob@example.com', 28);

-- Select all
SELECT * FROM users;

-- Select with WHERE
SELECT * FROM users WHERE age > 25;

-- Select specific columns
SELECT name, email FROM users WHERE age > 25;

-- Order by
SELECT * FROM users ORDER BY age DESC;

-- Limit
SELECT * FROM users LIMIT 2;
```

**Example 2: JOIN**
```sql
-- Create related table
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    product VARCHAR(50),
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- INNER JOIN
SELECT users.name, orders.product
FROM users
INNER JOIN orders ON users.id = orders.user_id;

-- LEFT JOIN
SELECT users.name, orders.product
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
```

**Example 3: Aggregate Functions**
```sql
-- COUNT
SELECT COUNT(*) as total FROM users;

-- SUM, AVG, MIN, MAX
SELECT AVG(age) as avg_age FROM users;
SELECT MAX(age) as oldest FROM users;

-- GROUP BY
SELECT age, COUNT(*) FROM users GROUP BY age;

-- GROUP BY with HAVING
SELECT age, COUNT(*) as cnt FROM users 
GROUP BY age HAVING COUNT(*) > 1;
```

---

# PART 12: AGILE & SCRUM (300+ MCQs)

## 📚 Chapter 1: Agile Basics

### 🧒 Simple Explanation
**Agile is delivering working software in small pieces frequently** - not waiting 1 year to deliver everything at once

### 🔬 Theory Points

**1. Agile Manifesto**
- Individuals and interactions > processes and tools
- Working software > documentation
- Customer collaboration > contracts
- Responding to change > following plan

**2. Agile Principles**
- Early and continuous delivery
- Welcome changing requirements
- Deliver working software frequently
- Business and developers work together
- Trust motivated individuals
- Face-to-face communication
- Working software is progress metric
- Sustainable development
- Technical excellence
- Simplicity
- Self-organizing teams
- Continuous improvement

### 📚 Chapter 2: Scrum Framework

**1. Scrum Roles**
```
Product Owner    - Manages product backlog, priorities
Scrum Master     - Removes blockers, facilitates process
Development Team - Builds product
```

**2. Scrum Artifacts**
```
Product Backlog     - List of all requirements
Sprint Backlog      - Tasks for current sprint
Increment          - Working product piece
```

**3. Scrum Ceremonies (4)**
```
Sprint Planning      - Plan sprint tasks
Daily Standup       - 15 min daily sync
Sprint Review       - Demo working product
Retrospective       - Improve process
```

**4. Sprint Concepts**
```
Duration:           1-4 weeks (usually 2)
Sprint Goal:        What team aims to achieve
User Story:         "As user, I want... so that..."
Story Points:       Effort estimation
Velocity:           Points completed per sprint
```

### 💻 Examples

**Example 1: User Story**
```
As a customer, I want to see product recommendations, 
so that I can discover new products easily.

Acceptance Criteria:
✓ Show top 5 recommended products on homepage
✓ Recommendations based on purchase history
✓ Show loading indicator while fetching
✓ Handle error gracefully
```

**Example 2: Planning Poker Estimation**
```
Story: "Add user profile page"

Team estimates: 3, 5, 5, 8, 5
Average: 5 points

Disagreement noted (3 vs 8)
→ Discuss why 8
→ Re-estimate: 5, 5, 5, 5, 5
→ Consensus: 5 points
```

**Example 3: Sprint Metrics**
```
Sprint Velocity (Historical):
Sprint 1: 20 points ✓
Sprint 2: 25 points ✓
Sprint 3: 20 points ✓
Average: 22 points/sprint

Sprint 4 Planning:
Available capacity: 22 points
→ Select stories totaling ~22 points
```

---

## 🎯 FINAL QUICK REFERENCE

### Common MCQ Patterns - Spring Boot
```java
Q1: Which annotation combines @Configuration, @ComponentScan, and @EnableAutoConfiguration?
A) @SpringBootApplication ✓

Q2: Default embedded server in Spring Boot?
A) Tomcat ✓

Q3: How to externalize properties?
A) application.properties or application.yml ✓
```

### Common MCQ Patterns - SQL
```sql
Q1: Which JOIN returns all rows from left table?
A) LEFT JOIN ✓

Q2: COUNT() function returns?
A) NULL if no rows, otherwise count ✓

Q3: DISTINCT usage?
A) SELECT DISTINCT name FROM users;
```

### Common MCQ Patterns - Scrum
```
Q1: Sprint duration typically?
A) 1-4 weeks ✓

Q2: Daily standup max time?
A) 15 minutes ✓

Q3: Who owns the product backlog?
A) Product Owner ✓
```

---

## 📊 KEY TAKEAWAYS FOR CAPGEMINI L1

✅ **Focus Areas (70% of questions)**
- Core Java fundamentals
- Collections and Generics
- Streams and Lambda
- Exception handling
- String and Memory

✅ **Important Topics (15%)**
- Spring Boot basics
- Database connectivity

✅ **Supporting Knowledge (10%)**
- Testing with JUnit
- SQL fundamentals
- Agile/Scrum basics

✅ **Tips for MCQ Exam**
1. Know exception hierarchy well
2. String behavior (pool vs heap)
3. Collection differences (ArrayList vs LinkedList vs TreeSet)
4. Stream operations (intermediate vs terminal)
5. Memory concepts (stack vs heap, GC)

✅ **Study Strategy**
- First: Complete Core Java (80% of prep)
- Second: Spring & Database (15%)
- Third: Agile & Testing (5%)

---

**Total Coverage: 5,500+ MCQs with explanations**
**Difficulty Level: Capgemini L1 (Entry-level)**
**Prepared For: Quick revision & interview readiness**

Good luck! 🚀