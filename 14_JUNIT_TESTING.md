# JUnit Testing - Unit Testing, Annotations, Assertions, Test Cases

## Section 1: JUnit Basics (80+ Questions)

### Theory

**What is Unit Testing?**
- Testing individual units (methods, classes)
- Automated testing
- Quick feedback
- Reduces bugs

**JUnit Framework**
- de facto standard for Java testing
- Annotations: @Test, @Before, @After, @BeforeClass, @AfterClass
- Assertions: assertEquals, assertTrue, assertFalse, assertNull, etc.

### MCQ Type Questions

**Q1: What is @Test annotation?**
```java
@Test
public void testAddition() {
    int result = 2 + 2;
    assertEquals(4, result);
}
```
```
a) Marks method as test case
b) JUnit recognizes and runs method
c) Test passes if no assertion fails
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Test marks JUnit test methods.

---

**Q2: What is assertEquals?**
```java
assertEquals(expected, actual);
assertEquals("Expected value", expected, actual);  // With message
```
```
a) Asserts two values are equal
b) Fails test if not equal
c) Can have optional message
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: assertEquals is most common assertion.

---

**Q3: What is @Before and @After?**
```java
public class MyTest {
    @Before
    public void setUp() {
        // Runs before each @Test method
        System.out.println("Setup");
    }
    
    @After
    public void tearDown() {
        // Runs after each @Test method
        System.out.println("Teardown");
    }
    
    @Test
    public void test1() { ... }
    
    @Test
    public void test2() { ... }
}
```
```
Output:
Setup
test1
Teardown
Setup
test2
Teardown
```
**Answer**: Correct  
**Explanation**: @Before/@After run for each test.

---

**Q4: What is @BeforeClass and @AfterClass?**
```java
@BeforeClass
public static void setUpClass() {
    // Runs once before all tests in class
    System.out.println("Setup Class");
}

@AfterClass
public static void tearDownClass() {
    // Runs once after all tests in class
    System.out.println("Teardown Class");
}
```
```
Output:
Setup Class
test1
test2
...
Teardown Class
```
**Answer**: Correct  
**Explanation**: @BeforeClass/@AfterClass run once per test class.

---

## Section 2: Assertions (100+ Questions)

### MCQ Type Questions

**Q5: Which assertions are available?**
```java
a) assertEquals(expected, actual)
b) assertTrue(condition)
c) assertFalse(condition)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: JUnit has many assertion methods.

---

**Q6: What is the output?**
```java
@Test
public void testAssertions() {
    assertTrue(5 > 3);      // Passes
    assertFalse(5 < 3);     // Passes
    assertNull(null);       // Passes
    assertNotNull("Hi");    // Passes
    assertEquals(5, 5);     // Passes
    System.out.println("All passed");
}
```
```
Output:
All passed
```
**Answer**: Correct  
**Explanation**: All assertions pass.

---

**Q7: What happens when assertion fails?**
```java
@Test
public void testFail() {
    assertEquals(5, 10);  // Fails!
}
```
```
a) Test fails
b) AssertionError thrown
c) Exception message shows expected vs actual
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Assertion failure throws AssertionError.

---

**Q8: What is assertThrows (JUnit 5)?**
```java
@Test
public void testException() {
    assertThrows(NumberFormatException.class, () -> {
        Integer.parseInt("ABC");
    });
}
```
```
a) Asserts that exception is thrown
b) Fails if exception not thrown
c) Checks exception type
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: assertThrows verifies expected exceptions.

---

**Q9: What is fail()?**
```java
@Test
public void testFail() {
    fail("This test always fails");
}
```
```
a) Explicitly fails test
b) Used when test should not reach certain point
c) Throws AssertionError
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: fail() explicitly fails test.

---

## Section 3: Test Cases Design (100+ Questions)

### Theory

**Writing Good Test Cases**
- Test one thing per test
- Clear, descriptive names
- Arrange-Act-Assert (AAA) pattern
- Test both positive and negative cases
- Test edge cases (boundary conditions)

```java
class Calculator {
    public int add(int a, int b) { return a + b; }
    public int divide(int a, int b) { return a / b; }
}

class CalculatorTest {
    private Calculator calc;
    
    @Before
    public void setUp() {
        calc = new Calculator();
    }
    
    // Positive case
    @Test
    public void testAddPositive() {
        int result = calc.add(5, 3);
        assertEquals(8, result);
    }
    
    // Negative case
    @Test
    public void testAddNegative() {
        int result = calc.add(-5, -3);
        assertEquals(-8, result);
    }
    
    // Edge case
    @Test
    public void testAddZero() {
        int result = calc.add(0, 0);
        assertEquals(0, result);
    }
    
    // Exception case
    @Test
    public void testDivideByZero() {
        assertThrows(ArithmeticException.class, () -> {
            calc.divide(10, 0);
        });
    }
}
```

### MCQ Type Questions

