# Ponderation

The feature is on for a given share of calls, for example 10%.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Class**: `org.ff4j.strategy.PonderationStrategy`, also available as `org.ff4j.strategy.DarkLaunchStrategy`.
- **Parameters**: `weight`, a number from `0` to `1`. Optional, default `0.5`.
- **Context**: none.
- **Use it when**: you roll a feature out gradually, or try it on a slice of traffic.

</div>

## What it is

On each check, FF4j draws a random number between 0 and 1 and turns the feature on when it is less
than or equal to `weight`. With `weight = 0.1`, about one call in ten gets the feature. Raise the
weight step by step to roll it out, then remove the strategy when it reaches `1`.

!!! tip "Random on every call"

    The draw is made on every `check`, not once per user. The same user can see the feature on
    one call and off on the next. To keep a user on one side, use
    [Client filter](../client-filter/index.md) or [write your own](../../about/core-concepts/flipping-strategy/index.md)
    strategy based on a hash of the user id.

### Dark launch

`DarkLaunchStrategy` is the same strategy under another name: it adds no code. Use it when the
name says what you mean, for example to send a share of traffic to new code whose result users
don't see yet.

```xml title="ff4j.xml"
<flipstrategy class="org.ff4j.strategy.DarkLaunchStrategy">
  <param name="weight" value="0.1" />
</flipstrategy>
```

## Usage

=== "XML"

    ```xml title="ff4j.xml"
    <feature uid="new-checkout" enable="true">
      <flipstrategy class="org.ff4j.strategy.PonderationStrategy">
        <param name="weight" value="0.1" />
      </flipstrategy>
    </feature>
    ```

=== "YAML"

    ```yaml title="ff4j.yml"
    ff4j:
      features:
        - uid: new-checkout
          enable: true
          flipstrategy:
            class: org.ff4j.strategy.PonderationStrategy
            param:
              - name: weight
                value: 0.1
    ```

=== "Java"

    ```java
    Feature f = new Feature("new-checkout", true);
    f.setFlippingStrategy(new PonderationStrategy(0.1));
    ff4j.createFeature(f);
    ```

## Key operations

??? abstract "Under the hood: how it decides"

    Source: [`PonderationStrategy`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/strategy/PonderationStrategy.java)

    ```mermaid
    flowchart LR
        A("check") --> B("r = Math.random()")
        B --> C{"r <= weight?"}
        C -- yes --> ON("ON")
        C -- no --> OFF("OFF")
    ```

??? warning "Common errors"

    - **`IllegalArgumentException` "The ponderation value is a percentage and should be set
      between 0 and 1"**: write `0.1` for 10%, not `10`.
    - **`NumberFormatException`**: `weight` isn't a number. Use a dot as the decimal separator.
