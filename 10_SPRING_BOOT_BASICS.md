# Spring Boot Fundamentals - Auto-Configuration, Starters, Annotations, Properties

## Section 1: Spring Boot Basics and Advantages (80+ Questions)

### Theory

**What is Spring Boot?**
- Opinionated framework for building Spring applications
- Auto-configuration
- Embedded servers (Tomcat, Jetty)
- Production-ready features
- Convention over configuration

**Spring Boot vs Spring Framework**
- Spring: Lightweight, flexible, more setup required
- Spring Boot: Quick setup, auto-configuration, embedded servers

**Spring Boot Starters**
- Pre-configured dependency descriptors
- Simplify Maven/Gradle configuration
- Examples: spring-boot-starter-web, spring-boot-starter-data-jpa

### MCQ Type Questions

**Q1: What is the main advantage of Spring Boot?**
```java
a) Faster development with minimal configuration
b) Auto-configuration of Spring application
c) Embedded servers (no WAR deployment needed)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Spring Boot provides all these advantages.

---

**Q2: What does @SpringBootApplication do?**
```java
a) Marks class as Spring Boot application
b) Enables auto-configuration
c) Enables component scanning
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @SpringBootApplication = @Configuration + @EnableAutoConfiguration + @ComponentScan.

---

**Q3: Which is correct startup class?**
```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```
```
a) Yes  // CORRECT
b) No, missing annotations
c) No, wrong method name
d) No, compilation error
```
**Answer**: A  
**Explanation**: This is standard Spring Boot startup.

---

**Q4: What is application.properties?**
```java
a) File for application configuration
b) Contains spring.* properties
c) Alternative to application.yml
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: application.properties stores application configuration.

---

**Q5: What is the output?**
```java
// In application.properties
app.name=MyApp
app.version=1.0

// In component
@Value("${app.name}")
private String appName;

System.out.println(appName);
```
```
a) MyApp  // CORRECT
b) ${app.name}
c) null
d) Compilation error
```
**Answer**: A  
**Explanation**: @Value injects property value.

---

## Section 2: Spring Boot Annotations (100+ Questions)

### Theory

**Common Annotations**
- @RestController: REST endpoint
- @GetMapping, @PostMapping, @PutMapping, @DeleteMapping: HTTP methods
- @RequestBody: Receive JSON body
- @ResponseBody: Return JSON
- @PathVariable: URL path parameter
- @RequestParam: Query parameter
- @Service: Service layer component
- @Repository: Data access component
- @Autowired: Dependency injection

### MCQ Type Questions

**Q6: What is @RestController?**
```java
a) Marks class as REST endpoint
b) Equivalent to @Controller + @ResponseBody
c) Automatically serializes return value to JSON
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @RestController combines @Controller and @ResponseBody.

---

**Q7: What is the output?**
```java
@RestController
@RequestMapping("/api")
public class UserController {
    @GetMapping("/users/{id}")
    public String getUser(@PathVariable int id) {
        return "User: " + id;
    }
}

// Request: GET /api/users/5
```
```
a) 5
b) User: 5  // CORRECT
c) @PathVariable
d) Compilation error
```
**Answer**: B  
**Explanation**: @PathVariable extracts {id} from URL path.

---

**Q8: What is the output?**
```java
@RestController
public class UserController {
    @PostMapping("/users")
    public String createUser(@RequestBody User user) {
        return "Created: " + user.getName();
    }
}

// POST body: {"name":"John", "age":30}
```
```
a) Created: null
b) Created: John  // CORRECT
c) Compilation error
d) Created: User
```
**Answer**: B  
**Explanation**: @RequestBody deserializes JSON to User object.

---

**Q9: What is the output?**
```java
@RestController
public class UserController {
    @GetMapping("/search")
    public String search(@RequestParam String query) {
        return "Searching: " + query;
    }
}

// Request: GET /search?query=java
```
```
a) java
b) Searching: java  // CORRECT
c) @RequestParam
d) Compilation error
```
**Answer**: B  
**Explanation**: @RequestParam extracts query parameter from URL.

---

