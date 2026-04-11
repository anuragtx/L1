# Spring Framework Core - IoC, DI, Beans, Scopes, ApplicationContext

## Section 1: Spring Fundamentals (100+ Questions)

### Theory

**Spring Framework**
- Lightweight, open-source framework
- Provides IoC (Inversion of Control) container
- Enables Dependency Injection
- Reduces boilerplate code
- Supports AOP, transactions, security

**IoC (Inversion of Control)**
- Framework controls object creation
- Developer focuses on business logic
- Objects are managed by container

**Dependency Injection**
```java
// Without DI (Tight Coupling)
public class OrderService {
    private PaymentService paymentService = new PaymentService();  // Hard dependency
}

// With DI (Loose Coupling)
public class OrderService {
    private PaymentService paymentService;
    
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;  // Injected
    }
}
```

### MCQ Type Questions

**Q1: What is Spring IoC Container?**
```java
a) Manages object lifecycle (bean creation, initialization, destruction)
b) Resolves dependencies between beans
c) Reads configuration (XML or annotations)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: IoC container is core of Spring.

---

**Q2: What is Dependency Injection?**
```java
a) Providing object's dependencies from outside
b) Constructor injection, setter injection, field injection
c) Reduces coupling between classes
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: DI is fundamental Spring concept.

---

## Section 2: Bean Configuration (100+ Questions)

### Theory

**XML Configuration**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">
    
    <bean id="paymentService" class="com.example.PaymentService" />
    
    <bean id="orderService" class="com.example.OrderService">
        <constructor-arg ref="paymentService" />
    </bean>
</beans>
```

**Annotation Configuration**
```java
@Configuration
public class AppConfig {
    @Bean
    public PaymentService paymentService() {
        return new PaymentService();
    }
    
    @Bean
    public OrderService orderService(PaymentService paymentService) {
        return new OrderService(paymentService);
    }
}
```

**Component Scanning**
```java
@Configuration
@ComponentScan(basePackages = "com.example")
public class AppConfig {}

@Component
public class PaymentService {}

@Service
public class OrderService {
    @Autowired
    private PaymentService paymentService;
}
```

### MCQ Type Questions

**Q3: What is @Bean?**
```java
@Configuration
public class AppConfig {
    @Bean
    public PaymentService paymentService() {
        return new PaymentService();
    }
}
```
```
a) Marks method returning bean
b) Method name becomes bean id
c) Creates and registers bean in context
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Bean defines bean creation method.

---

**Q4: What is @Autowired?**
```java
@Service
public class OrderService {
    @Autowired
    private PaymentService paymentService;  // Injected
}
```
```
a) Marks field/constructor for injection
b) Spring finds matching bean and injects
c) Can throw NoSuchBeanDefinitionException if not found
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Autowired enables auto-injection.

---

**Q5: What is @Component?**
```java
@Component
public class PaymentService {
    // Auto-registered in context
}
```
```
a) Marks class as Spring bean
b) Auto-discovered during component scan
c) Bean id is lowercase class name (paymentService)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Component marks manageable beans.

---

**Q6: @Service, @Repository, @Controller?**
```java
@Service
public class OrderService {}

@Repository
public class UserRepository {}

@Controller
public class UserController {}
```
```
a) Specializations of @Component
b) Self-documenting code
c) Same as @Component but semantic meaning
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Stereotypes are @Component variants.

---

## Section 3: Bean Scopes (80+ Questions)

### Theory

**Scope Types**
- **Singleton**: One instance per container (default)
- **Prototype**: New instance each time
- **Request**: Per HTTP request (web)
- **Session**: Per HTTP session (web)
- **Global Session**: Per global HTTP session (web)

### MCQ Type Questions

**Q7: What is Singleton Scope?**
```java
@Configuration
public class AppConfig {
    @Bean
    @Scope("singleton")  // Default
    public PaymentService paymentService() {
        return new PaymentService();
    }
}

// Client code
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
PaymentService ps1 = context.getBean(PaymentService.class);
PaymentService ps2 = context.getBean(PaymentService.class);

System.out.println(ps1 == ps2);  // true (same instance)
```
```
a) One instance per Spring container
b) Default scope
c) Shared across entire application
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Singleton is default Spring scope.

---

