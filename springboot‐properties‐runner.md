# Spring Boot Configuration Files and Runners (`springboot-properties-runner` project)

## Table of Contents
1. [Working with `application.properties`](#1-working-with-applicationproperties)
2. [Working with `application.yml`](#2-working-with-applicationyml)
3. [Properties vs YAML](#3-properties-vs-yaml)
4. [Runners in Spring Boot](#4-runners-in-spring-boot)
5. [Quick revision](#5-quick-revision)

---

## 1. Working with `application.properties`

`application.properties` is Spring Boot's default **external configuration file**. Boot loads it automatically from `src/main/resources` when the app starts. Each line is a `key=value` pair.

### Our file

```properties
spring.application.name=springboot-properties-runner
student.id=21
student.name=pwioi
student.address=noida
student.phone=123456789
```

| Key | Kind | Purpose |
|---|---|---|
| `spring.application.name` | **Built-in** Boot property | Names the application |
| `student.id`, `student.name`, `student.address`, `student.phone` | **Custom** (our own) | Data we defined and read in our code |

### Binding the properties to a class: `@ConfigurationProperties`

Here `Student` is both the bean **and** the holder of the properties:

```java
@Component
@ConfigurationProperties(prefix = "student")
public class Student {
    private int id;            // ← student.id
    private String name;       // ← student.name
    private String address;    // ← student.address   (needs setAddress)
    private String phone;      // ← student.phone     (needs setPhone)

    // getters and setters for all four fields
    public void setAddress(String address) { this.address = address; }
    public void setPhone(String phone)     { this.phone = phone; }
    // ...
}
```

| Property | Field | Value |
|---|---|---|
| `student.id=21` | `id` | `21` (text → `int` automatically) |
| `student.name=pwioi` | `name` | `"pwioi"` |
| `student.address=noida` | `address` | `"noida"` |
| `student.phone=123456789` | `phone` | `"123456789"` |

Rules to remember:
- `prefix = "student"` **+ field name** = the property key.
- Every field needs a **setter**. That is what the `// setAddress` and `// setPhone` comments in the code are reminding you. If you add `student.email=...` to the file, add `private String email;` plus `setEmail(...)` too. Without the setter, the value is **silently ignored**, and the field stays `null`.
- The class must be a Spring bean (`@Component`) so Boot can fill it and inject it elsewhere.
- Wrong types fail at startup: `student.id=abc` gives a binding error because `id` is an `int`.
- Relaxed binding: `student.phone-number`, `student.phoneNumber` and the env var `STUDENT_PHONENUMBER` all map to a field `phoneNumber`.

> `Student.java` also imports `org.springframework.beans.factory.annotation.Value` but never uses it. It's a leftover and can be deleted. `@Value` is explained below.

### Alternative: `@Value` for single values

```java
@Value("${student.name}")
private String name;

@Value("${student.email:not-provided}")   // default used if the key is missing
private String email;
```

| | `@ConfigurationProperties` (used in our code) | `@Value` |
|---|---|---|
| Best for | A group of related properties | One or two values |
| Needs setters | Yes | No |
| Relaxed binding | Yes | Limited |

### Overriding values without editing the file

```bash
# command-line argument
java -jar target/springboot-properties-runner-0.0.1-SNAPSHOT.jar --student.name=Raj --student.address=delhi

# environment variable
STUDENT_NAME=Raj java -jar target/springboot-properties-runner-0.0.1-SNAPSHOT.jar
```

Both win over `application.properties`, so one jar can run in different environments.

### Profiles: different settings per environment

```properties
# application-dev.properties
student.address=dev-city

# application-prod.properties
student.address=prod-city
```

```properties
# application.properties: pick the active profile
spring.profiles.active=dev
```

or `java -jar app.jar --spring.profiles.active=prod`. A profile file overrides matching keys in the main file.

---

## 2. Working with `application.yml`

`application.yml` is the **same configuration written in YAML**: nesting instead of repeated prefixes. Boot reads it the same way and the keys have the same names.

> `springboot-properties-runner` only has `application.properties`. Below is the same configuration as YAML. To try it, create `src/main/resources/application.yml` (and delete the `.properties` file).

```yaml
spring:
  application:
    name: springboot-properties-runner

student:
  id: 21
  name: pwioi
  address: noida
  phone: 123456789
```

`Student.java` and `PropertiesRunnerApplication.java` need **no changes**. `@ConfigurationProperties(prefix = "student")` binds from either format.

Notice what YAML saves here: `student.` is written **once** instead of four times.

### YAML syntax rules

- Indentation **is** the structure: **2 spaces per level, never tabs**.
- A space after the colon is required: `id: 21` (not `id:21`).
- Lists use dashes:

```yaml
student:
  id: 21
  name: pwioi
  subjects:
    - Java
    - Spring Boot
```

(binds to `private List<String> subjects;` with a getter and setter). In properties you'd write `student.subjects[0]=Java` and `student.subjects[1]=Spring Boot`, or `student.subjects=Java,Spring Boot`.

- Quote values with special characters: `phone: "+91-123456789"`. (Be careful: an unquoted `phone: 0123` can be read as a number and lose the leading zero.)

### Several profiles in one file

```yaml
student:
  address: noida

---
spring:
  config:
    activate:
      on-profile: dev
student:
  address: dev-city

---
spring:
  config:
    activate:
      on-profile: prod
student:
  address: prod-city
```

### If both files exist
Boot loads **both**. For a key defined in both, the **`.properties` value wins**. Use one format per project.

---

## 3. Properties vs YAML

| | `application.properties` | `application.yml` |
|---|---|---|
| Syntax | Flat `key=value` | Indented hierarchy |
| Repeated prefixes | Yes (`student.` ×4) | No |
| Lists | `a[0]=…` or comma-separated | `- item` |
| Profiles in one file | No (separate files) | Yes (`---`) |
| Common mistakes | Few | Wrong indentation, tabs |
| Priority when both exist | **Higher** | Lower |
| Used in `springboot-properties-runner` | Yes | No |

**Rule of thumb:** `.properties` for small configs like ours, `.yml` when configuration grows nested (database, mail, logging, profiles).

---

## 4. Runners in Spring Boot

A **runner** is a bean whose `run()` method executes **once, automatically, after the application context has started**, just before `SpringApplication.run()` returns. Typical uses: seed data, print or validate config, one-time setup.

| | `CommandLineRunner` | `ApplicationRunner` |
|---|---|---|
| Method | `run(String... args)` | `run(ApplicationArguments args)` |
| Arguments | Raw `String` array | Parsed: options (`--key=value`) and plain args |
| Use when | Simple startup task | You need to read `--option=value` arguments |

### a) `CommandLineRunner`: prints the properties

```java
@Override
public void run(String... args) throws Exception {
    System.out.println(student.getId());
    System.out.println(student.getName());
    System.out.println(student.getAddress());
    System.out.println(student.getPhone());
}
```

Receives arguments exactly as typed:

```bash
java -jar app.jar --student.name=Raj hello
# args = ["--student.name=Raj", "hello"]
```

### b) `ApplicationRunner`: prints a greeting

```java
@Override
public void run(ApplicationArguments args) throws Exception {
    System.out.println("Hello");
}
```

`ApplicationArguments` gives parsed access:

```java
args.getOptionNames();                  // ["student.name"]
args.getOptionValues("student.name");   // ["Raj"]
args.containsOption("debug");           // true / false
args.getNonOptionArgs();                // ["hello"]
args.getSourceArgs();                   // original String[]
```

### Our code: one class, both runners

```java
@SpringBootApplication
public class PropertiesRunnerApplication implements CommandLineRunner, ApplicationRunner {

    private Student student;

    public PropertiesRunnerApplication(Student student) {        // constructor injection
        this.student = student;
    }

    public static void main(String[] args) {
        SpringApplication.run(PropertiesRunnerApplication.class, args);
    }

    @Override
    public void run(String... args) throws Exception {            // CommandLineRunner
        System.out.println(student.getId());
        System.out.println(student.getName());
        System.out.println(student.getAddress());
        System.out.println(student.getPhone());
    }

    @Override
    public void run(ApplicationArguments args) throws Exception { // ApplicationRunner
        System.out.println("Hello");
    }
}
```

The main class is itself a bean, so Boot spots it as a runner and injects `Student` (already filled from `application.properties`) into it.

Expected console output (after the Spring logs):

```
Hello
21
pwioi
noida
123456789
```

> When one bean implements both interfaces, Boot calls the `ApplicationRunner` method **first**, so `Hello` should appear before the four values. Run it once to confirm on your Boot version.

### Important: why does the app exit immediately?

`pom.xml` has only the core starter:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
</dependency>
```

There is **no web starter**, so no Tomcat starts. After the runners finish, there is nothing left to keep the JVM alive, so the app **prints its output and stops**. That is normal for a console/batch app. In the earlier `pw` project, `spring-boot-starter-webmvc` kept the server running after the runners.

| | `springboot-properties-runner` (this page) | `pw` (earlier page) |
|---|---|---|
| Starter | `spring-boot-starter` | `spring-boot-starter-webmvc` |
| App type | Console | Web (REST) |
| After runners finish | **Exits** | Keeps running on `:8080` |
| Test starter | `spring-boot-starter-test` | `spring-boot-starter-webmvc-test` |
| Properties bound to | `Student` directly | A separate `StudentConfiguration` class |

### Ordering several runners: `@Order`

`springboot-properties-runner` has no `@Order`, which is fine with one runner bean. With several, use `@Order(n)`: **lower number runs first**.

```java
@Component
@Order(1)
class FirstRunner implements CommandLineRunner {
    public void run(String... args) { System.out.println("first"); }
}

@Component
@Order(2)
class SecondRunner implements CommandLineRunner {
    public void run(String... args) { System.out.println("second"); }
}
```

### Cleaner design: separate runner beans

```java
@Component
class PrintStudentRunner implements CommandLineRunner {
    private final Student student;

    PrintStudentRunner(Student student) { this.student = student; }

    @Override
    public void run(String... args) {
        System.out.println(student.getName());
    }
}
```

Or as a lambda bean: `@Bean CommandLineRunner r(Student s) { return args -> System.out.println(s.getName()); }`

### Things to know
- Runners execute once at startup, not per request.
- An **exception** thrown in a runner makes the app fail to start.
- Keep them short, since a long-running runner blocks startup from completing.

---

## 5. Quick revision

- `application.properties` / `application.yml` are read automatically from `src/main/resources`. Same data, different syntax. If both exist, `.properties` wins.
- `@ConfigurationProperties(prefix = "student")` binds `student.*` keys to fields. It needs **setters** for **every** field and the class must be a bean.
- Command-line args and environment variables override the file. Profiles switch values per environment.
- Runners run once after startup. `CommandLineRunner` gets raw `String...`, `ApplicationRunner` gets parsed `ApplicationArguments`. Use `@Order` to sequence them.
- Without a web starter (like `springboot-properties-runner`), the app exits when the runners finish.

### Try it yourself

| Do this | Expect |
|---|---|
| Run `PropertiesRunnerApplication.main()` or `./mvnw spring-boot:run` | `Hello`, `21`, `pwioi`, `noida`, `123456789`, then the app exits |
| `./mvnw spring-boot:run -Dspring-boot.run.arguments="--student.name=Raj --student.address=delhi"` | Name and address change to `Raj` and `delhi` |
| Comment out `setPhone(...)` in `Student` and rerun | Phone prints `null`: the property is silently not bound |
| Replace the `.properties` file with the YAML from section 2 | Identical output |
| Add `spring-boot-starter-webmvc` to `pom.xml` | The app now keeps running after printing |
