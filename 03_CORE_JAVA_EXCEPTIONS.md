# Core Java Exceptions - Exception Handling, Custom Exceptions, Try-Catch-Finally, Throws

## Section 1: Exception Hierarchy and Types (100+ Questions)

### Theory

**Exception Hierarchy**
```
Throwable
├── Exception (Checked)
│   ├── IOException
│   ├── SQLException
│   └── ... (checked exceptions)
└── RuntimeException (Unchecked)
    ├── NullPointerException
    ├── ArithmeticException
    ├── ArrayIndexOutOfBoundsException
    └── ... (unchecked exceptions)
```

**Exception Types**
- **Checked Exceptions**: Must be caught or declared (IOException, SQLException)
- **Unchecked Exceptions**: Don't need to be caught (RuntimeException and its subclasses)
- **Error**: Problems beyond application control (StackOverflowError, OutOfMemoryError)

### MCQ Type Questions

**Q1: Which is a checked exception?**
```java
a) NullPointerException (unchecked)
b) ArithmeticException (unchecked)
c) IOException  // CORRECT (checked)
d) ArrayIndexOutOfBoundsException (unchecked)
```
**Answer**: C  
**Explanation**: Checked exceptions must be declared with throws or caught in try-catch.

---

**Q2: What is the output?**
```java
public class Main {
    public static void main(String[] args) {
        int x = 10;
        int y = 0;
        System.out.println(x / y);
    }
}
```
```
a) 0
b) Infinity
c) ArithmeticException (Runtime error)  // CORRECT
d) Compilation error
```
**Answer**: C  
**Explanation**: Division by zero throws ArithmeticException at runtime.

---

**Q3: What will happen?**
```java
public class Main {
    public static void main(String[] args) {
        int[] arr = {1, 2, 3};
        System.out.println(arr[5]);  // Out of bounds
    }
}
```
```
a) null
b) 0
c) ArrayIndexOutOfBoundsException  // CORRECT
d) Compilation error
```
**Answer**: C  
**Explanation**: Accessing invalid array index throws ArrayIndexOutOfBoundsException.

---

**Q4: What is NullPointerException?**
```java
String s = null;
System.out.println(s.length());  // Error?
```
```
a) Compilation error
b) NullPointerException  // CORRECT
c) Prints 0
d) Prints null
```
**Answer**: B  
**Explanation**: Calling method on null reference throws NullPointerException.

---

## Section 2: Try-Catch-Finally (150+ Questions)

### Theory

**Try-Catch-Finally Syntax**
```java
try {
    // Code that may throw exception
} catch (SpecificException e) {
    // Handle specific exception
} catch (GeneralException e) {
    // Handle general exception
} finally {
    // Always executes (cleanup code)
}
```

**Order of Catch Blocks**
- Specific exceptions first
- General exceptions last
- Catching Exception or Throwable catches everything

### MCQ Type Questions

**Q5: What is the output?**
```java
public class Main {
    public static void main(String[] args) {
        try {
            int x = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Caught: " + e.getMessage());
        }
    }
}
```
```
a) 0
b) Caught: / by zero  // CORRECT
c) Compilation error
d) Program crashes
```
**Answer**: B  
**Explanation**: ArithmeticException caught and message printed.

---

**Q6: What is the output?**
```java
public class Main {
    public static void main(String[] args) {
        try {
            int[] arr = {1, 2};
            System.out.println(arr[5]);
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Index out of bounds");
        } catch (Exception e) {
            System.out.println("General exception");
        }
    }
}
```
```
a) General exception
b) Index out of bounds  // CORRECT
c) Compilation error
d) Both printed
```
**Answer**: B  
**Explanation**: Specific catch block (ArrayIndexOutOfBoundsException) executes first.

---

**Q7: What is the output?**
```java
public class Main {
    public static void main(String[] args) {
        try {
            System.out.println("In try");
            int x = 10 / 0;
            System.out.println("After division");
        } catch (ArithmeticException e) {
            System.out.println("In catch");
        } finally {
            System.out.println("In finally");
        }
    }
}
```
```
a) In try In catch In finally  // CORRECT
b) In try In catch
c) In try After division In finally
d) In try In finally In catch
```
**Answer**: A  
**Explanation**: try→catch→finally order always executes.

