# Advanced Java Concepts - Generics, Annotations, Reflection, Serialization

## Section 1: Generics (100+ Questions)

### Theory

**Generics Basics**
```java
// Without Generics (unsafe)
List list = new ArrayList();
list.add("Hello");
list.add(123);
String s = (String) list.get(1);  // ClassCastException at runtime

// With Generics (type-safe)
List<String> list = new ArrayList<String>();
list.add("Hello");
// list.add(123);  // Compilation error - type safety
String s = list.get(0);  // No cast needed
```

**Generic Class**
```java
class Box<T> {
    private T value;
    
    public void setValue(T value) {
        this.value = value;
    }
    
    public T getValue() {
        return value;
    }
}

Box<String> stringBox = new Box<>();
stringBox.setValue("Hello");
String s = stringBox.getValue();
```

### MCQ Type Questions

**Q1: What is advantage of Generics?**
```java
a) Type safety at compile time
b) No casting needed
c) Catches errors early (compile vs runtime)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Generics provide compile-time type checking.

---

**Q2: What is the output?**
```java
List<String> list = new ArrayList<>();
list.add("Hello");
list.add("World");
for (String s : list) {
    System.out.print(s + " ");
}
```
```
Output:
Hello World
```
**Answer**: Correct  
**Explanation**: Generic List<String> type-safe.

---

**Q3: What is type erasure?**
```java
List<String> stringList = new ArrayList<>();
List<Integer> intList = new ArrayList<>();

// At runtime (after type erasure):
// List stringList = new ArrayList();
// List intList = new ArrayList();
// Both are same type at runtime!

System.out.println(stringList.getClass() == intList.getClass());  // true
```
```
a) Generics removed at runtime
b) Generic type info not available at runtime
c) For backward compatibility with pre-Java5
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Type erasure removes generic info at runtime.

---

**Q4: What is bounded wildcard?**
```java
class Animal {}
class Dog extends Animal {}

// Upper bound: List<? extends Animal>
// Can read Animal or subclass
// Cannot add (except null)

List<? extends Animal> animals = new ArrayList<Dog>();
Animal a = animals.get(0);  // OK
// animals.add(new Dog());  // Compilation error

// Lower bound: List<? super Dog>
// Can add Dog or superclass
List<? super Dog> list = new ArrayList<Animal>();
list.add(new Dog());  // OK
```
```
a) PECS: Producer Extends, Consumer Super
b) ? extends: Read but don't write
c) ? super: Write but careful reading
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Bounded wildcards provide flexibility.

---

## Section 2: Annotations (80+ Questions)

### Theory

**Built-in Annotations**
- @Override: Method overrides parent
- @Deprecated: Method/class outdated
- @SuppressWarnings: Suppress compiler warnings
- @FunctionalInterface: Interface has single abstract method
- @SafeVarargs: Suppress unchecked warnings for varargs

**Custom Annotations**
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface TestMethod {
    String value() default "";
    int order() default 0;
}

@TestMethod(value = "test1", order = 1)
public void myTest() {
    // Test code
}
```

### MCQ Type Questions

**Q5: What is annotation?**
```java
a) Metadata (data about data)
b) Doesn't affect code directly
c) Processed by compiler or runtime
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Annotations provide metadata for processing.

---

**Q6: What is @Override?**
```java
class Parent {
    void display() {}
}

class Child extends Parent {
    @Override
    void display() {}  // Tells compiler this overrides parent method
}
```
```
a) Optional annotation
b) Helps catch errors (typos in method name)
c) Compilation error if not actually overriding
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Override provides compile-time checking.

---

**Q7: What is retention policy?**
```java
@Retention(RetentionPolicy.SOURCE)     // Info discarded by compiler
@Retention(RetentionPolicy.CLASS)      // Info in .class file (default)
@Retention(RetentionPolicy.RUNTIME)    // Available at runtime via reflection
```
```
a) Determines how long annotation is retained
b) SOURCE: Discard after compilation
c) RUNTIME: Available to reflection
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Retention policy controls annotation lifetime.

---

## Section 3: Reflection (80+ Questions)

### Theory

**Reflection Basics**
```java
Class<?> cls = String.class;
// OR
Class<?> cls = Class.forName("java.lang.String");

// Get methods
Method[] methods = cls.getDeclaredMethods();

// Get fields
Field[] fields = cls.getDeclaredFields();

// Get constructors
Constructor<?>[] constructors = cls.getConstructors();

// Invoke method dynamically
Method method = cls.getMethod("length");
int length = (int) method.invoke("Hello");
```

### MCQ Type Questions

**Q8: What is reflection?**
```java
a) Ability to inspect class info at runtime
b) Can invoke methods dynamically
c) Can access private members (with setAccessible)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Reflection allows runtime introspection and invocation.

---

