# Couchbase

Keep features and properties as JSON documents in Couchbase buckets.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-couchbase`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span>
- **Classes**: `FeatureStoreCouchbase`, `PropertyStoreCouchbase`, `CouchbaseConnection`.
- **Use it when**: you already run a Couchbase cluster and want low-latency reads.

</div>

## What it is

A `CouchbaseConnection` describes the cluster and the buckets; the stores open the buckets on first
use. Each feature or property is one JSON document, keyed by its id or name.

- **Features**: bucket `ff4jFeatures` by default.
- **Properties**: bucket `ff4jProperties` by default.
- **Audit**: not available. Use another [event repository](../overview/index.md), for example
  [Elasticsearch](../elastic/index.md).

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-couchbase</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    The module uses the Couchbase Java SDK 2.x.

=== "Java"

    ```java
    CouchbaseConnection conn = new CouchbaseConnection()
        .addNode("127.0.0.1")
        .userName("Administrator")
        .password("password")
        .featureBucketName("ff4jFeatures")        // the defaults, shown here
        .propertyBucketName("ff4jProperties");

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreCouchbase(conn));
    ff4j.setPropertiesStore(new PropertyStoreCouchbase(conn));
    ```

=== "Spring"

    ```java
    @Bean
    public CouchbaseConnection couchbaseConnection() {
        return new CouchbaseConnection().addNode("couchbase").userName("app").password("secret");
    }

    @Bean
    public FF4j ff4j(CouchbaseConnection conn) {
        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new FeatureStoreCouchbase(conn));
        ff4j.setPropertiesStore(new PropertyStoreCouchbase(conn));
        return ff4j;
    }
    ```

## Key operations

- **Create the buckets** in Couchbase before you start: the stores open them, they don't create them.
- **Connect**: by nodes (`addNode`), or with a connection string and a `CouchbaseEnvironment`.
- **Import a file**: `importFeaturesFromXmlFile("ff4j.xml")`.

??? abstract "Under the hood: one connection, several buckets"

    Source: [`CouchbaseConnection`](https://github.com/ff4j/ff4j/blob/main/ff4j-store-couchbase/src/main/java/org/ff4j/couchbase/CouchbaseConnection.java)

    `initCluster()` builds the cluster from a connection string, from the listed nodes, or with the
    defaults, then authenticates when a user name and password are set. Each bucket is opened once
    and reused. Features and properties are saved as Couchbase `JsonDocument`s, converted with FF4j's
    JSON parser.

??? warning "Common errors"

    - **`BucketDoesNotExistException`**: create `ff4jFeatures` and `ff4jProperties` (or your names)
      in Couchbase.
    - **Authentication failure**: set `userName` and `password` on the connection; with Couchbase 5+
      the bucket password is not enough.
