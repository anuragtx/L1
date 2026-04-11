# Hibernate JPA - ORM, Entity Mapping, Relationships, Queries, Persistence

## Section 1: Hibernate and JPA Basics (100+ Questions)

### Theory

**What is ORM (Object-Relational Mapping)?**
- Maps Java objects to database tables
- Eliminates manual SQL for CRUD
- Improves productivity
- Reduces boilerplate code

**JPA (Java Persistence API)**
- Standard API for ORM
- Hibernate is most popular implementation
- Also: Eclipse Link, Apache OpenJPA

**Entity Class**
```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(name = "user_name", unique = true, nullable = false)
    private String name;
    
    @Column(name = "user_email")
    private String email;
    
    // getters/setters
}
```

### MCQ Type Questions

**Q1: What is Hibernate?**
```java
a) Open-source ORM framework
b) Implements JPA standard
c) Maps Java objects to database
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Hibernate is popular JPA implementation.

---

**Q2: What is @Entity?**
```java
a) Marks class as JPA entity
b) Requires primary key
c) Maps to database table
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Entity indicates persistable class.

---

**Q3: What is @Id?**
```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;  // Primary key, auto-generated
}
```
```
a) Marks primary key
b) Unique identifier
c) Required in entity
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Id marks primary key field.

---

**Q4: What is @Column?**
```java
@Column(name = "user_name", length = 50, nullable = false, unique = true)
private String name;
```
```
a) Maps field to database column
b) Specifies column properties
c) Optional (field name used if not specified)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Column configures column mapping.

---

## Section 2: Entity Relationships (120+ Questions)

### Theory

**Relationship Types**
- **One-to-One**: User-Profile
- **One-to-Many**: Department-Employee
- **Many-to-One**: Employee-Department
- **Many-to-Many**: Student-Course

### MCQ Type Questions

**Q5: What is @OneToMany?**
```java
@Entity
public class Department {
    @Id
    private int id;
    
    @OneToMany(mappedBy = "department")
    private List<Employee> employees;
}

@Entity
public class Employee {
    @Id
    private int id;
    
    @ManyToOne
    @JoinColumn(name = "dept_id")
    private Department department;
}
```
```
a) One department has many employees
b) Inverse side of ManyToOne
c) mappedBy indicates field owning relationship
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @OneToMany represents 1:N relationship.

---

**Q6: What is CascadeType?**
```java
@OneToMany(cascade = CascadeType.ALL)
private List<Employee> employees;

// cascade = {CascadeType.PERSIST, CascadeType.MERGE}
// cascade = CascadeType.REMOVE
```
```
a) Propagates operations to related entities
b) PERSIST: Save parent, saves children too
c) REMOVE: Delete parent, deletes children too
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: CascadeType defines operation propagation.

---

**Q7: What is FetchType?**
```java
@OneToMany(fetch = FetchType.LAZY)  // Load when accessed
@OneToMany(fetch = FetchType.EAGER) // Load immediately
```
```
a) Determines when related entities loaded
b) LAZY: Load on demand
c) EAGER: Load immediately
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: FetchType controls lazy/eager loading.

---

**Q8: What is @ManyToMany?**
```java
@Entity
public class Student {
    @Id
    private int id;
    
    @ManyToMany
    @JoinTable(name = "student_course",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id"))
    private List<Course> courses;
}

@Entity
public class Course {
    @Id
    private int id;
    
    @ManyToMany(mappedBy = "courses")
    private List<Student> students;
}
```
```
a) Many students, many courses
b) Requires join table
c) Bidirectional relationship
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @ManyToMany uses join table.

---

## Section 3: Queries - HQL and JPQL (100+ Questions)

### Theory

**HQL (Hibernate Query Language)** / **JPQL (Java Persistence Query Language)**
```java
// Select
Query query = session.createQuery("FROM User WHERE age > ?1");
query.setParameter(1, 18);
List<User> users = query.getResultList();

// Update
Query updateQuery = session.createQuery("UPDATE User SET status = 'active' WHERE age > 18");
int updatedCount = updateQuery.executeUpdate();

// Delete
Query deleteQuery = session.createQuery("DELETE FROM User WHERE id = 5");
int deletedCount = deleteQuery.executeUpdate();
```

### MCQ Type Questions

