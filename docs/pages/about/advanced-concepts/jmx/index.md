# JMX

The JMX module lets you see and toggle features from JConsole, VisualVM or any JMX client.
{ .cc-lead }

<div class="cc-glance" markdown>

- One MBean, **`org.ff4j.jmx:type=FF4J`**, published through **Spring JMX**.
- Read every feature's state; **enable**, **disable** and manage **roles**.
- No web server needed: useful for back-end services and batch jobs.

</div>

## What it is

`FF4JMBean` is a Spring bean that wraps your `FF4j` bean and publishes a few of its operations
over JMX. Connect any JMX client to the running JVM and the MBean appears under `org.ff4j.jmx`.
Changes are made through `FF4j`, so they go to your store and, if it's on, to the
[audit](../audit/index.md) trail.

For a browser interface or remote automation, the Web Console and the
[REST API](../../../web/restful-api/index.md) do more.

## Usage

=== "Add the dependency"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-jmx</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Expose with Spring"

    Register `FF4JMBean` next to your `FF4j` bean and turn on MBean export.

    ```java title="FF4jConfig.java"
    @Configuration
    @EnableMBeanExport
    @Import(FF4JMBean.class)
    public class FF4jConfig {

      @Bean
      public FF4j ff4j() {
        return new FF4j("ff4j-features.xml");
      }
    }
    ```

    With Spring Boot, drop `@EnableMBeanExport` and set `spring.jmx.enabled: true` instead.

=== "Use from JConsole"

    1. Start the application, then run `jconsole` and pick its process.
    2. Open the **MBeans** tab, then **org.ff4j.jmx → FF4J**.
    3. **Attributes → FeaturesStatus** shows every feature and its state.
    4. **Operations** runs `enableFeature`, `disableFeature`, `getPermissions`,
       `grantRoleOnFeature` and `removeAuthRoleFromFeature`.

## Key operations

??? abstract "Under the hood: the `FF4JMBean`"

    Source: [`org.ff4j.jmx.FF4JMBean`](https://github.com/ff4j/ff4j/blob/main/ff4j-jmx/src/main/java/org/ff4j/jmx/FF4JMBean.java)

    ```mermaid
    classDiagram
        class FF4JMBean {
            <<MBean>>
            getFeaturesStatus() Map
            enableFeature(String featureId)
            disableFeature(String featureId)
            getPermissions(String featureId) Set
            grantRoleOnFeature(String authRole, String featureId)
            removeAuthRoleFromFeature(String authRole, String featureId)
        }
        class FF4j
        FF4JMBean --> FF4j : autowired
    ```

??? warning "Common errors"

    - **The MBean doesn't appear**: MBean export is off. Add `@EnableMBeanExport`, or
      `spring.jmx.enabled: true` with Spring Boot.
    - **`NoSuchBeanDefinitionException` for `FF4j`**: `FF4JMBean` needs an `FF4j` bean in the
      same Spring context.
    - **`FeatureNotFoundException`** from an operation: the feature id isn't in the store.
