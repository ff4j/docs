# Neo4j

Keep features, groups, strategies and properties as a graph of nodes and relationships.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-neo4j`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span>
- **Classes**: `FeatureStoreNeo4J`, `PropertyStoreNeo4j`.
- **Use it when**: you already use embedded Neo4j and want to query toggles with Cypher.

</div>

## What it is

The stores work with an embedded `GraphDatabaseService`. Each feature is a node; its group, its
strategy and its custom properties are nodes linked to it.

```mermaid
graph LR
    S[FF4J_FLIPPING_STRATEGY] -- STRATEGY_OF --> F[FF4J_FEATURE]
    P[FF4J_FEATURE_PROPERTY] -- PROPERTY_OF --> F
    F -- MEMBER_OF --> G[FF4J_FEATURE_GROUP]
```

- **Features**: label `FF4J_FEATURE`, attributes `uid`, `enable`, `description`, `roles`.
- **Properties**: label `FF4J_PROPERTY`, attributes `name`, `type`, `value`, `fixedValues`.
- **Audit**: not available. Use another event repository.

!!! warning "Embedded Neo4j 2.3"

    The module is built on the embedded API of Neo4j 2.3. It doesn't connect to a Neo4j server
    with the Bolt driver.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-neo4j</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    GraphDatabaseService graphDb = new GraphDatabaseFactory()
        .newEmbeddedDatabase(new File("data/ff4j.db"));

    FeatureStoreNeo4J features = new FeatureStoreNeo4J(graphDb);
    features.createSchema();                      // unique constraints

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(features);
    ff4j.setPropertiesStore(new PropertyStoreNeo4j(graphDb));
    ```

=== "Spring"

    ```java
    @Bean(destroyMethod = "shutdown")
    public GraphDatabaseService graphDb() {
        return new GraphDatabaseFactory().newEmbeddedDatabase(new File("data/ff4j.db"));
    }

    @Bean
    public FF4j ff4j(GraphDatabaseService graphDb) {
        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new FeatureStoreNeo4J(graphDb));
        return ff4j;
    }
    ```

## Key operations

- **Create the schema**: `createSchema()` adds unique constraints on the feature `uid` and the
  group `name`.
- **Query with Cypher**: for example `MATCH (f:FF4J_FEATURE)-[:MEMBER_OF]->(g) RETURN f.uid, g.name`.
- **Speed up checks**: add a [cache](../../about/advanced-concepts/caching/index.md).

??? abstract "Under the hood: Cypher queries"

    Source: [`ff4j-store-neo4j`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-neo4j/src/main/java/org/ff4j/neo4j)

    Labels are in `FF4jNeo4jLabels`, relationship types in `FF4jNeo4jRelationShips`, and the Cypher
    text in `FF4jNeo4jConstants`. Each operation runs in a transaction. Deleting a feature also
    deletes its strategy and property nodes.

??? warning "Common errors"

    - **"Store is locked"**: two processes opened the same embedded database folder. Only one may.
    - **Constraint violation on create**: a feature with the same `uid` already exists.
