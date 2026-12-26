# Flipping strategies

FF4j ships ready-made strategies that decide when an enabled feature is really on.
{ .cc-lead }

<div class="cc-glance" markdown>

- A strategy runs **only when the feature is enabled** and the user is **allowed**.
- Attach **one strategy per feature**, in the configuration file or in code.
- Most strategies take **parameters**; some also read values the caller passes in a **context**.
- None fits? [Write your own](../../about/core-concepts/flipping-strategy/index.md).

</div>

## What it is

On its own, a feature is on or off for everyone. A strategy adds a condition, such as "for half of
the calls" or "only after 1 March". FF4j asks the strategy last, after the enabled and
[permissions](../../about/core-concepts/permissions/index.md) checks. How strategies run, and how to
pass a context, is explained in
[Core concepts › Flipping strategy](../../about/core-concepts/flipping-strategy/index.md).

## Which strategy should I use?

Pick the group that matches what should decide, then the strategy.

:material-dice-multiple-outline: Chance
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp cc-comp--wide" href="../ponderation/">
  <span class="cc-comp__icon">:material-percent-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Ponderation <span class="cc-tag">also Dark launch</span></span>
    <span class="cc-comp__desc">On for a share of calls, for example 10%.</span>
  </span>
</a>

</div>

:material-clock-outline: Time
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../release-date/">
  <span class="cc-comp__icon">:material-calendar-clock:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Release date</span>
    <span class="cc-comp__desc">On from a given date and time.</span>
  </span>
</a>

<a class="cc-comp" href="../office-hour/">
  <span class="cc-comp__icon">:material-briefcase-clock-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Office hour <span class="cc-tag">optional context</span></span>
    <span class="cc-comp__desc">On during opening hours, off on public holidays.</span>
  </span>
</a>

</div>

:material-account-group-outline: Who & where
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../client-filter/">
  <span class="cc-comp__icon">:material-account-check-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Client filter <span class="cc-tag">context</span> <span class="cc-tag">also Whitelist / Blacklist</span></span>
    <span class="cc-comp__desc">On for the clients you list, or for everyone except them.</span>
  </span>
</a>

<a class="cc-comp" href="../server-filter/">
  <span class="cc-comp__icon">:material-server-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Server filter <span class="cc-tag">optional context</span></span>
    <span class="cc-comp__desc">On only on the servers you list.</span>
  </span>
</a>

<a class="cc-comp cc-comp--wide" href="../region/">
  <span class="cc-comp__icon">:material-earth:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Region <span class="cc-tag">context</span></span>
    <span class="cc-comp__desc">On only in the regions you list.</span>
  </span>
</a>

</div>

:material-function-variant: Logic & rules
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../expression/">
  <span class="cc-comp__icon">:material-code-braces:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Expression</span>
    <span class="cc-comp__desc">On when other features are, for example <code>a &amp; !b</code>.</span>
  </span>
</a>

<a class="cc-comp" href="../drools/">
  <span class="cc-comp__icon">:material-scale-balance:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Drools <span class="cc-tag">extra module</span></span>
    <span class="cc-comp__desc">On when your business rules say so.</span>
  </span>
</a>

</div>

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp cc-comp--core" href="../../about/core-concepts/flipping-strategy/">
  <span class="cc-comp__icon">:material-tools:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">None of these? Write your own</span>
    <span class="cc-comp__desc">Extend <code>AbstractFlipStrategy</code> and implement <code>evaluate</code>.</span>
  </span>
</a>

</div>

<span class="cc-tag">context</span> means the caller must pass a value in a `FlippingExecutionContext`, as shown on each page.
{ .cc-note }

## Attach a strategy

The same pattern works for every strategy: a class name and its parameters.

=== "XML"

    ```xml title="ff4j.xml"
    <feature uid="new-checkout" enable="true">
      <flipstrategy class="org.ff4j.strategy.PonderationStrategy">
        <param name="weight" value="0.5" />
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
                value: 0.5
    ```

=== "Java"

    ```java
    Feature f = new Feature("new-checkout", true);
    f.setFlippingStrategy(new PonderationStrategy(0.5));
    ff4j.createFeature(f);
    ```
