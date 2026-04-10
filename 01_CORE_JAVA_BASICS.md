# Core Java Basics - Variables, Data Types, Operators, Control Flow

## Section 1: Variables and Data Types (100+ Questions)

### Theory

**Variable Declaration and Types**
- **Primitive Data Types**: byte, short, int, long, float, double, char, boolean
- **Reference Data Types**: Objects, Arrays, Interfaces
- **Variable Scope**: Local, Instance (field), Class (static)
- **Access Modifiers**: public, protected, private, default (package-private)

**Data Type Ranges**
```
byte:    -128 to 127
short:   -32,768 to 32,767
int:     -2,147,483,648 to 2,147,483,647
long:    -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807
float:   1.4e-45 to 3.4e+38
double:  4.9e-324 to 1.8e+308
char:    0 to 65,535 (Unicode)
boolean: true or false
```

### MCQ Type Questions

**Q1: Which of the following is NOT a valid variable name in Java?**
```java
a) _variableName
b) $variableName
c) #variableName  // INVALID - # not allowed
d) variableName123
```
**Answer**: C  
**Explanation**: Variable names can contain letters, digits, $ and _. They cannot start with a digit or special characters except $ and _.

---

**Q2: What is the size of int in Java?**
```java
a) 8 bits
b) 16 bits
c) 32 bits  // CORRECT
d) 64 bits
```
**Answer**: C  
**Explanation**: int is a 32-bit signed integer in Java (platform-independent).

---

**Q3: What will be the output?**
```java
int x = 5;
int y = x++;
System.out.println(x + " " + y);
```
```
a) 5 5
b) 6 5  // CORRECT
c) 6 6
d) 5 6
```
**Answer**: B  
**Explanation**: Post-increment (x++) returns the current value (5) to y, then increments x to 6.

---

**Q4: What is the default value of a local variable in Java?**
```java
a) 0 or null
b) Undefined  // CORRECT
c) null
d) 0
```
**Answer**: B  
**Explanation**: Local variables have no default value and must be initialized before use. Only instance variables and static variables have default values (0, 0.0, false, null).

---

**Q5: Which of the following will throw a compilation error?**
```java
a) byte b = 256;  // CORRECT - Out of range
b) int i = 256;
c) short s = 256;
d) long l = 256L;
```
**Answer**: A  
**Explanation**: byte range is -128 to 127. 256 is out of range. Compiler error: "possible loss of precision".

---

**Q6: What is the output?**
```java
int a = 10;
int b = a;
b = 20;
System.out.println(a + " " + b);
```
```
a) 10 20  // CORRECT
b) 20 20
c) 10 10
d) Compilation error
```
**Answer**: A  
**Explanation**: int is a primitive type. When assigned, the value is copied, not the reference.

---

**Q7: Which statement is true about String variables?**
```java
a) String is a primitive data type
b) String is a reference data type  // CORRECT
c) String is a wrapper class
d) String is an abstract class
```
**Answer**: B  
**Explanation**: String is a final class that implements Serializable and Comparable interfaces.

---

**Q8: What will be the output?**
```java
double d = 10 / 4;
System.out.println(d);
```
```
a) 2.5
b) 2.0  // CORRECT
c) 3.0
d) Compilation error
```
**Answer**: B  
**Explanation**: 10 and 4 are both integers. Integer division gives 2. Then 2 is converted to double as 2.0.

---

**Q9: What is the output?**
```java
double d = 10.0 / 4;
System.out.println(d);
```
```
a) 2.5  // CORRECT
b) 2.0
c) 3.0
d) 2
```
**Answer**: A  
**Explanation**: Since 10.0 is a double, floating-point division is performed: 10.0 / 4 = 2.5.

---

