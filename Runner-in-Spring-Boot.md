<html><head></head><body><h1>Runner in Spring Boot: <code>ApplicationRunner</code></h1>
<h2>Table of Contents</h2>
<ol>
<li><a href="#1-what-is-a-runner">What is a runner?</a></li>
<li><a href="#2-what-is-applicationrunner">What is <code>ApplicationRunner</code>?</a></li>
<li><a href="#3-the-project-step-by-step">The project, step by step</a></li>
<li><a href="#4-output-and-when-the-runner-executes">Output and when the runner executes</a></li>
<li><a href="#5-using-applicationarguments">Using <code>ApplicationArguments</code></a></li>
<li><a href="#6-several-runners-and-order">Several runners and <code>@Order</code></a></li>
<li><a href="#7-other-ways-to-write-a-runner">Other ways to write a runner</a></li>
<li><a href="#8-things-to-know">Things to know</a></li>
<li><a href="#9-quick-revision">Quick revision</a></li>
</ol>

## 1. What is a runner?

A **runner** is a Spring bean whose `run()` method is executed **once, automatically, right after the application has started**. You never call it yourself. Spring Boot finds it and calls it.

Typical uses:
- Load initial or sample data into a database
- Print or validate configuration at startup
- Warm up a cache
- Check that required services are reachable

Spring Boot has two runner interfaces:

| Interface | Method | Receives |
|---|---|---|
| **`ApplicationRunner`** (this page) | `run(ApplicationArguments args)` | Parsed arguments |
| `CommandLineRunner` | `run(String... args)` | Raw `String` array |

---

## 2. What is `ApplicationRunner`?

`ApplicationRunner` is an interface in `org.springframework.boot` with a single method:

```java
    @FunctionalInterface
    public interface ApplicationRunner extends Runner {
        void run(ApplicationArguments args) throws Exception;

    }
```

To use it:
1. Create a class that **implements** `ApplicationRunner`.
2. Put the startup code in `run(ApplicationArguments args)`.
3. Make the class a **Spring bean** (for example with `@Component`).

That's all. Spring Boot detects every `ApplicationRunner` bean and calls its `run()` method once.

What makes it different from `CommandLineRunner` is the argument: instead of a plain `String[]`, you get an `ApplicationArguments` object that has already **parsed** the command-line arguments into options and plain values (see section 5).

---

## 3. The project, step by step

### Step 1: the configuration, `application.yaml`

```yaml
spring:
  application:
    name: Nov23Batch1Batch2
user:
  naam: swap
  city: noida
```

`spring.application.name` is a built-in Boot property. The `user.*` keys are our own custom properties. (`naam` is just the name of the field, here meaning "name".)

### Step 2: bind the properties to a bean, `User`

```java
@Component
@ConfigurationProperties(prefix = "user")
public class User {
    private String naam;     // ← user.naam
    private String city;     // ← user.city

    public String getNaam() { return naam; }
    public void setNaam(String naam) { this.naam = naam; }

    public String getCity() { return city; }
    public void setCity(String city) { this.city = city; }
}
```

| Key in `application.yaml` | Field | Value |
|---|---|---|
| `user.naam` | `naam` | `"swap"` |
| `user.city` | `city` | `"noida"` |

`prefix = "user"` plus the field name gives the key. **Setters are required**, because Boot fills the fields by calling them.

### Step 3: the runner, `MyRunner`

```java
@Component
public class MyRunner implements ApplicationRunner {

    private User user;

    @Autowired
    public MyRunner(User user) {          // Spring injects the filled User bean
        this.user = user;
    }

    @Override
    public void run(ApplicationArguments args) throws Exception {
        System.out.println(user.getNaam());
        System.out.println(user.getCity());
    }
}
```

Line by line:

| Part | Meaning |
|---|---|
| `implements ApplicationRunner` | Marks the class as a runner and requires the `run(...)` method |
| `@Component` | Makes it a bean, so Boot can find and call it. **Without it, nothing runs.** |
| Constructor with `User` | Dependency injection: Spring passes in the `User` bean, already filled from the YAML |
| `@Autowired` on the constructor | Optional here: with a single constructor, Spring injects it anyway |
| `run(ApplicationArguments args)` | The code to execute once at startup |

### Step 4: the main class

```java
@SpringBootApplication
public class ApplicationRunnerDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(ApplicationRunnerDemoApplication.class, args);
    }
}
```

There is **no code here that mentions `MyRunner`**. Nothing calls `run()` manually. `@SpringBootApplication` scans the package, finds `MyRunner` (`@Component`) and `User`, and `SpringApplication.run(...)` calls the runner at the right moment.

(The main class in the original project also has an unused `import org.springframework.context.ApplicationContext;`. It can be deleted.)

### The whole flow

```
application.yaml ──binds──► User ──injected──► MyRunner.run() ──prints──► console
  user.naam: swap            naam="swap"                                   swap
  user.city: noida           city="noida"                                  noida
```

---

## 4. Output and when the runner executes

Console output (after the Spring Boot banner and logs):

```
swap
noida
```

### Startup order

```
SpringApplication.run()
   ├── 1. Create the ApplicationContext
   ├── 2. Bind properties  (user.naam → User.naam)
   ├── 3. Create all beans (User, MyRunner)
   ├── 4. Start the embedded Tomcat server on port 8080
   ├── 5. Log "Started ... in x seconds"
   └── 6. Call every ApplicationRunner / CommandLineRunner  ◄── MyRunner.run() executes here
```

So the `swap` and `noida` lines appear **after** the "Started ..." log line.

### The app keeps running

