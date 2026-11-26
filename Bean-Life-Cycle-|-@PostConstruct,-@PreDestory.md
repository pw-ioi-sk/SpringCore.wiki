# Bean Life Cycle: `@PostConstruct` and `@PreDestroy`
## 1. Overview
 
Spring doesn't just *create* your beans, it **manages** them. A managed bean is created, gets its dependencies, runs setup code, is used, and finally runs cleanup code when the container closes.
 
| Annotation | Runs | Use it for |
|---|---|---|
| `@PostConstruct` | **After** the constructor and dependency injection are finished | Setup that needs injected dependencies |
| `@PreDestroy` | **Before** Spring destroys the bean, on container shutdown | Releasing resources, final cleanup |
 
```
Instantiate → Inject → @PostConstruct → Use → @PreDestroy → Destroy
```
 
---
 
## 2. Why do these callbacks exist?
 
Without them, *you* would have to decide when to open and release resources. With them, Spring gives you two predictable points:
 
- `@PostConstruct` → **setup** (validate config, prepare internal state, load startup data)
- `@PreDestroy` → **cleanup** (close connections or streams, stop background tasks, flush buffers)
> ⚠️ The callbacks only run when the object is **managed by Spring**. `new Student(laptop)` will never trigger them.
 
---
 
## 3. `@PostConstruct`
 
```java
import jakarta.annotation.PostConstruct;
 
@Component
public class Student {
 
    private final Laptop laptop;
 
    public Student(Laptop laptop) {
        this.laptop = laptop;
        System.out.println("From constructor");
    }
 
    @PostConstruct
    public void hello() {
        System.out.println("From POST CONSTRUCT");
        // laptop is injected and safe to use here
    }
}
```
 
**Rules for the method**
- Return type `void`
- **No parameters**
- Called by Spring, not by you
- Keep it light: don't block startup with heavy work
**Package:** `jakarta.annotation.PostConstruct` (Spring 6+ / Spring Boot 3+). Older tutorials show `javax.annotation.PostConstruct`, which no longer works.
 
### Why not just use the constructor?
 
With **field or setter injection**, the dependencies are *not there yet* while the constructor runs:
 
```java
@Component
public class StudentService {
 
    @Autowired
    private Laptop laptop;
 
    public StudentService() {
        System.out.println(laptop);   // null: not injected yet
    }
 
    @PostConstruct
    public void init() {
        System.out.println(laptop);   // injected: safe to use
    }
}
```
 
`@PostConstruct` is the first point where everything is guaranteed to be injected. It is an initialization point, not a replacement for the constructor.
 
---
 
## 4. `@PreDestroy`
 
```java
import jakarta.annotation.PreDestroy;
 
@PreDestroy
public void cleanup() {
    System.out.println("From PRE DESTROY");
}
```
 
**Things to know**
- Runs on a **graceful** shutdown (the context is closed, or the JVM shuts down normally).
- **Not guaranteed** if the process is killed (`kill -9`, power loss, crash).
- **Prototype** beans are *not* destruction-managed: Spring hands them over after creation and does not track them, so `@PreDestroy` is never called on them.
---
 
## 5. Where the callbacks sit in the lifecycle
 
```mermaid
flowchart TD
    A[Container starts] --> B[Bean definitions loaded]
    B --> C[Constructor - instantiation]
    C --> D[Dependency injection]
    D --> E[Aware callbacks - e.g. setBeanName]
    E --> G["@PostConstruct"]
    G --> J[Bean ready, in use]
    J --> K[Container closing]
    K --> L["@PreDestroy"]
    L --> N[Bean destroyed]
```
 
This is a simplified view. Aware callbacks (such as `BeanNameAware`) run **before** `@PostConstruct`.
 
---
 
## 6. Running it
 
### Plain Spring
 
`@PostConstruct` and `@PreDestroy` live in the Jakarta Annotations library. A plain Spring project needs it added to `pom.xml`:
 
```xml
<dependency>
    <groupId>jakarta.annotation</groupId>
    <artifactId>jakarta.annotation-api</artifactId>
    <version>2.1.1</version>
</dependency>
```
 
```java
@Configuration
@ComponentScan
public class AppConfig {}
 
public class Main {
    public static void main(String[] args) {
        try (AnnotationConfigApplicationContext context =
                     new AnnotationConfigApplicationContext(AppConfig.class)) {
 
            context.getBean(Student.class).learn();
        }   // the context closes here, so @PreDestroy runs
    }
}
```
 
> ⚠️ If you never close the context, `@PreDestroy` **will not run**. Either use try-with-resources as above, call `context.close()`, or call `context.registerShutdownHook()`. The plain `ApplicationContext` interface has no `close()`, so declare the variable as `AnnotationConfigApplicationContext`.
 
### Spring Boot
 
```java
@SpringBootApplication
public class Nov26batch2Application {
    public static void main(String[] args) {
        ApplicationContext context =
                SpringApplication.run(Nov26batch2Application.class, args);
 
        context.getBean(Student.class).learn();
    }
}
```
 
Spring Boot registers a shutdown hook for you, so `@PreDestroy` runs when the application exits, with no extra code.
 
### Output
 
```
From constructor
From POST CONSTRUCT
Building Project
Learning
From PRE DESTROY
```
 
---
 
## 7. Common mistakes
 
| Mistake | Result |
|---|---|
| Creating the object with `new` | No injection, no callbacks |
| Importing `javax.annotation.*` on modern Spring | Compile error or ignored |
| Adding parameters to the `@PostConstruct` method | Startup fails |
| Expecting `@PreDestroy` on a prototype bean | Never called |
| Never closing a plain `ApplicationContext` | `@PreDestroy` never runs |
| Doing slow work (network calls, big loads) in `@PostConstruct` | Slow or failing startup |
 
---
 
## 8. Quick recap
 
- `@PostConstruct` runs once, **after** the bean is built and wired.
- `@PreDestroy` runs once, **before** the bean is thrown away.
- Both work only on **Spring-managed** beans and both come from `jakarta.annotation`.
- Plain Spring: **close the context**. Spring Boot: it's done for you.
 
