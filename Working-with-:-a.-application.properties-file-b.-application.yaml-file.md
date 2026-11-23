<html><head></head><body><h1>Working with <code>application.properties</code> and <code>application.yml</code></h1>
<h2>Table of Contents</h2>
<ol>
<li><a href="#1-external-configuration-in-spring-boot">External configuration in Spring Boot</a></li>
<li><a href="#2-a-applicationproperties">a) <code>application.properties</code></a></li>
<li><a href="#3-b-applicationyml">b) <code>application.yml</code></a></li>
<li><a href="#4-side-by-side-contrast">Side-by-side contrast</a></li>
<li><a href="#5-how-our-java-code-reads-either-file">How our Java code reads either file</a></li>
<li><a href="#6-overriding-values-and-using-profiles">Overriding values and using profiles</a></li>
<li><a href="#7-if-both-files-exist">If both files exist</a></li>
<li><a href="#8-quick-revision">Quick revision</a></li>
</ol>
<hr>

## 1. External configuration in Spring Boot

Instead of hard-coding values in Java, Spring Boot reads settings from a configuration file at startup. It looks in `src/main/resources` and supports two formats:

| Format | File name | Style |
|---|---|---|
| **Properties** | `application.properties` | Flat `key=value` lines |
| **YAML** | `application.yml` or `application.yaml` | Indented, hierarchical |

> `.yml` and `.yaml` are the same thing. Boot accepts both extensions. Our project uses `application.yaml`.

Both formats carry the **same information**. Only the syntax differs. No setup is needed: Boot finds and loads the file automatically.

The settings are of two kinds:

| Kind | Examples | Read by |
|---|---|---|
| **Built-in** Boot properties | `spring.application.name`, `server.port`, `server.servlet.context-path` | Spring Boot itself |
| **Custom** (our own) | `student.name`, `student.school`, `email.student.id` | Our own classes |

---

## 2. a) `application.properties`

Each line is one setting: the **full dotted key**, an `=`, then the value.

```properties
spring.application.name=nov23
student.name=swap
student.school=SOT
student.code=NOI
email.student.id=swap@pw.live
email.student.name=swap noi
server.port=8080
server.servlet.context-path=/myapp
```

Syntax rules:
- One `key=value` per line. Spaces inside a value are fine and need no quotes: `email.student.name=swap noi`.
- Dots in the key show the grouping (`student.name` means the `name` setting of the `student` group), but the grouping is only a naming convention. Each line stands alone.
- `#` starts a comment.
- Lists: `student.contact[0]=1234567`, `student.contact[1]=1234568`, or comma-separated `student.contact=1234567,1234568`.

---

## 3. b) `application.yml`

The same settings, written with **indentation** instead of repeated prefixes. This is the project's real `application.yaml`:

```yaml
spring:
  application:
    name: nov23
student:
  name: swap
  school: SOT
  code: NOI
email:
  student:
    id: swap@pw.live
    name: swap noi
server:
  port: 8080
  servlet:
    context-path: /myapp
```

Boot **flattens** the indentation into the same dotted keys as in the properties file:

| YAML path | Flattened key |
|---|---|
| `spring` → `application` → `name` | `spring.application.name` |
| `student` → `name` | `student.name` |
| `email` → `student` → `id` | `email.student.id` |
| `server` → `servlet` → `context-path` | `server.servlet.context-path` |

Syntax rules:
- **Indentation is the structure.** Use 2 spaces per level, and **never tabs**.
- A **space after the colon** is required: `port: 8080` (not `port:8080`).
- Quote values that contain special characters (`:` or `#`) or must stay text: `code: "0123"`.
- `#` starts a comment.
- Lists use dashes:

```yaml
student:
  contact:
    - 1234567
    - 1234568
    - 2345678
```

