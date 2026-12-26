# Audit

Audit records every feature check and every change to your features and properties.
{ .cc-lead }

<div class="cc-glance" markdown>

- Turn it on with **`ff4j.audit(true)`**, or `ff4j.audit.enabled: true` in [Spring Boot](../spring-boot/index.md).
- Records **checks** (`checkOn` / `checkOff`) and **changes** (toggle on/off, create, update, delete, roles).
- Events are saved in an **`EventRepository`**: in memory by default, or a database.
- Read them back as **hit counts**, **charts** and an **audit trail**, also in the Web Console.

</div>

## What it is

When audit is on, FF4j writes an event each time code calls `check`, and each time someone
changes a feature or a property, from code, the REST API or the Web Console. Use the events to
see which features are really used, by whom and from which host, and who changed what.

Events are sent in the background, so audit doesn't slow down `check`. By default they are kept
in memory and lost on restart. To keep them, use a database repository.

!!! tip "Keep audit lean"

    Audit writes one event per check. On a busy service, store events in a database built for
    time series, and purge old events with `purgeFeatureUsage(query)`.

## Usage

=== "Add the dependency"

    The in-memory and JDBC repositories are in `ff4j-core`. Other databases need their store
    module, for example:

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-mongodb</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    Modules with an event repository: `ff4j-store-springjdbc`, `ff4j-store-mongodb`,
    `ff4j-store-redis`, `ff4j-store-elastic`, `ff4j-store-cassandra`, `ff4j-store-hbase`,
    `ff4j-store-couchdb`, `ff4j-store-arangodb`, `ff4j-store-ehcache`, `ff4j-store-gcp-datastore`.

=== "Turn on"

    ```java
    FF4j ff4j = new FF4j("ff4j-features.xml");
    ff4j.audit(true);
    ```

    ```yaml title="application.yml (Spring Boot)"
    ff4j:
      audit:
        enabled: true
    ```

=== "Choose a repository"

    ```java
    // JDBC (ff4j-core) or Spring JDBC (ff4j-store-springjdbc)
    ff4j.setEventRepository(new JdbcEventRepository(dataSource));
    ff4j.setEventRepository(new EventRepositorySpringJdbc(dataSource));

    // MongoDB
    ff4j.setEventRepository(new EventRepositoryMongo(mongoClient, "ff4j"));

    // Redis
    ff4j.setEventRepository(new EventRepositoryRedis(new RedisConnection("localhost", 6379)));

    // Cassandra
    ff4j.setEventRepository(new EventRepositoryCassandra(cqlSession));

    // Elasticsearch
    ff4j.setEventRepository(new EventRepositoryElastic(jestClient));
    ```

    On a new database, call `ff4j.getEventRepository().createSchema()` once.

=== "Read usage"

    ```java
    EventRepository events = ff4j.getEventRepository();

    // Default time slot: today, from midnight to midnight
    EventQueryDefinition today = new EventQueryDefinition();

    // Checks per feature
    Map<String, MutableHitCount> hits = events.getFeatureUsageHitCount(today);
    int newCheckoutHits = hits.get("new-checkout").get();

    // Checks per user, host or source
    events.getUserHitCount(today);
    events.getHostHitCount(today);
    events.getSourceHitCount(today);

    // Who changed what, over the last 7 days
    long now = System.currentTimeMillis();
    EventSeries trail = events.getAuditTrail(
        new EventQueryDefinition(now - TimeUnit.DAYS.toMillis(7), now));
    ```

## Key operations

??? abstract "Under the hood: how events are recorded"

    Source: [`org.ff4j.audit`](https://github.com/ff4j/ff4j/tree/main/ff4j-core/src/main/java/org/ff4j/audit)

    When audit is on, FF4j wraps the feature store and the property store in audit proxies
    (`FeatureStoreAuditProxy`, `PropertyStoreAuditProxy`). Each change goes to the real store,
    then the proxy publishes an event. `check` publishes its own event.

    ```mermaid
    flowchart LR
        A("ff4j.check(...)<br/>store changes") --> B("EventPublisher<br/>background threads")
        B --> C("EventRepository<br/>memory · JDBC · Mongo…")
        C --> D("Hit counts · charts<br/>audit trail · Web Console")
    ```

    ```mermaid
    classDiagram
        class EventRepository {
            <<interface>>
            saveEvent(Event) boolean
            getFeatureUsageHitCount(EventQueryDefinition) Map
            getFeatureUsageHistory(EventQueryDefinition, TimeUnit) TimeSeriesChart
            getUserHitCount(EventQueryDefinition) Map
            getHostHitCount(EventQueryDefinition) Map
            getSourceHitCount(EventQueryDefinition) Map
            getAuditTrail(EventQueryDefinition) EventSeries
            purgeFeatureUsage(EventQueryDefinition)
            purgeAuditTrail(EventQueryDefinition)
            createSchema()
        }
        class InMemoryEventRepository
        class JdbcEventRepository
        EventRepository <|.. InMemoryEventRepository
        EventRepository <|.. JdbcEventRepository
    ```

    Call `ff4j.stop()` when the application shuts down, to stop the publisher threads.

??? warning "Common errors"

    - **No events**: audit is off. Call `ff4j.audit(true)` or set `ff4j.audit.enabled: true`.
    - **Events lost on restart**: the default repository is in memory. Set a database repository.
    - **`AuditAccessException`**: the repository can't write or read the database, for example
      a missing table. Call `createSchema()` once.