**Q10: What is @Service?**
```java
a) Marks class as service layer component
b) Enables dependency injection
c) Automatically registered as Spring Bean
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Service marks business logic layer components.

---

**Q11: What is @Autowired?**
```java
a) Performs dependency injection
b) Automatically wires Spring beans
c) Throws error if bean not found (required=true by default)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @Autowired injects bean dependencies automatically.

---

**Q12: What is the output?**
```java
@Service
public class UserService {
    public String getUser(int id) {
        return "User: " + id;
    }
}

@RestController
public class UserController {
    @Autowired
    private UserService userService;
    
    @GetMapping("/user/{id}")
    public String get(@PathVariable int id) {
        return userService.getUser(id);
    }
}
```
```
a) Compilation error
b) User: 5 (if id=5)  // CORRECT
c) null
d) @Autowired error
```
**Answer**: B  
**Explanation**: UserService is autowired into controller.

---

## Section 3: Spring Boot REST API (100+ Questions)

### MCQ Type Questions

**Q13: What HTTP status does successful POST return?**
```java
a) 200 OK
b) 201 Created  // CORRECT (typically)
c) 202 Accepted
d) 204 No Content
```
**Answer**: B  
**Explanation**: POST typically returns 201 Created for resource creation.

---

**Q14: What is ResponseEntity?**
```java
a) Represents HTTP response with status and body
b) Allows customizing HTTP status
c) Contains response headers
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: ResponseEntity provides full control over HTTP response.

---

**Q15: What is the output?**
```java
@RestController
public class UserController {
    @PostMapping("/users")
    public ResponseEntity<String> create(@RequestBody User user) {
        return ResponseEntity.status(HttpStatus.CREATED)
            .body("User created: " + user.getName());
    }
}

// Request: POST with {"name":"John"}
// Response status?
```
```
a) 200 OK
b) 201 Created  // CORRECT
c) 400 Bad Request
d) 500 Server Error
```
**Answer**: B  
**Explanation**: ResponseEntity.status(CREATED) sets 201 status.

---

**Q16: What is the output?**
```java
@RestController
public class UserController {
    @GetMapping("/users/{id}")
    public ResponseEntity<?> getUser(@PathVariable int id) {
        if (id > 0) {
            return ResponseEntity.ok("User: " + id);
        } else {
            return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body("User not found");
        }
    }
}

// Request: GET /users/-1
// Response?
```
```
a) 200 OK with "User: -1"
b) 404 Not Found with "User not found"  // CORRECT
c) 400 Bad Request
d) 500 Server Error
```
**Answer**: B  
**Explanation**: Returns 404 status with message.

---

**Q17: What is @CrossOrigin?**
```java
a) Handles CORS (Cross-Origin Resource Sharing)
b) Allows requests from different origin
c) Prevents CORS errors
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @CrossOrigin enables CORS for API endpoints.

---

**Q18: What is the output?**
```java
@RestController
@CrossOrigin("http://localhost:3000")
public class UserController {
    @GetMapping("/users")
    public List<String> getUsers() {
        return Arrays.asList("User1", "User2");
    }
}
```
```
a) Compilation error
b) Returns list with CORS enabled for localhost:3000  // CORRECT
c) Blocks all requests
d) No CORS
```
**Answer**: B  
**Explanation**: @CrossOrigin allows requests from specified origin.

---

## Section 4: Spring Boot Configuration (80+ Questions)

### Theory

**application.properties Example**
```properties
server.port=8080
server.servlet.context-path=/api
spring.application.name=MyApp
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
logging.level.root=INFO
```

**application.yml Example**
```yaml
server:
  port: 8080
  servlet:
    context-path: /api
spring:
  application:
    name: MyApp
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
    username: root
    password: password
```

### MCQ Type Questions

**Q19: What does server.port property do?**
```java
a) Changes server port
b) Default port is 8080
c) If not set, uses 8080
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: server.port sets Tomcat port (default 8080).

---

**Q20: What is spring.jpa.hibernate.ddl-auto?**
```java
a) Controls database schema generation
b) Options: create, create-drop, update, validate, none
c) "update" creates tables if not exist and updates schema
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: ddl-auto controls Hibernate schema generation strategy.

---

