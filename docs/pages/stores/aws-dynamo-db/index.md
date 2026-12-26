# AWS DynamoDB

Keep features and properties in DynamoDB tables, managed by AWS.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-aws-dynamodb`
- **Provides**: <span class="cc-tag">Features</span> <span class="cc-tag">Properties</span>
- **Classes**: `FeatureStoreDynamoDB`, `PropertyStoreDynamoDB`.
- **Use it when**: your application runs on AWS and you want a serverless store.

</div>

## What it is

The stores use the AWS SDK v2 (`DynamoDbClient` and the enhanced client). Each store owns one table
and creates it on start if it doesn't exist. Table names and capacity come from a file,
`ff4j-dynamodb.properties`, that must be on the classpath.

- **Features**: table `ff4j-features`, key `featureUid`, with a global index `ff4j-feature-groups`
  on `groupName`.
- **Properties**: table `ff4j-properties`, key `name`.
- **Audit**: not available. Use another event repository.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-aws-dynamodb</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Configuration file"

    Required, even if empty: the missing keys take the defaults shown. The billing mode is
    `PROVISIONED` or `PAY_PER_REQUEST`.

    ```properties title="src/main/resources/ff4j-dynamodb.properties"
    ff4j.store.dynamodb.feature.table.name=ff4j-features
    ff4j.store.dynamodb.feature.table.billing=PROVISIONED
    ff4j.store.dynamodb.feature.table.billing.rcu=5
    ff4j.store.dynamodb.feature.table.billing.wcu=5

    ff4j.store.dynamodb.property.table.name=ff4j-properties
    ff4j.store.dynamodb.property.table.billing=PROVISIONED
    ff4j.store.dynamodb.property.table.billing.rcu=5
    ff4j.store.dynamodb.property.table.billing.wcu=5
    ```

=== "Java"

    ```java
    DynamoDbClient client = DynamoDbClient.builder()
        .region(Region.EU_WEST_1)
        .build();                                  // credentials from the default chain

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreDynamoDB(client));    // creates the table if missing
    ff4j.setPropertiesStore(new PropertyStoreDynamoDB(client));
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j(DynamoDbClient client) {
        FF4j ff4j = new FF4j();
        ff4j.setFeatureStore(new FeatureStoreDynamoDB(client));
        ff4j.setPropertiesStore(new PropertyStoreDynamoDB(client));
        return ff4j;
    }
    ```

## Key operations

- **Tables**: created on start when missing, with the billing mode from the file. `clear()` deletes
  the table and creates it again.
- **Credentials and region**: from the `DynamoDbClient`; the no-argument constructor uses the AWS
  default chain.
- **Speed up checks**: each check is a read request (and a cost). Add a
  [cache](../../about/advanced-concepts/caching/index.md).

??? abstract "Under the hood: the enhanced client"

    Source: [`ff4j-store-aws-dynamodb`](https://github.com/ff4j/ff4j/tree/main/ff4j-store-aws-dynamodb/src/main/java/org/ff4j/dynamodb)

    `DynamoDBClient` maps item classes to the table with `TableSchema.fromClass`. A feature item
    holds the core fields plus its roles, strategy and custom properties. Group queries use the
    `ff4j-feature-groups` index. Attribute names are in `DynamoDBConstants`.

??? warning "Common errors"

    - **`RuntimeException` "ff4j-dynamodb.properties was not found in the classpath"**: add the
      file, even with no keys.
    - **`AccessDeniedException`**: the IAM role needs `dynamodb:CreateTable`, `DescribeTable` and
      the item actions on both tables.
    - **`ProvisionedThroughputExceededException`**: raise the RCU/WCU, or use `PAY_PER_REQUEST`.