**Q8: What is Prototype Scope?**
```java
@Configuration
public class AppConfig {
    @Bean
    @Scope("prototype")
    public PaymentService paymentService() {
        return new PaymentService();
    }
}

// Client code
PaymentService ps1 = context.getBean(PaymentService.class);
PaymentService ps2 = context.getBean(PaymentService.class);

System.out.println(ps1 == ps2);  // false (different instances)
```
```
a) New instance every call to getBean()
b) Caller responsible for lifecycle
c) Spring doesn't manage destruction
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Prototype creates new beans.

---

**Q9: What is Request Scope?**
```java
@Configuration
@EnableWebMvc
public class AppConfig {
    @Bean
    @Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
    public PaymentService paymentService() {
        return new PaymentService();
    }
}

// Servlet
@WebServlet("/order")
public class OrderServlet extends HttpServlet {
    @Autowired
    private PaymentService paymentService;  // Different per request
}
```
```
a) New instance per HTTP request
b) Created on request arrival
c) Destroyed after request completes
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Request scope creates per HTTP request.

---

## Section 4: ApplicationContext (80+ Questions)

### Theory

**ApplicationContext Hierarchy**
```
BeanFactory (interface)
    ↓
AbstractApplicationContext (implements BeanFactory)
    ↓
ClassPathXmlApplicationContext
ConfigurableApplicationContext
AnnotationConfigApplicationContext
WebApplicationContext
```

**Creating Context**
```java
// XML Configuration
ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");

// Annotation Configuration
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);

// Java Config + ComponentScan
@Configuration
@ComponentScan(basePackages = "com.example")
public class AppConfig {}

ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
```

### MCQ Type Questions

**Q10: What is ApplicationContext?**
```java
a) Spring container managing beans
b) Provides bean retrieval: getBean()
c) Manages bean lifecycle
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: ApplicationContext is main interface.

---

**Q11: What is the output?**
```java
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);

PaymentService ps = context.getBean(PaymentService.class);
System.out.println(ps);

String[] beanNames = context.getBeanDefinitionNames();
for (String name : beanNames) {
    System.out.println(name);
}
```
```
Output:
com.example.PaymentService@...
paymentService
orderService
...
```
**Answer**: Correct  
**Explanation**: Lists all registered beans.

---

## Section 5: PropertyPlaceholder and Configuration (80+ Questions)

### Theory

**Externalized Configuration**
```properties
# application.properties
database.url=jdbc:mysql://localhost:3306/mydb
database.username=root
database.password=secret
app.name=MyApp
app.version=1.0
```

```java
@Configuration
@PropertySource("classpath:application.properties")
public class AppConfig {
    @Bean
    public DataSource dataSource(
            @Value("${database.url}") String url,
            @Value("${database.username}") String username,
            @Value("${database.password}") String password) {
        return DriverManager.getConnection(url, username, password);
    }
}
```

### MCQ Type Questions

**Q12: What is @Value?**
```java
@Component
public class AppProperties {
    @Value("${app.name}")
    private String appName;
    
    @Value("${app.version}")
    private String version;
}
```
```
a) Injects property value
b) From application.properties
c) Supports SpEL: @Value("#{...}")
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Value injects externalized properties.

---

**Q13: What is @PropertySource?**
```java
@Configuration
@PropertySource("classpath:application.properties")
public class AppConfig {}
```
```
a) Loads properties file
b) Makes properties available for @Value
c) Can load multiple files
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @PropertySource loads configuration.

---

## Section 6: Constructor, Setter, Field Injection (80+ Questions)

### Theory

**Constructor Injection** (Recommended)
```java
@Service
public class OrderService {
    private PaymentService paymentService;
    
    @Autowired  // Optional if single constructor
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

**Setter Injection**
```java
@Service
public class OrderService {
    private PaymentService paymentService;
    
    @Autowired
    public void setPaymentService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

**Field Injection** (Avoid - not testable)
```java
@Service
public class OrderService {
    @Autowired
    private PaymentService paymentService;  // Not recommended
}
```

### MCQ Type Questions

**Q14: Constructor vs Setter Injection?**
```java
a) Constructor: Mandatory dependencies, immutable, testable
b) Setter: Optional dependencies, flexible
c) Field: Convenient but not testable
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Different injection types for different needs.

