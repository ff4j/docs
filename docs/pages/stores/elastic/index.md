# Elasticsearch

Keep features, properties and audit events in Elasticsearch indices, and search the audit trail.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-elastic`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span>
- **Classes**: `FeatureStoreElastic`, `PropertyStoreElastic`, `EventRepositoryElastic`.
- **Use it when**: you want audit events where your logs already are, for example with Kibana.

</div>

## What it is

The stores talk to Elasticsearch over HTTP with a Jest `JestClient`. Each kind of object has its
own index.

- **Features**: index `ff4j_features`.
- **Properties**: index `ff4j_properties`.
- **Events**: index `ff4j_events`. Searches select the events; FF4j counts them for the charts.

!!! tip "Audit only"

    A common setup keeps features in a database or [Redis](../redis/index.md) and sends only the
    events to Elasticsearch. Each store is independent: mix them freely.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-elastic</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    JestClientFactory factory = new JestClientFactory();
    factory.setHttpClientConfig(new HttpClientConfig.Builder("http://localhost:9200")
        .multiThreaded(true)
        .build());
    JestClient jest = factory.getObject();

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreElastic(jest));          // index ff4j_features
    ff4j.setPropertiesStore(new PropertyStoreElastic(jest));
    EventRepositoryElastic events = new EventRepositoryElastic(jest);
    events.createSchema();                                        // index ff4j_events
    ff4j.setEventRepository(events);
    ff4j.audit(true);
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j(JestClient jest) {
        FF4j ff4j = new FF4j("ff4j.xml");                         // features from a file
        EventRepositoryElastic events = new EventRepositoryElastic(jest, "app_ff4j_events");
        events.createSchema();
        ff4j.setEventRepository(events);
        ff4j.audit(true);
        return ff4j;
    }
    ```

## Key operations

- **Indices**: the feature and property stores create their index, when missing, as soon as they
  get a client. For the event repository, call `createSchema()` yourself.
- **Custom index name**: pass it as the second constructor argument.
- **Explore the audit**: query `ff4j_events` from Kibana, or use the FF4j console's audit pages.

??? abstract "Under the hood: Jest and query builders"

    Source: [`ff4j-store-elastic`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-elastic/src/main/java/org/ff4j/elastic)

    Features and properties are written as JSON documents, keyed by their id or name, through
    mapper classes. `ElasticQueryBuilder` builds the search requests: by id, by group, by time
    range for events. For hit counts and charts, the matching events are fetched and counted in Java.

??? warning "Common errors"

    - **Connection refused**: check the URL given to `HttpClientConfig`.
    - **Audit events not saved**: the events index doesn't exist. Call `createSchema()` on the
      event repository.
    - **Mapping errors on a new cluster version**: the module relies on the Jest client, which is
      no longer maintained. Test against your Elasticsearch version before going live.
