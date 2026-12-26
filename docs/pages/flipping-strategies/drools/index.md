# Drools

Drools business rules decide whether the feature is on.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Class**: `org.ff4j.drools.FF4jDroolsFlippingStrategy`, in the `ff4j-strategy-drools` module.
- **Parameters**: `ruleFiles` (comma-separated `.drl` files on the classpath) **or** `basename` (a session name from `kmodule.xml`). One is required.
- **Context**: optional; your rules can read anything you put in it.
- **Use it when**: the decision follows business rules that change often or are owned by another team.

</div>

## What it is

On each check, FF4j sends Drools an `FF4jDroolsRequest` with the feature name, the feature store
and the execution context, then fires the rules. A rule that matches the feature sets
`toggled = true` (on) and `evaluated = true`. If no rule sets `toggled`, the feature is off. The
feature store is also available to the rules as the global `store`.

!!! tip "One rule session for the whole application"

    The Drools session is created once per JVM, by the first feature that uses this strategy.
    Later features share it, and their `ruleFiles` or `basename` are ignored. Put the rules for
    all features in the same files, and match on `featureName` in each rule.

## Usage

=== "Add the dependency"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-strategy-drools</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Write the rules"

    ```text title="src/main/resources/ff4j-rules.drl"
    import org.ff4j.drools.FF4jDroolsRequest;
    global org.ff4j.core.FeatureStore store

    rule "vip-lounge: only for VIP customers"
        dialect "mvel"
        when
            $req : FF4jDroolsRequest( featureName == "vip-lounge", evaluated == false,
                                      executionContext.getString("tier", false) == "VIP" )
        then
            modify ($req) { evaluated = true, toggled = true };
    end
    ```

=== "XML"

    ```xml title="ff4j.xml"
    <feature uid="vip-lounge" enable="true">
      <flipstrategy class="org.ff4j.drools.FF4jDroolsFlippingStrategy">
        <param name="ruleFiles" value="ff4j-rules.drl" />
        <!-- or: <param name="basename" value="ff4jDroolsStrategy" /> -->
      </flipstrategy>
    </feature>
    ```

    `basename` is the name of a `<ksession>` declared in `META-INF/kmodule.xml`.

=== "YAML"

    ```yaml title="ff4j.yml"
    ff4j:
      features:
        - uid: vip-lounge
          enable: true
          flipstrategy:
            class: org.ff4j.drools.FF4jDroolsFlippingStrategy
            param:
              - name: ruleFiles
                value: ff4j-rules.drl
    ```

=== "Java"

    ```java
    Feature f = new Feature("vip-lounge", true);
    f.setFlippingStrategy(new FF4jDroolsFlippingStrategy(Set.of("ff4j-rules.drl")));
    // or: new FF4jDroolsFlippingStrategy("ff4jDroolsStrategy")   // basename
    ff4j.createFeature(f);
    ```

=== "Pass context"

    ```java
    FlippingExecutionContext ctx = new FlippingExecutionContext();
    ctx.addValue("tier", "VIP");

    ff4j.check("vip-lounge", ctx);   // true with the rule above
    ```

## Key operations

??? abstract "Under the hood: how it decides"

    Source: [`ff4j-strategy-drools`](https://github.com/ff4j/ff4j/tree/main/ff4j-strategy-drools)

    ```mermaid
    flowchart LR
        A("check(uid, ctx)") --> B("FF4jDroolsRequest<br/>uid · store · ctx")
        B --> C("Insert into the<br/>Drools session")
        C --> D("fireAllRules()")
        D --> E{"toggled?"}
        E -- yes --> ON("ON")
        E -- no --> OFF("OFF")
    ```

??? warning "Common errors"

    - **`IllegalArgumentException` "Init param 'basename' is required to fetch Drools
      settings"**: give `ruleFiles` or `basename`.
    - **`IllegalArgumentException` "Cannot find kName …, check kmodule.xml file"**: `basename`
      doesn't match a `<ksession name="…">` in `META-INF/kmodule.xml`.
    - **`IllegalArgumentException` "Cannot read resource …"**: a file in `ruleFiles` isn't on
      the classpath.
    - **A rule change has no effect**: the session is built once, at startup. Restart the
      application.
    - **Always off**: no rule matches the feature. Check the `featureName` in the rule.
