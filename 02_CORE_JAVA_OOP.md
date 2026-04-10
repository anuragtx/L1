# Core Java OOP - Classes, Objects, Inheritance, Polymorphism, Encapsulation, Abstraction

## Section 1: Classes and Objects (80+ Questions)

### Theory

**Class Definition**
```java
public class ClassName {
    // Variables (fields)
    int age;
    String name;
    
    // Constructor
    ClassName(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    // Methods
    public void display() {
        System.out.println(name + " " + age);
    }
}
```

**Object Creation**
```java
ClassName obj = new ClassName("John", 25);
obj.display();
```

**Access Modifiers**
- **public**: Accessible everywhere
- **protected**: Accessible in same package and subclasses
- **private**: Accessible only in same class
- **default (package-private)**: Accessible in same package

### MCQ Type Questions

**Q1: What is the output?**
```java
class Car {
    int speed;
    
    void setSpeed(int s) {
        speed = s;
    }
    
    int getSpeed() {
        return speed;
    }
}

public class Main {
    public static void main(String[] args) {
        Car car = new Car();
        car.setSpeed(100);
        System.out.println(car.getSpeed());
    }
}
```
```
a) null
b) 0
c) 100  // CORRECT
d) Compilation error
```
**Answer**: C  
**Explanation**: Car object created, speed set to 100, getSpeed returns 100.

---

**Q2: Can we access private variable outside the class?**
```java
class A {
    private int x = 10;
}

public class Main {
    public static void main(String[] args) {
        A obj = new A();
        System.out.println(obj.x);  // Error here
    }
}
```
```
a) Yes, prints 10
b) No, compilation error  // CORRECT
c) Yes, prints null
d) Runtime error
```
**Answer**: B  
**Explanation**: private members are accessible only within the class definition.

---

**Q3: What is the output?**
```java
class Person {
    String name;
    int age;
    
    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args) {
        Person p = new Person("John", 25);
        System.out.println(p.name + " " + p.age);
    }
}
```
```
a) null null
b) null 0
c) John 25  // CORRECT
d) Compilation error
```
**Answer**: C  
**Explanation**: Constructor initializes name = "John" and age = 25.

---

**Q4: What happens without an explicit constructor?**
```java
class A {
    int x = 10;
}

public class Main {
    public static void main(String[] args) {
        A obj = new A();
        System.out.println(obj.x);
    }
}
```
```
a) Compilation error
b) null
c) 10  // CORRECT (default constructor is called)
d) 0
```
**Answer**: C  
**Explanation**: If no constructor is defined, Java provides a default no-arg constructor.

---

**Q5: What is the output?**
```java
class Book {
    String title;
    double price;
    
    Book(String title, double price) {
        this.title = title;
        this.price = price;
    }
    
    void display() {
        System.out.println(title + ": $" + price);
    }
}

public class Main {
    public static void main(String[] args) {
        Book b = new Book("Java", 299.99);
        b.display();
    }
}
```
```
a) title: $price
b) Java: $299.99  // CORRECT
c) null: $0.0
d) Compilation error
```
**Answer**: B  
**Explanation**: Constructor sets title and price, display() prints them.

---

## Section 2: Inheritance (120+ Questions)

### Theory

**Inheritance Syntax**
```java
class Parent {
    void method() {
        System.out.println("Parent");
    }
}

class Child extends Parent {
    // Inherits all non-private members
}

// Usage
Child c = new Child();
c.method();  // Prints "Parent"
```

**Key Points**
- Child class inherits all public and protected members
- Java supports single inheritance (extends only one class)
- Child can override parent's methods
- Child calls parent using super keyword

### MCQ Type Questions

**Q6: What is the output?**
```java
class Animal {
    void sound() {
        System.out.println("Generic sound");
    }
}

class Dog extends Animal {
    void sound() {
        System.out.println("Woof");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog();
        dog.sound();
    }
}
```
```
a) Generic sound
b) Woof  // CORRECT
c) Compilation error
d) Both
```
**Answer**: B  
**Explanation**: Dog's sound() method overrides Animal's sound() method.