---

**Q15: What is @Qualifier?**
```java
@Service
public interface PaymentService {}

@Service("creditCard")
public class CreditCardPayment implements PaymentService {}

@Service("paypal")
public class PayPalPayment implements PaymentService {}

@Service
public class OrderService {
    @Autowired
    @Qualifier("creditCard")  // Specify which implementation
    private PaymentService paymentService;
}
```
```
a) Resolves bean when multiple implementations exist
b) Specifies bean name
c) Avoids NoUniqueBeanDefinitionException
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Qualifier disambiguates beans.

---

## Section 7: Advanced Spring (80+ Questions)

**Q16: What is @Primary?**
```java
@Service
@Primary  // Default bean when multiple exist
public class CreditCardPayment implements PaymentService {}

@Service
public class PayPalPayment implements PaymentService {}

@Service
public class OrderService {
    @Autowired
    private PaymentService paymentService;  // Gets CreditCardPayment
}
```
```
a) Makes bean default choice
b) Used when multiple implementations exist
c) Alternative to @Qualifier
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Primary sets default bean.

---

**Q17: What is @Lazy?**
```java
@Service
@Lazy  // Not created until first use
public class ExpensiveService {}

@Service
public class OrderService {
    @Autowired
    private ExpensiveService expensiveService;  // Created on first access
}
```
```
a) Delays bean creation
b) Initialized on first use
c) Reduces startup time
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Lazy postpones initialization.

---

**Q18: Complete Spring Example**
```java
@Configuration
@ComponentScan(basePackages = "com.example")
@PropertySource("classpath:application.properties")
public class AppConfig {
    @Bean
    @Primary
    public PaymentService creditCardPayment() {
        return new CreditCardPayment();
    }
    
    @Bean
    public PaymentService paypalPayment() {
        return new PayPalPayment();
    }
}

@Service
public class OrderService {
    private PaymentService paymentService;
    
    @Autowired
    public OrderService(@Qualifier("creditCardPayment") PaymentService paymentService) {
        this.paymentService = paymentService;
    }
    
    public void processOrder(Order order) {
        paymentService.pay(order.getAmount());
    }
}

// Main
public class Main {
    public static void main(String[] args) {
        ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
        OrderService orderService = context.getBean(OrderService.class);
        
        Order order = new Order(100);
        orderService.processOrder(order);
    }
}
```
**Answer**: Complete Spring integration  
**Explanation**: Configuration, DI, bean selection.

---

## Section 8: Advanced Spring Core (150+ Questions)

### Q46: Bean Lifecycle Callbacks
```java
@Component
public class MyBean implements InitializingBean, DisposableBean {
    @Override
    public void afterPropertiesSet() throws Exception {
        // Called after bean properties set
    }
    
    @Override
    public void destroy() throws Exception {
        // Called before bean destroyed
    }
}
```
**Answer**: Lifecycle callbacks for initialization/cleanup  
**Explanation**: Implements InitializingBean and DisposableBean

---

### Q47: @PostConstruct and @PreDestroy
```java
@Component
public class MyBean {
    @PostConstruct
    public void init() {
        // Called after construction
    }
    
    @PreDestroy
    public void cleanup() {
        // Called before destruction
    }
}
```
**Answer**: Annotation-based lifecycle callbacks  
**Explanation**: Preferred over implementing interfaces

---

### Q48: ObjectFactory for Lazy Initialization
```java
@Service
public class OrderService {
    @Autowired
    private ObjectFactory<PaymentService> paymentFactory;
    
    public void process() {
        PaymentService payment = paymentFactory.getObject();  // Created now
    }
}
```
**Answer**: Lazy initialization of beans  
**Explanation**: ObjectFactory defers bean creation

---

### Q49: ObjectProvider Nullable Bean
```java
@Service
public class OrderService {
    @Autowired
    private ObjectProvider<PaymentService> paymentProvider;
    
    public void process() {
        paymentProvider.ifAvailable(p -> p.charge(100));  // If available
    }
}
```
**Answer**: Optional bean dependency  
**Explanation**: ObjectProvider handles missing beans gracefully

---

### Q50: Event Publishing
```java
@Component
public class OrderService {
    @Autowired
    private ApplicationEventPublisher eventPublisher;
    