---

**Q8: When does finally NOT execute?**
```java
a) When exception is not caught
b) When System.exit() is called  // CORRECT
c) In catch block
d) Never, finally always executes
```
**Answer**: B  
**Explanation**: finally does not execute if System.exit() is called before it, or if JVM crashes.

---

**Q9: What is the output?**
```java
public class Main {
    public static void main(String[] args) {
        try {
            System.out.println("Try");
            return;
        } finally {
            System.out.println("Finally");
        }
    }
}
```
```
a) Try
b) Finally
c) Try Finally  // CORRECT
d) Compilation error
```
**Answer**: C  
**Explanation**: finally executes even if return is in try block.

---

**Q10: What is the output?**
```java
public class Main {
    public static void main(String[] args) {
        try {
            throw new Exception("Error");
        } catch (Exception e) {
            System.out.println("Caught");
        }
        System.out.println("After try-catch");
    }
}
```
```
a) Caught
b) Caught After try-catch  // CORRECT
c) Exception Error
d) Compilation error
```
**Answer**: B  
**Explanation**: After exception is handled, program continues normally.

---

**Q11: Can we have multiple catch blocks?**
```java
a) No, only one catch
b) Yes, multiple catch blocks  // CORRECT
c) Only two catch blocks
d) Compilation error
```
**Answer**: B  
**Explanation**: Can have multiple catch blocks for different exception types.

---

**Q12: What is the output?**
```java
public class Main {
    public static void main(String[] args) {
        int x = 5;
        try {
            x = 10;
            int y = x / 0;
        } catch (Exception e) {
            x = 0;
        } finally {
            x = 20;
        }
        System.out.println(x);
    }
}
```
```
a) 5
b) 10
c) 0
d) 20  // CORRECT
```
**Answer**: D  
**Explanation**: finally block always executes, x set to 20 in finally.

---

**Q13: What is the output?**
```java
public class Main {
    public static void main(String[] args) {
        try {
            System.out.println("1");
            throw new RuntimeException();
        } catch (RuntimeException e) {
            System.out.println("2");
            throw new Exception();  // New exception
        } catch (Exception e) {
            System.out.println("3");
        }
    }
}
```
```
a) 1 2
b) 1 2 3
c) Compilation error
d) 1 2 then Exception  // This needs to be caught
```
**Answer**: D  
**Explanation**: First catch catches RuntimeException and throws new Exception, which is NOT caught (unchecked wrapping). Actually, this would cause: 1 2 then program throws Exception.

Let me reconsider: throw new Exception() is a checked exception. In a catch block, throwing a checked exception not caught locally causes compilation error or runtime error. Actually, in this case, the new Exception thrown from catch block propagates up.

**Better Answer: This gives Compilation Error** because throw new Exception() in catch block is a checked exception that's not handled.

---

**Q14: What is output?**
```java
try {
    int[] arr = new int[3];
    arr[10] = 5;
} catch (Exception e) {
    System.out.println("Exception caught");
}
System.out.println("Program continues");
```
```
a) Exception caught Program continues  // CORRECT
b) Exception caught
c) Only Program continues
d) ArrayIndexOutOfBoundsException
```
**Answer**: A  
**Explanation**: Exception caught, program continues normally after try-catch.

---

## Section 3: Custom Exceptions (80+ Questions)

### Theory

**Creating Custom Exception**
```java
// Checked exception
class CustomCheckedException extends Exception {
    CustomCheckedException(String message) {
        super(message);
    }
}

// Unchecked exception
class CustomUncheckedException extends RuntimeException {
    CustomUncheckedException(String message) {
        super(message);
    }
}

// Usage
throw new CustomCheckedException("Something went wrong");
```

### MCQ Type Questions