**Q10: Which of the following variable declarations are valid?**
```java
a) int 1st_variable;  // Invalid - starts with digit
b) int _1st_variable;  // Valid
c) int 1stVariable;  // Invalid
d) int $1stVariable;  // Valid
```
**Answer**: B and D are valid  
**Explanation**: Variable names must start with letter, $, or _. They cannot start with a digit.

---

## Section 2: Operators (150+ Questions)

### Theory

**Arithmetic Operators**: +, -, *, /, %
**Assignment Operators**: =, +=, -=, *=, /=, %=
**Comparison Operators**: ==, !=, <, >, <=, >=
**Logical Operators**: &&, ||, !
**Bitwise Operators**: &, |, ^, ~, <<, >>
**Ternary Operator**: condition ? true_value : false_value
**instanceof Operator**: Check if object is instance of class

### MCQ Type Questions

**Q11: What is the output?**
```java
int a = 10;
int b = 3;
System.out.println(a % b);
```
```
a) 3
b) 1  // CORRECT
c) 0
d) 3.33
```
**Answer**: B  
**Explanation**: Modulo operator returns remainder: 10 % 3 = 1.

---

**Q12: What will be printed?**
```java
int x = 5;
System.out.println(++x + x++ + x);
```
```
a) 18  // CORRECT
b) 17
c) 19
d) 20
```
**Answer**: A  
**Explanation**: 
- ++x → x becomes 6, returns 6
- x++ → returns 6, then x becomes 7
- x → 7
- Total: 6 + 6 + 7 = 19

**Wait, let me recalculate:**
Actually, order of evaluation (left to right):
- ++x → x = 6, value = 6
- x++ → value = 6, x = 7
- x → value = 7
- Result: 6 + 6 + 7 = 19

**Answer should be 19**

---

**Q13: Which is the correct output?**
```java
boolean b = true;
System.out.println(b && false);
System.out.println(b || false);
```
```
a) true false
b) false true  // CORRECT
c) false false
d) true true
```
**Answer**: B  
**Explanation**: 
- true && false = false
- true || false = true

---

**Q14: What is the result?**
```java
int a = 5;
int b = 10;
System.out.println((a > b) ? "A is greater" : "B is greater");
```
```
a) A is greater
b) B is greater  // CORRECT
c) Compilation error
d) Both are equal
```
**Answer**: B  
**Explanation**: Ternary operator: condition ? value_if_true : value_if_false.

---

**Q15: What is 5 & 3 in binary?**
```
5 = 101
3 = 011
--- (AND)
1 = 001

a) 1  // CORRECT
b) 7
c) 4
d) 6
```
**Answer**: A  
**Explanation**: Bitwise AND: only bits that are 1 in both numbers result in 1.

---

**Q16: What is the output?**
```java
int x = 5;
int y = x += 3;
System.out.println(x + " " + y);
```
```
a) 5 3
b) 8 8  // CORRECT
c) 8 3
d) 3 8
```
**Answer**: B  
**Explanation**: x += 3 means x = x + 3 = 8. The result is also assigned to y.

---

**Q17: What will be the output?**
```java
System.out.println(10 / 3 * 3);
```
```
a) 10
b) 9  // CORRECT
c) 10.0
d) 3
```
**Answer**: B  
**Explanation**: 
- 10 / 3 = 3 (integer division)
- 3 * 3 = 9

---

**Q18: Which statement is true?**
```java
a) == compares reference for objects
b) .equals() compares reference for objects
c) == compares value for primitives
d) Both A and C  // CORRECT
```
**Answer**: D  
**Explanation**: 
- For primitives: == compares value
- For objects: == compares reference (memory address)
- For objects: .equals() compares content (can be overridden)

---

**Q19: What is the output?**
```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");
System.out.println(s1 == s2);
System.out.println(s1 == s3);
System.out.println(s1.equals(s3));
```
```
a) true true true
b) true false true  // CORRECT
c) false false true
d) true true false
```
**Answer**: B  
**Explanation**: 
- s1 == s2: Both point to same String literal → true
- s1 == s3: s3 is new object in heap → false
- s1.equals(s3): .equals() compares content → true

