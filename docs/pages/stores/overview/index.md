# Stores

A store is where FF4j keeps your features, properties and audit events. Pick one for each.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Feature store**: the features, their state, roles, groups and strategies.
- **Property store**: the properties, on their own or attached to features.
- **Event repository**: the audit trail and usage counts, when audit is on.
- **Cache**: optional, in front of the feature and property stores.
- Each is chosen **on its own**: mix them freely. Nothing fits? [Write your own](../custom-store/index.md).

</div>

## What it is

Out of the box, FF4j keeps everything [in memory](../default/index.md). For real applications, you
move the data to a store that every instance shares, so a toggle in the console is seen everywhere.
FF4j ships one module per backend; each provides some of the three kinds of store, and some also
provide a cache.

!!! tip "Mix and match"

    Features in [Redis](../redis/index.md), properties in
    [AWS SSM](../aws-ssm-parameter-store/index.md), audit in [Elasticsearch](../elastic/index.md):
    that's three setters on the same `FF4j`. Add a [cache](../../about/advanced-concepts/caching/index.md)
    in front of a slow or paid backend.

## Which store should I use?

Start from what your platform already runs, then check that the store provides what you need.

:material-package-variant-closed: Built-in, no extra module
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../default/">
  <span class="cc-comp__icon">:material-memory:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">In-memory <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span> <span class="cc-tag">cache</span></span>
    <span class="cc-comp__desc">The default. Loaded from XML or YAML, lost on restart.</span>
  </span>
</a>

<a class="cc-comp" href="../jdbc/">
  <span class="cc-comp__icon">:material-database:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">JDBC <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span></span>
    <span class="cc-comp__desc">Any SQL database, through a <code>DataSource</code>.</span>
  </span>
</a>

</div>

:material-leaf: SQL with Spring
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp cc-comp--wide" href="../spring-jdbc/">
  <span class="cc-comp__icon">:material-leaf:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Spring JDBC <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span></span>
    <span class="cc-comp__desc">The JDBC tables, through Spring's <code>JdbcTemplate</code>.</span>
  </span>
</a>

</div>

:material-file-document-multiple-outline: NoSQL: documents
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../arangodb/">
  <span class="cc-comp__icon">:material-graph-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">ArangoDB <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span></span>
    <span class="cc-comp__desc">Documents in ArangoDB collections.</span>
  </span>
</a>

<a class="cc-comp" href="../couchbase/">
  <span class="cc-comp__icon">:material-sofa-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Couchbase <span class="cc-tag">features</span> <span class="cc-tag">properties</span></span>
    <span class="cc-comp__desc">JSON documents in Couchbase buckets.</span>
  </span>
</a>

<a class="cc-comp" href="../couchdb/">
  <span class="cc-comp__icon">:material-sofa:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">CouchDB <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span></span>
    <span class="cc-comp__desc">Typed documents in one CouchDB database.</span>
  </span>
</a>

<a class="cc-comp" href="../elastic/">
  <span class="cc-comp__icon">:material-magnify:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Elasticsearch <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span></span>
    <span class="cc-comp__desc">Indices you can search, e.g. the audit in Kibana.</span>
  </span>
</a>

<a class="cc-comp cc-comp--wide" href="../mongodb/">
  <span class="cc-comp__icon">:material-code-json:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">MongoDB <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span></span>
    <span class="cc-comp__desc">Documents in MongoDB collections.</span>
  </span>
</a>

</div>

:material-table-large: NoSQL: wide-column and graph
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../cassandra/">
  <span class="cc-comp__icon">:material-table-large:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Cassandra <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span></span>
    <span class="cc-comp__desc">Tables in a Cassandra keyspace.</span>
  </span>
</a>

<a class="cc-comp" href="../hbase/">
  <span class="cc-comp__icon">:material-elephant:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">HBase <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span></span>
    <span class="cc-comp__desc">Tables and column families on Hadoop.</span>
  </span>
</a>

<a class="cc-comp cc-comp--wide" href="../neo4j/">
  <span class="cc-comp__icon">:material-graph:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Neo4j <span class="cc-tag">features</span> <span class="cc-tag">properties</span></span>
    <span class="cc-comp__desc">Nodes and relationships, in embedded Neo4j.</span>
  </span>
</a>

</div>

:material-flash-outline: Key-value and cache
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../redis/">
  <span class="cc-comp__icon">:material-lightning-bolt:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Redis <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span> <span class="cc-tag">cache</span></span>
    <span class="cc-comp__desc">Fast, shared by every instance. Jedis or Lettuce.</span>
  </span>
</a>

<a class="cc-comp" href="../eh-cache/">
  <span class="cc-comp__icon">:material-cached:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Ehcache <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">cache</span></span>
    <span class="cc-comp__desc">Ehcache 2, local or clustered with Terracotta.</span>
  </span>
</a>

<a class="cc-comp" href="../hazelcast/">
  <span class="cc-comp__icon">:material-lan:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Hazelcast <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">cache</span></span>
    <span class="cc-comp__desc">In memory, spread over a Hazelcast cluster.</span>
  </span>
</a>

<a class="cc-comp" href="../ignite/">
  <span class="cc-comp__icon">:material-fire:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Apache Ignite <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">cache</span></span>
    <span class="cc-comp__desc">In memory, in an Ignite cluster.</span>
  </span>
</a>

<a class="cc-comp cc-comp--wide" href="../jcache/">
  <span class="cc-comp__icon">:material-coffee-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">JCache <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">cache</span></span>
    <span class="cc-comp__desc">Any JSR-107 provider: Ehcache 3, Caffeine, Infinispan…</span>
  </span>