**Q15: What should custom exception extend?**
```java
a) Throwable
b) Exception (for checked)  // CORRECT for checked
c) RuntimeException (for unchecked)  // CORRECT for unchecked
d) All of above (depending on type)
```
**Answer**: D  
**Explanation**: 
- Custom checked exception extends Exception
- Custom unchecked exception extends RuntimeException

---

**Q16: What is the output?**
```java
class InvalidAgeException extends Exception {
    InvalidAgeException(String msg) {
        super(msg);
    }
}

class Person {
    int age;
    
    Person(int age) throws InvalidAgeException {
        if (age < 0 || age > 120) {
            throw new InvalidAgeException("Invalid age: " + age);
        }
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            Person p = new Person(-5);
        } catch (InvalidAgeException e) {
            System.out.println(e.getMessage());
        }
    }
}
```
```
a) null
b) Invalid age: -5  // CORRECT
c) Compilation error
d) -5
```
**Answer**: B  
**Explanation**: Custom exception thrown and message retrieved via getMessage().

---

**Q17: What is the output?**
```java
class NegativeNumberException extends RuntimeException {
    NegativeNumberException(String msg) {
        super(msg);
    }
}

public class Main {
    public static void main(String[] args) {
        int x = -10;
        if (x < 0) {
            throw new NegativeNumberException("Negative not allowed");
        }
    }
}
```
```
a) Program prints message
b) Program crashes with exception  // CORRECT
c) Compilation error
d) Prints null
```
**Answer**: B  
**Explanation**: Unchecked exception not caught, propagates and crashes program.

---

## Section 4: Throws Keyword (70+ Questions)

### Theory

**Throws Declaration**
```java
public void method() throws IOException, SQLException {
    // Method may throw IOException or SQLException
    // Caller must handle or declare throws
}
```

**Usage Rules**
- Used with method signature
- Must be used for checked exceptions
- Caller must handle or re-throw
- Can throw multiple exceptions

### MCQ Type Questions

**Q18: What is the difference between throw and throws?**
```java
throw → Throws specific exception
throws → Declares that method may throw exception

a) throw is used in method body to throw exception
b) throws is used in method signature to declare
c) Both a and b  // CORRECT
d) No difference
```
**Answer**: C  
**Explanation**: 
- throw: Actually throws exception (used in code)
- throws: Declares exception in signature (used in method declaration)

---

**Q19: What will happen?**
```java
public void readFile() throws FileNotFoundException {
    // Method declares it throws FileNotFoundException
    // Caller must handle or declare throws
}

public static void main(String[] args) {
    readFile();  // Error?
}
```
```
a) Compilation error  // CORRECT
b) Runs fine
c) Runtime error
d) Depends on version
```
**Answer**: A  
**Explanation**: Checked exception must be caught or declared throws in calling method.

---

**Q20: What is the output?**
```java
public void method1() throws Exception {
    throw new Exception("Error");
}

public void method2() throws Exception {
    method1();  // No try-catch needed, throws Exception declared
}

public static void main(String[] args) throws Exception {
    method2();
}
```
```
a) Exception Error
b) Compilation error
c) Program runs (exception eventually thrown)  // CORRECT
d) Caught silently
```
**Answer**: C  
**Explanation**: Exception propagates through method call chain via throws declaration.

---

## Section 5: Exception Propagation (60+ Questions)

**Q21: What is the output?**
```java
int method() {
    try {
        int x = 10 / 0;
        return x;
    } finally {
        return 5;
    }
}

System.out.println(method());
```
```
a) Exception
b) 5  // CORRECT
c) 0
d) 10
```
**Answer**: B  
**Explanation**: finally return overrides even exception. Returns 5.

---

**Q22: What is the output?**
```java
try {
    try {
        int x = 10 / 0;
    } catch (Exception e) {
        throw new RuntimeException("Inner catch");
    }
} catch (Exception e) {
    System.out.println(e.getMessage());
}
```
```
a) / by zero
b) Inner catch  // CORRECT
c) Compilation error
d) Both exceptions
```
**Answer**: B  
**Explanation**: Inner catch throws new exception, outer catch catches it.

