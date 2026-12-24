# Quickstart

Your first feature toggle, in a few minutes.
{ .qs-lead }

<div class="qs-paths" markdown>

<a class="qs-path" href="#try-it-with-docker">
  <span class="qs-path__icon">:material-docker:</span>
  <span class="qs-path__title">Try it with Docker</span>
  <span class="qs-path__desc">Run a ready-made sample. No code.</span>
  <span class="qs-path__meta">~ 1 min</span>
</a>

<a class="qs-path" href="#add-it-to-your-spring-boot-app">
  <span class="qs-path__icon">:material-leaf:</span>
  <span class="qs-path__title">Add it to Spring Boot</span>
  <span class="qs-path__desc">Toggle a feature in your own app.</span>
  <span class="qs-path__meta">~ 5 min</span>
</a>

</div>

## Try it with Docker

<span class="qs-need">:material-check-circle-outline: Docker installed</span>

<div class="qs-steps" markdown>

1. **Start the sample**

    ```shell
    docker run -p 8080:8080 ff4j/ff4j-sample-springboot2x:1.8.5
    ```

2. **Open the app** at [localhost:8080](http://localhost:8080)

3. **Flip a switch** in the FF4j web console, linked from the home page

</div>

## Add it to your Spring Boot app

<span class="qs-need">:material-check-circle-outline: Spring Boot web app</span>
<span class="qs-need">:material-check-circle-outline: Java 17+</span>
<span class="qs-need">:material-check-circle-outline: Maven</span>

<div class="qs-steps" markdown>

1. **Add the dependency**

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-spring-boot-starter-webmvc</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

2. **Declare a feature**

    ```xml title="src/main/resources/ff4j-features.xml"
    <ff4j xmlns="http://www.ff4j.org/schema/ff4j">
      <features>
        <feature uid="hello" enable="true" />
      </features>
    </ff4j>
    ```

3. **Load FF4j**

    ```java title="FF4jConfiguration.java"
    @Configuration
    public class FF4jConfiguration {

        @Bean
        public FF4j ff4j() {
            return new FF4j(new XmlParser(), "ff4j-features.xml");
        }
    }
    ```

4. **Check the feature in your code**

    ```java
    if (ff4j.check("hello")) {
        // ON
    } else {
        // OFF
    }
    ```

5. **Run and toggle**

    ```shell
    mvn spring-boot:run
    ```

    Then flip `hello` at [localhost:8080/ff4j-console](http://localhost:8080/ff4j-console).

</div>

## Watch the demo

<div class="qs-video">
  <iframe src="https://www.youtube.com/embed/P6PtQtOYhus" title="FF4j demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>