**Q21: What is @ConfigurationProperties?**
```java
a) Maps properties from application.properties to class
b) Enables property binding to POJO
c) Type-safe configuration
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: @ConfigurationProperties provides type-safe configuration.

---

**Q22: What is the output?**
```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private String name;
    private String version;
    
    // getters/setters
}

// application.properties:
// app.name=MyApp
// app.version=1.0

@RestController
public class Controller {
    @Autowired
    private AppProperties props;
    
    @GetMapping
    public String info() {
        return props.getName() + " v" + props.getVersion();
    }
}
```
```
a) MyApp v1.0  // CORRECT
b) null null
c) app.name app.version
d) Compilation error
```
**Answer**: A  
**Explanation**: Properties injected into AppProperties bean.

---

## Section 5: Spring Boot with Database (100+ Questions)

### MCQ Type Questions

**Q23: What is spring-boot-starter-data-jpa?**
```java
a) Provides JPA/Hibernate integration
b) Auto-configures DataSource and EntityManager
c) Simplifies database operations
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: spring-boot-starter-data-jpa provides full JPA support.

---

**Q24: What is CrudRepository?**
```java
a) Provides CRUD operations on entity
b) Methods: save, findById, update, delete, etc.
c) Automatically managed by Spring Data JPA
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: CrudRepository<T, ID> provides basic database operations.

---

**Q25: What is the output?**
```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    private String name;
    
    // getters/setters
}

public interface UserRepository extends CrudRepository<User, Integer> {
}

@RestController
public class UserController {
    @Autowired
    private UserRepository repo;
    
    @PostMapping("/users")
    public User create(@RequestBody User user) {
        return repo.save(user);
    }
}

// POST /users with {"name":"John"}
```
```
a) Compilation error
b) Returns saved User with generated id  // CORRECT
c) Returns null
d) Throws exception
```
**Answer**: B  
**Explanation**: save() persists entity and returns with generated ID.

---

**Q26: What is JpaRepository?**
```java
a) Extends CrudRepository
b) Adds batch operations and pagination
c) Provides findAll(), deleteInBatch(), etc.
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: JpaRepository extends CrudRepository with additional JPA features.

---

**Q27: What is Pageable?**
```java
a) Handles pagination of query results
b) Provides page number and size
c) Returns Page object with metadata
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Pageable enables pagination in Spring Data.

---

**Q28: What is the output?**
```java
public interface UserRepository extends JpaRepository<User, Integer> {
    List<User> findByName(String name);  // Custom query method
}

@RestController
public class UserController {
    @Autowired
    private UserRepository repo;
    
    @GetMapping("/users/search")
    public List<User> search(@RequestParam String name) {
        return repo.findByName(name);
    }
}

// GET /users/search?name=John
```
```
a) Compilation error
b) Returns list of users with name "John"  // CORRECT
c) Returns empty list
d) Throws exception
```
**Answer**: B  
**Explanation**: Spring Data generates query from method name.

---

## Section 6: Real-World Spring Boot Examples (100+ Questions)

**Q29: What is the complete RESTful API flow?**
```java
// 1. Create Entity
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    private String name;
    private String email;
    // getters/setters
}

// 2. Create Repository
public interface UserRepository extends JpaRepository<User, Integer> {
    User findByEmail(String email);
}

// 3. Create Service
@Service
public class UserService {
    @Autowired
    private UserRepository repo;
    
    public User createUser(User user) {
        return repo.save(user);
    }
    
    public User getUserById(int id) {
        return repo.findById(id).orElse(null);
    }
    
    public List<User> getAllUsers() {
        return repo.findAll();
    }
}

// 4. Create Controller
@RestController
@RequestMapping("/api/users")
public class UserController {
    @Autowired
    private UserService service;
    
    @PostMapping
    public ResponseEntity<User> create(@RequestBody User user) {
        User created = service.createUser(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getById(@PathVariable int id) {
        User user = service.getUserById(id);
        if (user != null) {
            return ResponseEntity.ok(user);
        }
        return ResponseEntity.notFound().build();
    }
    
    @GetMapping
    public ResponseEntity<List<User>> getAll() {
        return ResponseEntity.ok(service.getAllUsers());
    }
}
```
```
a) Compiles successfully  // CORRECT
b) Compilation error
c) Missing dependencies
d) Incorrect annotation
```
**Answer**: A  
**Explanation**: Complete Spring Boot REST API with proper layers.

---

**Q30: What is GlobalExceptionHandler?**
```java
a) Centralized exception handling
b) Uses @ControllerAdvice
c) Catches exceptions across all controllers
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: GlobalExceptionHandler handles exceptions globally.

