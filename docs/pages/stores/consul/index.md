# Consul

Keep features and properties in HashiCorp Consul's key-value store.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-consul`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span>
- **Classes**: `FeatureStoreConsul`, `PropertyStoreConsul`, `ConsulConnection`.
- **Use it when**: your services already read their configuration from Consul.

</div>

## What it is

Each feature and property is one JSON value in Consul's KV store, under the `FF4J` folder. A
`ConsulConnection` wraps the Consul client (`com.orbitz.consul`) and builds the keys.

- **Features**: `FF4J/FEATURES/<id>`.
- **Properties**: `FF4J/PROPERTIES/<name>`.
- **Audit**: not available. Use another event repository.

!!! tip "Built on the key-value template"

    These stores are the core `KeyValueFeatureStore` and `KeyValuePropertyStore` with a Consul
    driver. To plug in another key-value system, see
    [Write your own store](../custom-store/index.md).

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-consul</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    Consul consul = Consul.builder()
        .withUrl("http://localhost:8500")
        .build();
    ConsulConnection conn = new ConsulConnection(consul);

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreConsul(conn));
    ff4j.setPropertiesStore(new PropertyStoreConsul(conn));
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j() {
        ConsulConnection conn = new ConsulConnection(Consul.builder().withUrl("http://consul:8500").build());
        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new FeatureStoreConsul(conn));
        ff4j.setPropertiesStore(new PropertyStoreConsul(conn));
        return ff4j;
    }
    ```

## Key operations

- **No schema**: keys are created on the first write.
- **Read in Consul**: open the `FF4J/` folder in the Consul UI, or `consul kv get -recurse FF4J/`.
- **Default connection**: `new ConsulConnection()` uses the Consul client's defaults (`localhost:8500`).

??? abstract "Under the hood: a `KeyValueDriver`"

    Source: [`ConsulConnection`](https://github.com/ff4j/ff4j/blob/main/ff4j-store-consul/src/main/java/org/ff4j/consul/ConsulConnection.java)

    `ConsulConnection` implements `KeyValueDriver<String, String>`: put, get, delete and exists on
    keys, plus the lists of feature and property names. `FeatureStoreConsul` gives it to
    `KeyValueFeatureStore` with a JSON mapper, which does the rest: groups, roles, enable and disable.

??? warning "Common errors"

    - **`ConsulException` connection refused**: check the URL and that the agent is running.
    - **HTTP 403**: ACLs are on. Build the `Consul` client with a token that can read and write `FF4J/`.