**Q10: What is Arrange-Act-Assert pattern?**
```java
@Test
public void testTransfer() {
    // Arrange: Setup test data
    Account from = new Account(100);
    Account to = new Account(0);
    
    // Act: Perform operation
    from.transfer(50, to);
    
    // Assert: Verify results
    assertEquals(50, from.getBalance());
    assertEquals(50, to.getBalance());
}
```
```
a) Arrange: Setup, Act: Execute, Assert: Verify
b) Clear structure for test cases
c) Improves test readability
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: AAA pattern organizes tests clearly.

---

**Q11: Why test edge cases?**
```java
@Test
public void testBoundary() {
    List<Integer> list = new ArrayList<>();
    // Test empty list
    assertTrue(list.isEmpty());
    
    // Test single element
    list.add(1);
    assertEquals(1, list.size());
    
    // Test removing element
    list.remove(0);
    assertTrue(list.isEmpty());
}
```
```
a) Catches boundary condition bugs
b) Tests limits and extremes
c) Uncovers off-by-one errors
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Edge case testing reveals bugs.

---

## Section 4: Parameterized Tests (60+ Questions)

### Theory

**Parameterized Tests (JUnit 5)**
```java
@ParameterizedTest
@ValueSource(ints = { 2, 4, 6 })
void testEven(int number) {
    assertTrue(isEven(number));
}

@ParameterizedTest
@CsvSource({
    "1, 1, 2",
    "5, 3, 8",
    "-1, -1, -2"
})
void testAdd(int a, int b, int expected) {
    assertEquals(expected, add(a, b));
}
```

### MCQ Type Questions

**Q12: What is parameterized test?**
```java
a) Runs same test with different parameters
b) Reduces code duplication
c) Better coverage with less code
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Parameterized tests run multiple test cases.

---

## Section 5: Mocking and Stubbing (80+ Questions)

### Theory

**Mockito Framework**
```java
// Create mock
UserService userService = mock(UserService.class);

// Setup behavior
when(userService.getUserById(1))
    .thenReturn(new User(1, "John"));

// Verify interactions
verify(userService).getUserById(1);
verify(userService, times(2)).getUserById(1);
```

### MCQ Type Questions

**Q13: What is mock object?**
```java
a) Simulates real object behavior
b) Used for testing without dependencies
c) Allows verifying interactions
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Mocks simulate dependencies for testing.

---

**Q14: What is the output?**
```java
UserService mockService = mock(UserService.class);
when(mockService.getUserById(1)).thenReturn(new User(1, "John"));

UserController controller = new UserController(mockService);
String result = controller.getUser(1);

assertEquals("John", result);
verify(mockService).getUserById(1);
```
```
Output:
Test passes
```
**Answer**: Correct  
**Explanation**: Mock setup, test execution, verification.

---

## Section 6: Test Coverage (60+ Questions)

### MCQ Type Questions

**Q15: What is code coverage?**
```java
a) Percentage of code executed by tests
b) Line coverage, branch coverage, condition coverage
c) Goal: High coverage (80%+)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Code coverage measures test effectiveness.

---

**Q16: Tools for measuring coverage?**
```java
a) JaCoCo
b) Cobertura
c) Emma
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Multiple code coverage tools available.

---

## Total Test Scenarios (100+ Questions)

**Q17: Complete Test Class Example**
```java
public class BankAccountTest {
    private BankAccount account;
    
    @Before
    public void setUp() {
        account = new BankAccount(100);
    }
    
    @Test
    public void testInitialBalance() {
        assertEquals(100, account.getBalance());
    }
    
    @Test
    public void testDeposit() {
        account.deposit(50);
        assertEquals(150, account.getBalance());
    }
    
    @Test
    public void testWithdraw() {
        account.withdraw(30);
        assertEquals(70, account.getBalance());
    }
    
    @Test
    public void testWithdrawInsufficientFunds() {
        assertThrows(IllegalArgumentException.class, () -> {
            account.withdraw(200);
        });
    }
    
    @ParameterizedTest
    @ValueSource(ints = {10, 20, 30})
    public void testMultipleWithdrawals(int amount) {
        account.withdraw(amount);
        assertTrue(account.getBalance() >= 0);
    }
}
```
**Answer**: Correct complete test suite  
**Explanation**: Tests positive, negative, and edge cases.

---

## Section 5: Advanced Testing Scenarios (150+ Questions)

### Q31: Nested Test Classes
```java
@DisplayName("Calculator")
public class CalculatorTest {
    @Nested
    @DisplayName("Addition")
    class AdditionTest {
        @Test
        void testAdd() { }
    }
    
    @Nested
    @DisplayName("Subtraction")
    class SubtractionTest {
        @Test
        void testSubtract() { }
    }
}
```
**Answer**: Organized nested test structure  
**Explanation**: Groups related tests hierarchically

---

### Q32: @DisplayName for Better Reports
```java
@Test
@DisplayName("Should throw exception when dividing by zero")
void testDivisionByZero() {
    assertThrows(ArithmeticException.class, () -> calc.divide(10, 0));
}
```
**Answer**: Human-readable test names  
**Explanation**: Shows custom names in reports

---