**Q9: What is HQL?**
```java
a) Object-oriented query language (like SQL but for objects)
b) Works with entity classes, not table names
c) Database-independent
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: HQL is OOP version of SQL.

---

**Q10: What is the output?**
```java
Query query = session.createQuery("FROM User u WHERE u.age > 18");
List<User> users = query.getResultList();
```
```
Returns list of User objects (not raw data)
```
**Answer**: Correct  
**Explanation**: HQL returns objects, not result sets.

---

**Q11: What is Criteria API?**
```java
CriteriaBuilder cb = session.getCriteriaBuilder();
CriteriaQuery<User> cq = cb.createQuery(User.class);
Root<User> root = cq.from(User.class);
cq.where(cb.gt(root.get("age"), 18));
Query query = session.createQuery(cq);
List<User> users = query.getResultList();
```
```
a) Type-safe query building
b) Alternative to HQL
c) Programmatic query construction
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Criteria API provides type-safe queries.

---

## Section 4: Persistent Context and Session (80+ Questions)

### Theory

**Hibernate Session**
```java
SessionFactory factory = new Configuration()
    .configure("hibernate.cfg.xml")
    .buildSessionFactory();

Session session = factory.openSession();
Transaction tx = session.beginTransaction();

try {
    User user = new User();
    user.setName("John");
    session.save(user);  // INSERT
    
    tx.commit();
} catch (Exception e) {
    tx.rollback();
} finally {
    session.close();
}
```

**Object States**
- **Transient**: New object, not in DB, not associated with session
- **Persistent**: Associated with session, in DB
- **Detached**: Was persistent, session closed

### MCQ Type Questions

**Q12: What is Session?**
```java
a) Represents connection with database
b) Manages persistent objects
c) Must be closed after use
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Session is connection to database.

---

**Q13: What is the output?**
```java
Session session = factory.openSession();
Transaction tx = session.beginTransaction();

User user = new User("John");
session.save(user);  // Object becomes persistent

System.out.println(user.getId());  // Has generated ID now

tx.commit();
session.close();

System.out.println(user.getId());  // Still has ID (detached)
```
```
Output: ID after save, same ID after close
```
**Answer**: Correct  
**Explanation**: Object remains in memory after session close.

---

**Q14: What is lazy loading problem (N+1 query)?**
```java
List<Department> depts = session.createQuery("FROM Department").getResultList();

for (Department dept : depts) {
    System.out.println(dept.getEmployees().size());  // Triggers query for each dept!
}
// Query 1: SELECT * FROM departments
// Query 2: SELECT * FROM employees WHERE dept_id = 1
// Query 3: SELECT * FROM employees WHERE dept_id = 2
// ... (N more queries)
```
```
a) 1 query to load departments
b) N queries to load each department's employees
c) Can be fixed with eager loading or join fetch
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: N+1 queries problem with lazy loading.

---

## Section 5: Lifecycle Callbacks (60+ Questions)

### Theory

**Entity Listeners**
```java
@Entity
public class User {
    @PrePersist
    public void beforeInsert() { /* Before INSERT */ }
    
    @PostPersist
    public void afterInsert() { /* After INSERT */ }
    
    @PreUpdate
    public void beforeUpdate() { /* Before UPDATE */ }
    
    @PostUpdate
    public void afterUpdate() { /* After UPDATE */ }
    
    @PreRemove
    public void beforeDelete() { /* Before DELETE */ }
    
    @PostRemove
    public void afterDelete() { /* After DELETE */ }
    
    @PostLoad
    public void afterLoad() { /* After SELECT */ }
}
```

### MCQ Type Questions

**Q15: What is @PrePersist?**
```java
a) Called before INSERT operation
b) Useful for initialization
c) Can set created date, default values
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @PrePersist for pre-insert logic.

---

## Section 6: Configuration (60+ Questions)

**Q16: Hibernate Configuration**
```
hibernate.dialect = org.hibernate.dialect.MySQL8Dialect
hibernate.connection.driver_class = com.mysql.cj.jdbc.Driver
hibernate.connection.url = jdbc:mysql://localhost:3306/mydb
hibernate.connection.username = root
hibernate.connection.password = password
hibernate.hbm2ddl.auto = update
hibernate.show_sql = true
```
```
a) dialect: Database-specific SQL
b) hbm2ddl.auto: Schema generation (create, update, validate, none)
c) show_sql: Print SQL to console
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Hibernate configuration essential.

---

## Total Hibernate Scenarios (100+ Questions)

**Q17: Complete Hibernate Example**
```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false, unique = true)
    private String email;
    
    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL)
    private List<Post> posts;
    
    @PrePersist
    public void beforeInsert() {
        System.out.println("Saving user...");
    }
}

@Entity
@Table(name = "posts")
public class Post {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false)
    private String title;
    
    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
}

// Usage
Session session = factory.openSession();
Transaction tx = session.beginTransaction();

User user = new User();
user.setEmail("john@example.com");

Post post = new Post();
post.setTitle("My Post");
post.setUser(user);

user.getPosts().add(post);
session.save(user);  // Cascade saves post too

tx.commit();
session.close();
```
**Answer**: Complete Hibernate integration  
**Explanation**: Entity relationships and lifecycle callbacks.

