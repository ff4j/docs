# JDBC

Keep features, properties and audit events in any relational database, with plain JDBC.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-core`, plus your JDBC driver.
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span>
- **Classes**: `JdbcFeatureStore`, `JdbcPropertyStore`, `JdbcEventRepository`.
- **Use it when**: you already run a SQL database and want state shared by every instance.

</div>

## What it is

The JDBC stores take a `DataSource` and run standard SQL against five tables, so they work with any
database that has a JDBC driver. Every instance reads the same tables, so a toggle is seen everywhere
at once.

- `FF4J_FEATURES`: one row per feature (enabled, description, strategy, group).
- `FF4J_ROLES`: the permissions of each feature.
- `FF4J_CUSTOM_PROPERTIES`: the properties attached to a feature.
- `FF4J_PROPERTIES`: the standalone properties.
- `FF4J_AUDIT`: the audit events.

!!! tip "Using Spring?"

    [Spring JDBC](../spring-jdbc/index.md) uses the same tables through a Spring `JdbcTemplate`.

## Usage

=== "Maven"

    The stores are in `ff4j-core`. Add your driver and a connection pool:

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.postgresql</groupId>
      <artifactId>postgresql</artifactId>
    </dependency>
    ```

=== "Java"

    ```java
    DataSource ds = ...;                         // HikariCP, DBCP, ...

    JdbcFeatureStore features = new JdbcFeatureStore(ds);
    features.createSchema();                     // creates missing tables

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(features);
    ff4j.setPropertiesStore(new JdbcPropertyStore(ds));
    ff4j.setEventRepository(new JdbcEventRepository(ds));
    ff4j.audit(true);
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

=== "Table names"

    Change the prefix, add a suffix or a schema with a `JdbcQueryBuilder`. Set the same builder on
    all three stores.

    ```java
    JdbcQueryBuilder qb = new JdbcQueryBuilder("APP_", "", "ff4j");  // prefix, suffix, schema
    features.setQueryBuilder(qb);   // tables: ff4j.APP_FEATURES, ...
    ```

## Key operations

- **Create the tables**: call `createSchema()` on each store. It only creates the tables that are
  missing. You can also run `schema-ddl.sql` from `ff4j-core` (`schema-ddl-db2.sql` for DB2).
- **Import a file**: `new JdbcFeatureStore(ds, "ff4j.xml")` loads the file into the tables.
- **Speed up checks**: each `check` runs a query. Add a [cache](../../about/advanced-concepts/caching/index.md).

??? abstract "Under the hood: plain SQL"

    Source: [`JdbcFeatureStore`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/store/JdbcFeatureStore.java),
    [`JdbcQueryBuilder`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/store/JdbcQueryBuilder.java)

    Every SQL statement comes from `JdbcQueryBuilder`, so the table names live in one place. The
    store takes a connection from the `DataSource` for each call and closes it afterwards. A
    strategy is saved as its class name plus its parameters; roles and custom properties are rows
    in their own tables.

??? warning "Common errors"

    - **`FeatureAccessException` "Cannot check feature existence"**: the tables don't exist. Call
      `createSchema()` or run the DDL.
    - **Tables not found with a custom prefix**: the builder was set on one store only. Set it on all three.
    - **Slow pages under load**: every check is a query. Use a cache.
