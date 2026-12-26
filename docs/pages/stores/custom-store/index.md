# Write your own store

Plug FF4j into a database it doesn't support yet: extend a base class, run the contract tests, wire it.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Feature store**: extend `AbstractFeatureStore` and write **7 methods**.
- **Property store**: extend `AbstractPropertyStore` and write **7 methods**.
- **Audit** (optional): extend `AbstractEventRepository`.
- **Test it** with the ready-made suites in `ff4j-test`, then pass it to `FF4j` like any other store.

</div>

## What it is

FF4j talks to every backend through three interfaces: `FeatureStore`, `PropertyStore` and
`EventRepository`. Each one has an abstract base class that already implements the operations built
on top of the basic ones: enabling a feature is *read, enable, update*; groups and roles are
*read all, filter, update*. You only write the basic reads and writes for your database.

!!! tip "A key-value database?"

    If your backend only does *get, put, delete* on keys, implement a `KeyValueDriver` instead and
    reuse `KeyValueFeatureStore` and `KeyValuePropertyStore`. This is how
    [Consul](../consul/index.md) is built. See the **Key-value shortcut** tab.

## Usage

=== "1. Feature store"

    `AbstractFeatureStore` implements enable and disable, groups, roles, `importFeatures` and
    `toJson`. Write the rest:

    ```java
    public class FeatureStoreMyDb extends AbstractFeatureStore {

        private final MyDbClient db;                    // your client

        public FeatureStoreMyDb(MyDbClient db) { this.db = db; }

        @Override
        public boolean exist(String uid) {
            Util.assertHasLength(uid);
            return db.containsKey("feature:" + uid);
        }

        @Override
        public void create(Feature fp) {
            assertFeatureNotNull(fp);
            assertFeatureNotExist(fp.getUid());         // throws FeatureAlreadyExistException
            db.put("feature:" + fp.getUid(), fp.toJson());
        }

        @Override
        public Feature read(String uid) {
            assertFeatureExist(uid);                    // throws FeatureNotFoundException
            return FeatureJsonParser.parseFeature(db.get("feature:" + uid));
        }

        @Override
        public Map<String, Feature> readAll() {
            Map<String, Feature> all = new HashMap<>();
            for (String key : db.keys("feature:")) {
                Feature f = FeatureJsonParser.parseFeature(db.get(key));
                all.put(f.getUid(), f);
            }
            return all;
        }

        @Override
        public void update(Feature fp) {
            assertFeatureNotNull(fp);
            assertFeatureExist(fp.getUid());
            db.put("feature:" + fp.getUid(), fp.toJson());
        }

        @Override
        public void delete(String uid) {
            assertFeatureExist(uid);
            db.remove("feature:" + uid);
        }

        @Override
        public void clear() {
            db.keys("feature:").forEach(db::remove);
        }

        @Override
        public void createSchema() {
            // optional: create tables or collections; does nothing by default
        }
    }
    ```

    `FeatureJsonParser` is in `org.ff4j:ff4j-utils-json`. Any format works, as long as roles,
    group, strategy and custom properties survive the round trip.

=== "2. Property store"

    `AbstractPropertyStore` implements `updateProperty` (as delete then create), `importProperties`,
    `isEmpty` and `toJson`. Write:

    ```java
    public class PropertyStoreMyDb extends AbstractPropertyStore {

        @Override public boolean existProperty(String name)                 { ... }
        @Override public <T> void createProperty(Property<T> value)          { ... } // assertPropertyNotExist
        @Override public Property<?> readProperty(String name)              { ... } // assertPropertyExist
        @Override public void deleteProperty(String name)                   { ... }
        @Override public Map<String, Property<?>> readAllProperties()       { ... }
        @Override public Set<String> listPropertyNames()                    { ... }
        @Override public void clear()                                       { ... }
    }
    ```

    Save the property type with its value (`PropertyJsonParser` does it), so an `int` comes back as
    a `PropertyInt`, not as text.

=== "3. Audit (optional)"

    Skip it and FF4j keeps the [in-memory](../default/index.md) event repository. Otherwise, extend
    `AbstractEventRepository`: it draws the pie and bar charts from your hit counts.

    ```java
    public class EventRepositoryMyDb extends AbstractEventRepository {
        // write: saveEvent, getEventByUUID, createSchema
        // read:  searchFeatureUsageEvents, getAuditTrail, getFeatureUsageHistory
        // count: getFeatureUsageHitCount, getHostHitCount, getUserHitCount, getSourceHitCount
        // purge: purgeFeatureUsage, purgeAuditTrail
    }
    ```

    Each query receives an `EventQueryDefinition`: a time range and optional filters on names,
    actions, hosts and sources.

