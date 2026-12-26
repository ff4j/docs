# Expression

The feature is on when a boolean expression over other features is true, such as `payments & !maintenance`.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Class**: `org.ff4j.strategy.el.ExpressionFlipStrategy`.
- **Parameters**: `expression`, built from feature uids with `&` (and), `|` (or), `!` (not) and parentheses. Required.
- **Context**: optional `expression`, to replace the configured expression for one check.
- **Use it when**: a feature depends on others, for example "only if the new API is on".

</div>

## What it is

Each name in the expression is the uid of another feature. FF4j works out whether each of those
features is on, then computes the expression. A referenced feature that has its own strategy is
evaluated with it (unless that strategy is also an expression); otherwise its enabled state is
used. An unknown uid counts as off.

`!` binds tightest, then `&`, then `|`; use parentheses to be explicit. You may also write
` AND ` and ` OR ` with spaces around them. Spaces are removed before parsing, so feature uids in
an expression can't contain spaces.

## Usage

=== "XML"

    ```xml title="ff4j.xml"
    <feature uid="one-click-pay" enable="true">
      <flipstrategy class="org.ff4j.strategy.el.ExpressionFlipStrategy">
        <param name="expression" value="payments-v2 &amp; !maintenance" />
      </flipstrategy>
    </feature>
    ```

    In XML, write `&` as `&amp;`.

=== "YAML"

    ```yaml title="ff4j.yml"
    ff4j:
      features:
        - uid: one-click-pay
          enable: true
          flipstrategy:
            class: org.ff4j.strategy.el.ExpressionFlipStrategy
            param:
              - name: expression
                value: "payments-v2 & !maintenance"
    ```

=== "Java"

    The feature uid is passed twice: to the strategy and to the feature.

    ```java
    Feature f = new Feature("one-click-pay", true);
    f.setFlippingStrategy(new ExpressionFlipStrategy("one-click-pay", "payments-v2 & !maintenance"));
    ff4j.createFeature(f);
    ```

=== "Pass context"

    Try another expression for one check, without changing the configuration:

    ```java
    FlippingExecutionContext ctx = new FlippingExecutionContext();
    ctx.addValue("expression", "payments-v2 | beta");

    ff4j.check("one-click-pay", ctx);
    ```

    The context is also passed on to the strategies of the referenced features.

## Key operations

??? abstract "Under the hood: how it decides"

    Source: [`org.ff4j.strategy.el`](https://github.com/ff4j/ff4j/tree/main/ff4j-core/src/main/java/org/ff4j/strategy/el)

    ```mermaid
    flowchart TD
        A("check(uid, ctx)") --> B{"expression<br/>in context?"}
        B -- yes --> X1("use the context expression")
        B -- no --> X2("use the configured expression")
        X1 --> C("Read every feature:<br/>own strategy, or enabled state")
        X2 --> C
        C --> D("Compute ! then & then |")
        D --> R("ON / OFF")
    ```

    Parsed expressions are cached, so each distinct expression is parsed only once.

??? warning "Common errors"

    - **`IllegalArgumentException` "Parameter 'expression' is required for this
      FlippingStrategy"**: add the parameter.
    - **Always off**: a uid in the expression is misspelled; unknown features count as off.
    - **XML parse error**: a raw `&` in the XML file. Write `&amp;`.
    - **Slow checks on a large store**: every evaluation reads **all** features of the store.
      Put a [cache](../../about/advanced-concepts/caching/index.md) in front of it.
