# Flipping strategy

A flipping strategy is a rule that decides, at each check, whether an enabled feature is really on.
{ .cc-lead }

<div class="cc-glance" markdown>

- Turn a feature on **for some users, some servers, some hours** or a **percentage** of requests.
- A strategy only runs when the feature is **enabled** and **allowed** for the user.
- Pass request data, such as the user or the country, with a **`FlippingExecutionContext`**.

</div>

## What it is

On its own, a feature is on or off for everyone. A strategy adds a condition: "on, but only for
50% of requests", "on, but only after 1 March", "on, but only for these users". FF4j asks the
strategy last, after it has checked that the feature is enabled and that the user has the right
[permissions](../permissions/index.md).

FF4j ships ready-made strategies (release date, office hours, whitelist, ponderation, expression…),
described in [Flipping strategies](../../../flipping-strategies/overview/index.md). When none fits,
write your own.

## Usage

=== "Attach"

    ```java
    // In code: ON for about half of the checks
    Feature f = new Feature("new-checkout", true);
    f.setFlippingStrategy(new PonderationStrategy(0.5));
    ff4j.createFeature(f);
    ```

    ```xml title="ff4j.xml"
    <feature uid="new-checkout" enable="true">
      <flipstrategy class="org.ff4j.strategy.PonderationStrategy">
        <param name="weight" value="0.5" />
      </flipstrategy>
    </feature>
    ```

=== "Pass context"

    ```java
    FlippingExecutionContext ctx = new FlippingExecutionContext();
    ctx.addValue("country", "FR");

    if (ff4j.check("new-checkout", ctx)) {
        // the strategy received the country
    }
    ```

    The context is kept per thread: later calls to `ff4j.check("...")` on the same thread reuse it,
    and `ff4j.getCurrentContext()` returns it.

=== "Write your own"

    ```java title="CountryStrategy.java"
    public class CountryStrategy extends AbstractFlipStrategy {

        private Set<String> countries = new HashSet<>();

        @Override
        public void init(String featureName, Map<String, String> params) {
            super.init(featureName, params);
            countries = Set.of(params.get("countries").split(","));
        }

        @Override
        public boolean evaluate(String featureName, FeatureStore store,
                                FlippingExecutionContext ctx) {
            return ctx != null && countries.contains(ctx.getString("country", false));
        }
    }
    ```

    ```xml title="ff4j.xml"
    <flipstrategy class="com.acme.CountryStrategy">
      <param name="countries" value="FR,BE,CH" />
    </flipstrategy>
    ```

    The full guide, with tests and pitfalls, is in
    [Write your own strategy](../../../flipping-strategies/custom-strategy/index.md).

## Key operations

??? abstract "Under the hood: `FlippingStrategy` and `FlippingExecutionContext`"

    Source: [`org.ff4j.core`](https://github.com/ff4j/ff4j/tree/main/ff4j-core/src/main/java/org/ff4j/core)

    ```mermaid
    classDiagram
        class FlippingStrategy {
            <<interface>>
            init(String featureName, Map params)
            getInitParams() Map
            evaluate(String featureName, FeatureStore store, FlippingExecutionContext ctx) boolean
        }
        class AbstractFlipStrategy {
            <<abstract>>
            assertRequiredParameter(String name)
            toJson() String
        }
        class FlippingExecutionContext {
            addValue(String key, Object value)
            getValue(String key, boolean required) Object
            getString(String key, boolean required) String
            getInt(String key) Integer
            getBoolean(String key) Boolean
            getDate(String key) Date
            containsKey(String key) boolean
        }
        FlippingStrategy <|.. AbstractFlipStrategy
        FlippingStrategy ..> FlippingExecutionContext : reads
    ```

    `init` receives the `<param>` values from the configuration. A strategy needs a no-argument
    constructor, because FF4j creates it from its class name.

??? warning "Common errors"

    - **`FeatureAccessException: Cannot instantiate Strategy`**: the strategy class isn't on the
      classpath, has no public no-argument constructor, or its `init` failed (for example, a missing `<param>`).
    - **`IllegalArgumentException` from `getValue(key, true)`**: a required context value is missing.
      Read optional values with `required = false` and handle `null`.