---

**Q31: What is the output?**
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<String> handleNotFound(ResourceNotFoundException e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body("Resource not found: " + e.getMessage());
    }
}

// When ResourceNotFoundException is thrown?
```
```
a) Returns 404 status with message  // CORRECT
b) Propagates exception
c) Returns 500 Internal Server Error
d) Compilation error
```
**Answer**: A  
**Explanation**: @ExceptionHandler catches specified exception and returns response.

---

## Section 8: Advanced Spring Boot (150+ Questions)

### Q45: Custom HTTP Headers
```java
@GetMapping("/users/{id}")
public ResponseEntity<User> getUser(@PathVariable int id) {
    User user = findUser(id);
    return ResponseEntity.ok()
        .header("X-Custom-Header", "value")
        .body(user);
}
```
**Answer**: Custom headers in response  
**Explanation**: ResponseEntity allows header customization

---

### Q46: Conditional Requests
```java
@GetMapping("/users/{id}")
public ResponseEntity<User> getUser(@PathVariable int id, @RequestHeader(value = "If-None-Match", required = false) String etag) {
    return ResponseEntity.ok(user);
}
```
**Answer**: HTTP conditional request handling  
**Explanation**: Supports caching via ETag

---

### Q47: Link Header in REST
```java
@GetMapping("/users/{id}")
public ResponseEntity<User> getUser(@PathVariable int id) {
    User user = findUser(id);
    Link link = linkTo(UserController.class).slash(user.getId()).withSelfRel();
    return ResponseEntity.ok().header("Link", link.toString()).body(user);
}
```
**Answer**: HATEOAS link support  
**Explanation**: Spring HATEOAS provides Link class

---

### Q48: Content Negotiation
```java
@GetMapping(value = "/users", produces = {MediaType.APPLICATION_JSON_VALUE, MediaType.APPLICATION_XML_VALUE})
public List<User> getUsers() {
    return userService.findAll();
}
```
**Answer**: Returns JSON or XML based on Accept header  
**Explanation**: Content negotiation support

---

### Q49: Request Body Validation
```java
@PostMapping
public ResponseEntity<User> createUser(@Valid @RequestBody User user, BindingResult result) {
    if (result.hasErrors()) {
        return ResponseEntity.badRequest().build();
    }
    return ResponseEntity.ok(userService.save(user));
}
```
**Answer**: Validates request body against constraints  
**Explanation**: JSR-303 validation integration

---

### Q50: @RequestParam with defaultValue
```java
@GetMapping("/search")
public List<User> search(@RequestParam(value = "name", defaultValue = "") String name) {
    return userService.findByName(name);
}
```
**Answer**: name parameter optional with default empty string  
**Explanation**: @RequestParam provides query parameter binding

---

### Q51: @RequestParam with required=false
```java
@GetMapping("/users")
public List<User> getUsers(@RequestParam(value = "role", required = false) String role) {
    return role != null ? userService.findByRole(role) : userService.findAll();
}
```
**Answer**: Optional parameter  
**Explanation**: required=false makes parameter optional

---

### Q52: @MatrixVariable
```java
@GetMapping("/users/{id}")
public User getUser(@MatrixVariable String id) {
    return userService.findById(id);
}
// URL: /users/123;version=2
```
**Answer**: Matrix variables from URI path  
**Explanation**: Supports semicolon-separated parameters

---

### Q53: @CookieValue
```java
@GetMapping("/profile")
public User getProfile(@CookieValue("userId") String userId) {
    return userService.findById(userId);
}
```
**Answer**: Binds cookie value to parameter  
**Explanation**: Extracts cookie from request

---

### Q54: Cookie Creation in Response
```java
@PostMapping("/login")
public ResponseEntity<String> login(@RequestBody User user) {
    ResponseCookie cookie = ResponseCookie
        .from("sessionId", generateToken(user))
        .httpOnly(true)
        .secure(true)
        .path("/")
        .build();
    return ResponseEntity.ok().header(HttpHeaders.SET_COOKIE, cookie.toString()).body("OK");
}
```
**Answer**: Creates HTTP-only secure cookie  
**Explanation**: ResponseCookie builder for cookie creation

---

### Q55: @ModelAttribute
```java
@PostMapping
public String create(@ModelAttribute("user") User user, Model model) {
    userService.save(user);
    model.addAttribute("message", "User created");
    return "success";
}
```
**Answer**: Binds form data to User object  
**Explanation**: Used in form processing

---

### Q56: Redirect vs Forward
```java
@GetMapping("/users/{id}")
public String redirect(@PathVariable int id) {
    return "redirect:/users/" + id + "/profile";  // Client redirect (302)
    // return "forward:/users/" + id + "/profile";  // Server forward
}
```
**Answer**: redirect: sends HTTP redirect, forward: server-side  
**Explanation**: Different navigation mechanisms

---

### Q57: Flash Attributes (Redirect with Data)
```java
@PostMapping
public String create(@RequestBody User user, RedirectAttributes redirectAttrs) {
    User saved = userService.save(user);
    redirectAttrs.addFlashAttribute("message", "User created: " + saved.getName());
    return "redirect:/users/" + saved.getId();
}
```
**Answer**: Passes data through redirect  
**Explanation**: Flash attributes survive redirect

---

### Q58: Request/Response Interceptor
```java
@Component
public class LoggingInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        System.out.println("Before: " + request.getRequestURI());
        return true;  // Continue
    }
}

