# In-memory

The default store: features, properties and events live in the JVM, loaded from a configuration file.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-core`, nothing to add.
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span> <span class="cc-tag">Cache</span>
- **Classes**: `InMemoryFeatureStore`, `InMemoryPropertyStore`, `InMemoryEventRepository`, `InMemoryCacheManager`.
- **Use it when**: you start out, write tests, or the configuration ships with the application.

</div>

## What it is

A plain `new FF4j()` already uses the in-memory stores. Features and properties are kept in Java
maps and can be loaded from an XML, YAML or properties file. Changes made at runtime, through the
API or the web console, are lost when the application stops.

- **Features**: a map by feature id, plus a map of groups.
- **Properties**: a map by property name.
- **Events**: sorted series, one per day, each capped at 100,000 events by default.

!!! tip "Several instances?"

    Each instance has its own copy. A toggle on one instance is not seen by the others. To share
    state, move to a database, [Redis](../redis/index.md) or another shared store.

## Usage

=== "XML"

    ```java
    FF4j ff4j = new FF4j("ff4j.xml");      // file on the classpath
    ```

    This is the same as:

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new InMemoryFeatureStore("ff4j.xml"));
    ff4j.setPropertiesStore(new InMemoryPropertyStore("ff4j.xml"));
    ```

=== "YAML"

    Add `org.ff4j:ff4j-config-yaml`, then:

    ```java
    FF4j ff4j = new FF4j(new YamlParser(), "ff4j.yml");
    ```

    For a `.properties` file, add `org.ff4j:ff4j-config-properties` and use `PropertiesParser`.

=== "Java"

    ```java
    InMemoryFeatureStore features = new InMemoryFeatureStore();
    features.create(new Feature("dark-mode", true));

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(features);
    ff4j.setEventRepository(new InMemoryEventRepository(10_000)); // events per series
    ff4j.audit(true);
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j() {
        return new FF4j("ff4j.xml");
    }
    ```

## Key operations

- **Load a file**: pass a classpath file name, an `InputStream` or a parsed `FF4jConfiguration`.
- **Start empty**: `new InMemoryFeatureStore()`, then `create(...)` or `importFeatures(...)`.
- **Cap the audit memory**: `new InMemoryEventRepository(capacity)` sets the size of each event series.
- **No schema**: `createSchema()` does nothing.

??? abstract "Under the hood: maps in the JVM"

    Source: [`InMemoryFeatureStore`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/store/InMemoryFeatureStore.java)

    The file is parsed once, when the store is built, by `XmlParser` (or the parser you pass to
    `FF4j`). After that, every call reads or writes the maps directly: there is no I/O and no
    serialisation. When an event series is full, new events are not recorded.

??? warning "Common errors"

    - **`IllegalArgumentException` "File … could not be read"**: the file name is looked up on the
      classpath. Put the file in `src/main/resources`, or pass an `InputStream`.
    - **Changes vanish after a restart**: expected. Persist them with a database store.
    - **Instances disagree**: each one has its own memory. Use a shared store.
    - **The audit stops growing**: an event series reached its capacity. Raise it, or use a
      persistent event repository.
