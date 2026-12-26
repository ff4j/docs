# Commons Configuration

Use an Apache Commons Configuration source as FF4j's property store, or expose FF4j properties as
a Commons `Configuration`.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-commonsconfig`
- **Provides**: <span class="cc-tag">Properties</span>
- **Classes**: `PropertyStoreCommonsConfig`, `FF4jConfiguration`.
- **Use it when**: your settings already come from Commons Configuration 1.x (properties, XML,
  system properties, JNDI…).

</div>

## What it is

The module is a bridge, in both directions:

- **`PropertyStoreCommonsConfig`** wraps any Commons `Configuration` as an FF4j property store. FF4j
  and its console then read and edit those keys.
- **`FF4jConfiguration`** does the opposite: it wraps an FF4j `PropertyStore` as a Commons
  `Configuration`, so code written for Commons reads FF4j properties.

Values cross the bridge as strings: a property read from Commons is a `PropertyString`.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-commonsconfig</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Commons → FF4j"

    ```java
    Configuration conf = new PropertiesConfiguration("application.properties");

    FF4j ff4j = new FF4j("ff4j-features.xml");
    ff4j.setPropertiesStore(new PropertyStoreCommonsConfig(conf));

    String url = ff4j.getProperty("service.url").asString();
    ```

=== "FF4j → Commons"

    ```java
    PropertyStore store = new JdbcPropertyStore(dataSource);
    Configuration conf = new FF4jConfiguration(store);

    int retries = conf.getInt("retries");          // read from the FF4j store
    ```

## Key operations

- **Combine sources**: pass a Commons `CompositeConfiguration` to read several sources as one store.
- **Save changes**: changes made through FF4j go to the `Configuration` object. A
  `PropertiesConfiguration` writes them to its file only if you call `save()` or turn on auto-save.
- **Feed Archaius**: [Archaius](../archaius/index.md) builds on this module.

??? abstract "Under the hood: `getString` and `addProperty`"

    Source: [`ff4j-store-commonsconfig`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-commonsconfig/src/main/java/org/ff4j/commonsconf)

    `readProperty` calls `getString(name)` and wraps the result in a `PropertyString`;
    `createProperty` calls `addProperty(name, value.asString())`; `listPropertyNames` iterates the
    keys. `FF4jConfiguration` extends Commons' `AbstractConfiguration` and forwards each call to the
    FF4j store.

??? warning "Common errors"

    - **`IllegalStateException` "Configuration has not been initialized yet"**: the store was built
      without a `Configuration`. Pass one, or call `setConfiguration`.
    - **Edits lost on restart**: the file wasn't saved. Call `save()` or enable auto-save.
    - **A number comes back as text**: values cross as strings; convert them, or use a typed store.
