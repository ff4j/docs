# Feature store

The feature store is where FF4j keeps your features: their state, groups, permissions and strategies.
{ .cc-lead }

<div class="cc-glance" markdown>

- One interface, `FeatureStore`, and **a dozen backends**: in-memory, JDBC, Redis, MongoDB…
- Swap the backend **without changing** the code that checks features.
- Reach it with `ff4j.getFeatureStore()`.

</div>

## What it is

FF4j never hard-codes where features are saved. It talks to a `FeatureStore`, and you choose the
implementation. Start in memory, from an XML file, and move to a database when you need features
shared across instances or changed from the web console.

!!! tip "Choosing a backend"

    The [Stores overview](../../../stores/overview/index.md) lists every implementation with its setup.

## Usage

=== "Initialize"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new InMemoryFeatureStore("ff4j-features.xml"));
    ```

=== "Manage"

    ```java
    FeatureStore store = ff4j.getFeatureStore();

    store.create(new Feature("new-feature", false, "This is a new feature"));
    store.enable("new-feature");
    store.exist("new-feature");               // true
    Feature f = store.read("new-feature");
    store.disable("new-feature");
    store.delete("new-feature");
    ```

## Key operations

??? abstract "Under the hood: the `FeatureStore` interface"

    Source: [`org.ff4j.core.FeatureStore`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/core/FeatureStore.java)

    ```mermaid
    classDiagram
        class FeatureStore {
            <<interface>>
            create(Feature)
            read(String) Feature
            readAll() Map
            update(Feature)
            delete(String)
            exist(String) boolean
            enable(String)
            disable(String)
            grantRoleOnFeature(String, String)
            removeRoleFromFeature(String, String)
            enableGroup(String)
            disableGroup(String)
            existGroup(String) boolean
            readGroup(String) Map
            readAllGroups() Set
            addToGroup(String, String)
            removeFromGroup(String, String)
            importFeatures(Collection)
            clear()
            createSchema()
        }
        class InMemoryFeatureStore
        FeatureStore <|.. InMemoryFeatureStore
    ```

??? warning "Common errors"

    - **`FeatureNotFoundException`**: `read`, `update`, `delete`, `enable` or `disable` on a `uid`
      that isn't in the store. Check with `exist(uid)` first.
    - **`FeatureAlreadyExistException`**: `create` with a `uid` that is already in the store.
    - **`FeatureAccessException`**: the backend can't be reached or its schema is missing, for
      example a JDBC table that doesn't exist. Call `createSchema()` once on a new database.
