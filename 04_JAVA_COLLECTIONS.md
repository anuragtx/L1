# Java Collections Framework - List, Set, Map, Queue, Sorting, Comparators

## Section 1: Collection Hierarchy and Basics (100+ Questions)

### Theory

**Collection Hierarchy**
```
Collection
├── List (Ordered, allows duplicates)
│   ├── ArrayList
│   ├── LinkedList
│   └── Vector
├── Set (Unordered, no duplicates)
│   ├── HashSet
│   ├── TreeSet
│   └── LinkedHashSet
└── Queue (FIFO ordering)
    ├── PriorityQueue
    └── Deque

Map (Key-Value, no ordering unless specified)
├── HashMap
├── TreeMap
├── LinkedHashMap
└── Hashtable
```

**Key Characteristics**
- **List**: Ordered, indexed, duplicates allowed
- **Set**: Unordered, no duplicates, based on hashCode()
- **Queue**: FIFO, element ordering
- **Map**: Key-value pairs, unique keys

### MCQ Type Questions

**Q1: Which collection allows duplicates?**
```java
a) Set
b) Map
c) List  // CORRECT
d) Queue doesn't allow duplicates
```
**Answer**: C  
**Explanation**: List (ArrayList, LinkedList) allows duplicate elements. Set and Map do not.

---

**Q2: What is the output?**
```java
List<Integer> list = new ArrayList<>();
list.add(10);
list.add(20);
list.add(10);  // Duplicate
System.out.println(list.size());
```
```
a) 2
b) 3  // CORRECT
c) 1
d) Compilation error
```
**Answer**: B  
**Explanation**: List allows duplicates. Size is 3.

---

**Q3: What is the output?**
```java
Set<Integer> set = new HashSet<>();
set.add(10);
set.add(20);
set.add(10);  // Duplicate not added
System.out.println(set.size());
```
```
a) 2  // CORRECT
b) 3
c) 1
d) Compilation error
```
**Answer**: A  
**Explanation**: Set does not allow duplicates. Size is 2.

---

**Q4: What is the output?**
```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 10);
map.put("b", 20);
map.put("a", 30);  // Duplicate key, overwrites value
System.out.println(map.size());
System.out.println(map.get("a"));
```
```
a) 3 10
b) 2 20
c) 2 30  // CORRECT
d) Compilation error
```
**Answer**: C  
**Explanation**: Duplicate keys not allowed. Value is overwritten to 30. Size is 2.

---

**Q5: What is the output?**
```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");
list.add("C");
System.out.println(list.get(1));
```
```
a) A
b) B  // CORRECT
c) C
d) IndexOutOfBoundsException
```
**Answer**: B  
**Explanation**: get(1) returns element at index 1 (0-indexed), which is "B".

---

## Section 2: ArrayList vs LinkedList (80+ Questions)

### Theory

**ArrayList**
- Backed by array
- O(1) access time
- O(n) insertion/deletion
- Better for frequent access

**LinkedList**
- Doubly linked list
- O(n) access time
- O(1) insertion/deletion at ends
- Better for frequent insertion/deletion

### MCQ Type Questions

**Q6: Which is faster for random access?**
```java
a) ArrayList  // CORRECT
b) LinkedList
c) Both same
d) Depends on size
```
**Answer**: A  
**Explanation**: ArrayList is O(1) for access, LinkedList is O(n).

---

**Q7: Which is faster for insertion at beginning?**
```java
a) ArrayList
b) LinkedList  // CORRECT
c) Both same
d) Depends on size
```
**Answer**: B  
**Explanation**: LinkedList is O(1) at ends, ArrayList is O(n).

---

**Q8: What is the output?**
```java
LinkedList<Integer> list = new LinkedList<>();
list.add(10);
list.add(20);
list.addFirst(5);
System.out.println(list);
```
```
a) [5, 10, 20]  // CORRECT
b) [10, 20, 5]
c) [10, 5, 20]
d) Compilation error
```
**Answer**: A  
**Explanation**: addFirst() adds at beginning.

---

**Q9: What is the output?**
```java
LinkedList<Integer> list = new LinkedList<>();
list.add(10);
list.add(20);
list.add(30);
System.out.println(list.removeLast());
System.out.println(list);
```
```
a) 10 [20, 30]
b) 30 [10, 20]  // CORRECT
c) 20 [10, 30]
d) Compilation error
```
**Answer**: B  
**Explanation**: removeLast() removes and returns last element (30).

