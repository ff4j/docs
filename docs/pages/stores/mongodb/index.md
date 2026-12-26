# MongoDB

Keep features, properties and audit events as documents in MongoDB collections.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-mongodb`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span>
- **Classes**: `FeatureStoreMongo`, `PropertyStoreMongo`, `EventRepositoryMongo`.
- **Use it when**: your application already uses MongoDB.

</div>

## What it is

The stores use the synchronous MongoDB Java driver. By default they write to the database `ff4j`,
one collection per kind of object. A feature is one document: its id is the `_id`, and its roles,
strategy and custom properties are stored inside it.

- **Features**: collection `ff4j_feature`, fields `_id`, `enable`, `description`, `strategy`,
  `expression`, `groupname`, `roles`, `customProperties`.
- **Properties**: collection `ff4j_property`.
- **Events**: collection `ff4j_event`.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-mongodb</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    MongoClient client = MongoClients.create("mongodb://localhost:27017");

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreMongo(client));          // db ff4j, collection ff4j_feature
    ff4j.setPropertiesStore(new PropertyStoreMongo(client));
    ff4j.setEventRepository(new EventRepositoryMongo(client));
    ff4j.audit(true);
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j(MongoClient client) {
        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new FeatureStoreMongo(client, "app", "toggles"));  // db, collection
        ff4j.setPropertiesStore(new PropertyStoreMongo(client, "app"));
        return ff4j;
    }
    ```

=== "Collection"

    Already hold a collection? Pass it directly:

    ```java
    MongoCollection<Document> col = client.getDatabase("app").getCollection("toggles");
    ff4j.setFeatureStore(new FeatureStoreMongo(col, "ff4j.xml"));  // and import a file
    ```

## Key operations

- **Create the collection**: `createSchema()` creates it when missing; MongoDB also creates it on
  the first write.
- **Choose names**: database and collection are constructor arguments.
- **Import a file**: the `(collection, "ff4j.xml")` constructor, or `importFeaturesFromXmlFile`.

??? abstract "Under the hood: documents"

    Source: [`ff4j-store-mongodb`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-mongodb/src/main/java/org/ff4j/mongo)

    Mapper classes turn a `Feature` or a `Property` into a BSON `Document` and back; the field names
    are in `MongoDbConstants`. Group operations are queries on `groupname`. Enabling a feature
    updates its `enable` field.

??? warning "Common errors"

    - **`IllegalArgumentException` "Feature identifier cannot be null nor empty"**: a blank feature id
      was passed.
    - **Features not found after changing names**: the store looks only in the database and
      collection it was given. Check both.
