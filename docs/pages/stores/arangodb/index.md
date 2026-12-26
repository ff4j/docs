# ArangoDB

Keep features, properties and audit events as documents in ArangoDB collections.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-arangodb`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span>
- **Classes**: `FeatureStoreArangoDB`, `PropertyStoreArangoDB`, `EventStoreArangoDB`.
- **Use it when**: your platform already runs ArangoDB.

</div>

## What it is

Each store takes an `ArangoCollection` from the official Java driver: you choose the database and
the collection names. A feature is saved as one document, keyed by its id, with its roles, its
strategy and its custom properties inside.

- **Features**: one document per feature: `uid`, `enable`, `description`, `group`, `permissions`,
  `flippingStrategy`, `customProperties`.
- **Properties**: one document per property.
- **Events**: one document per audit event.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-arangodb</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    ArangoDB arango = new ArangoDB.Builder()
        .host("localhost", 8529)
        .user("root").password("secret")
        .build();
    ArangoDatabase db = arango.db("ff4j");

    FeatureStoreArangoDB features = new FeatureStoreArangoDB(db.collection("features"));
    features.createSchema();                      // creates the database and collection if missing

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(features);
    ff4j.setPropertiesStore(new PropertyStoreArangoDB(db.collection("properties")));
    ff4j.setEventRepository(new EventStoreArangoDB(db.collection("events")));
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j(ArangoDatabase db) {
        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new FeatureStoreArangoDB(db.collection("features")));
        ff4j.setPropertiesStore(new PropertyStoreArangoDB(db.collection("properties")));
        return ff4j;
    }
    ```

## Key operations

- **Create the schema**: `createSchema()` creates the database and the collection when they don't
  exist. Call it once per store.
- **Import a file**: `importFeaturesFromXmlFile("ff4j.xml")` on the feature store.
- **Speed up checks**: add a [cache](../../about/advanced-concepts/caching/index.md).

??? abstract "Under the hood: documents and mappers"

    Source: [`ff4j-store-arangodb`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-arangodb/src/main/java/org/ff4j/arangodb)

    A `StoreMapper` turns a `Feature` into an `ArangoDBFeature` document (and back), the same for
    properties and events. The document key is the feature uid or property name. All calls go
    through a small generic client that wraps the collection.

??? warning "Common errors"

    - **"collection or view not found"**: the collection doesn't exist. Call `createSchema()` first.
    - **`FeatureAccessException`**: the driver call failed; the cause holds the ArangoDB error.
      Check the host, the credentials and that the database is reachable.