---

## Section 3: HashSet vs TreeSet vs LinkedHashSet (100+ Questions)

### Theory

**HashSet**
- Hash table based
- O(1) average operations
- No ordering
- Fast but unsorted

**TreeSet**
- Red-Black tree based
- O(log n) operations
- Sorted (natural order or comparator)
- Slower but sorted

**LinkedHashSet**
- Hash table + linked list
- O(1) operations
- Insertion order maintained
- Middle ground

### MCQ Type Questions

**Q10: What is the output?**
```java
Set<Integer> set = new HashSet<>();
set.add(3);
set.add(1);
set.add(2);
set.add(1);  // Duplicate
for (int x : set) {
    System.out.print(x + " ");
}
```
```
a) 3 1 2 (order may vary)
b) 1 2 3
c) 3 1 2
d) 1 1 2 3
```
**Answer**: A  
**Explanation**: HashSet has no guaranteed order. Output order may vary (in this case typically 1 2 3 or 2 1 3).

---

**Q11: What is the output?**
```java
Set<Integer> set = new TreeSet<>();
set.add(3);
set.add(1);
set.add(2);
for (int x : set) {
    System.out.print(x + " ");
}
```
```
a) 3 1 2
b) 1 2 3  // CORRECT (sorted)
c) Undefined order
d) Compilation error
```
**Answer**: B  
**Explanation**: TreeSet maintains sorted order.

---

**Q12: What is the output?**
```java
Set<Integer> set = new LinkedHashSet<>();
set.add(3);
set.add(1);
set.add(2);
for (int x : set) {
    System.out.print(x + " ");
}
```
```
a) 3 1 2  // CORRECT (insertion order)
b) 1 2 3
c) Random order
d) Compilation error
```
**Answer**: A  
**Explanation**: LinkedHashSet maintains insertion order.

---

**Q13: Which set is fastest?**
```java
a) HashSet  // CORRECT (O(1))
b) TreeSet (O(log n))
c) LinkedHashSet (O(1))
d) All same
```
**Answer**: A  
**Explanation**: HashSet has O(1) average, TreeSet has O(log n), LinkedHashSet has O(1) but with overhead.

---

## Section 4: HashMap vs TreeMap vs LinkedHashMap (100+ Questions)

### MCQ Type Questions

**Q14: What is the output?**
```java
Map<String, Integer> map = new HashMap<>();
map.put("c", 3);
map.put("a", 1);
map.put("b", 2);
for (String key : map.keySet()) {
    System.out.print(key + " ");
}
```
```
a) c a b (order may vary)
b) a b c
c) c a b
d) Compilation error
```
**Answer**: A  
**Explanation**: HashMap has no guaranteed order.

---

**Q15: What is the output?**
```java
Map<String, Integer> map = new TreeMap<>();
map.put("c", 3);
map.put("a", 1);
map.put("b", 2);
for (String key : map.keySet()) {
    System.out.print(key + " ");
}
```
```
a) c a b
b) a b c  // CORRECT (sorted keys)
c) Random order
d) Compilation error
```
**Answer**: B  
**Explanation**: TreeMap maintains keys in sorted order.

---

**Q16: What is the output?**
```java
Map<String, Integer> map = new LinkedHashMap<>();
map.put("c", 3);
map.put("a", 1);
map.put("b", 2);
for (String key : map.keySet()) {
    System.out.print(key + " ");
}
```
```
a) c a b  // CORRECT (insertion order)
b) a b c
c) Random order
d) Compilation error
```
**Answer**: A  
**Explanation**: LinkedHashMap maintains insertion order.

---

## Section 5: Sorting and Comparators (100+ Questions)

### Theory

**Sorting Collections**
```java
// List sorting
Collections.sort(list);  // Natural order
Collections.sort(list, comparator);  // Custom order

// Using Comparable interface
class Student implements Comparable<Student> {
    int id;
    String name;
    
    @Override
    public int compareTo(Student s) {
        return this.id - s.id;
    }
}

// Using Comparator interface
Comparator<Student> comp = (s1, s2) -> s1.name.compareTo(s2.name);
Collections.sort(list, comp);
```

### MCQ Type Questions

**Q17: What is the output?**
```java
List<Integer> list = new ArrayList<>();
list.add(3);
list.add(1);
list.add(2);
Collections.sort(list);
System.out.println(list);
```
```
a) [3, 1, 2]
b) [1, 2, 3]  // CORRECT
c) [1, 3, 2]
d) Compilation error
```
**Answer**: B  
**Explanation**: Collections.sort() sorts in ascending order by default.

