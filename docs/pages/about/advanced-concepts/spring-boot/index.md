# Spring boot

The FF4j Spring Boot starters add an `FF4j` bean, a REST API and, for Spring MVC, the Web Console.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Two starters**: `ff4j-spring-boot-starter-webmvc` and `ff4j-spring-boot-starter-webflux` (beta).
- Adds the **REST API** at `/api/ff4j`, **OpenAPI** docs, and the **Web Console** at `/ff4j-web-console` (webmvc only).
- Configured with `ff4j.*` keys in `application.yml`.
- `@Flip`, `@FF4JFeature` and `@FF4JProperty` **work out of the box**.

</div>

## What it is

Add a starter and Spring Boot sets FF4j up for you. If you declare no `FF4j` bean, the starter
creates an empty one that keeps features in memory. Most applications declare their own bean so
they can load a [configuration file](../../core-concepts/configuration/index.md) or use a
[store](../../core-concepts/feature-store/index.md).

The **webmvc** starter is the complete one: REST API, OpenAPI docs and Web Console. The
**webflux** starter gives the REST API and OpenAPI docs only, and is still in beta.

The starter also scans the FF4j Spring packages, so the [`@Flip`](../aop/index.md) annotation
and [field injection](../spring-annotations/index.md) need no extra setup.

!!! info "Samples"

    Complete projects:
    [webmvc sample](https://github.com/ff4j/ff4j-samples/tree/master/ff4j-spring-boot-samples/ff4j-spring-boot-starter-webmvc-sample) ·
    [webflux sample](https://github.com/ff4j/ff4j-samples/tree/master/ff4j-spring-boot-samples/ff4j-spring-boot-starter-webflux-sample)

## Usage

=== "Add the dependency"

    ```xml title="pom.xml (Spring MVC)"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-spring-boot-starter-webmvc</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    ```xml title="pom.xml (Spring WebFlux, beta)"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-spring-boot-starter-webflux</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Declare your FF4j bean"

    Your bean replaces the default, empty one.

    ```java title="FF4jConfig.java"
    @Configuration
    public class FF4jConfig {

      @Bean
      public FF4j ff4j() {
        return new FF4j(new XmlParser(), "ff4j-features.xml");
      }
    }
    ```

    ```kotlin title="FF4jConfig.kt"
    @Configuration
    class FF4jConfig {

      @Bean
      fun ff4j(): FF4j = FF4j(XmlParser(), "ff4j-features.xml")
    }
    ```

=== "application.yml"

    Every key is optional. The values shown are the defaults.

    ```yaml title="application.yml"
    ff4j:
      audit:
        enabled: false                       # record checks and changes (see Audit)
      api:
        context-path: /api/ff4j              # base path of the REST API
        spring-doc:
          enabled: false                     # show the FF4j endpoints in OpenAPI / Swagger UI
          group: ff4j                        # OpenAPI group name for those endpoints
      web-console:
        enabled: true                        # webmvc only
        context-path: /ff4j-web-console      # webmvc only
    ```

    !!! note

        The starter's metadata says `ff4j.web-console.enabled` defaults to `false`, but the
        console is **on when the key is missing**. Set it to `false` to turn the console off.

=== "Run"

    ```bash
    mvn spring-boot:run
    ```

    - Web Console: `http://localhost:8080/ff4j-web-console`
    - REST API: `http://localhost:8080/api/ff4j`
    - Swagger UI, with `ff4j.api.spring-doc.enabled: true`: `http://localhost:8080/swagger-ui/index.html`

## Key operations

??? abstract "Under the hood: what the starter auto-configures"

    Source: [`ff4j-spring-boot-starter-parent`](https://github.com/ff4j/ff4j-spring-boot-starter-parent)

    ```mermaid
    classDiagram
        class FF4JConfiguration {
            <<AutoConfiguration>>
            FF4j bean (if missing)
            audit from ff4j.audit.enabled
            scans REST API, services, aop, spring
        }
        class FF4JOpenApiConfiguration {
            <<AutoConfiguration>>
            GroupedOpenApi for ff4j.api.context-path
            needs springdoc on the classpath
        }
        class FF4JWebConsoleConfiguration {
            <<AutoConfiguration, webmvc>>
            FF4jDispatcherServlet
            mapped on ff4j.web-console.context-path
        }
        FF4JConfiguration <.. FF4JOpenApiConfiguration : after
        FF4JConfiguration <.. FF4JWebConsoleConfiguration : after
    ```

    The REST API and the services behind it come from `ff4j-spring-rest-api` and
    `ff4j-spring-services`, which both starters include.

??? warning "Common errors"

    - **Web Console returns 404**: the path is `/ff4j-web-console` (or your
      `ff4j.web-console.context-path`). The webflux starter has no console.
    - **No features in the console or the API**: the default bean is empty. Declare your own
      `FF4j` bean that loads a file or a store.
    - **FF4j endpoints missing from Swagger UI**: they are hidden by default. Set
      `ff4j.api.spring-doc.enabled: true`.
