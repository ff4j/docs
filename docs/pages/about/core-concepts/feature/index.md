# Feature

A feature is a flag that turns a piece of your application on or off at runtime, without a redeploy.
{ .cc-lead }

<div class="cc-glance" markdown>

- Each feature has a **unique id** (`uid`) and an **on/off state**.
- Your code asks `ff4j.check("uid")` and runs the matching branch.
- You can add a **group**, **permissions** or a **flipping strategy** when you need them.

</div>

## What it is

A feature models one unit of behavior: a new button, a new algorithm, a new data source. It can live in
any layer of your application, from the user interface down to data access. FF4j provides an
integration point for each layer.

![Application layers where a feature can be checked](img/application-layers.svg)

In code, a feature is just a condition:

```java
if (ff4j.check("f1")) {
    // new behavior
} else {
    // current behavior
}
```

## Usage

=== "Create"

    ```java
    // Disabled, no description, group, permissions or strategy
    Feature f1 = new Feature("f1");

    // Enabled, with a description
    Feature f2 = new Feature("f2", true, "This is feature f2");

    ff4j.createFeature(f2);
    ```

=== "Check"

    ```java
    if (ff4j.check("f1")) {
        System.out.println("f1 is ON");
    } else {
        System.out.println("f1 is OFF");
    }
    ```

=== "Enable / Disable"

    ```java
    ff4j.enable("f1");   // turn ON
    ff4j.disable("f1");  // turn OFF
    ```

## Key operations

??? abstract "Under the hood: the `Feature` class"

    Source: [`org.ff4j.core.Feature`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/core/Feature.java)

    Only `uid` is required. A feature is off by default, and can also carry a
    [group](../feature-groups/index.md), [permissions](../../../security/spring/index.md), a
    [flipping strategy](../../../flipping-strategies/overview/index.md) and
    [custom properties](../property/index.md).

    ```mermaid
    classDiagram
        class Feature {
            - String uid
            - boolean enable
            - String description
            - String group
            - Set~String~ permissions
            - FlippingStrategy flippingStrategy
            - Map~String, Property~ customProperties
            + enable()
            + disable()
            + toggle()
            + addProperty(Property p)
            + getProperty(String name) Property
            + toJson() String
        }
    ```

    Each attribute also has a getter and a setter. Constructors accept the attributes in order:
    `Feature(uid)`, `Feature(uid, enable)`, `Feature(uid, enable, description)`, and so on up to
    `Feature(uid, enable, description, group, permissions, strategy)`.