`pom.xml` has `spring-boot-starter-webmvc`, so a Tomcat server is running. After the runner finishes, the application stays alive on `http://localhost:8080`. (In a project with only `spring-boot-starter` and no web server, the application would exit right after the runner finishes.)

---

## 5. Using `ApplicationArguments`

The `args` parameter is what sets `ApplicationRunner` apart. It splits the command-line arguments into two groups:

| Kind | Example | How to read it |
|---|---|---|
| **Option arguments** (start with `--`) | `--user.naam=Raj`, `--debug` | `getOptionNames()`, `getOptionValues(name)`, `containsOption(name)` |
| **Non-option arguments** (plain values) | `hello`, `world` | `getNonOptionArgs()` |

The original, unparsed array is still available with `getSourceArgs()`.

`MyRunner` doesn't use `args` yet. Here is a version that does (this is an extension, not in the project):

```java
@Override
public void run(ApplicationArguments args) throws Exception {
    System.out.println("Name: " + user.getNaam());
    System.out.println("City: " + user.getCity());

    System.out.println("Option names: " + args.getOptionNames());
    System.out.println("user.naam option: " + args.getOptionValues("user.naam"));
    System.out.println("Has --debug? " + args.containsOption("debug"));
    System.out.println("Plain args: " + args.getNonOptionArgs());
    System.out.println("Raw args: " + Arrays.toString(args.getSourceArgs()));
}
```

Start the application like this:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--user.naam=Raj --debug hello world"
```

Expected output:

```
Name: Raj
City: noida
Option names: [user.naam, debug]
user.naam option: [Raj]
Has --debug? true
Plain args: [hello, world]
Raw args: [--user.naam=Raj, --debug, hello, world]
```

Notice two things:
- `--user.naam=Raj` is **both** an option for the runner **and** an override for the configuration, so `User.naam` becomes `Raj` instead of `swap`. Command-line arguments beat the values in `application.yaml`.
- `getOptionValues(...)` returns a **list**, because the same option can be given more than once.

---

## 6. Several runners and `@Order`

If you have more than one runner, Spring Boot calls them all, one after another. Use `@Order(n)` to control the sequence: the **lower number runs first**.

```java
@Component
@Order(1)
public class FirstRunner implements ApplicationRunner {
    @Override
    public void run(ApplicationArguments args) {
        System.out.println("first");
    }
}

@Component
@Order(2)
public class SecondRunner implements ApplicationRunner {
    @Override
    public void run(ApplicationArguments args) {
        System.out.println("second");
    }
}
```

Output:

```
first
second
```

Without `@Order`, the order is not something to rely on. `MyRunner` is the only runner in this project, so it doesn't need one.

---

## 7. Other ways to write a runner

**As a bean method with a lambda.** `ApplicationRunner` has one method, so a lambda works:

```java
@SpringBootApplication
public class ApplicationRunnerDemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(ApplicationRunnerDemoApplication.class, args);
    }

    @Bean
    ApplicationRunner printUser(User user) {
        return args -> {
            System.out.println(user.getNaam());
            System.out.println(user.getCity());
        };
    }
}
```

**On the main class itself.** The main class is a bean too, so it can implement the interface directly:

```java
@SpringBootApplication
public class ApplicationRunnerDemoApplication implements ApplicationRunner {
    // ...
    @Override
    public void run(ApplicationArguments args) { /* ... */ }
}
```

| Style | Good for |
|---|---|
| Separate `@Component` class (our `MyRunner`) | Real projects: one class, one job, easy to test |
| `@Bean` lambda | Short one-liners |
| On the main class | Quick demos |

---

## 8. Things to know

| Point | Explanation |
|---|---|
| Runs **once** | At startup only. It does not run again per request. |
| Needs to be a **bean** | Forgetting `@Component` (or `@Bean`) is the most common reason a runner "does nothing". |
| **Exceptions stop the app** | If `run()` throws, the application fails to start. Handle errors you can recover from. |
| **Keep it short** | Startup is not complete until all runners return, so a long task delays it. |
| Runs **after** the server is up | The web endpoints are already reachable while the runner executes. |
| `ApplicationRunner` vs `CommandLineRunner` | Both run at the same stage. Use `ApplicationRunner` when you want parsed `--key=value` options, and `CommandLineRunner` for the raw `String...`. |

---

## 9. Quick revision

- A **runner** runs **once** after startup. It is used for one-time startup tasks.
- **`ApplicationRunner`** has `run(ApplicationArguments args)`. The arguments come already parsed into **options** (`--key=value`) and **non-option** values.
- To create one: implement the interface, put the code in `run(...)`, and make the class a bean (`@Component`).
- Nothing calls `run()` manually. Spring Boot finds the bean and calls it after the context and web server are up.
- Beans are injected through the constructor (`User` into `MyRunner`), and `User` is filled from `application.yaml` through `@ConfigurationProperties`.
- Use `@Order(n)` to sequence several runners (lower first).
- An exception in a runner stops the application from starting.

### Try it yourself

| Do this | Expect |
|---|---|
| Run the project | `swap` then `noida` printed after the "Started ..." log. The server stays up on port 8080. |
| Remove `@Component` from `MyRunner` | Nothing is printed: the runner is not a bean, so it is never called. |
| Run with `--user.naam=Raj` | `Raj` and `noida` are printed. |
| Remove `setCity(...)` from `User` | `null` is printed for the city, because the value is silently not bound. |
| Add a `throw new RuntimeException("stop")` in `run()` | The application fails to start. |
| Add the `@Order` example runners from section 6 | `first` and `second` print in that order. |