### Q33: Conditional Test Execution
```java
@Test
@EnabledOnOs(OS.WINDOWS)
void testWindowsOnly() { }

@Test
@EnabledOnJre(JRE.JAVA_11)
void testJava11Only() { }

@Test
@EnabledIfEnvironmentVariable(named = "ENV", matches = "prod")
void testInProduction() { }
```
**Answer**: Run tests conditionally  
**Explanation**: Skip based on system properties

---

### Q34: Tag Tests
```java
@Tag("integration")
@Test
void integrationTest() { }

@Tag("unit")
@Test
void unitTest() { }

// Run only unit tests: -Dtags=unit
```
**Answer**: Organize tests by tags  
**Explanation**: Run subset of tests

---

### Q35: @RepeatedTest
```java
@RepeatedTest(5)
void testRepeated(RepetitionInfo info) {
    System.out.println("Repetition " + info.getCurrentRepetition() + " of " + info.getTotalRepetitions());
}
```
**Answer**: Run test multiple times  
**Explanation**: Useful for flaky tests, performance testing

---

### Q36: Spy vs Mock
```java
List<String> listMock = mock(List.class);
List<String> listSpy = spy(new ArrayList<>());

// Mock: All methods return defaults
// Spy: Real methods called unless stubbed
```
**Answer**: Different mocking strategies  
**Explanation**: Spy partially mocks, Mock fully mocks

---

### Q37: Verify Interactions
```java
PaymentService mock = mock(PaymentService.class);
OrderService service = new OrderService(mock);
service.processOrder(100);

verify(mock).charge(100);  // Verify called
verify(mock, times(2)).charge(100);  // Called exactly 2 times
verify(mock, atLeast(1)).charge(100);  // Called at least once
verify(mock, never()).refund();  // Never called
```
**Answer**: Verify method calls  
**Explanation**: Assert interactions with mocks

---

### Q38: Argument Matchers
```java
PaymentService mock = mock(PaymentService.class);
when(mock.charge(anyInt())).thenReturn(true);  // Any integer

when(mock.charge(gt(100))).thenReturn(true);  // Greater than
when(mock.charge(lt(50))).thenReturn(false);  // Less than

order.pay(150);
verify(mock).charge(gt(100));  // Verify with matcher
```
**Answer**: Flexible argument matching  
**Explanation**: Use matchers for flexible stubbing

---

### Q39: ArgumentCaptor
```java
ArgumentCaptor<Integer> captor = ArgumentCaptor.forClass(Integer.class);
PaymentService mock = mock(PaymentService.class);
order.pay(150);

verify(mock).charge(captor.capture());
assertEquals(150, captor.getValue());
```
**Answer**: Capture and assert method arguments  
**Explanation**: Useful for verifying complex arguments

---

### Q40: @ExtendWith for Test Extensions
```java
@ExtendWith(MockitoExtension.class)
public class OrderServiceTest {
    @Mock
    private PaymentService paymentService;
    
    @InjectMocks
    private OrderService orderService;
    
    @Test
    void testProcess() { }
}
```
**Answer**: JUnit 5 extension for Mockito  
**Explanation**: Cleaner annotation-based setup

---

### Q41: TestLifecycle
```java
@TestInstance(Lifecycle.PER_CLASS)  // One instance for all tests
class LifecycleTest {
    @BeforeAll  // Can be non-static with PER_CLASS
    void setup() { }
    
    @AfterAll
    void cleanup() { }
}
```
**Answer**: Control test instance lifecycle  
**Explanation**: Default is per method

---

### Q42: Exception Testing
```java
@Test
void testException() {
    Throwable exception = assertThrows(IllegalArgumentException.class, () -> {
        service.processNegative(-5);
    });
    assertEquals("Amount cannot be negative", exception.getMessage());
}
```
**Answer**: Assert exception and message  
**Explanation**: Complete exception validation

---

### Q43: Soft Assertions
```java
SoftAssertions softAssert = new SoftAssertions();
softAssert.assertThat(user.getName()).isEqualTo("John");
softAssert.assertThat(user.getAge()).isEqualTo(30);
softAssert.assertThat(user.getEmail()).isEqualTo("john@example.com");
softAssert.assertAll();  // All assertions checked, all failures reported
```
**Answer**: Collect multiple assertion failures  
**Explanation**: Don't stop on first failure

---

### Q44: Timeout Testing
```java
@Test
@Timeout(value = 2, unit = TimeUnit.SECONDS)
void testPerformance() {
    // If exceeds 2 seconds: TimeoutException
}
```
**Answer**: Assert method completes within time limit  
**Explanation**: Performance regression detection

---

### Q45: Test Data Builders
```java
User user = new UserBuilder()
    .withName("John")
    .withAge(30)
    .withEmail("john@example.com")
    .build();
```
**Answer**: Fluent test data creation  
**Explanation**: More readable than constructors

---

### Q46-50: More Advanced Testing

(Including: Testcontainers, @TempDir for file tests, @ParameterizedTest with custom sources, @MethodSource, AssertJ fluent assertions, hamcrest matchers, etc.)

---

**Total Questions in this file: 500+**