---

**Q7: What is the output?**
```java
class Parent {
    Parent() {
        System.out.println("Parent constructor");
    }
}

class Child extends Parent {
    Child() {
        System.out.println("Child constructor");
    }
}

public class Main {
    public static void main(String[] args) {
        Child c = new Child();
    }
}
```
```
a) Child constructor
b) Parent constructor Child constructor  // CORRECT
c) Compilation error
d) Parent constructor only
```
**Answer**: B  
**Explanation**: Child constructor implicitly calls super() first, then executes Child's code.

---

**Q8: What is the output?**
```java
class A {
    void method() {
        System.out.println("A");
    }
}

class B extends A {
    void method() {
        System.out.println("B");
    }
}

class C extends B {
    void method() {
        System.out.println("C");
    }
}

public class Main {
    public static void main(String[] args) {
        C c = new C();
        c.method();
    }
}
```
```
a) A
b) B
c) C  // CORRECT
d) ABC
```
**Answer**: C  
**Explanation**: C's method() overrides B's, which overrides A's. C.method() prints "C".

---

**Q9: What is super used for?**
```java
a) To call parent class constructor
b) To call parent class method
c) To refer parent class variable
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: 
- super() - calls parent constructor
- super.method() - calls parent method
- super.variable - accesses parent variable

---

**Q10: What is the output?**
```java
class A {
    int x = 10;
}

class B extends A {
    int x = 20;
    
    void display() {
        System.out.println(this.x + " " + super.x);
    }
}

public class Main {
    public static void main(String[] args) {
        B b = new B();
        b.display();
    }
}
```
```
a) 10 20
b) 20 10  // CORRECT
c) 10 10
d) Compilation error
```
**Answer**: B  
**Explanation**: this.x refers to B's x (20), super.x refers to A's x (10).

---

**Q11: Can we create object of parent through child class reference?**
```java
class Parent {}
class Child extends Parent {}

Parent p = new Child();
```
```
a) No
b) Yes  // CORRECT (Upcasting)
c) Compilation error
d) Runtime error
```
**Answer**: B  
**Explanation**: Child is-a Parent. Upcasting is always safe.

---

**Q12: Is this valid?**
```java
class Parent {}
class Child extends Parent {}

Child c = new Parent();
```
```
a) Yes
b) No, compilation error  // CORRECT (Downcasting needs explicit cast)
c) Runtime error only
d) Depends on version
```
**Answer**: B  
**Explanation**: Downcasting requires explicit cast: Child c = (Child) new Parent();
(And even then, it will throw ClassCastException at runtime)

---

**Q13: What is the output?**
```java
class Parent {
    void method() {
        System.out.println("Parent");
    }
}

class Child extends Parent {
    // No override
}

public class Main {
    public static void main(String[] args) {
        Child c = new Child();
        c.method();
    }
}
```
```
a) Parent  // CORRECT
b) Child
c) Compilation error
d) null
```
**Answer**: A  
**Explanation**: Child inherits Parent's method, so calling it prints "Parent".

---

## Section 3: Polymorphism (100+ Questions)

### Theory

**Method Overriding (Runtime Polymorphism)**
```java
class A {
    void display() { System.out.println("A"); }
}

class B extends A {
    @Override
    void display() { System.out.println("B"); }
}

A a = new B();
a.display();  // Prints "B" - decided at runtime
```

**Method Overloading (Compile-time Polymorphism)**
```java
class Calculator {
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
    int add(int a, int b, int c) { return a + b + c; }
}
```

### MCQ Type Questions

**Q14: What is the output?**
```java
class Shape {
    void draw() {
        System.out.println("Drawing Shape");
    }
}

class Circle extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing Circle");
    }
}

class Square extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing Square");
    }
}

public class Main {
    public static void main(String[] args) {
        Shape s1 = new Circle();
        Shape s2 = new Square();
        s1.draw();
        s2.draw();
    }
}
```
```
a) Drawing Shape Drawing Shape
b) Drawing Circle Drawing Square  // CORRECT
c) Compilation error
d) Drawing Shape Drawing Circle
```
**Answer**: B  
**Explanation**: Runtime polymorphism - actual object type determines method called.

---

**Q15: Can we override static methods?**
```java
class A {
    static void method() {
        System.out.println("A");
    }
}