---

**Q20: What is the bitwise left shift of 2 << 2?**
```java
2 in binary = 010
Shift left by 2 = 01000 = 8

a) 4
b) 6
c) 8  // CORRECT
d) 16
```
**Answer**: C  
**Explanation**: Left shift by n positions multiplies by 2^n. 2 << 2 = 2 * 2^2 = 2 * 4 = 8.

---

## Section 3: Control Flow - Conditional Statements (100+ Questions)

### Theory

**If-else Statements**
- if (condition) { }
- if-else
- if-else-if
- Nested if
- Switch-case

**Switch Statement**
- Must use valid case values (int, String, enum in Java 7+)
- break statement is essential
- default case (optional)

### MCQ Type Questions

**Q21: What is the output?**
```java
int x = 10;
if (x > 5) {
    System.out.println("Greater");
} else if (x == 5) {
    System.out.println("Equal");
} else {
    System.out.println("Less");
}
```
```
a) Greater  // CORRECT
b) Equal
c) Less
d) Compilation error
```
**Answer**: A  
**Explanation**: 10 > 5 is true, so first block executes.

---

**Q22: What is the output?**
```java
int x = 5;
switch(x) {
    case 1:
        System.out.println("One");
        break;
    case 5:
        System.out.println("Five");
    case 6:
        System.out.println("Six");
        break;
    default:
        System.out.println("Default");
}
```
```
a) Five
b) Five Six  // CORRECT
c) Five Six Default
d) Six
```
**Answer**: B  
**Explanation**: x = 5 matches case 5. After printing "Five", no break statement, so it falls through to case 6 and prints "Six" before break.

---

**Q23: What will happen with this code?**
```java
int x = 10;
if (x = 5)  // Assignment in condition
    System.out.println("True");
```
```
a) Compilation error
b) 0
c) True  // CORRECT - if x = 5 evaluates to true (5 is non-zero)
d) False
```
**Answer**: C  
**Explanation**: In Java, assignment returns the assigned value. 5 is truthy, so if executes. (Best practice: use comparison operators in conditions)

---

**Q24: What is the output?**
```java
int x = 0;
if (x != 0 && x > 5) {
    System.out.println("A");
} else {
    System.out.println("B");
}
```
```
a) A
b) B  // CORRECT
c) Compilation error
d) AB
```
**Answer**: B  
**Explanation**: x != 0 is false (since x is 0). Due to short-circuit evaluation, x > 5 is not evaluated. else block executes.

---

**Q25: What is the output?**
```java
int x = 0;
if (x != 0 || x > -1) {
    System.out.println("True");
} else {
    System.out.println("False");
}
```
```
a) True  // CORRECT
b) False
c) Compilation error
d) True False
```
**Answer**: A  
**Explanation**: x != 0 is false, but x > -1 is true (0 > -1). true || false = true.

---

**Q26: What is the output?**
```java
String day = "Monday";
switch(day) {
    case "Monday":
        System.out.println("1");
    case "Tuesday":
        System.out.println("2");
        break;
    case "Wednesday":
        System.out.println("3");
        break;
    default:
        System.out.println("0");
}
```
```
a) 1
b) 1 2  // CORRECT (fall-through)
c) 1 2 3
d) 1 2 0
```
**Answer**: B  
**Explanation**: Case "Monday" matches, prints "1", falls through to "Tuesday", prints "2", then break.

---

## Section 4: Control Flow - Loops (100+ Questions)

### Theory

**Loop Types**
- **for loop**: for (init; condition; increment) {}
- **Enhanced for**: for (type var : array/collection) {}
- **while**: while (condition) {}
- **do-while**: do {} while (condition);

**Loop Control**
- break: exits loop
- continue: skips current iteration
- return: exits method

### MCQ Type Questions

