# Release date

The feature turns on by itself at a given date and time.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Class**: `org.ff4j.strategy.time.ReleaseDateFlipStrategy`.
- **Parameters**: `releaseDate`, format `yyyy-MM-dd-HH:mm`. Required.
- **Context**: none.
- **Use it when**: a feature must go live at a planned time, such as a launch or a sale.

</div>

## What it is

Before the release date the feature is off; after it, the feature is on. The date is compared with
the clock of the server running the check, in that server's time zone. Nobody needs to be awake to
flip the feature at midnight.

!!! tip "Time zones"

    `2026-03-01-00:00` means midnight in the JVM's default time zone. If your servers run in UTC,
    write the date in UTC.

## Usage

=== "XML"

    ```xml title="ff4j.xml"
    <feature uid="spring-sale" enable="true">
      <flipstrategy class="org.ff4j.strategy.time.ReleaseDateFlipStrategy">
        <param name="releaseDate" value="2026-03-01-09:00" />
      </flipstrategy>
    </feature>
    ```

=== "YAML"

    ```yaml title="ff4j.yml"
    ff4j:
      features:
        - uid: spring-sale
          enable: true
          flipstrategy:
            class: org.ff4j.strategy.time.ReleaseDateFlipStrategy
            param:
              - name: releaseDate
                value: "2026-03-01-09:00"
    ```

=== "Java"

    ```java
    Feature f = new Feature("spring-sale", true);
    f.setFlippingStrategy(new ReleaseDateFlipStrategy("2026-03-01-09:00"));
    // or: new ReleaseDateFlipStrategy(someJavaUtilDate)
    ff4j.createFeature(f);
    ```

## Key operations

??? abstract "Under the hood: how it decides"

    Source: [`ReleaseDateFlipStrategy`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/strategy/time/ReleaseDateFlipStrategy.java)

    ```mermaid
    flowchart LR
        A("check") --> B{"now after<br/>releaseDate?"}
        B -- yes --> ON("ON")
        B -- no --> OFF("OFF")
    ```

??? warning "Common errors"

    - **`IllegalArgumentException` "Cannot parse release date, invalid format correct is
      'yyyy-MM-dd-HH:mm'"**: note the dash between the date and the time, for example
      `2026-03-01-09:00`.
    - **`IllegalArgumentException` "Parameter 'releaseDate' is required for this
      FlippingStrategy"**: add the parameter.
    - **The feature turns on an hour early or late**: the server's time zone isn't the one you
      wrote the date in.
