# Redis

Keep features, properties and audit events in Redis, and use it as a shared cache.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-redis`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span> <span class="cc-tag">Cache</span>
- **Classes**: Jedis: `FeatureStoreRedis`, `PropertyStoreRedis`, `EventRepositoryRedis`, `FF4jCacheManagerRedis`.
  Lettuce: the same names ending in `Lettuce`.
- **Use it when**: you want fast reads shared by every instance, or a cache in front of a slower store.

</div>

## What it is

The module comes with two families of classes, one per Redis client: **Jedis** (Jedis 5, with a
`RedisConnection`) and **Lettuce** (Lettuce 6, with a `RedisClient` or a `RedisClusterClient`).
Pick the client your application already uses. Each feature and property is a JSON string under its
own key.

- **Features**: `FF4J_FEATURE_<id>`, plus the set `FF4J_FEATURE_MAP` that lists the ids.
- **Properties**: `FF4J_PROPERTY_<name>`, plus the set `FF4J_PROPERTY_MAP`.
- **Events**: sorted sets `FF4J_EVENT_AUDITRAIL_<day>`, scored by timestamp.

!!! tip "Store or cache?"

    Use the stores to keep Redis as the source of truth. Use `FF4jCacheManagerRedis` to put Redis
    in front of another store, such as [JDBC](../jdbc/index.md): every instance then shares one cache.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-redis</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Jedis"

    ```java
    RedisConnection redis = new RedisConnection("localhost", 6379);   // also: password, ssl

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreRedis(redis));
    ff4j.setPropertiesStore(new PropertyStoreRedis(redis));
    ff4j.setEventRepository(new EventRepositoryRedis(redis));
    ff4j.audit(true);
    ```

=== "Lettuce"

    ```java
    RedisClient client = RedisClient.create("redis://localhost:6379");
    // or a cluster: RedisClusterClient.create("redis://node1:6379")

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreRedisLettuce(client));
    ff4j.setPropertiesStore(new PropertyStoreRedisLettuce(client));
    ff4j.setEventRepository(new EventRepositoryRedisLettuce(client));
    ```

=== "As a cache"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new JdbcFeatureStore(dataSource));
    ff4j.cache(new FF4jCacheManagerRedis(new RedisConnection("localhost", 6379)));

    // Lettuce, with client-side caching on top:
    // ff4j.cache(new FF4jCacheManagerRedisLettuce(client, new RedisKeysBuilder(), true));
    ```

=== "Key prefix"

    Several applications on one Redis? Give each its own prefix:

    ```java
    RedisKeysBuilder keys = new RedisKeysBuilder("APP1_");           // default "FF4J_"
    ff4j.setFeatureStore(new FeatureStoreRedis(redis, keys));       // keys APP1_FEATURE_...
    ```

## Key operations

- **No schema**: keys are created on the first write.
- **Connect**: `RedisConnection(host, port[, password[, ssl]])`, or pass your own Jedis `Pool`.
  The no-argument constructor uses `localhost:6379`.
- **Share between apps**: one `RedisKeysBuilder` prefix (and suffix) per application.

??? abstract "Under the hood: keys, sets and sorted sets"

    Source: [`ff4j-store-redis`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-redis/src/main/java/org/ff4j)

    `create` writes the feature JSON with `SET` and adds the id to `FF4J_FEATURE_MAP` with `SADD`;
    `readAll` reads that set, then each key. Events are written with `ZADD` to one sorted set per day,
    so a time range reads only the days it covers. The cache manager writes the same JSON under its
    keys and sets an expiry on each one. With Lettuce, the optional client-side cache keeps hot keys
    in the application's memory.

??? warning "Common errors"

    - **`JedisConnectionException`**: Redis isn't reachable at the host and port given.
    - **`NOAUTH Authentication required`**: pass the password to `RedisConnection`, or in the
      Lettuce URI (`redis://:password@host:6379`).
    - **Two applications see each other's features**: give each a different `RedisKeysBuilder` prefix.