</a>

</div>

:material-cloud-outline: Cloud services
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../aws-dynamo-db/">
  <span class="cc-comp__icon">:material-aws:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">AWS DynamoDB <span class="cc-tag">features</span> <span class="cc-tag">properties</span></span>
    <span class="cc-comp__desc">Serverless tables on AWS.</span>
  </span>
</a>

<a class="cc-comp" href="../aws-ssm-parameter-store/">
  <span class="cc-comp__icon">:material-key-variant:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">AWS SSM Parameter Store <span class="cc-tag">properties</span></span>
    <span class="cc-comp__desc">Properties as AWS parameters.</span>
  </span>
</a>

<a class="cc-comp cc-comp--wide" href="../gcp-datastore/">
  <span class="cc-comp__icon">:material-google-cloud:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">GCP Datastore <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span></span>
    <span class="cc-comp__desc">Entities in Google Cloud Datastore.</span>
  </span>
</a>

</div>

:material-tune-variant: Configuration sources
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../archaius/">
  <span class="cc-comp__icon">:material-tune:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Archaius <span class="cc-tag">properties</span></span>
    <span class="cc-comp__desc">Share properties with Netflix Archaius.</span>
  </span>
</a>

<a class="cc-comp" href="../commons-config/">
  <span class="cc-comp__icon">:material-cog-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Commons Configuration <span class="cc-tag">properties</span></span>
    <span class="cc-comp__desc">Any Apache Commons <code>Configuration</code>.</span>
  </span>
</a>

<a class="cc-comp cc-comp--wide" href="../consul/">
  <span class="cc-comp__icon">:material-hexagon-multiple-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Consul <span class="cc-tag">features</span> <span class="cc-tag">properties</span></span>
    <span class="cc-comp__desc">Keys in Consul's KV store.</span>
  </span>
</a>

</div>

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp cc-comp--core cc-comp--wide" href="../custom-store/">
  <span class="cc-comp__icon">:material-puzzle-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">None of these? Write your own store</span>
    <span class="cc-comp__desc">Extend <code>AbstractFeatureStore</code> and write 7 methods.</span>
  </span>
</a>

</div>

The tags show what each module provides: <span class="cc-tag">features</span> <span class="cc-tag">properties</span> <span class="cc-tag">audit</span> <span class="cc-tag">cache</span>. To use another FF4j over HTTP as a store, see [Remote client](../../about/advanced-concepts/remote-client/index.md).
{ .cc-note }

## Usage

=== "Mix stores"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreRedis(new RedisConnection("localhost", 6379)));
    ff4j.setPropertiesStore(new PropertyStoreAwsSSM("/myapp/ff4j"));
    ff4j.setEventRepository(new EventRepositoryElastic(jestClient));
    ff4j.audit(true);
    ```

=== "Add a cache"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new JdbcFeatureStore(dataSource));
    ff4j.setPropertiesStore(new JdbcPropertyStore(dataSource));
    ff4j.cache(new InMemoryCacheManager());       // after the stores
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j(DataSource ds) {
        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new JdbcFeatureStore(ds));
        ff4j.setPropertiesStore(new JdbcPropertyStore(ds));
        ff4j.setEventRepository(new JdbcEventRepository(ds));
        return ff4j;
    }
    ```

=== "Seed from a file"

    Load features from XML into an empty store, once:

    ```java
    JdbcFeatureStore store = new JdbcFeatureStore(dataSource);
    store.createSchema();
    if (store.readAll().isEmpty()) {
        store.importFeaturesFromXmlFile("ff4j.xml");
    }
    ```

## Key operations

- **Set a store**: `setFeatureStore`, `setPropertiesStore`, `setEventRepository` on `FF4j`.
- **Create the schema**: `createSchema()` creates the tables, indices or collections a store needs.
  It does nothing for stores that need none.
- **Import**: `importFeaturesFromXmlFile(...)` and `importPropertiesFromXmlFile(...)` load a file
  into any store.
- **Cache**: `ff4j.cache(...)` wraps both stores; see [Caching](../../about/advanced-concepts/caching/index.md).

??? abstract "Under the hood: three interfaces"

    Source: [`FeatureStore`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/core/FeatureStore.java),
    [`PropertyStore`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/property/store/PropertyStore.java),
    [`EventRepository`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/audit/repository/EventRepository.java)

    Every store implements one of these interfaces, usually through an abstract base class that
    provides the group, role and import logic. `FF4j` only talks to the interfaces, so the console,
    the REST API and `check` work the same with every store.

    ```mermaid
    classDiagram
        class FeatureStore {
            <<interface>>
        }
        class PropertyStore {
            <<interface>>
        }
        class EventRepository {
            <<interface>>
        }
        FeatureStore <|.. AbstractFeatureStore
        PropertyStore <|.. AbstractPropertyStore
        EventRepository <|.. AbstractEventRepository
        AbstractFeatureStore <|-- JdbcFeatureStore
        AbstractFeatureStore <|-- FeatureStoreRedis
        AbstractPropertyStore <|-- JdbcPropertyStore
        AbstractEventRepository <|-- JdbcEventRepository
    ```

??? warning "Common errors"

    - **Toggles differ between instances**: they use the in-memory store, or a local cache. Use a
      shared store, a shared cache or polling.
    - **"Table not found" or "index not found" on the first call**: call `createSchema()`.
    - **No audit data**: audit is off by default. Call `ff4j.audit(true)`, and check that the
      store you chose provides <span class="cc-tag">audit</span>.
