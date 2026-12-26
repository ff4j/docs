# Server filter

The feature is on only on the servers you list.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Class**: `org.ff4j.strategy.ServerFilterStrategy`.
- **Parameters**: `grantedServers`, a comma-separated list of host names such as `node-1,node-2`. Required.
- **Context**: optional `serverHostName`. Without it, FF4j uses the local host name.
- **Use it when**: you try a feature on a canary server, or on one node of a cluster.

</div>

## What it is

Each server checks its own name against `grantedServers`. Deploy the same configuration
everywhere and the feature is on only on the listed machines. That makes this strategy a simple
canary: watch the listed node, then add more names.

!!! tip "Which name is used?"

    FF4j reads the name with `InetAddress.getLocalHost().getHostName()`. Containers often get a
    generated host name; set `serverHostName` in the context if you'd rather use your own name.
    As with [Client filter](../client-filter/index.md), write the list without spaces.

## Usage

=== "XML"

    ```xml title="ff4j.xml"
    <feature uid="new-indexer" enable="true">
      <flipstrategy class="org.ff4j.strategy.ServerFilterStrategy">
        <param name="grantedServers" value="node-1,node-2" />
      </flipstrategy>
    </feature>
    ```

=== "YAML"

    ```yaml title="ff4j.yml"
    ff4j:
      features:
        - uid: new-indexer
          enable: true
          flipstrategy:
            class: org.ff4j.strategy.ServerFilterStrategy
            param:
              - name: grantedServers
                value: node-1,node-2
    ```

=== "Java"

    ```java
    Feature f = new Feature("new-indexer", true);
    f.setFlippingStrategy(new ServerFilterStrategy("node-1,node-2"));
    ff4j.createFeature(f);
    ```

=== "Pass context"

    Only needed to use a name other than the local host name:

    ```java
    FlippingExecutionContext ctx = new FlippingExecutionContext();
    ctx.addValue(ServerFilterStrategy.SERVER_HOSTNAME, "node-1");   // "serverHostName"

    ff4j.check("new-indexer", ctx);   // true
    ```

## Key operations

??? abstract "Under the hood: how it decides"

    Source: [`ServerFilterStrategy`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/strategy/ServerFilterStrategy.java)

    ```mermaid
    flowchart LR
        A("check(uid, ctx)") --> B{"serverHostName<br/>in context?"}
        B -- yes --> N1("name = context value")
        B -- no --> N2("name = local host name")
        N1 --> C{"in grantedServers?"}
        N2 --> C
        C -- yes --> ON("ON")
        C -- no --> OFF("OFF")
    ```

??? warning "Common errors"

    - **Off on a listed server**: the host name isn't what you expect. Print
      `InetAddress.getLocalHost().getHostName()` on that server, and check for spaces in the list.
    - **`IllegalArgumentException` "Cannot find the target host by itself"**: the host name
      can't be resolved. Pass `serverHostName` in the context.
    - **`NullPointerException` while loading**: `grantedServers` is missing.
