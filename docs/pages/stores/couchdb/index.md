# CouchDB

Keep features, properties and audit events as documents in one CouchDB database.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-couchdb`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span>
- **Classes**: `FeatureStoreCouchDb`, `PropertyStoreCouchDb`, `EventStoreCouchDb`, `CouchDbConnection`.
- **Use it when**: you already run CouchDB, or want HTTP-replicated storage.

</div>

## What it is

All three stores share one database, `ff4j` by default. Each document carries a `type` field, so
features, properties and events can live side by side. The module uses the Ektorp client; each
store is given a *view* that queries its type.

- **Features**: documents of type `ff4j_feature`.
- **Properties**: documents of type `ff4j_property`.
- **Events**: documents of type `ff4j_event`.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-couchdb</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    CouchDbConnection conn = new CouchDbConnection()
        .host("localhost").port(5984)            // 5984 is the default
        .dbName("ff4j")
        .userName("admin").password("secret")
        .createDatabaseIfNotExists(true);
    CouchDbConnector db = conn.getCouchDbConnector();

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreCouchDb(conn, new CouchDbFeatureView(db)));
    ff4j.setPropertiesStore(new PropertyStoreCouchDb(conn, new CouchDbPropertyView(db)));
    ff4j.setEventRepository(new EventStoreCouchDb(conn, new CouchDbEventView(db)));
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j() {
        CouchDbConnection conn = new CouchDbConnection("http://admin:secret@couchdb:5984");
        CouchDbConnector db = conn.getCouchDbConnector();

        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new FeatureStoreCouchDb(conn, new CouchDbFeatureView(db)));
        ff4j.setPropertiesStore(new PropertyStoreCouchDb(conn, new CouchDbPropertyView(db)));
        return ff4j;
    }
    ```

## Key operations

- **Create the database**: set `createDatabaseIfNotExists(true)`; it is `false` by default.
- **Connect with a URL**: `new CouchDbConnection("http://user:pass@host:5984")`.
- **Use HTTPS**: `enableSsl(true)`.

??? abstract "Under the hood: Ektorp repositories"

    Source: [`ff4j-store-couchdb`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-couchdb/src/main/java/org/ff4j/couchdb)

    Each view extends Ektorp's `CouchDbRepositorySupport` and declares an `all` map function that
    selects the documents of its type.
    The stores map FF4j objects to `CouchDbFeature`, `CouchDbProperty` and `CouchDbEvent` documents
    and back. The connection keeps an HTTP client pool, 100 connections by default.

??? warning "Common errors"

    - **`DocumentNotFoundException` or "database does not exist"**: create the database or set
      `createDatabaseIfNotExists(true)`.
    - **HTTP 401**: CouchDB 3 needs a user; set `userName` and `password`, or put them in the URL.
    - **Nothing listed after renaming a type**: the views select the default types
      (`ff4j_feature`, `ff4j_property`, `ff4j_event`). Keep the defaults.
