# GCP Datastore

Keep features, properties and audit events as entities in Google Cloud Datastore (Firestore in
Datastore mode).
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-gcp-datastore`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span>
- **Classes**: `DatastoreFeatureStore`, `DatastorePropertyStore`, `DatastoreEventRepository`.
- **Use it when**: your application runs on Google Cloud and you want a managed, serverless store.

</div>

## What it is

The stores take a `Datastore` service from the Google Cloud Java client. Each kind of object is an
entity *kind*; you can also isolate an application in its own *namespace*.

- **Features**: kind `Ff4jFeature`.
- **Properties**: kind `Ff4jProperty`.
- **Events**: kind `Ff4jEvent`.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-gcp-datastore</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    Datastore datastore = DatastoreOptions.getDefaultInstance().getService();

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new DatastoreFeatureStore(datastore));
    ff4j.setPropertiesStore(new DatastorePropertyStore(datastore));
    ff4j.setEventRepository(new DatastoreEventRepository(datastore));
    ff4j.audit(true);
    ```

=== "Namespace and kind"

    ```java
    new DatastoreFeatureStore(datastore, "myapp");                 // namespace
    new DatastoreFeatureStore(datastore, "myapp", "Toggle");       // namespace and kind
    ```

=== "Emulator"

    ```java
    Datastore datastore = DatastoreOptions.newBuilder()
        .setHost("localhost:8081")
        .setProjectId("test")
        .build()
        .getService();
    ```

## Key operations

- **No schema**: kinds are created on the first write.
- **Isolate applications**: one namespace each.
- **Speed up checks**: each check is a read (and a cost). Add a
  [cache](../../about/advanced-concepts/caching/index.md).

??? abstract "Under the hood: entities"

    Source: [`ff4j-store-gcp-datastore`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-gcp-datastore/src/main/java/org/ff4j/gcpdatastore)

    The entity key is the feature uid or the property name, in the given namespace and kind. Mapper
    classes turn a `Feature`, `Property` or `Event` into an `Entity` and back.

??? warning "Common errors"

    - **"The Application Default Credentials are not available"**: run
      `gcloud auth application-default login`, or give the service account to the application.
    - **Data not visible in the console**: check the namespace; the default namespace is empty.
