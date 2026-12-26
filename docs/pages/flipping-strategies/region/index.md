# Region

The feature is on only for the regions you list, such as `EU` or `US`.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Class**: `org.ff4j.strategy.RegionFlippingStrategy`.
- **Parameters**: `environments`, a comma-separated list of regions such as `EU,APAC`. Required.
- **Context**: `region`, the caller's region. Required on every check.
- **Use it when**: you launch a feature country by country, or keep it out of a region for legal reasons.

</div>

## What it is

The caller passes its region in a `FlippingExecutionContext`, and the feature is on when that
region is in the list. The names are yours: `EU`, `FR`, `us-east-1`… as long as the context value
is written exactly as in the list.

!!! note "The parameter is called `environments`"

    The list of regions is read from a parameter named `environments`, not `regions`. As with
    [Client filter](../client-filter/index.md), write it without spaces.

## Usage

=== "XML"

    ```xml title="ff4j.xml"
    <feature uid="instant-payout" enable="true">
      <flipstrategy class="org.ff4j.strategy.RegionFlippingStrategy">
        <param name="environments" value="EU,APAC" />
      </flipstrategy>
    </feature>
    ```

=== "YAML"

    ```yaml title="ff4j.yml"
    ff4j:
      features:
        - uid: instant-payout
          enable: true
          flipstrategy:
            class: org.ff4j.strategy.RegionFlippingStrategy
            param:
              - name: environments
                value: EU,APAC
    ```

=== "Java"

    There is no shortcut constructor: pass the parameter to `init`.

    ```java
    RegionFlippingStrategy strategy = new RegionFlippingStrategy();
    Map<String, String> params = new HashMap<>();   // keep it mutable
    params.put("environments", "EU,APAC");
    strategy.init("instant-payout", params);

    Feature f = new Feature("instant-payout", true);
    f.setFlippingStrategy(strategy);
    ff4j.createFeature(f);
    ```

=== "Pass context"

    ```java
    FlippingExecutionContext ctx = new FlippingExecutionContext();
    ctx.addValue(RegionFlippingStrategy.PARAMNAME_USER_REGION, "EU");   // "region"

    ff4j.check("instant-payout", ctx);   // true
    ```

## Key operations

??? abstract "Under the hood: how it decides"

    Source: [`RegionFlippingStrategy`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/strategy/RegionFlippingStrategy.java)

    ```mermaid
    flowchart LR
        A("check(uid, ctx)") --> B{"region<br/>in context?"}
        B -- no --> E("IllegalArgumentException")
        B -- yes --> C{"in environments?"}
        C -- yes --> ON("ON")
        C -- no --> OFF("OFF")
    ```

??? warning "Common errors"

    - **`IllegalArgumentException`** about a missing `region`: the context has no `region` key.
      Always call `ff4j.check(uid, ctx)`.
    - **`NullPointerException`** on `check(uid)`: without a context, FF4j reuses the last context
      passed on the same thread, and there is none yet. Pass one explicitly.
    - **`IllegalArgumentException` "Parameter 'environments' is required for this
      FlippingStrategy"**: add the parameter.
