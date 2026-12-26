# Spring annotations

Inject a feature or a property straight into a Spring bean field, or declare FF4j in Spring XML.
{ .cc-lead }

<div class="cc-glance" markdown>

- **`@FF4JFeature("uid")`** injects a feature's state into a `boolean` or `Feature` field.
- **`@FF4JProperty("name")`** injects a property into a typed field or a `Property<?>` field.
- Values are read **once, when the bean is created**.
- For XML contexts: the **`<ff4j:ff4j>`** tag and **`@ff4jProperty{…}`** placeholders.

</div>

## What it is

Instead of calling `ff4j.check(...)` or `ff4j.getProperty(...)`, you can annotate a field and let
Spring fill it in. FF4j looks the value up in its stores while Spring creates the bean.

Because the value is read only once, use injection for settings that are fixed at startup.
For a feature you toggle at runtime, inject `FF4j` and call `check` at the point of use, or use
[`@Flip`](../aop/index.md).

## Usage

=== "Add the dependency"

    Included in the [Spring Boot starters](../spring-boot/index.md). In a plain Spring
    application, add `ff4j-aop` and scan `org.ff4j.spring`.

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-aop</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    ```java
    @Configuration
    @ComponentScan({"org.ff4j.spring", "com.example"})
    public class FF4jConfig {

      @Bean
      public FF4j ff4j() {
        return new FF4j("ff4j-features.xml");
      }
    }
    ```

=== "Inject a feature"

    ```java
    @Component
    public class CheckoutService {

      @FF4JFeature("new-checkout")
      private boolean newCheckout;          // state at startup

      @FF4JFeature(value = "beta-banner", required = false)
      private Feature betaBanner;           // the Feature itself, or null if missing
    }
    ```

=== "Inject a property"

    ```java
    @Component
    public class ClientSettings {

      @FF4JProperty("app.timeout")
      private int timeout;                  // converted from the property's type

      @FF4JProperty("app.theme")
      private Property<?> theme;            // the Property itself
    }
    ```

=== "Spring XML"

    The `ff4j` namespace creates the `FF4j` bean from a file, and the placeholder injects
    features and properties into other beans.

    ```xml title="applicationContext.xml"
    <beans xmlns="http://www.springframework.org/schema/beans"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xmlns:ff4j="http://www.ff4j.org/schema/springns"
           xsi:schemaLocation="
             http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
             http://www.ff4j.org/schema/springns http://www.ff4j.org/schema/springns/springns-tags-1.4.xsd">

      <ff4j:ff4j id="ff4j" autocreate="true" fileName="ff4j-features.xml" />
      <ff4j:property-placeholder />

      <bean id="settings" class="com.example.Settings">
        <property name="timeout" value="@ff4jProperty{app.timeout}" />
        <property name="newCheckout" value="@ff4jFeature{new-checkout}" />
      </bean>
    </beans>
    ```

    `fileName` loads features and properties into in-memory stores. `authManager` takes the id
    of an [`AuthorizationsManager`](../../core-concepts/permissions/index.md) bean.

## Key operations

??? abstract "Under the hood: how fields are filled"

    Source: [`AutowiredFF4JBeanPostProcessor`](https://github.com/ff4j/ff4j/blob/main/ff4j-aop/src/main/java/org/ff4j/spring/autowire/AutowiredFF4JBeanPostProcessor.java)

    ```mermaid
    flowchart LR
        A("Spring creates a bean") --> B("Post-processor finds<br/>@FF4JFeature / @FF4JProperty")
        B --> C("Reads the FF4j bean's stores")
        C --> D("Converts and sets the field")
    ```

    - `@FF4JFeature` accepts `boolean`, `Boolean` or `Feature` fields.
    - `@FF4JProperty` accepts a `Property<?>` field or a field of the property's value type
      (`int`, `long`, `double`, `boolean`, `String`…).
    - Both have `required`, `true` by default.

??? warning "Common errors"

    - **`IllegalStateException` "Cannot autowire FF4J annotated fields as no FF4j instance is
      available"**: declare an `FF4j` bean.
    - **`IllegalArgumentException` "Cannot autowiring field … "**: the feature or property isn't
      in the store and `required` is `true`. Declare it, or set `required = false`.
    - **`IllegalArgumentException` "Field annotated with @FF4JFeature must inherit from
      org.ff4j.Feature or be boolean"**: wrong field type. The same check applies to
      `@FF4JProperty` when the field type doesn't match the property type.
