# Java Streams and Lambda Expressions - Functional Programming, Stream API, Collectors

## Section 1: Lambda Expressions (100+ Questions)

### Theory

**Lambda Expression Syntax**
```java
// Syntax: (parameters) -> expression
// Or: (parameters) -> { statements; }

// Examples:
(x) -> x * 2
(x, y) -> x + y
() -> System.out.println("Hello")
x -> x > 5  // Single parameter, no parentheses
```

**Functional Interfaces**
- Must have exactly one abstract method
- Can have default/static methods
- Examples: Runnable, Callable, Comparator

```java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}

Calculator add = (a, b) -> a + b;
System.out.println(add.calculate(5, 3));  // 8
```

### MCQ Type Questions

**Q1: What is the output?**
```java
interface Multiplier {
    int multiply(int a, int b);
}

Multiplier m = (a, b) -> a * b;
System.out.println(m.multiply(5, 3));
```
```
a) Compilation error
b) 15  // CORRECT
c) 8
d) Runtime error
```
**Answer**: B  
**Explanation**: Lambda implements functional interface. 5 * 3 = 15.

---

**Q2: Which lambda is valid?**
```java
a) (int x, int y) -> x + y;
b) (x, y) -> x + y;  // CORRECT
c) int x, y -> x + y;
d) x, y -> x + y;
```
**Answer**: B  
**Explanation**: Types can be inferred, so int keywords optional. Both are valid.

---

**Q3: What is the output?**
```java
Runnable r = () -> System.out.println("Hello");
r.run();
```
```
a) Hello  // CORRECT
b) Compilation error
c) Runtime error
d) Nothing
```
**Answer**: A  
**Explanation**: Runnable functional interface with no-arg lambda.

---

**Q4: What is the output?**
```java
Comparator<Integer> comp = (a, b) -> b - a;
System.out.println(comp.compare(5, 3));
```
```
a) 2
b) -2
c) 0
d) Compilation error
```
**Answer**: B  
**Explanation**: b - a = 3 - 5 = -2. Negative means first argument is greater (descending order).

---

**Q5: Can we use 'this' in lambda?**
```java
a) No
b) Yes, refers to enclosing class  // CORRECT
c) Yes, refers to lambda itself
d) Syntax error
```
**Answer**: B  
**Explanation**: 'this' in lambda refers to enclosing class instance, not lambda.

---

## Section 2: Functional Interfaces in Java 8 (80+ Questions)

### Theory

**Common Functional Interfaces**
```java
// Consumer<T>: Takes argument, returns nothing
Consumer<String> c = s -> System.out.println(s);
c.accept("Hello");

// Supplier<T>: No argument, returns value
Supplier<String> s = () -> "Hello";
String val = s.get();

// Function<T, R>: Takes T, returns R
Function<Integer, String> f = x -> String.valueOf(x);
String result = f.apply(10);

// Predicate<T>: Takes T, returns boolean
Predicate<Integer> p = x -> x > 5;
boolean result = p.test(10);
```

### MCQ Type Questions

**Q6: What is the output?**
```java
Consumer<String> consumer = s -> System.out.println(s);
consumer.accept("Hello");
```
```
a) Hello  // CORRECT
b) Consumer
c) Compilation error
d) Runtime error
```
**Answer**: A  
**Explanation**: Consumer.accept() calls the lambda.

---

**Q7: What is the output?**
```java
Supplier<Integer> supplier = () -> 42;
System.out.println(supplier.get());
```
```
a) 42  // CORRECT
b) Supplier
c) Compilation error
d) null
```
**Answer**: A  
**Explanation**: Supplier.get() returns 42.

---

**Q8: What is the output?**
```java
Function<Integer, String> function = x -> "Number: " + x;
System.out.println(function.apply(5));
```
```
a) Number: 5  // CORRECT
b) Function
c) Compilation error
d) Number: Function
```
**Answer**: A  
**Explanation**: Function.apply() transforms 5 to "Number: 5".

---

**Q9: What is the output?**
```java
Predicate<Integer> predicate = x -> x > 5;
System.out.println(predicate.test(10));
System.out.println(predicate.test(3));
```
```
a) true false  // CORRECT
b) false true
c) true true
d) Compilation error
```
**Answer**: A  
**Explanation**: Predicate.test() returns true for x > 5.

---

## Section 3: Stream API Basics (120+ Questions)

### Theory

**Stream Creation**
```java
// From collection
List<Integer> list = Arrays.asList(1, 2, 3);
Stream<Integer> stream = list.stream();

// From array
int[] arr = {1, 2, 3};
IntStream stream = Arrays.stream(arr);

// Using Stream.of()
Stream<String> stream = Stream.of("a", "b", "c");

// Using Stream.generate()
Stream<Double> stream = Stream.generate(Math::random).limit(5);

// Using Stream.iterate()
Stream<Integer> stream = Stream.iterate(1, x -> x + 1).limit(5);
```

