# AWS SSM Parameter Store

Read and write FF4j properties as parameters in AWS Systems Manager Parameter Store.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-store-aws-ssm`
- **Provides**: <span class="cc-tag">Properties</span>
- **Classes**: `PropertyStoreAwsSSM`.
- **Use it when**: your configuration already lives in Parameter Store and you want to edit it
  from the FF4j console.

</div>

## What it is

The store maps each FF4j property to one parameter under a path you choose. With the path
`/myapp/ff4j`, the property `timeout` is the parameter `/myapp/ff4j/timeout`. Values are saved as
`String` parameters and read back as string properties.

- **Properties only**: keep features in another store, for example
  [DynamoDB](../aws-dynamo-db/index.md).
- **Path**: must start with `/` and must not end with `/`.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-store-aws-ssm</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Java"

    ```java
    FF4j ff4j = new FF4j("ff4j-features.xml");                 // features from a file
    ff4j.setPropertiesStore(new PropertyStoreAwsSSM("/myapp/ff4j"));

    String timeout = ff4j.getProperty("timeout").asString();   // reads /myapp/ff4j/timeout
    ```

=== "Own client"

    ```java
    SsmClient ssm = SsmClient.builder().region(Region.EU_WEST_1).build();
    ff4j.setPropertiesStore(new PropertyStoreAwsSSM(ssm, "/myapp/ff4j"));
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j(SsmClient ssm, @Value("${app.env}") String env) {
        FF4j ff4j = new FF4j();
        ff4j.setPropertiesStore(new PropertyStoreAwsSSM(ssm, "/" + env + "/ff4j"));
        return ff4j;
    }
    ```

## Key operations

- **One path per environment**: `/dev/ff4j`, `/prod/ff4j`.
- **List**: `readAllProperties()` reads the parameters directly under the path (not sub-paths).
- **Create and update**: write `String` parameters; `createProperty` fails if the parameter
  already exists.

??? abstract "Under the hood: `GetParameter` and `PutParameter`"

    Source: [`PropertyStoreAwsSSM`](https://github.com/ff4j/ff4j/blob/main/ff4j-store-aws-ssm/src/main/java/org/ff4j/awsssm/store/PropertyStoreAwsSSM.java)

    `readProperty` calls `GetParameter` on `path/name`. Listing uses `GetParametersByPath` on the
    path. Writes call `PutParameter` with type `String`. The no-argument client is built with the
    URL connection HTTP client and the AWS default credentials and region.

??? warning "Common errors"

    - **`IllegalArgumentException` "path must start with '/' and not finish with '/'"**: fix the path.
    - **`PropertyNotFoundException`**: no parameter at `path/name`. Check the full name in the AWS
      console.
    - **`AccessDeniedException`**: the IAM role needs `ssm:GetParameter`, `GetParametersByPath`,
      `PutParameter` and `DeleteParameter` on the path.
    - **A typed property comes back as text**: the store reads every value as a string.