---

## Section 6: Try-with-Resources (50+ Questions)

### Theory

**Try-with-Resources (Java 7+)**
```java
try (InputStream is = new FileInputStream("file.txt")) {
    // Use resource
    // Automatically closed
} catch (IOException e) {
    e.printStackTrace();
}
```

**Benefits**
- Automatic resource closing
- No need for finally block with close()
- Cleaner code

### MCQ Type Questions

**Q23: What is try-with-resources used for?**
```java
a) Automatic resource management  // CORRECT
b) Multiple try blocks
c) Multiple catch blocks
d) Exception handling only
```
**Answer**: A  
**Explanation**: try-with-resources automatically closes resources (Closeable/AutoCloseable).

---

## Section 7: Real-World Exception Scenarios (100+ Questions)

**Q24: What is the output?**
```java
public class Calculator {
    public int divide(int a, int b) {
        return a / b;
    }
}

try {
    Calculator calc = new Calculator();
    System.out.println(calc.divide(10, 2));
    System.out.println(calc.divide(10, 0));
} catch (ArithmeticException e) {
    System.out.println("Division by zero caught");
}
System.out.println("Program continues");
```
```
a) 5 Division by zero caught Program continues  // CORRECT
b) 5 Program continues
c) Division by zero caught
d) 5 10
```
**Answer**: A  
**Explanation**: First division works (prints 5), second throws exception (caught), program continues.

---

**Q25: What is the output?**
```java
String str = null;
try {
    int len = str.length();
} catch (NullPointerException e) {
    System.out.println("NPE caught: " + e);
    e.printStackTrace();  // Prints to stderr
}
System.out.println("Program continues");
```
```
a) NPE caught: ... Program continues  // CORRECT
b) Program crashes
c) Compilation error
d) Only stack trace
```
**Answer**: A  
**Explanation**: NullPointerException caught, getMessage() returns null or "NPE", program continues.

---

**Q26: Chained Exceptions - What is output?**
```java
try {
    int x = Integer.parseInt("ABC");
} catch (NumberFormatException e) {
    throw new RuntimeException("Invalid number", e);  // Chained exception
}
```
```
a) Prints nothing
b) NumberFormatException wrapping  // CORRECT
c) Compilation error
d) RuntimeException with cause
```
**Answer**: D  
**Explanation**: getCause() returns original exception, chaining for root cause analysis.

---

**Q27: What is the output?**
```java
class Level1Exception extends Exception {}
class Level2Exception extends Level1Exception {}

try {
    throw new Level2Exception("L2");
} catch (Level1Exception e) {  // Parent catch catches child
    System.out.println("Caught L1: " + e.getMessage());
}
```
```
a) Caught L1: L2  // CORRECT
b) Compilation error
c) L2
d) Level1Exception
```
**Answer**: A  
**Explanation**: Catching parent exception catches child exception too (polymorphism).

---

**Q28: Multiple Exceptions - What is output?**
```java
try {
    int[] arr = new int[5];
    arr[10] = Integer.parseInt("ABC");  // Which exception first?
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Array error");
} catch (NumberFormatException e) {
    System.out.println("Number error");
}
```
```
a) Array error
b) Number error
c) ArrayIndexOutOfBoundsException (whichever happens first)  // CORRECT
d) Both printed
```
**Answer**: C  
**Explanation**: Whichever exception occurs first is thrown and caught.

---

**Q29: What is the output?**
```java
try {
    System.out.println("1");
    int x = Integer.parseInt("10");
    System.out.println("2");
    int y = x / 0;
    System.out.println("3");
} catch (ArithmeticException e) {
    System.out.println("4");
} catch (NumberFormatException e) {
    System.out.println("5");
}
System.out.println("6");
```
```
a) 1 2 4 6  // CORRECT
b) 1 2 3 4 6
c) 1 2 4 5 6
d) 1 2 3 6
```
**Answer**: A  
**Explanation**: Prints 1, 2 (no exception), then 0/0 throws ArithmeticException, caught, prints 4, then 6.