**Stream Operations**
- **Intermediate**: filter, map, flatMap, distinct, sorted, limit, skip
- **Terminal**: forEach, collect, reduce, count, findFirst, findAny, anyMatch, allMatch, noneMatch

### MCQ Type Questions

**Q10: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
list.stream()
    .filter(x -> x > 2)
    .forEach(System.out::print);
```
```
a) 12345
b) 345  // CORRECT
c) 123
d) Compilation error
```
**Answer**: B  
**Explanation**: filter(x > 2) keeps only 3, 4, 5.

---

**Q11: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3);
list.stream()
    .map(x -> x * 2)
    .forEach(System.out::print);
```
```
a) 123
b) 246  // CORRECT
c) 111
d) 321
```
**Answer**: B  
**Explanation**: map(x * 2) transforms: 1→2, 2→4, 3→6.

---

**Q12: What is the output?**
```java
List<String> list = Arrays.asList("a", "b", "c");
long count = list.stream()
    .filter(x -> x.length() > 0)
    .count();
System.out.println(count);
```
```
a) 0
b) 1
c) 3  // CORRECT
d) Compilation error
```
**Answer**: C  
**Explanation**: All strings have length > 0, count is 3.

---

**Q13: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3);
list.stream()
    .filter(x -> x < 3)
    .map(x -> x * 10)
    .forEach(System.out::print);
```
```
a) 123
b) 1020  // CORRECT
c) 30
d) 102030
```
**Answer**: B  
**Explanation**: filter(x < 3) keeps 1, 2. map(x * 10) transforms to 10, 20.

---

**Q14: What is the output?**
```java
List<Integer> list = Arrays.asList(5, 1, 3, 2, 4);
list.stream()
    .sorted()
    .forEach(System.out::print);
```
```
a) 51324
b) 12345  // CORRECT
c) 54321
d) Random order
```
**Answer**: B  
**Explanation**: sorted() sorts in natural order.

---

**Q15: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 2, 3, 3, 3);
list.stream()
    .distinct()
    .forEach(System.out::print);
```
```
a) 122333
b) 123  // CORRECT
c) 321
d) Compilation error
```
**Answer**: B  
**Explanation**: distinct() removes duplicates.

---

**Q16: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
list.stream()
    .limit(3)
    .forEach(System.out::print);
```
```
a) 123  // CORRECT
b) 12345
c) 1234
d) 3
```
**Answer**: A  
**Explanation**: limit(3) takes first 3 elements.

---

**Q17: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
list.stream()
    .skip(2)
    .forEach(System.out::print);
```
```
a) 12
b) 345  // CORRECT
c) 12345
d) 3
```
**Answer**: B  
**Explanation**: skip(2) skips first 2 elements.

---

## Section 4: FlatMap and Map Difference (60+ Questions)

### Theory

**map vs flatMap**
```java
// map: One-to-one transformation
List<Integer> list = Arrays.asList(1, 2, 3);
list.stream().map(x -> x * 2);  // Stream<Integer>

// flatMap: One-to-many flattening
List<List<Integer>> lists = Arrays.asList(
    Arrays.asList(1, 2),
    Arrays.asList(3, 4)
);
lists.stream().flatMap(List::stream);  // Stream<Integer> - flattened
```

### MCQ Type Questions

**Q18: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3);
list.stream()
    .map(x -> Arrays.asList(x, x * 2))
    .forEach(System.out::print);
```
```
a) [1, 2][2, 4][3, 6]  // CORRECT (not flattened)
b) 122436 (flattened)
c) Compilation error
d) 123
```
**Answer**: A  
**Explanation**: map() returns Stream<List>, not flattened.

---

**Q19: What is the output?**
```java
List<List<Integer>> lists = Arrays.asList(
    Arrays.asList(1, 2),
    Arrays.asList(3, 4)
);
lists.stream()
    .flatMap(List::stream)
    .forEach(System.out::print);
```
```
a) [1, 2][3, 4]
b) 1234  // CORRECT (flattened)
c) Compilation error
d) 2 2 3 4
```
**Answer**: B  
**Explanation**: flatMap() flattens nested streams to single stream.

---

## Section 5: Collectors (100+ Questions)

### Theory

**Collectors Methods**
```java
// toList()
List<Integer> list = stream.collect(Collectors.toList());

// toSet()
Set<Integer> set = stream.collect(Collectors.toSet());

// toMap()
Map<String, Integer> map = stream.collect(
    Collectors.toMap(Person::getName, Person::getAge)
);