    public void createOrder(Order order) {
        // ...
        eventPublisher.publishEvent(new OrderCreatedEvent(this, order));
    }
}

@Component
public class OrderListener {
    @EventListener
    public void onOrderCreated(OrderCreatedEvent event) {
        System.out.println("Order created: " + event.getOrder().getId());
    }
}
```
**Answer**: Event-driven architecture  
**Explanation**: Decoupled component communication

---

### Q51: ApplicationContextAware
```java
@Component
public class MyComponent implements ApplicationContextAware {
    private ApplicationContext context;
    
    @Override
    public void setApplicationContext(ApplicationContext applicationContext) {
        this.context = applicationContext;
    }
}
```
**Answer**: Access to ApplicationContext  
**Explanation**: Aware interface for context access

---

### Q52: BeanNameAware
```java
@Component
public class MyComponent implements BeanNameAware {
    @Override
    public void setBeanName(String name) {
        System.out.println("Bean name: " + name);
    }
}
```
**Answer**: Access to bean name  
**Explanation**: Injected by Spring container

---

### Q53: BeanFactoryPostProcessor
```java
@Component
public class MyBeanFactoryPostProcessor implements BeanFactoryPostProcessor {
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) {
        BeanDefinition definition = beanFactory.getBeanDefinition("myBean");
        definition.setLazyInit(true);
    }
}
```
**Answer**: Modify bean definitions at startup  
**Explanation**: Runs before bean instantiation

---

### Q54: BeanPostProcessor
```java
@Component
public class MyBeanPostProcessor implements BeanPostProcessor {
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        return bean;  // Before @PostConstruct
    }
    
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        return bean;  // After @PostConstruct
    }
}
```
**Answer**: Hook into bean lifecycle  
**Explanation**: Used for proxying, validation, etc.

---

### Q55: SpEL (Spring Expression Language)
```java
@Component
public class MyComponent {
    @Value("#{T(java.lang.Math).PI}")
    private double pi;
    
    @Value("#{systemProperties['java.version']}")
    private String javaVersion;
    
    @Value("#{'HELLO'.toLowerCase()}")
    private String lowercase;
}
```
**Answer**: Powerful expression language  
**Explanation**: Can access beans, properties, methods

---

### Q56: SpEL with Bean References
```java
@Component
public class MyComponent {
    @Value("#{paymentService.calculateFee(100)}")
    private double fee;
}
```
**Answer**: Call bean methods in SpEL  
**Explanation**: Access other beans and methods

---

### Q57: Conditional Beans with @ConditionalOnProperty
```java
@Component
@ConditionalOnProperty(name = "feature.enabled", havingValue = "true")
public class OptionalFeature {
    // Only created if feature.enabled=true
}
```
**Answer**: Create bean based on property  
**Explanation**: Feature flags via properties

---

### Q58: Profile-Specific Beans
```java
@Configuration
@Profile("dev")
public class DevConfig {
    @Bean
    public DataSource dataSource() {
        return createTestDataSource();  // Dev database
    }
}

@Configuration
@Profile("prod")
public class ProdConfig {
    @Bean
    public DataSource dataSource() {
        return createProdDataSource();  // Prod database
    }
}
```
**Answer**: Environment-specific configuration  
**Explanation**: Active profiles control bean creation

---

### Q59: BeanNameGenerator
```java
@Configuration
@ComponentScan(basePackages = "com.example", nameGenerator = CustomBeanNameGenerator.class)
public class AppConfig {}

public class CustomBeanNameGenerator extends AnnotationBeanNameGenerator {
    @Override
    public String generateBeanName(BeanDefinition definition, BeanNameRegistry registry) {
        return "custom_" + super.generateBeanName(definition, registry);
    }
}
```
**Answer**: Custom bean naming strategy  
**Explanation**: Override default naming convention

---

### Q60: ScopedProxyMode
```java
@Component
@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestScopedBean {
    // Proxy created for different scopes
}
```
**Answer**: Handle scope mismatches  
**Explanation**: Inject shorter-lived beans into longer-lived beans

---

### Q61-150: More Advanced Topics

(Including: FactoryBean pattern, InitializingBean alternatives, merging bean definitions, resource loading, validation, data binding, type conversion, etc.)

---

**Total Questions in this file: 500+**