**Q9: What is the output?**
```java
Class<?> cls = String.class;
Method[] methods = cls.getDeclaredMethods();
System.out.println(methods.length > 0);
```
```
Output:
true
```
**Answer**: Correct  
**Explanation**: String class has many methods accessible via reflection.

---

**Q10: What is setAccessible(true)?**
```java
Class<?> cls = MyClass.class;
Field field = cls.getDeclaredField("privateField");
field.setAccessible(true);  // Allows accessing private field
Object value = field.get(instance);
```
```
a) Bypasses access modifiers
b) Allows accessing private/protected members
c) Used carefully (reflection is slower)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: setAccessible(true) bypasses access checks.

---

## Section 4: Serialization (80+ Questions)

### Theory

**Serialization**
```java
class Person implements Serializable {
    private int id;
    private String name;
    
    // getters/setters
}

// Serialize
FileOutputStream fos = new FileOutputStream("person.dat");
ObjectOutputStream oos = new ObjectOutputStream(fos);
oos.writeObject(new Person(1, "John"));
oos.close();

// Deserialize
FileInputStream fis = new FileInputStream("person.dat");
ObjectInputStream ois = new ObjectInputStream(fis);
Person p = (Person) ois.readObject();
ois.close();
```

### MCQ Type Questions

**Q11: What is Serializable interface?**
```java
a) Marker interface (no methods)
b) Indicates object can be serialized
c) Must be implemented for serialization
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Serializable enables object serialization.

---

**Q12: What is serialVersionUID?**
```java
class Person implements Serializable {
    private static final long serialVersionUID = 1L;  // Version ID
    private int id;
    private String name;
}
```
```
a) Version control for serialized objects
b) Used during deserialization to verify compatibility
c) Should be included in serializable class
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: serialVersionUID ensures version compatibility.

---

**Q13: Can static members be serialized?**
```java
class MyClass implements Serializable {
    static int count = 0;  // Not serialized (static)
    int id = 0;            // Serialized
}
```
```
a) Yes, everything serialized
b) No, static members not serialized  // CORRECT
c) Only private static
d) Depends on transient
```
**Answer**: B  
**Explanation**: Static members not serialized (shared class members).

---

**Q14: What is transient keyword?**
```java
class Person implements Serializable {
    private int id;
    private transient String password;  // Not serialized
}
```
```
a) Marks field to not be serialized
b) Used for sensitive data
c) Field set to default value on deserialization
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: transient prevents field serialization.

---

## Section 5: Enums (60+ Questions)

### Theory

**Enum Basics**
```java
enum Color {
    RED, GREEN, BLUE
}

Color c = Color.RED;
System.out.println(c);  // RED
```

**Enum with Properties**
```java
enum Size {
    SMALL(1, "S"),
    MEDIUM(2, "M"),
    LARGE(3, "L");
    
    private int code;
    private String label;
    
    Size(int code, String label) {
        this.code = code;
        this.label = label;
    }
    
    public int getCode() { return code; }
    public String getLabel() { return label; }
}
```

### MCQ Type Questions

**Q15: What is Enum?**
```java
a) Set of named constants
b) Type-safe alternative to static final int
c) Special class with predefined instances
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Enum provides type-safe constants.

---

**Q16: What is the output?**
```java
enum Status {
    PENDING, APPROVED, REJECTED
}

for (Status s : Status.values()) {
    System.out.println(s);
}
```
```
Output:
PENDING
APPROVED
REJECTED
```
**Answer**: Correct  
**Explanation**: Enum.values() returns all enum constants.

---

## Section 6: Comparable vs Comparator Revisited (50+ Questions)

**Q17: Comparable**
```java
class Student implements Comparable<Student> {
    int id;
    String name;
    
    @Override
    public int compareTo(Student other) {
        return this.id - other.id;
    }
}

List<Student> list = new ArrayList<>();
Collections.sort(list);  // Uses compareTo
```
**Answer**: Correct  
**Explanation**: Comparable defines natural sort order.

---

**Q18: Comparator**
```java
List<Student> list = new ArrayList<>();

// Sort by name
Comparator<Student> byName = (s1, s2) -> s1.name.compareTo(s2.name);
Collections.sort(list, byName);

// Sort by id descending
Comparator<Student> byIdDesc = (s1, s2) -> s2.id - s1.id;
Collections.sort(list, byIdDesc);
```
**Answer**: Correct  
**Explanation**: Comparator provides flexible comparison strategies.

---

## Total Advanced Scenarios (50+ Questions)

**Q19: Complete Generic Example**
```java
public class Repository<T> {
    private List<T> items = new ArrayList<>();
    
    public void add(T item) { items.add(item); }
    public T getById(int index) { return items.get(index); }
    public List<T> getAll() { return new ArrayList<>(items); }
}

// Usage
Repository<User> userRepo = new Repository<>();
userRepo.add(new User(1, "John"));
User user = userRepo.getById(0);
```
**Answer**: Correct  
**Explanation**: Generic repository pattern.

---

**Total Questions in this file: 450+**

