# Property

A property is a named, typed configuration value you can read and change at runtime.
{ .cc-lead }

<div class="cc-glance" markdown>

- A property has a **name** and a **typed value**: a string, a number, a date, a log level…
- Use it **on its own** as application configuration, or **attach it to a feature** as context.
- You can restrict it to a **fixed set of values**, or mark it **read-only**.

</div>

## What it is

Features answer "on or off?". Properties answer "with which value?": a timeout, a theme, a limit.
Like features, they live in a store and can be changed without redeploying.

## Usage

=== "Declare"

    Declare global properties in a [configuration file](../configuration/index.md).
    `fixedValues` restricts the property to a list of allowed values.

    ```xml title="ff4j.xml"
    <ff4j xmlns="http://www.ff4j.org/schema/ff4j">
      <properties>
        <property name="app.theme" value="dark">
          <fixedValues>
            <value>dark</value>
            <value>light</value>
          </fixedValues>
        </property>
        <property name="app.timeout" type="int" value="30" />
      </properties>
    </ff4j>
    ```

    ```yaml title="ff4j.yml"
    ff4j:
      properties:
        - name: app.theme
          value: dark
          fixedValues: [dark, light]
        - name: app.timeout
          type: int
          value: 30
    ```

=== "Create"

    ```java
    PropertyString theme = new PropertyString("app.theme", "dark");
    ff4j.createProperty(theme);

    // Read it anywhere
    String value = ff4j.getPropertyAsString("app.theme");   // "dark"
    ```

=== "Attach to a feature"

    ```java
    Feature checkout = new Feature("new-checkout", true);
    checkout.addProperty(new PropertyInt("timeout", 30));
    ff4j.createFeature(checkout);

    // Later
    int timeout = ff4j.getFeature("new-checkout")
                      .getProperty("timeout")
                      .asInt();   // 30
    ```

=== "Custom type"

    Extend `Property<T>` and implement `fromString`. Passing the allowed values to the constructor
    restricts the property to them.

    ```java title="CardinalPoint.java"
    public class CardinalPoint extends Property<CardinalPoint.Point> {

        public enum Point { NORTH, SOUTH, EAST, WEST }

        public CardinalPoint(String name, Point value) {
            super(name, value, Point.values());   // only these values are allowed
        }

        @Override
        public Point fromString(String v) {
            return Point.valueOf(v);
        }
    }
    ```

## Key operations

??? abstract "Under the hood: the `Property<T>` class"

    Source: [`org.ff4j.property.Property`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/property/Property.java)

    ```mermaid
    classDiagram
        class Property~T~ {
            <<abstract>>
            - String name
            - String description
            - String type
            - T value
            - Set~T~ fixedValues
            - boolean readOnly
            + fromString(String v)* T
            + getValue() T
            + setValue(T value)
            + asString() String
            + asInt() int
            + asDouble() double
            + asBoolean() boolean
            + add2FixedValue(T value)
            + toJson() String
        }
    ```

    Each field also has a getter and a setter. A subclass only has to implement `fromString`,
    which turns the stored text back into a typed value.

    Built-in types: `PropertyString`, `PropertyBoolean`, `PropertyInt`, `PropertyLong`, `PropertyShort`,
    `PropertyByte`, `PropertyDouble`, `PropertyFloat`, `PropertyBigInteger`, `PropertyBigDecimal`,
    `PropertyDate`, `PropertyCalendar`, `PropertyInstant`, `PropertyLocalDateTime`, `PropertyLogLevel`,
    `PropertyClass`.

??? info "How does this relate to commons-configuration?"

    There is no JSR for properties. [Apache `commons-configuration`](https://commons.apache.org/proper/commons-configuration/)
    proposes a model, also used by Archaius. The FF4j model is broader, but you can still work with
    `commons-configuration`.

??? warning "Common errors"

    - **`PropertyNotFoundException`**: the property name isn't declared. Check the spelling, or
      read it with a default value: `getPropertiesStore().readProperty(name, defaultProperty)`.
    - **`PropertyAlreadyExistException`**: `createProperty` was called with a name that already exists.
    - **`InvalidPropertyTypeException`**: the value can't be converted to the property type, for
      example `value="abc"` on an `int` property.
    - **`IllegalArgumentException`** when loading or creating the property: its value isn't one of
      its `fixedValues`.