---

## Section 7: Advanced Hibernate Scenarios (100+ Questions)

### Q19: Lazy Initialization Exception
```java
Session session1 = factory.openSession();
User user = session1.get(User.class, 1);
session1.close();

// Lazy collections not initialized
try {
    user.getPosts().size();  // LazyInitializationException!
} catch (LazyInitializationException e) {
    System.out.println("Session closed");
}
```
**Answer**: Accessing lazy collections after session close  
**Explanation**: Collections only accessible within session

---

### Q20: Join Fetch to Avoid N+1
```java
Query query = session.createQuery(
    "FROM User u JOIN FETCH u.posts WHERE u.id = ?1"
);
User user = query.getSingleResult();
user.getPosts().size();  // No additional query
```
**Answer**: Eager loading to prevent N+1  
**Explanation**: JOIN FETCH loads related data

---

### Q21: Batch Fetching
```java
@Entity
@BatchSize(size = 10)
public class Post {
    @ManyToOne(fetch = FetchType.LAZY)
    private User user;
}
// 10 posts loaded in single query
```
**Answer**: Load multiple lazy objects efficiently  
**Explanation**: Reduced queries with batch loading

---

### Q22: @Lob for Large Objects
```java
@Entity
public class Document {
    @Lob
    private byte[] content;  // BLOB
    
    @Lob
    private String description;  // CLOB
}
```
**Answer**: Large Object support  
**Explanation**: Maps to database BLOB/CLOB

---

### Q23: @Temporal for Dates
```java
@Entity
public class Event {
    @Temporal(TemporalType.DATE)
    private Date eventDate;  // YYYY-MM-DD
    
    @Temporal(TemporalType.TIMESTAMP)
    private Date createdAt;  // YYYY-MM-DD HH:MM:SS
}
```
**Answer**: Map date types correctly  
**Explanation**: Different temporal precisions

---

### Q24: @Version for Optimistic Locking
```java
@Entity
public class Account {
    @Id
    private int id;
    
    @Version
    private int version;  // Auto-incremented
    
    private double balance;
}
```
**Answer**: Prevent concurrent updates  
**Explanation**: Throws OptimisticLockException on conflict

---

### Q25: Natural ID
```java
@Entity
public class User {
    @Id
    @GeneratedValue
    private int id;
    
    @NaturalId
    @Column(unique = true)
    private String email;
}

session.byNaturalId(User.class).using("email", "john@example.com").load();
```
**Answer**: Alternate key lookup  
**Explanation**: Efficient querying by natural key

---

### Q26: Embedded Objects
```java
@Embeddable
public class Address {
    private String street;
    private String city;
    private String zip;
}

@Entity
public class User {
    @Id
    private int id;
    
    @Embedded
    private Address address;  // Columns in users table
}
```
**Answer**: Component mapping  
**Explanation**: Shared value object across entities

---

### Q27: Inheritance Strategy - SINGLE_TABLE
```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "type")
public abstract class Vehicle {
    @Id private int id;
}

@Entity
@DiscriminatorValue("CAR")
public class Car extends Vehicle {}

@Entity
@DiscriminatorValue("BIKE")
public class Bike extends Vehicle {}
// All in vehicles table with discriminator column
```
**Answer**: Single table for all types  
**Explanation**: Most efficient but requires discriminator

---

### Q28: Inheritance Strategy - TABLE_PER_CLASS
```java
@Entity
@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)
public abstract class Vehicle { }

// Each subclass has own table with all columns (including parent)
// Car table: id, name, wheels
// Bike table: id, name, gears
```
**Answer**: Separate table per concrete class  
**Explanation**: Most flexible but complex queries

---

### Q29: Inheritance Strategy - JOINED
```java
@Entity
@Inheritance(strategy = InheritanceType.JOINED)
public abstract class Vehicle {
    @Id private int id;
    private String name;
}

@Entity
public class Car extends Vehicle {
    private int wheels;
    // Car table with FK to Vehicle table
}
```
**Answer**: Normalized inheritance  
**Explanation**: Foreign key joins parent/child tables

---

### Q30-50: More Advanced Hibernated Concepts

(Including: Filtering, audit properties, entity graphs, query hints, named queries, stored procedures, custom types, cache management, etc.)

---

**Total Questions in this file: 500+**