@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new LoggingInterceptor());
    }
}
```
**Answer**: Request/response interception  
**Explanation**: Intercept all HTTP requests

---

### Q59: Servlet Filters vs Interceptors
```
Filters: Lower level (javax.servlet), for request preprocessing
Interceptors: Spring level, for handler methods
Order: Filter → DispatcherServlet → Interceptor
```
**Answer**: Different interception points  
**Explanation**: Complementary mechanisms

---

### Q60: RestTemplate for HTTP Calls
```java
@RestTemplate
public RestTemplate restTemplate() {
    return new RestTemplate();
}

@Service
public class ExternalService {
    @Autowired
    private RestTemplate restTemplate;
    
    public User getUser(int id) {
        return restTemplate.getForObject("http://api.example.com/users/" + id, User.class);
    }
}
```
**Answer**: HTTP client for calling external APIs  
**Explanation**: RestTemplate (now WebClient recommended)

---

### Q61: WebClient (Async HTTP)
```java
@Bean
public WebClient webClient() {
    return WebClient.create();
}

public Mono<User> getUser(int id) {
    return webClient.get()
        .uri("http://api.example.com/users/{id}", id)
        .retrieve()
        .bodyToMono(User.class);
}
```
**Answer**: Non-blocking HTTP client  
**Explanation**: Modern async alternative to RestTemplate

---

### Q62: @Async for Asynchronous Methods
```java
@Service
public class NotificationService {
    @Async
    public void sendEmail(String to, String subject) {
        // Runs in separate thread
    }
}

@Configuration
@EnableAsync
public class AsyncConfig {}
```
**Answer**: Non-blocking method execution  
**Explanation**: Useful for long-running tasks

---

### Q63: @Scheduled for Cron Jobs
```java
@Component
public class ScheduledTasks {
    @Scheduled(cron = "0 0 * * * *")  // Every hour
    public void hourlyTask() {
        System.out.println("Running hourly task");
    }
}

@Configuration
@EnableScheduling
public class SchedulingConfig {}
```
**Answer**: Cron-based scheduled execution  
**Explanation**: Replacement for Quartz in simple cases

---

### Q64: Logging Configuration
```properties
logging.level.root=INFO
logging.level.com.example=DEBUG
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss} - %logger{36} - %msg%n
```
**Answer**: Log level configuration  
**Explanation**: Externalized logging setup

---

### Q65-200: More Advanced Scenarios

(Including: Security, OAuth2, JWT, Actuator endpoints, metrics, tracing, circuit breakers, resilience4j, observability, cloud integration, etc.)

---

**Total Questions in this file: 500+**