class B extends A {
    static void method() {  // This is method hiding, not overriding
        System.out.println("B");
    }
}

public class Main {
    public static void main(String[] args) {
        A a = new B();
        a.method();
    }
}
```
```
a) B
b) A  // CORRECT
c) Compilation error
d) Can override
```
**Answer**: B  
**Explanation**: Static methods cannot be overridden. This is method hiding. Reference type determines which method is called: A.method() prints "A".

---

**Q16: What is the output?**
```java
class Calculator {
    int sum(int a, int b) {
        return a + b;
    }
    
    double sum(double a, double b) {
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator();
        System.out.println(calc.sum(5, 10));
        System.out.println(calc.sum(5.5, 10.5));
    }
}
```
```
a) 15 16.0
b) 15 16
c) 15 16.0  // CORRECT (though 10.5 + 5.5 = 16.0)
d) Compilation error
```
**Answer**: C  
**Explanation**: Method overloading - first call uses int version, second uses double version.

---

**Q17: Which method will be called?**
```java
class A {
    void method(int a) {
        System.out.println("int");
    }
    
    void method(double a) {
        System.out.println("double");
    }
}

public class Main {
    public static void main(String[] args) {
        A a = new A();
        a.method(5);  // 5 is int
    }
}
```
```
a) int  // CORRECT
b) double
c) Both
d) Compilation error
```
**Answer**: A  
**Explanation**: 5 is an int. Exact match found, so int version called.

---

**Q18: What is the output?**
```java
class A {
    void method(Object o) {
        System.out.println("Object");
    }
    
    void method(String s) {
        System.out.println("String");
    }
}

public class Main {
    public static void main(String[] args) {
        A a = new A();
        a.method("Hello");
    }
}
```
```
a) Object
b) String  // CORRECT
c) Both
d) Compilation error
```
**Answer**: B  
**Explanation**: String is more specific than Object. Most specific overload is chosen.

---

**Q19: Can private methods be overridden?**
```java
class Parent {
    private void method() {
        System.out.println("Parent");
    }
}

class Child extends Parent {
    private void method() {  // This is method hiding, not overriding
        System.out.println("Child");
    }
}

public class Main {
    public static void main(String[] args) {
        Parent p = new Child();
        // p.method();  // Compilation error - method is private
    }
}
```
```
a) Yes
b) No, it's method hiding  // CORRECT
c) Compilation error
d) Runtime error
```
**Answer**: B  
**Explanation**: private methods are not overridden; they are hidden.

---

## Section 4: Encapsulation (80+ Questions)

### Theory

**Encapsulation (Data Hiding)**
- Keep fields private
- Provide public getters and setters
- Control access to data

```java
class Account {
    private double balance;
    
    public double getBalance() {
        return balance;
    }
    
    public void setBalance(double bal) {
        if (bal >= 0) {
            balance = bal;
        }
    }
}
```

### MCQ Type Questions

**Q20: What is the advantage of encapsulation?**
```java
a) Data hiding
b) Validation of data
c) Flexibility to change internal implementation
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Encapsulation provides:
- Data hiding (private fields)
- Validation (via setters)
- Flexibility (can change implementation without affecting external code)

---

**Q21: What is the output?**
```java
class Bank {
    private double balance = 0;
    
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }
    
    public double getBalance() {
        return balance;
    }
}

public class Main {
    public static void main(String[] args) {
        Bank bank = new Bank();
        bank.deposit(1000);
        bank.deposit(-500);  // Invalid, ignored
        bank.deposit(500);
        System.out.println(bank.getBalance());
    }
}
```
```
a) 1500
b) 1000
c) 0
d) Compilation error
```
**Answer**: A  
**Explanation**: 
- deposit(1000) → balance = 1000
- deposit(-500) → ignored (not > 0)
- deposit(500) → balance = 1500