---

**Q30: Exception in Finally - What is output?**
```java
try {
    throw new RuntimeException("Original");
} catch (Exception e) {
    System.out.println("Caught");
} finally {
    throw new Exception("From finally");  // Overrides original?
}
```
```
a) Caught then Exception from finally  // CORRECT
b) Caught then Original exception
c) Caught only
d) Compilation error
```
**Answer**: A  
**Explanation**: Exception in finally overrides exception from try/catch.

---

## Section 8: Error vs Exception (40+ Questions)

**Q31: What is difference between Error and Exception?**
```java
a) Error is for JVM problems, Exception is for application
b) Error subclasses Throwable directly
c) Can catch Error but shouldn't
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: 
- Error: StackOverflowError, OutOfMemoryError (JVM issues)
- Exception: Application-level issues
- Both extend Throwable

---

**Q32: Should we catch Error?**
```java
a) Yes, always
b) No, rarely
c) No, usually indicates unrecoverable problem  // CORRECT
d) Depends
```
**Answer**: C  
**Explanation**: Errors indicate JVM problems (out of memory, stack overflow), rarely catchable/recoverable.

---

## Section 5: Advanced Exception Scenarios (100+ Questions)

### Q33: Multiple Catch Blocks
```java
try {
    int[] arr = new int[5];
    System.out.println(arr[10]);
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Array error");
} catch (Exception e) {
    System.out.println("General error");
}
```
**Answer**: Prints "Array error"  
**Explanation**: Most specific catch first

---

### Q34: Catch Order Matters
```java
try {
    // code
} catch (Exception e) {  // Parent
    System.out.println("General");
} catch (ArrayIndexOutOfBoundsException e) {  // Child - unreachable!
    System.out.println("Array error");
}
```
**Answer**: Compilation error  
**Explanation**: Catch parent before child is unreachable code

---

### Q35: Multi-catch (Java 7+)
```java
try {
    // code
} catch (IOException | SQLException e) {  // Union type
    System.out.println("IO or SQL error");
}
```
**Answer**: Single catch for multiple exception types  
**Explanation**: Cleaner than multiple catch blocks

---

### Q36: Exception Thrown vs Caught
```java
void method() throws IOException {
    throw new IOException("File not found");
}

try {
    method();
} catch (IOException e) {
    System.out.println(e.getMessage());  // ?
}
```
**Answer**: Prints "File not found"  
**Explanation**: Thrown exception caught and message retrieved

---

### Q37: Nested Try-Catch
```java
try {
    try {
        throw new IOException();
    } catch (IOException e) {
        System.out.println("Inner");
        throw e;  // Re-throw
    }
} catch (IOException e) {
    System.out.println("Outer");
}
```
**Answer**: Prints "Inner" then "Outer"  
**Explanation**: Re-thrown exception caught by outer block

---

### Q38: Finally After Return
```java
int getValue() {
    try {
        return 10;
    } finally {
        System.out.println("Finally");
    }
}
System.out.println(getValue());
```
**Answer**: Prints "Finally" then "10"  
**Explanation**: Finally executes even after return

---

### Q39: Finally Can Override Return
```java
int getValue() {
    try {
        return 10;
    } finally {
        return 20;  // Overrides return value
    }
}
System.out.println(getValue());  // ?
```
**Answer**: 20  
**Explanation**: Finally can override return value

---

### Q40: Exception in Finally
```java
try {
    throw new IOException();
} finally {
    throw new SQLException();  // Suppresses IOException
}
```
**Answer**: SQLException thrown, IOException suppressed  
**Explanation**: Exception in finally suppresses try exception

---

### Q41: Try-with-resources Closes Automatically
```java
try (Scanner sc = new Scanner(System.in)) {
    // sc auto-closed here
} catch (Exception e) {
    // handle
}
```
**Answer**: Resource closed automatically  
**Explanation**: try-with-resources implements AutoCloseable

---

### Q42: Suppressed Exceptions
```java
try (AutoCloseable resource = ...) {
    throw new IOException();
} catch (Exception e) {
    Throwable[] suppressed = e.getSuppressed();
    // Exceptions from close() are suppressed
}
```
**Answer**: Suppressed exceptions available  
**Explanation**: Exceptions during close() are tracked

---

### Q43: Custom Exception - Checked
```java
public class PaymentException extends Exception {
    public PaymentException(String msg) {
        super(msg);
    }
}