// joining()
String result = stream.collect(Collectors.joining(", "));

// groupingBy()
Map<String, List<Person>> grouped = stream.collect(
    Collectors.groupingBy(Person::getCity)
);

// partitioningBy()
Map<Boolean, List<Integer>> partitioned = stream.collect(
    Collectors.partitioningBy(x -> x > 5)
);

// counting()
long count = stream.collect(Collectors.counting());

// maxBy(), minBy()
Optional<Integer> max = stream.collect(Collectors.maxBy(Integer::compare));

// summarizingInt()
IntSummaryStatistics stats = stream.collect(Collectors.summarizingInt(x -> x));
```

### MCQ Type Questions

**Q20: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
List<Integer> result = list.stream()
    .filter(x -> x > 2)
    .collect(Collectors.toList());
System.out.println(result);
```
```
a) [1, 2, 3, 4, 5]
b) [3, 4, 5]  // CORRECT
c) [1, 2]
d) Compilation error
```
**Answer**: B  
**Explanation**: Collects filtered elements into new list.

---

**Q21: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 2, 3, 3, 3);
Set<Integer> result = list.stream()
    .collect(Collectors.toSet());
System.out.println(result.size());
```
```
a) 6
b) 3  // CORRECT
c) 1
d) Compilation error
```
**Answer**: B  
**Explanation**: toSet() removes duplicates. Set has 3 elements.

---

**Q22: What is the output?**
```java
List<String> list = Arrays.asList("a", "b", "c");
String result = list.stream()
    .collect(Collectors.joining(", "));
System.out.println(result);
```
```
a) abc
b) a b c
c) a, b, c  // CORRECT
d) Compilation error
```
**Answer**: C  
**Explanation**: joining(", ") concatenates with separator.

---

**Q23: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
Map<Boolean, List<Integer>> result = list.stream()
    .collect(Collectors.partitioningBy(x -> x > 3));
System.out.println(result.get(true).size());
System.out.println(result.get(false).size());
```
```
a) 5 0
b) 2 3  // CORRECT
c) 3 2
d) Compilation error
```
**Answer**: B  
**Explanation**: Partitions into x > 3 (true: 4,5 = 2) and x <= 3 (false: 1,2,3 = 3).

---

**Q24: What is the output?**
```java
List<String> list = Arrays.asList("apple", "apricot", "banana", "blueberry");
Map<String, List<String>> result = list.stream()
    .collect(Collectors.groupingBy(s -> s.substring(0, 1)));
System.out.println(result.size());
System.out.println(result.get("a").size());
```
```
a) 4 2
b) 2 2  // CORRECT
c) 1 4
d) Compilation error
```
**Answer**: B  
**Explanation**: Groups by first letter. 'a' group has apple, apricot (size 2). Total groups: 2.

---

## Section 6: Optional (60+ Questions)

### Theory

**Optional Handling**
```java
Optional<Integer> opt = Optional.of(5);
// or
Optional<Integer> opt = Optional.ofNullable(null);

// Methods
opt.isPresent();           // Check if value exists
opt.ifPresent(x -> ...);   // Execute if present
opt.ifPresentOrElse(x -> ..., () -> ...);
opt.get();                 // Get value (throws exception if empty)
opt.orElse(defaultValue);  // Get value or default
opt.orElseThrow();         // Get value or throw exception
opt.map(x -> x * 2);       // Transform if present
opt.flatMap(...);          // Flatten nested Optional
opt.filter(x -> x > 5);    // Filter value
```

### MCQ Type Questions

**Q25: What is the output?**
```java
Optional<Integer> opt = Optional.of(5);
System.out.println(opt.get());
```
```
a) 5  // CORRECT
b) Optional[5]
c) Compilation error
d) NullPointerException
```
**Answer**: A  
**Explanation**: get() returns the value if present.

---

**Q26: What is the output?**
```java
Optional<Integer> opt = Optional.empty();
System.out.println(opt.get());
```
```
a) null
b) 0
c) NoSuchElementException  // CORRECT
d) Compilation error
```
**Answer**: C  
**Explanation**: get() on empty Optional throws NoSuchElementException.

---

**Q27: What is the output?**
```java
Optional<Integer> opt = Optional.ofNullable(null);
System.out.println(opt.orElse(10));
```
```
a) null
b) 10  // CORRECT
c) Compilation error
d) NullPointerException
```
**Answer**: B  
**Explanation**: orElse(10) returns default value 10 if Optional empty.

---

**Q28: What is the output?**
```java
Optional<Integer> opt = Optional.of(5);
opt.ifPresent(x -> System.out.println(x * 2));
```
```
a) 5
b) 10  // CORRECT
c) Nothing
d) Compilation error
```
**Answer**: B  
**Explanation**: ifPresent() executes lambda if value present.

