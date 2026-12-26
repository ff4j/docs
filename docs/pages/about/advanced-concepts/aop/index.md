# AOP

Put `@Flip` on a method and FF4j picks the implementation to call, with no `if` in your code.
{ .cc-lead }

<div class="cc-glance" markdown>

- **`@Flip(name = "feature", alterBean = "bean")`**: when the feature is ON, the call goes to the other bean.
- Without an alternate bean, the method is **skipped** (returns `null`) when the feature is OFF.
- Works on Spring beans through a **proxy**: annotate the interface method.
- Included in the [Spring Boot starters](../spring-boot/index.md); otherwise add `ff4j-aop`.

</div>

## What it is

A check in code looks like `if (ff4j.check("f1")) { … } else { … }`. Spread across many classes,
these checks are hard to find and to remove. With `@Flip`, you write two implementations of a
service and FF4j chooses one on each call, depending on the feature's state.

Spring wraps the annotated bean in a proxy. On each call the proxy checks the feature, then calls
either the bean itself or the alternate bean.

!!! info "Sample"

    The complete project is in
    [ff4j-samples/ff4j-aop-sample](https://github.com/ff4j/ff4j-samples/tree/master/ff4j-aop-sample).

## Usage

The sample greets in English, or in French when the `language` feature is ON.

=== "Add the dependency"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-aop</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    With Spring Boot, the starters already include it.

=== "Annotate the interface"

    ```java title="GreetingService.java"
    public interface GreetingService {

      @Flip(name = "language", alterBean = "greeting.french")
      String sayHello(String name);
    }
    ```

=== "Write the implementations"

    `@Primary` marks the bean that is injected, used while `language` is OFF.

    ```java title="EnglishGreetingService.java"
    @Primary
    @Component("greeting.english")
    public class EnglishGreetingService implements GreetingService {

      @Override
      public String sayHello(String name) {
        return "Hello, " + name + "!";
      }
    }
    ```

    ```java title="FrenchGreetingService.java"
    @Component("greeting.french")
    public class FrenchGreetingService implements GreetingService {

      @Override
      public String sayHello(String name) {
        return "Bonjour, " + name + "!";
      }
    }
    ```

=== "Configure FF4j"

    Scan `org.ff4j.aop` to register the proxy (not needed with Spring Boot).

    ```java title="FF4jConfig.java"
    @Configuration
    @ComponentScan({"org.ff4j.aop", "org.ff4j.sample.aop"})
    public class FF4jConfig {

      @Bean
      public FF4j ff4j() {
        return new FF4j("ff4j-language-sample.xml");
      }
    }
    ```

    ```xml title="ff4j-language-sample.xml"
    <?xml version="1.0" encoding="UTF-8" ?>
    <ff4j xmlns="https://www.ff4j.org/schema/ff4j"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="https://www.ff4j.org/schema/ff4j https://ff4j.org/schema/ff4j-1.4.0.xsd">
      <features>
        <feature uid="language" enable="false" />
      </features>
    </ff4j>
    ```

=== "Test it"

    ```java title="FF4jAopTest.java"
    @ExtendWith(SpringExtension.class)
    @ContextConfiguration(classes = FF4jConfig.class)
    class FF4jAopTest {

      @Autowired private FF4j ff4j;
      @Autowired private GreetingService greetingService;

      @Test
      void englishWhenOff() {
        assertThat(greetingService.sayHello("John")).isEqualTo("Hello, John!");
      }

      @Test
      void frenchWhenOn() {
        ff4j.enable("language");
        assertThat(greetingService.sayHello("John")).isEqualTo("Bonjour, John!");
      }
    }
    ```

=== "Other @Flip options"

    ```java
    // Alternate implementation chosen by class instead of bean name
    @Flip(name = "language", alterClazz = FrenchGreetingService.class)

    // Use a flipping strategy for this call only (parameters: key=value&key=value)
    @Flip(name = "language", alterBean = "greeting.french",
          flippingStrategy = PonderationStrategy.class, flippingInitParams = "weight=0.5")

    // Pass a FlippingExecutionContext found in the method's parameters
    @Flip(name = "language", alterBean = "greeting.french",
          contextLocation = ContextLocation.PARAMETER)
    String sayHello(String name, FlippingExecutionContext ctx);
    ```

    `contextLocation` is `NONE` (default), `PARAMETER` (the first `FlippingExecutionContext`
    parameter) or `FF4J` (the context of the current thread, `ff4j.getCurrentContext()`). See
    [Flipping strategy](../../core-concepts/flipping-strategy/index.md).

## Key operations

??? abstract "Under the hood: what the proxy does on each call"

    Source: [`org.ff4j.aop.FeatureAdvisor`](https://github.com/ff4j/ff4j/blob/main/ff4j-aop/src/main/java/org/ff4j/aop/FeatureAdvisor.java)

    ```mermaid
    flowchart TD
        A("Call on a proxied bean") --> B{"@Flip on the method<br/>or its interface?"}
        B -- no --> P("Call the bean")
        B -- yes --> C{"alterBean or<br/>alterClazz set?"}
        C -- no --> D{"ff4j.check(name)"}
        D -- ON --> P
        D -- OFF --> N("Skip, return null")
        C -- yes --> E{"ff4j.check(name)"}
        E -- ON --> Q("Call the alternate bean")
        E -- OFF --> P
    ```

    When the call is already on the alternate bean, the check is skipped and the bean runs.

??? warning "Common errors"

    - **The alternate bean is never called**: the bean isn't a Spring proxy. Check that
      `org.ff4j.aop` is scanned and that you call the bean through Spring, not with `new`.
    - **`IllegalArgumentException` "Static methods cannot be feature flipped"**: move the
      method to a bean.
    - **`IllegalArgumentException` "Feature bean must be annotated as a Service or a
      Component"**: annotate both implementations with `@Component` or `@Service`.
    - **`FeatureNotFoundException`**: the `name` in `@Flip` isn't in the store. Declare it or
      turn on `ff4j.autoCreate(true)`.