=== "Key-value shortcut"

    Implement `KeyValueDriver<String, V>` (in `org.ff4j.store.kv`): `existKey`, `putValue`,
    `getValue`, `deleteKey`, the key builders and the name lists. Then:

    ```java
    public class FeatureStoreMyKv extends KeyValueFeatureStore<String> {
        public FeatureStoreMyKv(MyKvDriver driver) {
            super(driver, new JsonStringFeatureMapper());   // ff4j-utils-json
        }
    }

    public class PropertyStoreMyKv extends KeyValuePropertyStore<String> {
        public PropertyStoreMyKv(MyKvDriver driver) {
            super(driver, new JsonStringPropertyMapper());
        }
    }
    ```

    `KeyValueEventRepository` saves events but doesn't answer queries yet: for a working audit,
    extend `AbstractEventRepository`.

=== "4. Test it"

    Add `ff4j-test` and extend the suites. They run the full contract: create, read, groups, roles,
    strategies, properties, errors.

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-test</artifactId>
      <version>${ff4j.version}</version>
      <scope>test</scope>
    </dependency>
    ```

    ```java
    class FeatureStoreMyDbTest extends FeatureStoreTestSupport {
        @Override
        protected FeatureStore initStore() {
            FeatureStoreMyDb store = new FeatureStoreMyDb(testClient());
            store.clear();
            store.importFeaturesFromXmlFile("test-ff4j-features.xml");   // data the tests expect
            return store;
        }
    }
    ```

    Do the same with `PropertyStoreTestSupport` (`initPropertyStore()`) and
    `EventRepositoryTestSupport` (`initRepository()`).

=== "5. Wire it"

    ```java
    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreMyDb(client));
    ff4j.setPropertiesStore(new PropertyStoreMyDb(client));
    ff4j.cache(new InMemoryCacheManager());         // optional: fewer calls to your database
    ```

    With Spring, return this `FF4j` from a `@Bean`. The console, the REST API and the
    [cache](../../about/advanced-concepts/caching/index.md) work with your store unchanged.

## Key operations

- **Start from the base classes**: they keep your store consistent with every other store.
- **Use the assert helpers**: `assertFeatureExist`, `assertFeatureNotExist`, `assertFeatureNotNull`,
  `assertGroupExist`; `assertPropertyExist`, `assertPropertyNotExist`, `assertPropertyNotNull`.
- **Validate ids** with `Util.assertHasLength(...)` before you call your database.
- **Override for speed**: replace `enable`, `readGroup` or `existGroup` with a single native
  query when your database can do it, as the [JDBC](../jdbc/index.md) store does.

??? abstract "Under the hood: what the base class does for you"

    Source: [`AbstractFeatureStore`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/store/AbstractFeatureStore.java)

    - `enable(uid)` and `disable(uid)`: `read`, change the flag, `update`.
    - `grantRoleOnFeature` and `removeRoleFromFeature`: `read`, change the roles, `update`.
    - `readGroup`, `existGroup`, `readAllGroups`: `readAll`, then filter on the group.
    - `enableGroup`, `disableGroup`, `addToGroup`, `removeFromGroup`: per feature, then `update`.
    - `importFeatures`: `delete` when the feature exists, then `create`.
    - `importFeaturesFromXmlFile`: parse the file with `XmlParser`, then `importFeatures`.

    These defaults are correct but not fast: `readGroup` reads every feature. Override them once
    your store works.

??? warning "Common errors"

    - **Contract tests fail on "feature not found" or "already exists"**: `read`, `update` and
      `delete` must throw `FeatureNotFoundException`; `create` must throw
      `FeatureAlreadyExistException`. Use the assert helpers.
    - **Tests fail on missing features**: `initStore()` must return a store loaded with
      `test-ff4j-features.xml` from `ff4j-test`.
    - **Strategies or roles lost after a restart**: the serialisation dropped them. Round-trip the
      whole feature, for example as JSON.
    - **Properties come back as strings**: store the property type with the value.
