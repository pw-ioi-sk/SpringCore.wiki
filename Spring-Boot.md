# Spring Boot Introduction

>  notes, explained with the two projects built in class:
> - **`SpringBoot `**: hand-made project in IntelliJ (`org.example`): dependency injection + a REST endpoint
> - **`pwioi`**: project generated from **start.spring.io** (`com.pwioi.pwioi`): a minimal "Hello, World" REST API

## Table of Contents
1. [What is Spring Boot](#1-what-is-spring-boot)
2. [Differences between Spring and Spring Boot](#2-differences-between-spring-and-spring-boot)
3. [Spring Boot Overview: Pros and Cons](#3-spring-boot-overview-pros-and-cons)
4. [Approaches to create a Spring Boot application](#4-approaches-to-create-a-spring-boot-application)
5. [Spring Boot Starters](#5-introduction-to-spring-boot-starters)
6. [Quick revision](#6-quick-revision)

---

## 1. What is Spring Boot

**Spring Boot** is a framework built on top of the Spring Framework that lets you create a production-ready, runnable Spring application with almost no configuration. It gives you three main things:

| Feature | What it means | Where you see it in our code |
|---|---|---|
| **Auto-configuration** | Looks at the jars on your classpath and configures beans for you | Adding `spring-boot-starter-webmvc` is enough for Spring to set up the web layer. We never wrote any config |
| **Starters** | One dependency that pulls in a whole, version-matched set of libraries | `pom.xml` has a single `spring-boot-starter-webmvc` entry |
| **Embedded server** | Tomcat is packaged inside the app, so there is no separate server to install | `server.port=8080` in `application.properties` |

### The entry point

Both projects start from one class annotated with `@SpringBootApplication`.

**`pwioi`**: the simplest possible version

```java
package com.pwioi.pwioi;

@SpringBootApplication
public class PwioiApplication {
    public static void main(String[] args) {
        SpringApplication.run(PwioiApplication.class, args);
    }
}
```

**`SpringBoot `**: same idea, but we also grab a bean from the container

```java
package org.example;

@SpringBootApplication
public class Main {
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(Main.class, args);

        Student student = context.getBean(Student.class);   // ask the container for a bean
        student.learn();
    }
}
```

`SpringApplication.run(...)` does the heavy lifting:
1. Creates the **ApplicationContext** (the Spring container)
2. Scans for components, and applies auto-configuration
3. Starts the embedded Tomcat server (on port `8080` by default)

### What `@SpringBootApplication` really is

It is a shortcut for three annotations:

```java
@SpringBootConfiguration   // this class can define beans (a specialised @Configuration)
@EnableAutoConfiguration   // turn on Boot's classpath-based auto-configuration
@ComponentScan             // scan this package AND its sub-packages for @Component, @RestController...
public class Main { }
```

> **Important:** `@ComponentScan` starts from the package of the main class. In our project, `Main` is in `org.example`, so `Student`, `Laptop`, `User` and `HelloController` (all in `org.example`) are found automatically. A class placed in a package *outside* `org.example` would **not** be detected.

### Beans and Dependency Injection in our code

Spring manages objects called **beans**. Classes marked `@Component` (or `@RestController`, `@Service`, etc.) become beans, and Spring wires them together through the constructor:

```java
@Component
public class Laptop {
    public void building() {
        System.out.println("Building Project");
    }
}

@Component
public class Student {

    private Laptop laptop;

    public Student(Laptop laptop) {      // Spring injects the Laptop bean here
        this.laptop = laptop;
    }

    public void learn() {
        laptop.building();
        System.out.println("Learning");
    }
}
```

We never write `new Laptop()` or `new Student(...)`. Spring creates `Laptop`, sees that `Student` needs one, and passes it in. This is **Inversion of Control (IoC)** / **Dependency Injection (DI)**.

Output when `Main` runs:
```
Building Project
Learning
```

### A REST endpoint

**`pwioi`**

```java
@RestController
public class HelloController {
    @GetMapping("hello")
    public String hello() {
        return "Hello, World";
    }
}
```

`GET http://localhost:8080/hello` returns `Hello, World`.

**`SpringBoot `** returns an object, which Spring converts to JSON:

```java
@RestController
public class HelloController {

    private User user;

    public HelloController(User user) {   // constructor injection again
        this.user = user;
    }

    @GetMapping("/user")
    public User hello() {
        user.setName("swap");
        user.setId(21);
        return user;
    }
}
```

`GET http://localhost:8080/user` returns:
```json
{ "id": 21, "name": "swap" }
```

`@RestController` = `@Controller` + `@ResponseBody`, meaning the return value is written straight to the HTTP response body (as text or JSON) instead of being treated as a view name.

### Bean scope: `@Scope("prototype")`

```java
@Component
@Scope(value = "prototype")
public class User { ... }
```

By default every bean is a **singleton** (one shared instance). With `prototype`, Spring creates a **new instance each time the bean is requested** from the container.

> **Gotcha worth knowing:** `HelloController` is itself a singleton, so its constructor runs only once and receives just **one** `User`. That same `User` is reused for every request to `/user`; the prototype scope isn't re-applied per request. To get a fresh `User` on each call, either create it with `new User()` in the method, or inject an `ObjectProvider<User>` and call `getObject()`.

---

## 2. Differences between Spring and Spring Boot

**Spring Framework** is the core platform (IoC container, DI, MVC, data access...). It is powerful but you configure most of it yourself. **Spring Boot** sits on top of it and removes that setup work.

| | **Spring Framework** | **Spring Boot** |
|---|---|---|
| Purpose | Core framework providing DI, MVC, transactions, etc. | Opinionated layer that makes Spring quick to start |
| Configuration | Manual (XML or Java `@Configuration`) | Auto-configuration + sensible defaults |
| Dependencies | You pick every library **and** its compatible version | **Starters** + the parent POM manage versions |
| Server | Build a WAR and deploy to an external Tomcat | **Embedded** Tomcat; run as a plain Java app |
| Setup time | Slow, lots of boilerplate | Minutes |
| Entry point | Create the context yourself | `SpringApplication.run(...)` |
| Production features | Add them yourself | Actuator (health, metrics) available out of the box |

### Same idea in code

**Plain Spring**: you build the container manually. (Notice `Main.java` still has this unused import left over: `import org.springframework.context.annotation.AnnotationConfigApplicationContext;`)

```java
// Plain Spring: you create and configure the container yourself
@Configuration
@ComponentScan("org.example")
class AppConfig { }

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
                new AnnotationConfigApplicationContext(AppConfig.class);

        Student student = context.getBean(Student.class);
        student.learn();
    }
}
```

**Spring Boot**: what we actually wrote

```java
@SpringBootApplication
public class Main {
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(Main.class, args);

        Student student = context.getBean(Student.class);
        student.learn();
    }
}
```

The beans (`Student`, `Laptop`) and `getBean(...)` are **identical** in both versions. Only the bootstrapping changes: `@SpringBootApplication` + `SpringApplication.run` replaces the manual config class and context creation.

### Plain Spring web app vs our Boot web app

In classic Spring MVC you also had to register the `DispatcherServlet` (in `web.xml` or a `WebApplicationInitializer`), configure a view/message converter, and deploy the WAR. In our `pwioi` project, the entire web setup is:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```

plus one `@RestController` class.

> Spring Boot does **not** replace Spring. Every Boot app is a Spring app underneath (`@Component`, DI, `ApplicationContext` all work exactly the same).

---

## 3. Spring Boot Overview: Pros and Cons

### Pros

| Pro | Evidence in our code |
|---|---|
| **Fast start** | A working REST API in about 10 lines (`pwioi`) |
| **No XML / minimal config** | `application.properties` only has 2 lines |
| **Dependency management** | No `<version>` on the starter. The parent `spring-boot-starter-parent` supplies it |
| **Embedded server** | Run `PwioiApplication.main()` and the site is live on `:8080`, with no Tomcat install |
| **Auto-configuration** | Web layer, JSON conversion (`User` → JSON) all configured for us |
| **Production-ready tools** | Actuator, externalised config, profiles |
| **Easy testing** | `@SpringBootTest` loads the full context (see `PwioiApplicationTests`) |
| **Huge ecosystem** | Data, Security, Mail, Messaging, Cloud, all as starters |

### Cons

| Con | Explanation |
|---|---|
| **"Magic" / hidden behaviour** | Auto-configuration hides what is happening. Debugging needs knowledge of what is auto-configured (`--debug` flag shows the report) |
| **Bigger footprint** | Pulls in many transitive dependencies; bigger jar and more memory than a tiny hand-rolled app |
| **Less control by default** | Opinionated defaults may not suit every project and need overriding |
| **Learning curve** | Easy to start, but easy to use without understanding the Spring core underneath |
| **Startup time** | Slower than minimal frameworks (can be improved with GraalVM native images) |
| **Version coupling** | Moving between major Boot versions can require code and starter renames |

---

## 4. Approaches to create a Spring Boot application

### a) Spring Initializr: [start.spring.io](https://start.spring.io)

A web tool that generates a ready-made project zip.

Steps:
1. Open https://start.spring.io
2. Choose **Project** (Maven / Gradle), **Language** (Java), **Spring Boot version**
3. Fill **Group** (`com.pwioi`), **Artifact** (`pwioi`), **Packaging** (Jar) and **Java** version (`21`)
4. Click **Add Dependencies** and pick **Spring Web**
5. Click **Generate**, unzip, and open in your IDE

**The `pwioi` project came from here.** The generated files give it away:

| File | Why it exists |
|---|---|
| `PwioiApplication.java` | Main class with `@SpringBootApplication` |
| `application.properties` | Config file (`spring.application.name=pwioi` was auto-filled from the artifact name) |
| `PwioiApplicationTests.java` | A `contextLoads()` smoke test |
| `mvnw`, `mvnw.cmd`, `.mvn/wrapper/` | **Maven Wrapper** runs Maven without a local install: `./mvnw spring-boot:run` |
| `HELP.md` | Reference links for the chosen dependencies |
| `.gitattributes`, `.gitignore` | Git housekeeping |
| `spring-boot-maven-plugin` in `pom.xml` | Lets you build a runnable fat jar |

### b) Spring Starter Wizard in STS (Spring Tool Suite) IDE

**Spring Tool Suite** is Eclipse with Spring support. The **New Spring Starter Project** wizard is the same Initializr, built into the IDE.

Steps: `File → New → Spring Starter Project` → fill in the name, group, artifact, Java version → select dependencies → **Finish**. The project is created and imported with no browser or unzipping.

> Other IDEs have the same thing: IntelliJ IDEA Ultimate (`New Project → Spring Boot`) and VS Code (Spring Initializr extension). All of them call the same Initializr service.

### c) Manual setup (what `SpringBoot ` did)

It is also possible to start from an empty Maven project and add Boot yourself. This is the **manual approach**. Compare the two `pom.xml` files:

| | `SpringBoot ` (manual) | `pwioi` (Initializr) |
|---|---|---|
| Parent | `spring-boot-starter-parent` `4.1.0` | `spring-boot-starter-parent` `4.1.2` |
| Java version set by | `maven.compiler.source/target` = `27` | `java.version` = `21` (the Boot-recommended property) |
| `spring-boot-maven-plugin` | Missing | Present |
| Test dependency | None | `spring-boot-starter-webmvc-test` |
| Maven wrapper | None | Included |
| `application.properties` | None | Present |
| Package | `org.example` | `com.pwioi.pwioi` |

Manual setup works, but Initializr gives you the recommended structure for free. Without `spring-boot-maven-plugin`, `mvn package` will **not** produce an executable jar, so you can only run the app from the IDE. Add the plugin to the manual project:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

### Running the application

```bash
# from the IDE: run the class with main()

# Maven wrapper (pwioi)
./mvnw spring-boot:run

# or build and run the jar
./mvnw clean package
java -jar target/pwioi-0.0.1-SNAPSHOT.jar
```

Then open `http://localhost:8080/hello`.

---

## 5. Introduction to Spring Boot Starters

A **starter** is a single dependency that bundles all the libraries needed for one feature, with compatible versions. Instead of adding Tomcat, Jackson, Spring MVC and validation separately, you add one starter. Naming pattern: `spring-boot-starter-*`.

### a) Spring Boot Parent Starter: `spring-boot-starter-parent`

Not a normal dependency; it is the `<parent>` of your POM. It provides:
- **Dependency version management** (that is why starters have no `<version>`)
- Sensible plugin configuration (compiler, resources, `spring-boot-maven-plugin`)
- Default encoding (UTF-8) and Java version handling

Both projects declare it:

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.1.2</version>
    <relativePath/> <!-- lookup parent from repository -->
</parent>
```

Changing this **one version number** upgrades the whole Spring Boot stack.

> `pwioi/HELP.md` explains the empty `<licenses/>`, `<developers/>`, `<scm/>` tags in the POM: they stop Maven from inheriting the parent's license and developer info into your project.

### b) `spring-boot-starter`

The **core starter**. Every other starter depends on it. It provides:
- Spring Core / the `ApplicationContext`
- Auto-configuration support
- Logging (Logback)
- YAML / properties config support

Use it alone for **non-web** apps (console apps, batch jobs). Our `Student` / `Laptop` demo needs nothing beyond this core:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
</dependency>
```

### c) `spring-boot-starter-web` / `spring-boot-starter-webmvc`

Builds **servlet-based web apps and REST APIs** using Spring MVC, with embedded **Tomcat** and **Jackson** (JSON).

> **Naming note:** in Spring Boot 4 this starter is named **`spring-boot-starter-webmvc`**, which is what both our projects use. Older tutorials, and Boot 3.x and earlier, call it `spring-boot-starter-web`. Same purpose, different name. Use the name that your Boot version supports.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```

**This is the only dependency both projects need.** It is the reason that these work:
- `@RestController`, `@GetMapping`: Spring MVC annotations
- `return user;` becoming JSON: Jackson
- `localhost:8080`: embedded Tomcat

### d) `spring-boot-starter-webflux`

For **reactive, non-blocking** web apps (Spring WebFlux, Project Reactor, Netty by default). Returns `Mono<T>` / `Flux<T>` instead of plain objects.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

```java
// The same endpoint as pwioi, reactive style
@GetMapping("hello")
public Mono<String> hello() {
    return Mono.just("Hello, World");
}
```

| | `webmvc` (our projects) | `webflux` |
|---|---|---|
| Model | Blocking, thread-per-request | Non-blocking, event loop |
| Server | Tomcat | Netty |
| Return types | `String`, `User` | `Mono<String>`, `Flux<User>` |
| Pick it when | Standard CRUD / REST apps | Very high concurrency, streaming |

> Not in our code yet. It is shown here for comparison. Don't put both `webmvc` and `webflux` in one project unless you know why; MVC wins by default.

### e) `spring-boot-starter-data-jpa`

For **relational databases** with Spring Data JPA, Hibernate and a connection pool (HikariCP). You write interfaces and Spring generates the queries.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<!-- plus a database driver, e.g. MySQL or H2 -->
```

Connection details go in `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/pwioi
spring.datasource.username=root
spring.datasource.password=secret
spring.jpa.hibernate.ddl-auto=update
```

How it could be applied to our `User` class:

```java
@Entity
public class User {
    @Id
    private int id;
    private String name;
    // getters and setters
}

public interface UserRepository extends JpaRepository<User, Integer> { }
```

> Not in our code yet. Our `User` is currently a plain `@Component` bean, so it would need to change into an `@Entity` and lose the `@Scope("prototype")` to be persisted.

### f) `spring-boot-devtools`

Developer-productivity tools: **automatic restart** when classes change, LiveReload, and development-friendly defaults. It is removed automatically from packaged production jars.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

With it, editing `HelloController` and recompiling restarts the app in seconds, so you don't have to stop and start manually.

### g) `spring-boot-starter-mail`

Sending email via **JavaMail** (Jakarta Mail) with Spring's `JavaMailSender`.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
```

```properties
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your-email@gmail.com
spring.mail.password=app-password
spring.mail.properties.mail.smtp.starttls.enable=true
```

```java
@Component
public class MailService {
    private final JavaMailSender mailSender;

    public MailService(JavaMailSender mailSender) {   // injected, like Laptop into Student
        this.mailSender = mailSender;
    }

    public void send(String to) {
        SimpleMailMessage msg = new SimpleMailMessage();
        msg.setTo(to);
        msg.setSubject("Hello");
        msg.setText("Hello from Spring Boot");
        mailSender.send(msg);
    }
}
```

> Never commit real passwords. Use environment variables or an app password.

### h) `spring-boot-starter-actuator` (Spring Boot Actuator)

Adds **production-ready monitoring endpoints** like health, metrics, environment, beans and more.

> The class notes list this as `spring-boot-actuator`. That name is the underlying library; the dependency you actually add is the **starter**: `spring-boot-starter-actuator`.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```properties
management.endpoints.web.exposure.include=health,info,metrics
```

| Endpoint | What it shows |
|---|---|
| `/actuator/health` | App status (`{"status":"UP"}`) |
| `/actuator/info` | App info |
| `/actuator/metrics` | JVM, HTTP and other metrics |
| `/actuator/beans` | All beans in the context (includes our `student`, `laptop`, `user`) |

### i) `spring-boot-starter-test`

For **testing**. Brings JUnit 5, Mockito, AssertJ, and Spring's test support. Our `pwioi` project actually uses the web-specific version for Boot 4, **`spring-boot-starter-webmvc-test`**:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc-test</artifactId>
    <scope>test</scope>
</dependency>
```

The generated test from the project:

```java
@SpringBootTest
class PwioiApplicationTests {

    @Test
    void contextLoads() {
    }
}
```

`@SpringBootTest` starts the full Spring context. If any bean cannot be created (for example, a missing dependency), this test fails. Run with `./mvnw test`.

### Starters at a glance

| Starter | Use it for | In our code? |
|---|---|---|
| `spring-boot-starter-parent` | Version management (parent POM) | Both projects |
| `spring-boot-starter` | Core: context, logging, auto-config | Included transitively |
| `spring-boot-starter-web` / `-webmvc` | REST APIs, Spring MVC, Tomcat | Both projects (`-webmvc`) |
| `spring-boot-starter-webflux` | Reactive web apps | No |
| `spring-boot-starter-data-jpa` | Relational DB with JPA/Hibernate | No |
| `spring-boot-devtools` | Auto-restart in development | No |
| `spring-boot-starter-mail` | Sending email | No |
| `spring-boot-starter-actuator` | Health checks and metrics | No |
| `spring-boot-starter-test` / `-webmvc-test` | Unit/integration tests | `pwioi` (`-webmvc-test`) |

---

## 6. Quick revision

- **Spring Boot** = Spring + auto-configuration + starters + embedded server.
- `@SpringBootApplication` = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`.
- Component scanning starts at the main class's package. Keep everything under it.
- A **starter** is one dependency that pulls in a full, compatible feature set. The **parent POM** supplies the versions.
- Create projects with **start.spring.io** or the **STS wizard** (both use Initializr). Manual setup works but misses the wrapper, the plugin and the test setup.
- Beans are **singleton** by default; `@Scope("prototype")` creates a new instance per request *to the container*.
- Default server port is `8080`; change it with `server.port` in `application.properties`.

### Try it yourself

| Project | Run | Visit / Expect |
|---|---|---|
| `SpringBoot ` | `Main.main()` | Console: `Building Project`, `Learning`. Browser: `http://localhost:8080/user` → `{"id":21,"name":"swap"}` |
| `pwioi` | `./mvnw spring-boot:run` | Browser: `http://localhost:8080/hello` → `Hello, World` |
