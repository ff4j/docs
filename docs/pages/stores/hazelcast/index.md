# Hazelcast

Keep features and properties in a Hazelcast cluster, shared in memory by every instance.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-hazelcast`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Cache</span>
- **Classes**: `FeatureStoreHazelCast`, `PropertyStoreHazelCast`, `CacheManagerHazelCast`.
- **Use it when**: your instances already form a Hazelcast cluster.

</div>

## What it is

The module is the [JCache](../jcache/index.md) store with Hazelcast 5 as the provider. Each
application node joins (or starts) a Hazelcast member, and the data is spread across the cluster: a
toggle on one node is seen by all, at memory speed.

- **Features**: JCache cache `ff4jFeatures`.
- **Properties**: JCache cache `ff4jProperties`.
- **Audit**: not available. Use another event repository.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-hazelcast</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    CacheManagerHazelCast hz = new CacheManagerHazelCast();       // hazelcast.xml or defaults

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreJCache(hz));             // shares the Hazelcast member
    ff4j.setPropertiesStore(new PropertyStoreHazelCast(hz));
    ```

    `new FeatureStoreHazelCast()` also works, but starts its own Hazelcast member. To run one member
    for both stores, share a `CacheManagerHazelCast` as above.

=== "Configuration"

    ```java
    Config config = new Config();
    config.setClusterName("ff4j");

    FeatureStoreHazelCast features = new FeatureStoreHazelCast(config, null);
    // or from a file: new FeatureStoreHazelCast("hazelcast.xml", null)
    ```

    The second argument holds optional system properties for Hazelcast.

=== "As a cache"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new JdbcFeatureStore(dataSource));
    ff4j.cache(new CacheManagerHazelCast());
    ```

## Key operations

- **Configure**: a Hazelcast `Config`, a configuration file name, or the default
  (`hazelcast.xml` on the classpath, else Hazelcast's defaults).
- **Cluster**: nodes with the same cluster name find each other; set up discovery as for any
  Hazelcast cluster.
- **Persist**: the data is in memory only. When the whole cluster stops, it is gone: load a file
  at start, or use Hazelcast as a cache in front of a database.

??? abstract "Under the hood: JCache on Hazelcast"

    Source: [`ff4j-store-hazelcast`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-hazelcast/src/main/java/org/ff4j/hazelcast)

    `CacheManagerHazelCast` extends `FF4jJCacheManager`: it starts Hazelcast with your configuration
    and uses its JCache provider. `FeatureStoreHazelCast` and `PropertyStoreHazelCast` extend the
    JCache stores, so the behaviour is the same as [JCache](../jcache/index.md).

??? warning "Common errors"

    - **Each node has its own features**: the members didn't join one cluster. Check the cluster name
      and the network discovery.
    - **Two Hazelcast members start in one application**: each store built its own. Share one
      `CacheManagerHazelCast`, as in the Java tab.
    - **Features lost after a full restart**: expected, the cluster is in memory. Import a file at
      start or put a database behind it.
