# Configuration

Declare your features, groups and properties in a file, and FF4j loads them at startup.
{ .cc-lead }

<div class="cc-glance" markdown>

- Three formats: **XML** (built in), **YAML** and **.properties**.
- One line loads them: `new FF4j(parser, "file")`.
- The file only seeds the stores: at runtime, changes go through the API or the web console.

</div>

## What it is

A configuration file describes the starting state of FF4j: which features exist, whether they are
on, who can see them, which strategy applies, and which properties are available. At startup a
parser reads the file and fills the [feature store](../feature-store/index.md) and the
[property store](../property-store/index.md).

!!! tip "Autocreate and audit"

    YAML and `.properties` files can also switch on `autocreate` (unknown features are created,
    disabled, instead of raising an error) and `audit` (every check is recorded). With XML, set
    them in code: `ff4j.autoCreate(true)` and `ff4j.audit(true)`.

## Usage

The same configuration in each format: one feature with a role, a strategy and a custom
property, plus one global property.

=== "XML"

    ```xml title="ff4j.xml"
    <ff4j xmlns="http://www.ff4j.org/schema/ff4j">
      <features>
        <feature uid="new-checkout" enable="true" description="Redesigned checkout">
          <security>
            <role name="BETA-TESTER" />
          </security>
          <flipstrategy class="org.ff4j.strategy.PonderationStrategy">
            <param name="weight" value="0.5" />
          </flipstrategy>
          <custom-properties>
            <property name="timeout" type="int" value="30" />
          </custom-properties>
        </feature>
      </features>

      <properties>
        <property name="app.theme" value="dark">
          <fixedValues>
            <value>dark</value>
            <value>light</value>
          </fixedValues>
        </property>
      </properties>
    </ff4j>
    ```

    ```java
    FF4j ff4j = new FF4j(new XmlParser(), "ff4j.xml");
    // or simply: new FF4j("ff4j.xml")
    ```

=== "YAML"

    ```yaml title="ff4j.yml"
    ff4j:
      autocreate: false
      audit: true

      features:
        - uid: new-checkout
          enable: true
          description: Redesigned checkout
          permissions: [BETA-TESTER]
          flipstrategy:
            class: org.ff4j.strategy.PonderationStrategy
            param:
              - name: weight
                value: 0.5
          custom-properties:
            - name: timeout
              type: int
              value: 30

      properties:
        - name: app.theme
          value: dark
          fixedValues: [dark, light]
    ```

    ```java
    FF4j ff4j = new FF4j(new YamlParser(), "ff4j.yml");
    ```

=== ".properties"

    ```properties title="ff4j.properties"
    ff4j.autocreate=false
    ff4j.audit=true

    ff4j.features.0.uid=new-checkout
    ff4j.features.0.enable=true
    ff4j.features.0.description=Redesigned checkout
    ff4j.features.0.permissions=BETA-TESTER
    ff4j.features.0.flipstrategy.class=org.ff4j.strategy.PonderationStrategy
    ff4j.features.0.flipstrategy.param.0.name=weight
    ff4j.features.0.flipstrategy.param.0.value=0.5
    ff4j.features.0.custom-properties.0.name=timeout
    ff4j.features.0.custom-properties.0.type=int
    ff4j.features.0.custom-properties.0.value=30

    ff4j.properties.0.name=app.theme
    ff4j.properties.0.value=dark
    ff4j.properties.0.fixedValues=dark,light
    ```

    ```java
    FF4j ff4j = new FF4j(new PropertiesParser(), "ff4j.properties");
    ```

??? info "Dependencies for YAML and .properties"

    XML support ships with `ff4j-core`. The other two formats need one extra module:

    ```xml title="pom.xml"
    <!-- YAML: org.ff4j.parser.yaml.YamlParser -->
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-config-yaml</artifactId>
      <version>${ff4j.version}</version>
    </dependency>

    <!-- .properties: org.ff4j.parser.properties.PropertiesParser -->
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-config-properties</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

## Key operations

??? abstract "Under the hood: parsers and `FF4jConfiguration`"

    Source: [`org.ff4j.conf`](https://github.com/ff4j/ff4j/tree/main/ff4j-core/src/main/java/org/ff4j/conf)

    ```mermaid
    classDiagram
        class FF4jConfigurationParser {
            <<interface>>
            parseConfigurationFile(InputStream) FF4jConfiguration
            export(FF4jConfiguration) InputStream
        }
        class FF4jConfiguration {
            boolean autoCreate
            boolean audit
            Map features
            Map properties
        }
        FF4jConfigurationParser <|.. XmlParser
        FF4jConfigurationParser <|.. YamlParser
        FF4jConfigurationParser <|.. PropertiesParser
        FF4jConfigurationParser ..> FF4jConfiguration : produces
    ```

    A parser turns a file into an `FF4jConfiguration`, which FF4j loads into its stores. Parsers
    also work the other way: `export(...)` writes the current configuration back to the format.
