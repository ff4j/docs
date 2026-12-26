# Write your own strategy

When no built-in strategy fits, write one: a Java class with a rule, declared like any other strategy.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Class**: your own, extending `org.ff4j.strategy.AbstractFlipStrategy`.
- **Parameters**: any you like, read in `init` from the `<param>` values.
- **Context**: optional. Read request values from the `FlippingExecutionContext`.
- **Use it when**: the rule depends on your business, such as a user's plan, a tenant or a hash of the user id.

</div>

## What it is

A strategy is a class with one important method, `evaluate`, which returns `true` when the
feature should be on. FF4j calls it only after the feature is enabled and the user is
[allowed](../../about/core-concepts/permissions/index.md). FF4j creates the strategy from its class
name, then calls `init` with the parameters from the configuration.

The example on this page turns a feature on for a fixed share of **users**, not of calls: the same
user always gets the same answer. That's what [Ponderation](../ponderation/index.md) can't do.

!!! tip "Keep `evaluate` fast"

    `evaluate` runs on every `check`. Do the parsing and set-up in `init`, and avoid network calls
    in `evaluate`. If you need remote data, cache it.

## Usage

=== "1. Write the class"

    ```java title="StickyPercentageStrategy.java"
    public class StickyPercentageStrategy extends AbstractFlipStrategy {

        private static final String PARAM_PERCENT = "percent";
        private int percent = 0;

        public StickyPercentageStrategy() {}                  // required: FF4j calls it

        public StickyPercentageStrategy(int percent) {        // handy in code
            this.percent = percent;
        }

        @Override
        public void init(String featureName, Map<String, String> params) {
            super.init(featureName, params);
            assertRequiredParameter(PARAM_PERCENT);           // IllegalArgumentException if missing
            this.percent = Integer.parseInt(params.get(PARAM_PERCENT));
        }

        @Override
        public boolean evaluate(String featureName, FeatureStore store,
                                FlippingExecutionContext ctx) {
            if (ctx == null || !ctx.containsKey("user")) {
                return false;                                  // no user: stay off
            }
            String user = ctx.getString("user", true);
            int bucket = Math.floorMod((featureName + user).hashCode(), 100);
            return bucket < percent;
        }

        @Override
        public Map<String, String> getInitParams() {          // what stores save
            initParams.put(PARAM_PERCENT, String.valueOf(percent));
            return initParams;
        }
    }
    ```

=== "2. Declare it (XML)"

    ```xml title="ff4j.xml"
    <feature uid="new-checkout" enable="true">
      <flipstrategy class="com.acme.StickyPercentageStrategy">
        <param name="percent" value="20" />
      </flipstrategy>
    </feature>
    ```

=== "2. Declare it (YAML)"

    ```yaml title="ff4j.yml"
    ff4j:
      features:
        - uid: new-checkout
          enable: true
          flipstrategy:
            class: com.acme.StickyPercentageStrategy
            param:
              - name: percent
                value: "20"
    ```

=== "2. Declare it (Java)"

    ```java
    Feature f = new Feature("new-checkout", true);
    f.setFlippingStrategy(new StickyPercentageStrategy(20));
    ff4j.createFeature(f);
    ```

=== "3. Pass context"

    ```java
    FlippingExecutionContext ctx = new FlippingExecutionContext();
    ctx.addValue("user", currentUser.getId());

    if (ff4j.check("new-checkout", ctx)) {
        // about 20% of users, always the same ones
    }
    ```

=== "4. Test it"

    ```java
    @Test
    void sameUserAlwaysGetsTheSameAnswer() {
        FF4j ff4j = new FF4j();
        Feature f = new Feature("new-checkout", true);
        f.setFlippingStrategy(new StickyPercentageStrategy(20));
        ff4j.createFeature(f);

        FlippingExecutionContext ctx = new FlippingExecutionContext();
        ctx.addValue("user", "alice");
        boolean first = ff4j.check("new-checkout", ctx);

        for (int i = 0; i < 100; i++) {
            assertEquals(first, ff4j.check("new-checkout", ctx));
        }
    }
    ```

    Also test `init` with the XML: load an `ff4j.xml` that uses your class, so a typo in the class
    name or a missing parameter fails the build, not production.

## Key operations

- **Keep a no-argument constructor**: FF4j creates the strategy by reflection from its class name.
- **Read parameters in `init`**: they arrive as strings; use `assertRequiredParameter` for the
  mandatory ones.
- **Return them in `getInitParams`**: stores, the REST API and the console save and show the
  strategy from this map. A value set in a constructor and missing from the map is lost on save.
- **Handle a missing context**: `ctx` is `null` when the caller never passed one on this thread.
- **Use the store when needed**: `evaluate` receives the `FeatureStore`, so a rule can depend on
  other features, as [Expression](../expression/index.md) does.

??? abstract "Under the hood: how FF4j builds and calls a strategy"

    Source: [`AbstractFlipStrategy`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/strategy/AbstractFlipStrategy.java),
    [`MappingUtil`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/utils/MappingUtil.java)

    1. A store reads the class name and the parameters (from XML, a database row or JSON).
    2. `MappingUtil.instanceFlippingStrategy` loads the class, calls the no-argument constructor,
       then `init(featureName, params)`.
    3. On each `check`, FF4j tests that the feature is enabled and allowed, then calls
       `evaluate(featureName, featureStore, context)`.
    4. On save, the store writes `getClass().getName()` and `getInitParams()`.

    `check(uid)` without a context passes the context last set on the current thread, or `null`.
    To load classes from a custom class loader, call `MappingUtil.setClassLoader(...)` at start.

??? warning "Common errors"

    - **`FeatureAccessException` "Cannot instantiate Strategy, no default constructor available"**:
      the class isn't on the classpath, has no public no-argument constructor, or `init` threw.
    - **`IllegalArgumentException` "Parameter 'percent' is required for this FlippingStrategy"**:
      add the `<param>` to the configuration.
    - **The parameters are lost after saving to a database**: `getInitParams` doesn't return them.
      Override it, as in the example.
    - **`NullPointerException` in `evaluate`**: the caller passed no context. Check for `null`
      before reading it.
    - **The feature is off for everyone**: the context key doesn't match. `"user"` in the strategy
      must be `"user"` in `addValue`.