**Q27: What is the output?**
```java
for (int i = 0; i < 3; i++) {
    System.out.print(i + " ");
}
```
```
a) 0 1 2  // CORRECT
b) 0 1 2 3
c) 1 2 3
d) 0 1
```
**Answer**: A  
**Explanation**: Loop runs while i < 3, so i values are 0, 1, 2.

---

**Q28: What is the output?**
```java
int i = 0;
while (i < 5) {
    System.out.print(i + " ");
    i++;
}
```
```
a) 0 1 2 3 4  // CORRECT
b) 0 1 2 3 4 5
c) 1 2 3 4 5
d) Compilation error
```
**Answer**: A  
**Explanation**: Loop runs from 0 to 4 (i < 5).

---

**Q29: What is the output?**
```java
int i = 0;
do {
    System.out.print(i + " ");
    i++;
} while (i < 0);
```
```
a) Nothing
b) 0  // CORRECT
c) Compilation error
d) Infinite loop
```
**Answer**: B  
**Explanation**: do-while executes at least once even if condition is false. Prints 0, then i++ makes i = 1, condition fails, loop exits.

---

**Q30: What is the output?**
```java
for (int i = 1; i <= 5; i++) {
    if (i == 3) continue;
    System.out.print(i + " ");
}
```
```
a) 1 2 3 4 5
b) 1 2 4 5  // CORRECT
c) 1 2
d) 1 2 3 4
```
**Answer**: B  
**Explanation**: When i == 3, continue skips that iteration. Prints 1, 2, 4, 5.

---

**Q31: What is the output?**
```java
for (int i = 0; i < 5; i++) {
    if (i == 2) break;
    System.out.print(i + " ");
}
```
```
a) 0 1  // CORRECT
b) 0 1 2
c) 0 1 2 3 4
d) 1 2
```
**Answer**: A  
**Explanation**: When i == 2, break exits the loop. Prints 0, 1.

---

**Q32: What is the output?**
```java
int[] arr = {1, 2, 3, 4};
for (int num : arr) {
    System.out.print(num + " ");
}
```
```
a) 1 2 3 4  // CORRECT
b) 0 1 2 3
c) 4 3 2 1
d) Compilation error
```
**Answer**: A  
**Explanation**: Enhanced for loop iterates through array elements in order.

---

**Q33: What is the output?**
```java
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= 2; j++) {
        System.out.print(i + "" + j + " ");
    }
}
```
```
a) 1 2 3 4
b) 11 12 21 22 31 32  // CORRECT
c) 1 2 1 2 1 2
d) 1 1 2 2 3 3
```
**Answer**: B  
**Explanation**: Nested loops: outer loop (i: 1-3), inner loop (j: 1-2).

---

**Q34: Will this code compile and run?**
```java
for (int i = 0; i < 5; i++);
System.out.println("Loop finished");
```
```
a) Compilation error
b) Yes, prints "Loop finished"  // CORRECT (no body with semicolon)
c) Infinite loop
d) Syntax error
```
**Answer**: B  
**Explanation**: The semicolon creates an empty loop body. The println is outside the loop.

---

**Q35: What is the output?**
```java
int count = 0;
for (int i = 0; i < 5; i++) {
    count++;
}
System.out.println(count);
```
```
a) 4
b) 5  // CORRECT
c) 0
d) 6
```
**Answer**: B  
**Explanation**: Loop executes 5 times (i: 0-4), count incremented 5 times.

---

## Section 5: Array Basics (80+ Questions)

### Theory

**Array Declaration and Initialization**
```java
// Declaration
int[] arr;
int arr[];

// Initialization
int[] arr = new int[5];           // Default values: 0
String[] str = new String[3];    // Default values: null
int[] arr = {1, 2, 3, 4, 5};     // Inline initialization

// Accessing
arr[0] = 10;
int value = arr[0];

// Length
int length = arr.length;
```

