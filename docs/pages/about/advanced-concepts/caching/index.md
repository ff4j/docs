# Caching

A cache keeps features and properties close to your code, so `check` doesn't call the store each time.
{ .cc-lead }

<div class="cc-glance" markdown>

- One line: **`ff4j.cache(new InMemoryCacheManager())`**.
- Wraps **both stores**. Reads come from the cache; writes go to the store and **evict** the entry.
- Entries expire after **1 hour** by default.
- Local (in memory) or distributed: **EhCache, JCache, Redis, Hazelcast, Ignite**.

</div>

## What it is

With a database or a [remote](../remote-client/index.md) store, every `check` is a network call.
A cache answers from memory instead. FF4j puts a cache proxy in front of the feature store and the
property store. A read looks in the cache first and, on a miss, reads the store and keeps the
result. A change made through FF4j is written to the store and removed from the cache.

!!! tip "Several instances?"

    An in-memory cache is local to each instance. A change made on one instance reaches the
    others only when their entry expires. Use a short time to live, a distributed cache, or
    polling. To clear the cache by hand, call `DELETE /api/ff4j/store/clearCache` on the
    [REST API](../../../web/restful-api/index.md).

## Usage

=== "Add the dependency"

    `InMemoryCacheManager` is in `ff4j-core`. Distributed caches need their module:

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-redis</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    Modules with a cache manager: `ff4j-store-ehcache`, `ff4j-store-jcache`, `ff4j-store-redis`,
    `ff4j-store-hazelcast`, `ff4j-store-ignite`.

=== "Turn on"

    Set the stores first, then call `cache`.

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new JdbcFeatureStore(dataSource));
    ff4j.setPropertiesStore(new JdbcPropertyStore(dataSource));

    ff4j.cache(new InMemoryCacheManager());       // time to live: 3600 s
    // or: ff4j.cache(new InMemoryCacheManager(60)); // 60 s
    ```

=== "Use a distributed cache"

    ```java
    // Redis (Jedis)
    ff4j.cache(new FF4jCacheManagerRedis(new RedisConnection("localhost", 6379)));

    // Redis (Lettuce)
    ff4j.cache(new FF4jCacheManagerRedisLettuce(redisClient));

    // EhCache
    ff4j.cache(new FeatureCacheProviderEhCache());

    // JCache (JSR-107)
    ff4j.cache(new FF4jJCacheManager());

    // Hazelcast
    ff4j.cache(new CacheManagerHazelCast());

    // Ignite
    ff4j.cache(new FF4jCacheManagerIgnite());
    ```

=== "Refresh with polling"

    A poller reloads the whole cache from the stores at a fixed delay, in milliseconds.

    ```java
    ff4j.cache(new InMemoryCacheManager());

    FF4jCacheProxy proxy = ff4j.getCacheProxy();
    proxy.setStore2CachePoller(new Store2CachePollingScheduler(proxy));
    proxy.startPolling(10_000);                    // every 10 s

    // on shutdown
    proxy.stopPolling();
    ```

## Key operations

??? abstract "Under the hood: the cache proxy"

    Source: [`org.ff4j.cache`](https://github.com/ff4j/ff4j/tree/main/ff4j-core/src/main/java/org/ff4j/cache)

    `ff4j.cache(cm)` creates an `FF4jCacheProxy` that implements both `FeatureStore` and
    `PropertyStore`, and sets it as both stores. A cache error never stops a check: FF4j falls back to the
    store. Errors are passed to `onException`, which does nothing by default.

    ```mermaid
    classDiagram
        class FF4jCacheProxy {
            getTargetFeatureStore() FeatureStore
            getTargetPropertyStore() PropertyStore
            getCacheManager() FF4JCacheManager
            startPolling(long)
            stopPolling()
        }
        class FF4JCacheManager {
            <<interface>>
            getFeature(String) Feature
            putFeature(Feature)
            evictFeature(String)
            clearFeatures()
            getProperty(String) Property
            putProperty(Property)
            evictProperty(String)
            clearProperties()
            getCacheProviderName() String
        }
        class InMemoryCacheManager
        FeatureStore <|.. FF4jCacheProxy
        PropertyStore <|.. FF4jCacheProxy
        FF4jCacheProxy --> FF4JCacheManager
        FF4JCacheManager <|.. InMemoryCacheManager
    ```

??? warning "Common errors"

    - **A change isn't visible on another instance**: its local cache still holds the old value.
      Wait for the time to live, clear the cache, or use a distributed cache or polling.
    - **`IllegalStateException` "The poller has not been initialize"**: call
      `setStore2CachePoller(...)` before `startPolling`.
    - **Clearing the cache from the REST API fails**: no cache is set on
      this `FF4j`. Call `ff4j.cache(...)` first.