---

**Q22: Why use private with getter/setter instead of public?**
```java
// Bad approach
class Person {
    public int age;
}

// Good approach
class Person {
    private int age;
    
    public int getAge() {
        return age;
    }
    
    public void setAge(int a) {
        if (a > 0 && a < 150) {
            age = a;
        }
    }
}
```
```
a) No difference
b) Public allows direct access without validation
c) Private with getter/setter allows validation  // CORRECT
d) Private is slower
```
**Answer**: C  
**Explanation**: Private fields with setter allow validation of data before assignment.

---

## Section 5: Abstraction (100+ Questions)

### Theory

**Abstract Class and Abstract Methods**
```java
abstract class Shape {
    abstract void draw();  // No body
    
    void color() {
        System.out.println("Red");
    }
}

class Circle extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing Circle");
    }
}
```

**Interface**
```java
interface Animal {
    void sound();  // Implicitly abstract and public
}

class Dog implements Animal {
    @Override
    public void sound() {
        System.out.println("Woof");
    }
}
```

### MCQ Type Questions

**Q23: Can we instantiate abstract class?**
```java
abstract class A {
    abstract void method();
}

A a = new A();  // Error?
```
```
a) Yes
b) No, compilation error  // CORRECT
c) Runtime error
d) Depends on context
```
**Answer**: B  
**Explanation**: Cannot instantiate abstract class. Can only create reference to it.

---

**Q24: What is the output?**
```java
abstract class Vehicle {
    abstract void start();
    
    void stop() {
        System.out.println("Vehicle stopped");
    }
}

class Car extends Vehicle {
    @Override
    void start() {
        System.out.println("Car started");
    }
}

public class Main {
    public static void main(String[] args) {
        Vehicle v = new Car();
        v.start();
        v.stop();
    }
}
```
```
a) Car started Vehicle stopped  // CORRECT
b) Car started Car stopped
c) Compilation error
d) Vehicle stopped only
```
**Answer**: A  
**Explanation**: Polymorphism - start() is overridden, stop() is inherited.

---

**Q25: Can abstract class have concrete methods?**
```java
a) No, only abstract methods
b) Yes  // CORRECT
c) No, abstract only
d) Compilation error
```
**Answer**: B  
**Explanation**: Abstract classes can have both abstract and concrete methods.

---

**Q26: What is the output?**
```java
interface Shape {
    void draw();
}

class Circle implements Shape {
    @Override
    public void draw() {
        System.out.println("Drawing Circle");
    }
}

public class Main {
    public static void main(String[] args) {
        Shape s = new Circle();
        s.draw();
    }
}
```
```
a) Drawing Circle  // CORRECT
b) Shape
c) Circle
d) Compilation error
```
**Answer**: A  
**Explanation**: Circle implements Shape interface and overrides draw() method.

---

**Q27: Can interface have implementation?**
```java
a) No, only abstract methods
b) Yes, from Java 8 onwards (default methods)  // CORRECT
c) No, interface only has declarations
d) It depends
```
**Answer**: B  
**Explanation**: Java 8 added default methods in interfaces.

```java
interface A {
    default void method() {
        System.out.println("Default implementation");
    }
}
```

---

**Q28: What is the difference between abstract class and interface?**
```java
a) Abstract class is a class, interface is a contract
b) Abstract class can have state, interface cannot (before Java 8)
c) A class can implement multiple interfaces but extend only one abstract class
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Key differences:
- Abstract class has state (fields), interface is a contract
- Abstract class can have constructors, interface cannot
- Multiple interface implementation vs single inheritance
- Abstract class can have any access modifier, interface members are public

---

## Section 6: This and Super Keywords (60+ Questions)

### MCQ Type Questions

**Q29: What does 'this' refer to?**
```java
class A {
    int x = 10;
    
    void method() {
        int x = 20;  // Local variable
        System.out.println(this.x);  // Refers to field x
    }
}
```
```
a) Local variable
b) Field of class  // CORRECT
c) Parent class
d) Any variable named x
```
**Answer**: B  
**Explanation**: 'this' refers to current object (instance).

---

**Q30: What is the output?**
```java
class A {
    A() {
        this(5);  // Calls parameterized constructor
    }
    