- Nested groups are just deeper indentation (this is the commented-out example at the bottom of the project's file):

```yaml
student:
  id: 21
  name:
    first: swap
    middle:
    last: noi
```

An empty value (`middle:`) means no value (`null`).

---

## 4. Side-by-side contrast

### The project's configuration

`application.properties` (8 lines)
```properties
spring.application.name=nov23
student.name=swap
student.school=SOT
student.code=NOI
email.student.id=swap@pw.live
email.student.name=swap noi
server.port=8080
server.servlet.context-path=/myapp
```

`application.yml` (15 lines)
```yaml
spring:
  application:
    name: nov23
student:
  name: swap
  school: SOT
  code: NOI
email:
  student:
    id: swap@pw.live
    name: swap noi
server:
  port: 8080
  servlet:
    context-path: /myapp
```

### The nested name and contact list

`application.properties`
```properties
student.id=21
student.name.first=swap
student.name.last=noi
student.contact[0]=1234567
student.contact[1]=1234568
student.contact[2]=2345678
```

`application.yml`
```yaml
student:
  id: 21
  name:
    first: swap
    middle:
    last: noi
  contact:
    - 1234567
    - 1234568
    - 2345678
```

For flat settings, `.properties` is shorter. As nesting and lists grow, YAML stays readable, while the `.properties` keys get longer and repeat themselves.

### Comparison table

| | `application.properties` | `application.yml` |
|---|---|---|
| Structure | Flat: one full key per line | Hierarchical: indentation shows nesting |
| Repeated prefixes | Yes (`student.` ×3, `email.student.` ×2, `server.` ×2) | No: each prefix is written once |
| Key/value separator | `=` | `:` **followed by a space** |
| Reading one line | Self-contained: the whole key is there | Needs the parent lines above to know the full key |
| Lists | `a[0]=…` or comma-separated | `- item` on separate lines |
| Nested objects | `student.name.first=swap` | `name:` with `first:` indented below |
| Typical mistake | Typos in long repeated keys | Wrong indentation, or tabs |
| Several profiles in **one** file | No (separate files per profile) | Yes (sections separated by `---`) |
| Best for | Small, flat configuration | Larger, nested configuration |
| Priority if both exist | **Higher** | Lower |

---

## 5. How our Java code reads either file

The Java code does not know or care which format the values came from. Both classes in the project work with either file, with **no code changes**.

**`@Value`** reads one key (`${key:default}`; the default is used if the key is missing):

```java
@Component
public class Student {
    private String name;
    private String school;
    private String code;

    public Student(@Value("${student.name:name}") String name,
                   @Value("${student.school:school}") String school,
                   @Value("${student.code:code}") String code) {
        this.name = name;
        this.school = school;
        this.code = code;
    }
    // getters and setters
}
```

**`@ConfigurationProperties`** binds a whole group of keys to fields (the prefix plus the field name gives the key, and setters are required):

```java
@Component
@ConfigurationProperties(prefix = "email.student")
public class Email {
    private String id = "21";       // default if email.student.id is missing
    private String name = "swap";   // default if email.student.name is missing
    // getters and setters
}
```

Output with **either** file:

```
swap
SOT
NOI
------------------------------
swap@pw.live
swap noi
```

| Key in the file | Read by | Value |
|---|---|---|
| `student.name` | `Student` (`@Value`) | `swap` |
| `student.school` | `Student` (`@Value`) | `SOT` |
| `student.code` | `Student` (`@Value`) | `NOI` |
| `email.student.id` | `Email` (`@ConfigurationProperties`) | `swap@pw.live` |
| `email.student.name` | `Email` (`@ConfigurationProperties`) | `swap noi` |

---

## 6. Overriding values and using profiles

### Command-line arguments and environment variables

These **beat** the values in the file, with no editing needed:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--student.name=Raj --email.student.name=Raj"

java -jar target/springboot-yaml-config-0.0.1-SNAPSHOT.jar --student.school=ABC
```

### Profiles: different settings per environment

**With properties:** one file per profile.

```properties
# application-dev.properties
student.school=DEV-SCHOOL

# application-prod.properties
student.school=PROD-SCHOOL
```

**With YAML:** several profiles in **one** file, separated by `---`.

```yaml
student:
  school: SOT

---
spring:
  config:
    activate:
      on-profile: dev
student:
  school: DEV-SCHOOL

---
spring:
  config:
    activate:
      on-profile: prod
student:
  school: PROD-SCHOOL
```

**Choosing the profile** (works for both formats):

```properties
spring.profiles.active=dev
```
```bash
java -jar app.jar --spring.profiles.active=prod
```

Values in the active profile override the same keys in the main configuration.

---

## 7. If both files exist

If `application.properties` **and** `application.yaml` are both in `src/main/resources`, Boot loads **both** and merges them. For a key defined in both, the **`.properties` value wins**.

Example:

```properties
# application.properties
student.name=Raj
```
```yaml
# application.yaml
student:
  name: swap
  school: SOT
```

| Key | Final value | Why |
|---|---|---|
| `student.name` | `Raj` | Defined in both, so `.properties` wins |
| `student.school` | `SOT` | Only in the YAML, so it is still used |

Keep **one** format per project so you always know where a value comes from.

---

## 8. Quick revision

- Boot automatically loads `application.properties` or `application.yml` / `.yaml` from `src/main/resources`.
- **Properties:** flat `key=value`, with the full key on every line. **YAML:** indentation shows the nesting, with `key: value` (a space after the colon).
- YAML rules: 2 spaces, **no tabs**, space after `:`, lists with `-`.
- Both formats produce the same keys, so the same Java code (`@Value`, `@ConfigurationProperties`) works with either.
- Command-line arguments and environment variables override the file. Profiles switch values per environment: separate files for properties, `---` sections for YAML.
- If both files exist, the **`.properties` value wins** for keys defined in both.
- Use `.properties` for small, flat settings and YAML for larger, nested ones.
- `server.*` settings only take effect when a **web starter** is on the classpath. Our project has only `spring-boot-starter`, so `server.port` and `context-path` are ignored there.

### Try it yourself

| Do this | Expect |
|---|---|
| Run the project with `application.yaml` only | `swap`, `SOT`, `NOI`, a dashed line, `swap@pw.live`, `swap noi` |
| Delete `application.yaml` and add the `application.properties` from section 2 | Identical output |
| Keep both files and set `student.name=Raj` in the `.properties` file | First line prints `Raj` (`.properties` wins) |
| Use a tab instead of spaces in the YAML | Startup fails with a YAML parsing error |
| Run with `--student.school=ABC` | Second line prints `ABC` |
| Delete `school: SOT` from the YAML | Second line prints `school` (the `@Value` default) |