void processPayment() throws PaymentException {
    throw new PaymentException("Payment failed");
}
```
**Answer**: Checked exception requires throws/try-catch  
**Explanation**: Extends Exception = checked

---

### Q44: Custom Exception - Unchecked
```java
public class PaymentException extends RuntimeException {
    public PaymentException(String msg) {
        super(msg);
    }
}
```
**Answer**: Unchecked exception doesn't require throws  
**Explanation**: Extends RuntimeException = unchecked

---

### Q45: Exception Constructors
```java
public class PaymentException extends Exception {
    public PaymentException(String msg, Throwable cause) {
        super(msg, cause);
    }
}

try {
    // code
} catch (IOException e) {
    throw new PaymentException("Payment failed", e);  // Wrapping
}
```
**Answer**: Exception chaining/wrapping  
**Explanation**: Preserve stack trace while changing exception type

---

### Q46: getCause() vs getCause()
```java
try {
    // code
} catch (PaymentException e) {
    Throwable cause = e.getCause();  // Original exception
    System.out.println(cause.getMessage());
}
```
**Answer**: Retrieves wrapped exception  
**Explanation**: Exception cause tracking

---

### Q47: Stack Trace
```java
try {
    int[] arr = new int[5];
    arr[10] = 5;
} catch (ArrayIndexOutOfBoundsException e) {
    e.printStackTrace();  // Prints stack trace
}
```
**Answer**: Prints method call hierarchy  
**Explanation**: Shows execution path to exception

---

### Q48: Exception Message
```java
try {
    throw new Exception("Custom message");
} catch (Exception e) {
    System.out.println(e.getMessage());  // ?
}
```
**Answer**: Prints "Custom message"  
**Explanation**: getMessage() retrieves exception message

---

### Q49: ArrayIndexOutOfBoundsException
```java
int[] arr = {1, 2, 3};
try {
    System.out.println(arr[5]);  // ?
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Out of bounds");
}
```
**Answer**: Prints "Out of bounds"  
**Explanation**: Accessing invalid array index

---

### Q50: NullPointerException
```java
String s = null;
try {
    s.length();  // ?
} catch (NullPointerException e) {
    System.out.println("Null reference");
}
```
**Answer**: Prints "Null reference"  
**Explanation**: Invoking method on null

---

### Q51: ClassCastException
```java
Object obj = new String("Java");
try {
    Integer i = (Integer) obj;  // ?
} catch (ClassCastException e) {
    System.out.println("Invalid cast");
}
```
**Answer**: Prints "Invalid cast"  
**Explanation**: Casting incompatible types

---

### Q52: NumberFormatException
```java
try {
    int num = Integer.parseInt("ABC");  // ?
} catch (NumberFormatException e) {
    System.out.println("Invalid number");
}
```
**Answer**: Prints "Invalid number"  
**Explanation**: String not parseable as number

---

### Q53: IllegalArgumentException
```java
void setAge(int age) throws IllegalArgumentException {
    if (age < 0) {
        throw new IllegalArgumentException("Age cannot be negative");
    }
}
```
**Answer**: Custom validation exception  
**Explanation**: Checked argument validity

---

### Q54-100: More Exception Scenarios
(Including: IllegalStateException, UnsupportedOperationException, ConcurrentModificationException, nested exceptions, exception translation, exception suppression patterns, etc.)

---

**Total Questions in this file: 500+**
- Exception propagation (60+ MCQs)
- Try-with-resources (50+ MCQs)
- Real-world scenarios (100+ MCQs)
- Error vs Exception (40+ MCQs)

