# JCache

Keep features and properties in any JSR-107 cache, or use it as a cache in front of another store.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-jcache`, plus a JCache provider.
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Cache</span>
- **Classes**: `FeatureStoreJCache`, `PropertyStoreJCache`, `FF4jJCacheManager`.
- **Use it when**: you use a JCache provider without a dedicated FF4j module.

</div>

## What it is

JCache (`javax.cache`) is the standard Java caching API. These classes work with any provider on the
classpath: Ehcache 3, Caffeine, Infinispan, Hazelcast, Ignite and others.
[Hazelcast](../hazelcast/index.md) and [Ignite](../ignite/index.md) are built on this module.

- **Features**: cache `ff4jFeatures`.
- **Properties**: cache `ff4jProperties`.
- **Audit**: not available. Use another event repository.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-jcache</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    <!-- and one provider, for example -->
    <dependency>
      <groupId>org.ehcache</groupId>
      <artifactId>ehcache</artifactId>
    </dependency>
    ```

=== "As a store"

    ```java
    FF4jJCacheManager cache = new FF4jJCacheManager();            // the provider on the classpath

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreJCache(cache));
    ff4j.setPropertiesStore(new PropertyStoreJCache(cache));
    ```

=== "As a cache"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new JdbcFeatureStore(dataSource));
    ff4j.cache(new FF4jJCacheManager());
    ```

=== "Pick a provider"

    With several providers on the classpath, name one:

    ```java
    new FF4jJCacheManager("org.ehcache.jsr107.EhcacheCachingProvider");
    // or pass a CachingProvider instance
    ```

## Key operations

- **Choose the provider**: no argument (the only one on the classpath), a class name, or a
  `CachingProvider`.
- **Share one manager**: give the same `FF4jJCacheManager` to both stores.
- **Caches**: FF4j creates `ff4jFeatures` and `ff4jProperties` through the provider's `CacheManager`.

??? abstract "Under the hood: `javax.cache.Cache`"

    Source: [`ff4j-store-jcache`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-jcache/src/main/java/org/ff4j)

    `FF4jJCacheManager` gets a `CacheManager` from the `CachingProvider` and creates the two caches.
    The stores read and write `Feature` and `Property` objects in them. The Hazelcast and Ignite
    modules extend these classes and only change how the provider is started.

??? warning "Common errors"

    - **`CacheException` "No CachingProviders have been configured"**: add a JCache provider.
    - **"Multiple CachingProviders have been configured"**: name one by class name.
    - **Features disappear**: the provider's default expiry or size limit evicted them.
