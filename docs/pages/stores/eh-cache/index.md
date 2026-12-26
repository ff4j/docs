# Ehcache

Keep features and properties in Ehcache, or use Ehcache as a local cache in front of another store.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-ehcache`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Cache</span>
- **Classes**: `FeatureStoreEhCache`, `PropertyStoreEhCache`, `FeatureCacheProviderEhCache`.
- **Use it when**: you already configure Ehcache 2, possibly clustered with Terracotta.

</div>

## What it is

The module is built on Ehcache 2 (`net.sf.ehcache`). Features and properties are cache entries,
keyed by id or name, in two named caches. Without a clustered configuration they live only in the
JVM, like the [in-memory](../default/index.md) store.

- **Features**: cache `ff4jCacheFeatures`.
- **Properties**: cache `ff4jCacheProperties`.
- **Audit**: not available. `EventRepositoryEhCache` exists but records nothing; use another
  event repository.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-ehcache</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "As a store"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreEhCache());              // default Ehcache configuration
    ff4j.setPropertiesStore(new PropertyStoreEhCache());

    // or with your own file: new FeatureStoreEhCache("ehcache.xml")
    ```

=== "As a cache"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new JdbcFeatureStore(dataSource));
    ff4j.cache(new FeatureCacheProviderEhCache());                // or (Configuration)
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j(DataSource ds) {
        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new JdbcFeatureStore(ds));
        ff4j.cache(new FeatureCacheProviderEhCache());
        return ff4j;
    }
    ```

## Key operations

- **Configure**: pass an Ehcache `Configuration` or the path of an `ehcache.xml`; otherwise the
  default `CacheManager` is used.
- **Caches**: created by FF4j when missing.
- **Expiry**: set time to live and size on the two caches in your Ehcache configuration.

??? abstract "Under the hood: a shared `CacheManager`"

    Source: [`ff4j-store-ehcache`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-ehcache/src/main/java/org/ff4j)

    `FF4jEhCacheWrapper` creates the `CacheManager` from your configuration (or the default one) and
    adds `ff4jCacheFeatures` and `ff4jCacheProperties` if they don't exist. Entries hold the
    `Feature` and `Property` objects themselves, with no JSON step.

??? warning "Common errors"

    - **A change isn't seen by other instances**: a local Ehcache is per JVM. Configure Terracotta,
      or use a shared store or [Redis](../redis/index.md).
    - **Features disappear**: the cache evicted them (size or time to live). As a store, give the
      caches no expiry; or use Ehcache only as a cache.
    - **Audit is empty**: `EventRepositoryEhCache` doesn't save events. Use another repository.
