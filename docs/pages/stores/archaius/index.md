# Archaius

Share properties between FF4j and Netflix Archaius: read Archaius as an FF4j store, or serve FF4j
properties to Archaius.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-archaius`
- **Provides**: <span class="cc-tag">Properties</span>
- **Classes**: `PropertyStoreArchaius`, `FF4jPolledConfigurationSource`.
- **Use it when**: your services already read dynamic properties with Archaius 1.

</div>

## What it is

Archaius 1 (`archaius-core`) is built on Apache Commons Configuration, so this module extends the
[Commons Configuration](../commons-config/index.md) store. It works in two directions:

- **`PropertyStoreArchaius`** uses an Archaius configuration as the FF4j property store. When no
  configuration is installed in Archaius yet, it installs this one with `ConfigurationManager`.
- **`FF4jPolledConfigurationSource`** turns an FF4j property store into an Archaius polled source:
  Archaius reloads the values on a schedule, so a change made in the FF4j console reaches
  `DynamicProperty` readers.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-archaius</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "FF4j → Archaius"

    ```java
    PropertyStore ff4jStore = new JdbcPropertyStore(dataSource);

    PolledConfigurationSource source = new FF4jPolledConfigurationSource(ff4jStore);
    AbstractPollingScheduler scheduler = new FixedDelayPollingScheduler(0, 10_000, true);
    ConfigurationManager.install(new DynamicConfiguration(source, scheduler));

    DynamicStringProperty url = DynamicPropertyFactory.getInstance()
        .getStringProperty("service.url", "http://default");
    ```

=== "Archaius → FF4j"

    ```java
    AbstractConfiguration archaius = ConfigurationManager.getConfigInstance();

    FF4j ff4j = new FF4j("ff4j-features.xml");
    ff4j.setPropertiesStore(new PropertyStoreArchaius(archaius));
    ```

=== "Shortcut"

    Build an Archaius view over an FF4j store in one line:

    ```java
    PropertyStore archaiusStore = new PropertyStoreArchaius(new InMemoryPropertyStore("ff4j.xml"));
    ```

## Key operations

- **Polling delay**: set by the `FixedDelayPollingScheduler` (initial delay, delay in ms, ignore
  deletes).
- **One installed configuration**: Archaius keeps a single global configuration; install it once,
  at start.
- **Strings only**: values cross as strings, as with [Commons Configuration](../commons-config/index.md).

??? abstract "Under the hood: a polled source"

    Source: [`ff4j-store-archaius`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-archaius/src/main/java/org/ff4j/archaius)

    On each poll, `FF4jPolledConfigurationSource` reads every property of the FF4j store and
    returns them as a full `PollResult`. `PropertyStoreArchaius` adds nothing to
    `PropertyStoreCommonsConfig` except the Archaius installation in its constructor.

??? warning "Common errors"

    - **`IllegalStateException` from `ConfigurationManager.install`**: Archaius already has a
      configuration. Install yours once, before anything reads a property.
    - **A change in the console isn't seen**: it arrives at the next poll. Lower the delay.
