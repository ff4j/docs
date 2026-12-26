# Architecture

How the pieces of FF4j fit together, in one picture.
{ .cc-lead }

<div class="cc-glance" markdown>

- Your code asks **one question**: is this feature on?
- **FF4j core** answers it, using rules called flipping strategies.
- Features, properties and audit events live in **stores** you can swap.
- A **REST API** and a **web console** let you change features at runtime.

</div>

## What it is

```mermaid
%%{init: {"flowchart": {"curve": "linear", "nodeSpacing": 40, "rankSpacing": 50}}}%%
flowchart TB
    APP("<b>Your application</b><br/>UI · services · REST clients")
    ADMIN("<b>Management</b><br/>REST API · Web Console")
    CORE("<b>FF4j core</b><br/>checks state · roles · rules")
    STRAT("<b>Flipping strategies</b><br/>date · user · percentage…")
    STORES("<b>Stores</b><br/>features · properties · events")

    APP -- "check('f1')" --> CORE
    ADMIN -- "enable / disable" --> CORE
    CORE --> STRAT
    CORE <--> STORES

    classDef core fill:#2fbf71,stroke:#1f6c4f,color:#fff;
    classDef box fill:transparent,stroke:#2fbf71,stroke-width:1px;
    class CORE core;
    class APP,ADMIN,STRAT,STORES box;
```

<div class="cc-components" markdown>

<a class="cc-comp cc-comp--core" href="#key-operations">
  <span class="cc-comp__icon">:material-cog-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">FF4j core</span>
    <span class="cc-comp__desc">The decision maker. Every rule is applied here before a feature is allowed.</span>
  </span>
</a>

<a class="cc-comp" href="../feature/">
  <span class="cc-comp__icon">:material-application-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Your application</span>
    <span class="cc-comp__desc">Asks whether a feature is on, then runs the right code path.</span>
  </span>
</a>

<a class="cc-comp" href="../flipping-strategy/">
  <span class="cc-comp__icon">:material-call-split:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Flipping strategies</span>
    <span class="cc-comp__desc">Rules that refine "on": by date, user, percentage… or your own.</span>
  </span>
</a>

<a class="cc-comp" href="../../../stores/overview/">
  <span class="cc-comp__icon">:material-database-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Stores</span>
    <span class="cc-comp__desc">Keep features, properties and events: in-memory, JDBC, Redis…</span>
  </span>
</a>

<a class="cc-comp" href="../../../web/web-console/">
  <span class="cc-comp__icon">:material-monitor-dashboard:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Management</span>
    <span class="cc-comp__desc">Change features at runtime from the REST API or the Web Console.</span>
  </span>
</a>

</div>

## Usage

=== "Set up"

    ```java
    // FF4j core + in-memory stores, loaded from an XML file
    FF4j ff4j = new FF4j("ff4j-features.xml");

    // Optional: record every check as an audit event
    ff4j.audit(true);
    ```

=== "Swap a store"

    ```java
    // Same core, features and properties now kept in a database
    ff4j.setFeatureStore(new JdbcFeatureStore(dataSource));
    ff4j.setPropertiesStore(new JdbcPropertyStore(dataSource));
    ```

## Key operations

??? abstract "Under the hood: what FF4j core checks on every `ff4j.check(...)`"

    ```mermaid
    flowchart LR
        A["check('f1')"] --> B{"Exists?"}
        B -- no --> X["Error<br/>(or created OFF, if auto-create is on)"]
        B -- yes --> C{"Enabled?"}
        C -- no --> OFF["OFF"]
        C -- yes --> D{"Permissions<br/>granted?"}
        D -- no --> OFF
        D -- yes --> E{"Strategy<br/>says yes?"}
        E -- no --> OFF
        E -- yes --> ON["ON"]
    ```

    1. **Exists**: the feature must be declared, usually in a [configuration file](../configuration/index.md). Otherwise FF4j throws a `FeatureNotFoundException`, or creates the feature disabled if auto-create is on.
    2. **Enabled**: its on/off switch must be on.
    3. **Permissions**: if roles are set and security is configured, the current user must have one of them. See [Permissions](../permissions/index.md).
    4. **Strategy**: if a flipping strategy is attached, it must return `true`. See [Flipping strategy](../flipping-strategy/index.md).

    If audit is enabled, each check is also recorded as an event. See [Audit](../../advanced-concepts/audit/index.md).