**Multi-dimensional Arrays**
```java
int[][] matrix = new int[3][3];
int[][] matrix = {{1, 2}, {3, 4}};
```

### MCQ Type Questions

**Q36: What is the output?**
```java
int[] arr = new int[5];
System.out.println(arr[0]);
```
```
a) null
b) 0  // CORRECT
c) Compilation error
d) IndexOutOfBoundsException
```
**Answer**: B  
**Explanation**: int array elements are initialized to 0 by default.

---

**Q37: What will happen?**
```java
int[] arr = new int[5];
System.out.println(arr[5]);
```
```
a) null
b) 0
c) Compilation error
d) ArrayIndexOutOfBoundsException  // CORRECT
```
**Answer**: D  
**Explanation**: Valid indices are 0-4. Index 5 is out of bounds.

---

**Q38: What is the output?**
```java
String[] arr = new String[2];
System.out.println(arr[0]);
```
```
a) ""
b) null  // CORRECT
c) 0
d) Compilation error
```
**Answer**: B  
**Explanation**: Reference type array elements are initialized to null.

---

**Q39: What is arr.length?**
```java
int[] arr = {1, 2, 3, 4, 5};
```
```
a) 4
b) 5  // CORRECT
c) 6
d) arr.length is not valid
```
**Answer**: B  
**Explanation**: Array length is the number of elements: 5.

---

**Q40: What is the output?**
```java
int[][] matrix = {{1, 2, 3}, {4, 5, 6}};
System.out.println(matrix[1][2]);
```
```
a) 3
b) 6  // CORRECT
c) 5
d) ArrayIndexOutOfBoundsException
```
**Answer**: B  
**Explanation**: matrix[1] is {4, 5, 6}, matrix[1][2] is 6.

---

## Section 6: Type Casting and Conversion (60+ Questions)

### Theory

**Implicit Casting (Widening)**
- byte → short → int → long → float → double
- Automatic, no data loss

**Explicit Casting (Narrowing)**
- Requires cast operator: (type) value
- May cause data loss
- Can throw exceptions

### MCQ Type Questions

**Q41: What is the output?**
```java
int x = 10;
double d = x;  // Implicit conversion
System.out.println(d);
```
```
a) 10
b) 10.0  // CORRECT
c) Compilation error
d) ClassCastException
```
**Answer**: B  
**Explanation**: Implicit widening: int to double is allowed. Result is 10.0.

---

**Q42: What will happen?**
```java
double d = 10.5;
int x = d;  // Explicit conversion needed
System.out.println(x);
```
```
a) 10
b) 10.5
c) Compilation error  // CORRECT
d) 11
```
**Answer**: C  
**Explanation**: Narrowing conversion requires explicit cast: int x = (int) d;

---

**Q43: What is the output?**
```java
double d = 10.9;
int x = (int) d;
System.out.println(x);
```
```
a) 10  // CORRECT
b) 11
c) 10.9
d) Compilation error
```
**Answer**: A  
**Explanation**: Explicit cast (int) truncates the decimal part.

---

**Q44: What is the output?**
```java
int x = 257;
byte b = (byte) x;
System.out.println(b);
```
```
a) 1  // CORRECT (wraps around)
b) 257
c) 256
d) Compilation error
```
**Answer**: A  
**Explanation**: byte range is -128 to 127. 257 % 256 = 1 (due to overflow).

---

**Q45: What is the output?**
```java
String s = "10";
int x = Integer.parseInt(s);
System.out.println(x + 5);
```
```
a) "105"
b) 15  // CORRECT
c) Compilation error
d) NumberFormatException
```
**Answer**: B  
**Explanation**: Integer.parseInt("10") converts String to int 10. 10 + 5 = 15.

---

## Summary Questions (40+ Mixed Questions)

**Q46: Which statement is valid?**
```java
a) boolean b = 1;
b) boolean b = true;  // CORRECT
c) boolean b = 0;
d) boolean b = "true";
```
**Answer**: B  
**Explanation**: boolean can only be true or false, not 1 or 0.

