# Spring JDBC

The JDBC stores, rebuilt on Spring's `JdbcTemplate`, for applications that already use Spring.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-springjdbc`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span> <span class="cc-tag">Audit</span>
- **Classes**: `FeatureStoreSpringJdbc`, `PropertyStoreSpringJdbc`, `EventRepositorySpringJdbc`.
- **Use it when**: your application is a Spring application with a `DataSource` bean.

</div>

## What it is

These stores run the same SQL, on the same tables, as the [JDBC](../jdbc/index.md) stores. The
difference is the plumbing: each store wraps your `DataSource` in a `JdbcTemplate`, so connections
are handled by Spring and SQL errors arrive as Spring `DataAccessException`s.

- Same five tables: `FF4J_FEATURES`, `FF4J_ROLES`, `FF4J_CUSTOM_PROPERTIES`, `FF4J_PROPERTIES`, `FF4J_AUDIT`.
- Same `JdbcQueryBuilder` to change the prefix, suffix or schema.
- You can switch between JDBC and Spring JDBC without migrating data.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-springjdbc</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j(DataSource ds) {
        FeatureStoreSpringJdbc features = new FeatureStoreSpringJdbc(ds);
        features.createSchema();

        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(features);
        ff4j.setPropertiesStore(new PropertyStoreSpringJdbc(ds));
        ff4j.setEventRepository(new EventRepositorySpringJdbc(ds));
        ff4j.audit(true);
        return ff4j;
    }
    ```

=== "Spring Boot"

    With the [Spring Boot starter](../../about/advanced-concepts/spring-boot/index.md), declare the
    `FF4j` bean as above: the starter picks it up and serves the console and REST API on top of it.

=== "Table names"

    ```java
    FeatureStoreSpringJdbc features = new FeatureStoreSpringJdbc(ds);
    features.setQueryBuilder(new JdbcQueryBuilder("APP_", ""));
    ```

    Set the same builder on the property store and the event repository.

## Key operations

- **Create the tables**: `createSchema()` on each store, or run `schema-ddl.sql` from `ff4j-core`.
- **Build later**: the no-argument constructors plus `setDataSource(ds)` suit XML bean definitions.
- **Speed up checks**: add a [cache](../../about/advanced-concepts/caching/index.md) in front.

??? abstract "Under the hood: `JdbcTemplate` and row mappers"

    Source: [`ff4j-store-springjdbc`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-springjdbc/src/main/java/org/ff4j/springjdbc/store)

    The `JdbcTemplate` is created from the `DataSource` on first use. Reads use row mappers that turn a row into a
    `Feature`, a `Property` or an `Event`; roles and custom properties are read with extra queries.
    The SQL text comes from the shared `JdbcQueryBuilder` in `ff4j-core`.

??? warning "Common errors"

    - **`BadSqlGrammarException` on the first check**: the tables don't exist. Call `createSchema()`.
    - **`IllegalStateException` "datasource is null"**: the store was built with the no-argument
      constructor and `setDataSource` was never called.
    - **Tables not found with a custom prefix**: set the `JdbcQueryBuilder` on all three stores.
