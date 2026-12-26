# Feature groups

A feature group lets you turn several related features on or off with a single call.
{ .cc-lead }

<div class="cc-glance" markdown>

- Group the user stories of a sprint, or everything shipped in **one release**.
- `ff4j.enableGroup("release-2.3")` switches every feature of the group at once.
- A feature belongs to **at most one** group.

</div>

## What it is

A group is a label shared by several features. It doesn't change how each feature is checked:
`ff4j.check("users-story1")` still works as usual. What the group gives you is a shortcut for
toggling them together, which is handy for release trains or for features that only make sense side by side.

!!! tip "One group per feature"

    Adding a feature to a new group removes it from its previous group. When the last feature
    leaves a group, the group disappears.

## Usage

=== "Declare"

    ```xml title="ff4j-features.xml"
    <ff4j xmlns="http://www.ff4j.org/schema/ff4j">
      <features>
        <feature-group name="release-2.3">
          <feature uid="users-story1" enable="false" />
          <feature uid="users-story2" enable="false" />
        </feature-group>

        <feature uid="featA" enable="true" />
        <feature uid="featB" enable="false" />
      </features>
    </ff4j>
    ```

    ```java
    FF4j ff4j = new FF4j("ff4j-features.xml");
    ```

=== "Toggle a group"

    ```java
    ff4j.enableGroup("release-2.3");   // users-story1 and users-story2 are now ON
    ff4j.disableGroup("release-2.3");  // ...and OFF again
    ```

=== "Manage groups"

    ```java
    FeatureStore store = ff4j.getFeatureStore();

    store.addToGroup("featA", "new-group");        // creates the group if needed
    store.existGroup("new-group");                 // true
    store.readAllGroups();                         // [release-2.3, new-group]
    store.readGroup("new-group");                  // { featA=... }
    store.removeFromGroup("featA", "new-group");   // featA has no group again
    ```

## Key operations

??? abstract "Under the hood: group methods"

    Groups are handled by [`FF4j`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/FF4j.java)
    for everyday toggling, and by the [feature store](../feature-store/index.md) for membership.

    ```mermaid
    classDiagram
        class FF4j {
            enableGroup(String) FF4j
            disableGroup(String) FF4j
            existGroup(String) boolean
            getFeaturesByGroup(String) Map
        }
        class FeatureStore {
            <<interface>>
            enableGroup(String)
            disableGroup(String)
            existGroup(String) boolean
            readGroup(String) Map
            readAllGroups() Set
            addToGroup(String, String)
            removeFromGroup(String, String)
        }
        FF4j --> FeatureStore
    ```

??? example "Full example as a JUnit test"

    ```java title="FeatureGroupTest.java"
    @Test
    public void toggleGroup() {
        FF4j ff4j = new FF4j("ff4j-features.xml");
        assertEquals(4, ff4j.getFeatures().size());
        assertTrue(ff4j.getFeatureStore().existGroup("release-2.3"));

        // Given
        assertFalse(ff4j.check("users-story1"));
        assertFalse(ff4j.check("users-story2"));
        // When
        ff4j.enableGroup("release-2.3");
        // Then
        assertTrue(ff4j.check("users-story1"));
        assertTrue(ff4j.check("users-story2"));
    }

    @Test
    public void moveBetweenGroups() {
        FF4j ff4j = new FF4j("ff4j-features.xml");
        FeatureStore store = ff4j.getFeatureStore();

        store.addToGroup("featA", "new-group");
        assertTrue(store.existGroup("new-group"));
        assertTrue(store.readGroup("new-group").containsKey("featA"));

        // A feature has a single group: moving it empties, and removes, "new-group"
        store.addToGroup("featA", "group2");
        assertFalse(store.existGroup("new-group"));
    }
    ```

??? warning "Common errors"

    - **`GroupNotFoundException`**: `enableGroup`, `disableGroup`, `readGroup` or `removeFromGroup`
      was called with a group that doesn't exist. Remember that a group disappears when its last
      feature leaves it. Check with `existGroup(name)` first.