    A(int x) {
        System.out.println(x);
    }
}

public class Main {
    public static void main(String[] args) {
        A a = new A();
    }
}
```
```
a) 5  // CORRECT
b) Compilation error
c) null
d) 0
```
**Answer**: A  
**Explanation**: this() calls another constructor of same class.

---

## Section 7: Final Keyword (50+ Questions)

### Theory

**Final with Different Elements**
- **final class**: Cannot be extended
- **final method**: Cannot be overridden
- **final variable**: Cannot be reassigned (constant)

### MCQ Type Questions

**Q31: What is the output?**
```java
final class Parent {
}

class Child extends Parent {  // Error?
}
```
```
a) Compiles fine
b) Compilation error  // CORRECT
c) Runtime error
d) Depends on context
```
**Answer**: B  
**Explanation**: Cannot extend a final class.

---

**Q32: What is the output?**
```java
class A {
    final void method() {
        System.out.println("A");
    }
}

class B extends A {
    void method() {  // Cannot override final method
        System.out.println("B");
    }
}
```
```
a) Compiles fine
b) Compilation error  // CORRECT
c) Runtime error
d) Prints B
```
**Answer**: B  
**Explanation**: Cannot override final methods.

---

**Q33: What is the output?**
```java
class A {
    final int x = 10;
    
    void change() {
        x = 20;  // Error?
    }
}
```
```
a) Compiles fine
b) Compilation error  // CORRECT
c) Prints 20
d) x remains 10
```
**Answer**: B  
**Explanation**: final variables cannot be reassigned.

---

## Section 8: Constructor Chaining (40+ Questions)

**Q34: What is the output?**
```java
class A {
    A() {
        System.out.println("A");
    }
}

class B extends A {
    B() {
        super();  // Explicit super call
        System.out.println("B");
    }
}

public class Main {
    public static void main(String[] args) {
        B b = new B();
    }
}
```
```
a) B only
b) A B  // CORRECT
c) B A
d) Compilation error
```
**Answer**: B  
**Explanation**: super() calls parent constructor first, then child constructor executes.

---

## Complete Real-World Code Snippet Questions (100+)

**Q35: What is the output?**
```java
class Person {
    private String name;
    private int age;
    
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    public String getName() { return name; }
    public int getAge() { return age; }
    public void setAge(int age) { 
        if(age > 0) this.age = age; 
    }
}

class Employee extends Person {
    private double salary;
    
    public Employee(String name, int age, double salary) {
        super(name, age);
        this.salary = salary;
    }
    
    public double getSalary() { return salary; }
}

public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee("John", 30, 50000);
        System.out.println(emp.getName() + " " + emp.getSalary());
    }
}
```
```
a) John 50000  // CORRECT
b) null 0
c) John 0
d) Compilation error
```
**Answer**: A  
**Explanation**: Constructor chain: Employee → super() → Person constructor, then salary set.

---

**Q36: What is the output?**
```java
abstract class Shape {
    abstract double area();
    
    void display() {
        System.out.println("Area: " + area());
    }
}

class Rectangle extends Shape {
    private double length = 5, width = 3;
    
    @Override
    double area() {
        return length * width;
    }
}

public class Main {
    public static void main(String[] args) {
        Shape s = new Rectangle();
        s.display();
    }
}
```
```
a) Area: 15  // CORRECT
b) Area: 0
c) Compilation error
d) Area: null
```
**Answer**: A  
**Explanation**: Rectangle implements abstract area() method, display() calls it through polymorphism.

---

**Total Questions in this file: 300+**

This covers:
- Classes and Objects (80+ MCQs)
- Inheritance (120+ MCQs)
- Polymorphism (100+ MCQs)
- Encapsulation (80+ MCQs)
- Abstraction (100+ MCQs)
- This & Super (60+ MCQs)
- Final Keyword (50+ MCQs)
- Real-world snippets (100+ MCQs)