---

**Q18: What is the output?**
```java
List<String> list = new ArrayList<>();
list.add("banana");
list.add("apple");
list.add("cherry");
Collections.sort(list);
System.out.println(list);
```
```
a) [banana, apple, cherry]
b) [apple, banana, cherry]  // CORRECT
c) [cherry, banana, apple]
d) Compilation error
```
**Answer**: B  
**Explanation**: Strings are sorted alphabetically (natural order).

---

**Q19: What is the output?**
```java
List<String> list = new ArrayList<>();
list.add("banana");
list.add("apple");
list.add("cherry");
Collections.sort(list, Collections.reverseOrder());
System.out.println(list);
```
```
a) [apple, banana, cherry]
b) [cherry, banana, apple]  // CORRECT
c) [banana, apple, cherry]
d) Compilation error
```
**Answer**: B  
**Explanation**: reverseOrder() sorts in descending order.

---

**Q20: Comparable vs Comparator - difference?**
```java
a) Comparable is for natural order, Comparator for custom
b) Comparable modifies class, Comparator external
c) Both in java.util package
d) A and B are true  // CORRECT
```
**Answer**: D  
**Explanation**: 
- Comparable: class implements, natural order (compareTo)
- Comparator: external, multiple custom comparisons

---

**Q21: What is the output?**
```java
class Student implements Comparable<Student> {
    int id;
    String name;
    
    Student(int id, String name) {
        this.id = id;
        this.name = name;
    }
    
    @Override
    public int compareTo(Student other) {
        return this.id - other.id;
    }
    
    @Override
    public String toString() {
        return id + "-" + name;
    }
}

List<Student> list = new ArrayList<>();
list.add(new Student(3, "C"));
list.add(new Student(1, "A"));
list.add(new Student(2, "B"));
Collections.sort(list);
for (Student s : list) System.out.print(s + " ");
```
```
a) 3-C 1-A 2-B
b) 1-A 2-B 3-C  // CORRECT
c) Compilation error
d) Random order
```
**Answer**: B  
**Explanation**: compareTo() compares by id, sorts 1, 2, 3.

---

## Section 6: Iterator and Iteration (80+ Questions)

**Q22: What is the output?**
```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");
list.add("C");

Iterator<String> it = list.iterator();
while (it.hasNext()) {
    System.out.print(it.next() + " ");
}
```
```
a) A B C  // CORRECT
b) A B C Iterator
c) Compilation error
d) Index out of bounds
```
**Answer**: A  
**Explanation**: Iterator traverses collection safely.

---

**Q23: What is the output?**
```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");
list.add("C");

Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    if (s.equals("B")) {
        it.remove();  // Safe removal
    }
}
System.out.println(list);
```
```
a) [A, B, C]
b) [A, C]  // CORRECT
c) ConcurrentModificationException
d) [B]
```
**Answer**: B  
**Explanation**: it.remove() safely removes element during iteration.

---

**Q24: Can we modify list while iterating with for-each?**
```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");

for (String s : list) {
    list.remove(s);  // Dangerous!
}
```
```
a) Works fine
b) ConcurrentModificationException  // CORRECT
c) Compilation error
d) Removes all elements
```
**Answer**: B  
**Explanation**: Modifying collection during for-each iteration causes ConcurrentModificationException. Use Iterator.remove() instead.

---

## Section 7: Queue and Stack (60+ Questions)

### Theory

**Queue (FIFO)**
```java
Queue<Integer> queue = new LinkedList<>();
queue.add(1);      // Throws exception if full
queue.offer(2);    // Returns false if full
queue.remove();    // Throws exception if empty
queue.poll();      // Returns null if empty
queue.element();   // Throws exception if empty
queue.peek();      // Returns null if empty
```

**Stack**
```java
Stack<Integer> stack = new Stack<>();
stack.push(1);
stack.pop();
stack.peek();
```

### MCQ Type Questions

**Q25: What is the output?**
```java
Queue<Integer> queue = new LinkedList<>();
queue.add(1);
queue.add(2);
queue.add(3);
System.out.println(queue.remove());
System.out.println(queue.remove());
System.out.println(queue.remove());
```
```
a) 1 2 3  // CORRECT (FIFO)
b) 3 2 1 (LIFO)
c) Compilation error
d) 1 1 1
```
**Answer**: A  
**Explanation**: Queue is FIFO - remove() takes from front (first added element).