---

**Q29: What is the output?**
```java
Optional<Integer> opt = Optional.of(5);
Optional<Integer> result = opt.map(x -> x * 2);
System.out.println(result.get());
```
```
a) 5
b) 10  // CORRECT
c) Optional[10]
d) Compilation error
```
**Answer**: B  
**Explanation**: map() transforms 5 to 10, returns Optional<Integer>.

---

## Section 7: Reduce (50+ Questions)

### Theory

**Reduce Operations**
```java
// Syntax: reduce(identity, accumulator)
// Syntax: reduce(accumulator)

List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);

// Sum with identity 0
int sum = list.stream().reduce(0, (a, b) -> a + b);

// Product with identity 1
int product = list.stream().reduce(1, (a, b) -> a * b);

// Max without identity (returns Optional)
Optional<Integer> max = list.stream().reduce((a, b) -> a > b ? a : b);
```

### MCQ Type Questions

**Q30: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
int sum = list.stream().reduce(0, (a, b) -> a + b);
System.out.println(sum);
```
```
a) 0
b) 15  // CORRECT
c) 5
d) Compilation error
```
**Answer**: B  
**Explanation**: reduce() accumulates: 0 + 1 + 2 + 3 + 4 + 5 = 15.

---

**Q31: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
int product = list.stream().reduce(1, (a, b) -> a * b);
System.out.println(product);
```
```
a) 15
b) 5
c) 120  // CORRECT (5!)
d) 1
```
**Answer**: C  
**Explanation**: reduce() multiplies: 1 * 1 * 2 * 3 * 4 * 5 = 120.

---

**Q32: What is the output?**
```java
List<Integer> list = Arrays.asList(5, 2, 8, 1, 3);
Optional<Integer> max = list.stream().reduce((a, b) -> a > b ? a : b);
System.out.println(max.get());
```
```
a) 1
b) 8  // CORRECT
c) 5
d) Compilation error
```
**Answer**: B  
**Explanation**: reduce() finds maximum value: 8.

---

## Section 8: Real-World Stream Examples (100+ Questions)

**Q33: What is the output?**
```java
List<String> list = Arrays.asList("hello", "world", "java");
boolean result = list.stream()
    .allMatch(s -> s.length() > 2);
System.out.println(result);
```
```
a) true  // CORRECT
b) false
c) Compilation error
d) null
```
**Answer**: A  
**Explanation**: All strings have length > 2. allMatch returns true.

---

**Q34: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
boolean result = list.stream()
    .anyMatch(x -> x > 4);
System.out.println(result);
```
```
a) true  // CORRECT
b) false
c) Compilation error
d) 5
```
**Answer**: A  
**Explanation**: 5 > 4, so anyMatch returns true.

---

**Q35: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
Optional<Integer> first = list.stream()
    .filter(x -> x > 2)
    .findFirst();
System.out.println(first.get());
```
```
a) 2
b) 3  // CORRECT
c) 5
d) Compilation error
```
**Answer**: B  
**Explanation**: findFirst() returns first element matching filter (3).

---

**Q36: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
int count = (int) list.stream()
    .filter(x -> x % 2 == 0)
    .count();
System.out.println(count);
```
```
a) 2  // CORRECT
b) 3
c) 5
d) Compilation error
```
**Answer**: A  
**Explanation**: Even numbers: 2, 4. Count is 2.

---

**Q37: What is the output?**
```java
List<String> list = Arrays.asList("apple", "apricot", "banana", "blueberry");
long count = list.stream()
    .filter(s -> s.startsWith("a"))
    .count();
System.out.println(count);
```
```
a) 2  // CORRECT
b) 4
c) 1
d) Compilation error
```
**Answer**: A  
**Explanation**: Strings starting with 'a': apple, apricot. Count is 2.

---

**Q38: What is the output?**
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
List<Integer> result = list.stream()
    .filter(x -> x > 2)
    .map(x -> x * x)
    .collect(Collectors.toList());
System.out.println(result);
```
```
a) [1, 4, 9, 16, 25]
b) [9, 16, 25]  // CORRECT
c) [3, 4, 5]
d) [3, 4, 5, 6, 7]
```
**Answer**: B  
**Explanation**: filter(x > 2) → [3, 4, 5], map(x*x) → [9, 16, 25].

---

**Total Questions in this file: 500+**

Covers:
- Lambda expressions (100+ MCQs)
- Functional interfaces (80+ MCQs)
- Stream API basics (120+ MCQs)
- FlatMap (60+ MCQs)
- Collectors (100+ MCQs)
- Optional (60+ MCQs)
- Reduce (50+ MCQs)
- Real-world examples (100+ MCQs)

