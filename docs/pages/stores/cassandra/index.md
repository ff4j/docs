# Cassandra

Keep features, properties and audit events in Cassandra tables, for large, multi-region clusters.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-cassandra`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span>
- **Classes**: `FeatureStoreCassandra`, `PropertyStoreCassandra`, `EventRepositoryCassandra`.
- **Use it when**: you already run Cassandra (or a compatible service such as Astra DB or ScyllaDB).

</div>

## What it is

The stores take a `CqlSession` from the DataStax Java driver 4 and work in the session's keyspace.
`createSchema()` creates the tables, user-defined types and indexes they need.

- **Features**: table `ff4j_features`, with the strategy and custom properties as user-defined types
  and an index on the group.
- **Properties**: table `ff4j_properties`.
- **Events**: tables `ff4j_audit` and `ff4j_audit_hitcount`.

!!! note "Create the keyspace first"

    The stores don't create the keyspace. Create it (for example `ff4j`) with your replication
    settings, then open the session on it.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-cassandra</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    CqlSession session = CqlSession.builder()
        .addContactPoint(new InetSocketAddress("localhost", 9042))
        .withLocalDatacenter("datacenter1")
        .withKeyspace("ff4j")
        .build();

    FeatureStoreCassandra features = new FeatureStoreCassandra(session);
    features.createSchema();
    PropertyStoreCassandra properties = new PropertyStoreCassandra(session);
    properties.createSchema();
    EventRepositoryCassandra events = new EventRepositoryCassandra(session);
    events.createSchema();

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(features);
    ff4j.setPropertiesStore(properties);
    ff4j.setEventRepository(events);
    ff4j.audit(true);
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j(CqlSession session) {           // e.g. the Spring Boot Cassandra session
        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new FeatureStoreCassandra(session));
        ff4j.setPropertiesStore(new PropertyStoreCassandra(session));
        return ff4j;
    }
    ```

=== "Keyspace"

    ```java
    try (CqlSession admin = CqlSession.builder().withLocalDatacenter("datacenter1").build()) {
        admin.execute(SchemaBuilder.createKeyspace("ff4j")
            .ifNotExists().withSimpleStrategy(1).build());
    }
    ```

## Key operations

- **Create the schema**: `createSchema()` on each store, once, before the first call.
- **Share the session**: one `CqlSession` for all three stores; it is thread-safe.
- **Speed up checks**: add a [cache](../../about/advanced-concepts/caching/index.md).

??? abstract "Under the hood: prepared statements"

    Source: [`ff4j-store-cassandra`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-cassandra/src/main/java/org/ff4j/cassandra)

    The CQL statements are in `FF4jCassandraSchema`. Each store prepares its statements once and
    binds values on each call. Toggling a feature is one `UPDATE` on its row. Each event is written,
    in one logged batch, to `ff4j_audit` and to `ff4j_audit_hitcount`, which serves the usage queries.

??? warning "Common errors"

    - **`InvalidQueryException` "Keyspace … does not exist"**: create the keyspace before the
      session uses it.
    - **"unconfigured table ff4j_features"**: call `createSchema()`.
    - **"No local datacenter"**: driver 4 needs `withLocalDatacenter(...)`.