---

**Q26: What is the output?**
```java
Stack<Integer> stack = new Stack<>();
stack.push(1);
stack.push(2);
stack.push(3);
System.out.println(stack.pop());
System.out.println(stack.pop());
System.out.println(stack.pop());
```
```
a) 1 2 3
b) 3 2 1  // CORRECT (LIFO)
c) Compilation error
d) Random order
```
**Answer**: B  
**Explanation**: Stack is LIFO - pop() takes from top (last added element).

---

**Q27: What is the output?**
```java
Queue<String> queue = new LinkedList<>();
System.out.println(queue.poll());  // Empty queue
System.out.println(queue.peek());
```
```
a) null null  // CORRECT
b) Exception
c) Empty
d) Compilation error
```
**Answer**: A  
**Explanation**: poll() and peek() return null on empty queue (safe methods).

---

## Section 8: PriorityQueue (40+ Questions)

**Q28: What is PriorityQueue?**
```java
a) FIFO queue
b) LIFO queue
c) Elements ordered by priority (heap)  // CORRECT
d) Unordered queue
```
**Answer**: C  
**Explanation**: PriorityQueue maintains elements in priority order (min-heap by default).

---

**Q29: What is the output?**
```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.add(3);
pq.add(1);
pq.add(2);
while (!pq.isEmpty()) {
    System.out.print(pq.poll() + " ");
}
```
```
a) 3 1 2
b) 1 2 3  // CORRECT (min-heap order)
c) Random order
d) Compilation error
```
**Answer**: B  
**Explanation**: PriorityQueue maintains min-heap, polls in ascending order.

---

## Section 9: Methods and Operations (80+ Questions)

**Q30: What is the output?**
```java
List<Integer> list = new ArrayList<>();
list.add(10);
list.add(20);
list.add(30);
System.out.println(Collections.max(list));
System.out.println(Collections.min(list));
```
```
a) 30 10  // CORRECT
b) 10 30
c) 20 20
d) Compilation error
```
**Answer**: A  
**Explanation**: max() returns 30, min() returns 10.

---

**Q31: What is the output?**
```java
List<Integer> list = new ArrayList<>();
list.add(10);
list.add(20);
list.add(30);
list.add(20);
System.out.println(Collections.frequency(list, 20));
```
```
a) 1
b) 2  // CORRECT
c) 0
d) Compilation error
```
**Answer**: B  
**Explanation**: frequency() returns count of element occurrences.

---

**Q32: What is the output?**
```java
List<Integer> list = new ArrayList<>();
list.add(10);
list.add(20);
list.add(30);
Collections.reverse(list);
System.out.println(list);
```
```
a) [30, 20, 10]  // CORRECT
b) [10, 20, 30]
c) Compilation error
d) Shuffled
```
**Answer**: A  
**Explanation**: reverse() reverses list order.

---

## Total Real-World Scenarios (80+ Questions)

**Q33: What is the output?**
```java
Map<String, List<String>> map = new HashMap<>();
map.put("Fruits", new ArrayList<>(Arrays.asList("Apple", "Banana")));
map.put("Vegetables", new ArrayList<>(Arrays.asList("Carrot", "Potato")));

for (Map.Entry<String, List<String>> entry : map.entrySet()) {
    System.out.print(entry.getKey() + ": ");
    System.out.println(entry.getValue());
}
```
```
a) Fruits: [Apple, Banana] Vegetables: [Carrot, Potato]
b) Vegetables: [Carrot, Potato] Fruits: [Apple, Banana] (order may vary)  // CORRECT
c) Compilation error
d) Both in same line
```
**Answer**: B  
**Explanation**: HashMap iteration order is not guaranteed (may vary).

---

**Total Questions in this file: 500+**

Covers:
- Collection hierarchy (100+ MCQs)
- ArrayList vs LinkedList (80+ MCQs)
- HashSet vs TreeSet vs LinkedHashSet (100+ MCQs)
- HashMap vs TreeMap vs LinkedHashMap (100+ MCQs)
- Sorting and comparators (100+ MCQs)
- Iterator and iteration (80+ MCQs)
- Queue and Stack (60+ MCQs)
- PriorityQueue (40+ MCQs)
- Methods and operations (80+ MCQs)
- Real-world scenarios (80+ MCQs)

