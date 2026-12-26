# Apache Ignite

Keep features and properties in an Apache Ignite cluster, shared in memory by every instance.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-ignite`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Cache</span>
- **Classes**: `FeatureStoreIgnite`, `PropertyStoreIgnite`, `FF4jCacheManagerIgnite`.
- **Use it when**: your platform already runs Ignite.

</div>

## What it is

The module is the [JCache](../jcache/index.md) store backed by Ignite 2. The stores start an Ignite
node, or reuse one you already have, and keep features and properties in Ignite caches.

- **Features**: cache `ff4jFeatures`.
- **Properties**: cache `ff4jProperties`.
- **Audit**: not available. Use another event repository.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-ignite</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    Ignite ignite = Ignition.start();                             // or your existing node

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreIgnite(ignite));
    ff4j.setPropertiesStore(new PropertyStoreIgnite(ignite));
    ```

=== "Configuration"

    ```java
    IgniteConfiguration cfg = new IgniteConfiguration().setIgniteInstanceName("ff4j");
    FeatureStoreIgnite features = new FeatureStoreIgnite(cfg);
    // or from a Spring XML file: new FeatureStoreIgnite("ignite-config.xml")
    ```

=== "As a cache"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new JdbcFeatureStore(dataSource));
    ff4j.cache(new FF4jCacheManagerIgnite(ignite));
    ```

## Key operations

- **Configure**: an `Ignite` instance, an `IgniteConfiguration`, an XML file name, or nothing
  (Ignite's defaults).
- **Share the node**: pass the same `Ignite` to both stores, so only one node starts.
- **Persist**: Ignite is in memory unless you turn on native persistence in its configuration.

??? abstract "Under the hood: a JCache provider for Ignite"

    Source: [`ff4j-store-ignite`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-ignite/src/main/java/org/ff4j/ignite)

    `IgniteCachingProviderImpl` and `IgniteCachingManagerImpl` adapt Ignite to the JCache API;
    `getOrCreateCache` creates `ff4jFeatures` and `ff4jProperties` on first use. The stores then work
    exactly like the [JCache](../jcache/index.md) stores.

??? warning "Common errors"

    - **Two nodes start in one JVM**: each store was given its own configuration. Pass one shared
      `Ignite` instance.
    - **"Default Ignite instance has already been started"**: start Ignite once and pass it to
      the stores.
