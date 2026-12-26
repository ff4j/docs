# HBase

Keep features, properties and audit events in HBase tables on your Hadoop cluster.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-hbase`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span>
- **Classes**: `FeatureStoreHBase`, `PropertyStoreHBase`, `EventRepositoryHBase`, `HBaseConnection`.
- **Use it when**: your data platform is built on HBase and you don't want another database.

</div>

## What it is

An `HBaseConnection` holds the HBase client configuration: the ZooKeeper quorum and port. Each store
works on its own table, with one row per feature, property or event.

- **Features**: table `ff4j_features`, column families `f` (core fields) and `p` (custom properties).
- **Properties**: table `ff4j_properties`.
- **Events**: table `ff4j_audit`, column family `evt`.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-hbase</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    The module uses the HBase 2.5 client.

=== "Java"

    ```java
    HBaseConnection conn = new HBaseConnection("zk-host", 2181, true);  // quorum, port, check config

    FeatureStoreHBase features = new FeatureStoreHBase(conn);
    features.createSchema();                       // creates the table if missing

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(features);
    ff4j.setPropertiesStore(new PropertyStoreHBase(conn));
    ff4j.setEventRepository(new EventRepositoryHBase(conn));
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j() {
        HBaseConnection conn = new HBaseConnection("hbase-site.xml", true);  // client config file
        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new FeatureStoreHBase(conn));
        ff4j.setPropertiesStore(new PropertyStoreHBase(conn));
        return ff4j;
    }
    ```

## Key operations

- **Create the tables**: `createSchema()` on each store; tables that exist are kept.
- **Connect**: by quorum and port, from an `hbase-site.xml`, or from an HBase `Configuration`.
  The no-argument `HBaseConnection()` uses `localhost`.
- **Speed up checks**: add a [cache](../../about/advanced-concepts/caching/index.md); each call
  opens an HBase connection.

??? abstract "Under the hood: column families"

    Source: [`ff4j-store-hbase`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-hbase/src/main/java/org/ff4j/hbase)

    The row key is the feature uid or the property name. Core fields (enabled, description, group,
    roles, strategy) are columns of the `f` family; each custom property is a column of `p`. The
    names are in `HBaseConstants`. Each store call opens a connection with `ConnectionFactory`
    and closes it when done.

??? warning "Common errors"

    - **Hangs on start, then a ZooKeeper timeout**: the quorum or port is wrong, or the region
      servers' host names don't resolve from the application.
    - **`TableNotFoundException`**: call `createSchema()`.
