# Client filter

The feature is on only for the clients you list, identified by a name the caller passes in.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Class**: `org.ff4j.strategy.ClientFilterStrategy`, also available as `WhiteListStrategy`; `BlackListStrategy` does the opposite.
- **Parameters**: `grantedClients`, a comma-separated list such as `client-a,client-b`. Required.
- **Context**: `clientHostName`, the caller's name. Required on every check.
- **Use it when**: a feature is for some partners, tenants or client hosts only.

</div>

## What it is

The caller says who is asking by putting `clientHostName` in a `FlippingExecutionContext`. The
feature is on when that name is in `grantedClients`. Despite its name, the value can be any
identifier: a host name, a tenant id, a partner code or a user name.

!!! tip "No spaces in the list"

    Names read from a configuration file are split on commas but not trimmed:
    `client-a, client-b` grants `client-a` and `" client-b"`. Write `client-a,client-b`.

### Whitelist

`WhiteListStrategy` is the same strategy under another name: it adds no code and uses the same
parameter and context key.

```xml title="ff4j.xml"
<flipstrategy class="org.ff4j.strategy.WhiteListStrategy">
  <param name="grantedClients" value="client-a,client-b" />
</flipstrategy>
```

### Blacklist

`BlackListStrategy` reverses the result: the feature is on for **every client except** the ones
listed. The parameter is still called `grantedClients`, and `clientHostName` is still required.

```xml title="ff4j.xml"
<flipstrategy class="org.ff4j.strategy.BlackListStrategy">
  <param name="grantedClients" value="legacy-app" />
</flipstrategy>
```

## Usage

=== "XML"

    ```xml title="ff4j.xml"
    <feature uid="partner-api-v2" enable="true">
      <flipstrategy class="org.ff4j.strategy.ClientFilterStrategy">
        <param name="grantedClients" value="client-a,client-b" />
      </flipstrategy>
    </feature>
    ```

=== "YAML"

    ```yaml title="ff4j.yml"
    ff4j:
      features:
        - uid: partner-api-v2
          enable: true
          flipstrategy:
            class: org.ff4j.strategy.ClientFilterStrategy
            param:
              - name: grantedClients
                value: client-a,client-b
    ```

=== "Java"

    ```java
    Feature f = new Feature("partner-api-v2", true);
    f.setFlippingStrategy(new ClientFilterStrategy("client-a,client-b"));
    // or: new WhiteListStrategy("client-a,client-b")
    // or: new BlackListStrategy("legacy-app")
    ff4j.createFeature(f);
    ```

=== "Pass context"

    ```java
    FlippingExecutionContext ctx = new FlippingExecutionContext();
    ctx.addValue(ClientFilterStrategy.CLIENT_HOSTNAME, "client-a");   // "clientHostName"

    ff4j.check("partner-api-v2", ctx);   // true
    ```

## Key operations

??? abstract "Under the hood: how it decides"

    Source: [`ClientFilterStrategy`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/strategy/ClientFilterStrategy.java) ·
    [`BlackListStrategy`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/strategy/BlackListStrategy.java)

    ```mermaid
    flowchart LR
        A("check(uid, ctx)") --> B{"clientHostName<br/>in context?"}
        B -- no --> E("IllegalArgumentException")
        B -- yes --> C{"in grantedClients?"}
        C -- yes --> ON("ON<br/>(OFF for blacklist)")
        C -- no --> OFF("OFF<br/>(ON for blacklist)")
    ```

??? warning "Common errors"

    - **`IllegalArgumentException` "To work with … you must provide 'clientHostName' parameter
      in execution context"**: call `ff4j.check(uid, ctx)` with the key set. `check(uid)`
      only reuses the last context passed on the same thread. This applies to the blacklist too.
    - **A listed client is refused**: a space or a different case in the list or in the
      context value. The comparison is exact.
    - **`NullPointerException` while loading**: `grantedClients` is missing.
