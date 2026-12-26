# Property store

The property store is where FF4j keeps your properties: their names, typed values and descriptions.
{ .cc-lead }

<div class="cc-glance" markdown>

- One interface, `PropertyStore`, and **a dozen backends**: in-memory, JDBC, Redis, MongoDB…
- Swap the backend **without changing** the code that reads properties.
- Reach it with `ff4j.getPropertiesStore()`.

</div>

## What it is

The property store is the twin of the [feature store](../feature-store/index.md). FF4j talks to a
`PropertyStore` interface and you choose the implementation, so properties can start in memory and
move to a shared database later.

!!! tip "Choosing a backend"

    The [Stores overview](../../../stores/overview/index.md) lists every implementation with its setup.

## Usage

=== "Initialize"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setPropertiesStore(new InMemoryPropertyStore("ff4j-features.xml"));
    ```

=== "Manage"

    ```java
    PropertyStore store = ff4j.getPropertiesStore();

    store.createProperty(new PropertyString("app.theme", "dark"));
    store.existProperty("app.theme");                // true
    Property<?> theme = store.readProperty("app.theme");
    store.updateProperty("app.theme", "light");
    store.deleteProperty("app.theme");
    ```

## Key operations

??? abstract "Under the hood: the `PropertyStore` interface"

    Source: [`org.ff4j.property.store.PropertyStore`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/property/store/PropertyStore.java)

    ```mermaid
    classDiagram
        class PropertyStore {
            <<interface>>
            createProperty(Property)
            readProperty(String) Property
            readProperty(String, Property) Property
            readAllProperties() Map
            updateProperty(String, String)
            updateProperty(Property)
            deleteProperty(String)
            existProperty(String) boolean
            listPropertyNames() Set
            isEmpty() boolean
            importProperties(Collection)
            clear()
            createSchema()
        }
        class InMemoryPropertyStore
        PropertyStore <|.. InMemoryPropertyStore
    ```

    `readProperty(name, defaultValue)` returns `defaultValue` when the property doesn't exist.

??? warning "Common errors"

    - **`PropertyNotFoundException`**: `readProperty`, `updateProperty` or `deleteProperty` on a name
      that isn't in the store. Check with `existProperty(name)`, or use `readProperty(name, default)`.
    - **`PropertyAlreadyExistException`**: `createProperty` with a name that is already in the store.
    - **`PropertyAccessException`**: the backend can't be reached or its schema is missing. Call
      `createSchema()` once on a new database.