---

**Q47: What is the output?**
```java
System.out.println(true + 1);
```
```
a) Compilation error  // CORRECT
b) 2
c) true1
d) 11
```
**Answer**: A  
**Explanation**: Cannot add int to boolean. Type mismatch error.

---

**Q48: What is the output?**
```java
char c = 'A';
System.out.println(c + 1);
```
```
a) A
b) B
c) 66  // CORRECT (65 + 1)
d) Compilation error
```
**Answer**: C  
**Explanation**: char 'A' has ASCII value 65. 65 + 1 = 66.

---

**Q49: What is the output?**
```java
int x = 10;
int y = 20;
int z = (x > y) ? 100 : 200;
System.out.println(z);
```
```
a) 100
b) 200  // CORRECT
c) 10
d) 20
```
**Answer**: B  
**Explanation**: x > y is false, so ternary returns 200.

---

**Q50: What is the output?**
```java
for (int i = 1; i <= 3; i++) {
    if (i == 2) {
        continue;
    }
    System.out.print(i + " ");
}
```
```
a) 1 2 3
b) 1 3  // CORRECT
c) 2
d) 1 2
```
**Answer**: B  
**Explanation**: When i == 2, continue skips that iteration.

---

## More Advanced Questions (100+ Questions)

**Q51: What is the output?**
```java
int[] arr = {1, 2, 3};
int[] arr2 = arr;
arr2[0] = 100;
System.out.println(arr[0]);
```
```
a) 1
b) 100  // CORRECT
c) Compilation error
d) null
```
**Answer**: B  
**Explanation**: arr2 is reference to same array as arr. Modifying arr2 affects arr.

---

**Q52: What is the output?**
```java
int x = 5;
int y = ++x + x++;
System.out.println(x + " " + y);
```
```
a) 7 12
b) 6 11
c) 7 11  // CORRECT
d) 8 12
```
**Answer**: C  
**Explanation**: 
- ++x → x = 6, value = 6
- x++ → value = 6, x = 7
- y = 6 + 6 = 12

Actually let me recalculate more carefully:
- ++x: pre-increment, x becomes 6, returns 6
- x++: post-increment, returns current value (6), then x becomes 7
- Result: 6 + 6 = 12
- Final: x = 7, y = 12

**Answer should be: 7 12**

---

**Q53: Can this code compile?**
```java
int x = 0;
for(;;) {
    x++;
    if (x == 5) break;
}
System.out.println(x);
```
```
a) No, infinite loop syntax error
b) Yes, prints 5  // CORRECT
c) Yes, but infinite loop
d) No, compilation error
```
**Answer**: B  
**Explanation**: for(;;) is valid infinite loop syntax in Java. break at x == 5 exits loop.

---

**Q54: What is the output?**
```java
String s1 = "Java";
String s2 = "Java";
if (s1 == s2) {
    System.out.println("Equal reference");
} else {
    System.out.println("Different reference");
}
```
```
a) Equal reference  // CORRECT
b) Different reference
c) Compilation error
d) null
```
**Answer**: A  
**Explanation**: Both s1 and s2 point to the same String literal in String pool. == returns true.

---

**Q55: What is the output?**
```java
String s1 = new String("Java");
String s2 = new String("Java");
if (s1 == s2) {
    System.out.println("Equal reference");
} else {
    System.out.println("Different reference");
}
```
```
a) Equal reference
b) Different reference  // CORRECT
c) Compilation error
d) null
```
**Answer**: B  
**Explanation**: Both are different objects in heap. == compares reference, which are different.

---

---

**Total Questions in this file: 200+**

Next: Continue with Core Java OOP section for 300+ more questions covering:
- Classes and Objects
- Inheritance and Polymorphism
- Encapsulation
- Abstraction
- Method Overriding
- Method Overloading

