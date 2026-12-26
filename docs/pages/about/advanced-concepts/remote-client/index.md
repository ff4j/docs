# Remote client

The remote client lets an application read its features and properties from a central FF4j server over HTTP.
{ .cc-lead }

<div class="cc-glance" markdown>

- **`FeatureStoreHttp`** and **`PropertyStoreHttp`** are stores that call the FF4j **REST API**.
- Many applications share **one** FF4j server and its database; none of them connects to the database.
- Authenticate with an **API key** or a **user and password**.
- Add a **[cache](../caching/index.md)** so `check` doesn't make an HTTP call each time.

</div>

## What it is

One application, the FF4j server, owns the features: it runs the
[REST API](../../../web/restful-api/index.md) (for example with the
[Spring Boot starter](../spring-boot/index.md)) and the Web Console, on top of a real store.
Other applications use HTTP stores pointed at that API. Their code doesn't change: they still call
`ff4j.check(...)`. The feature is read over HTTP, then its permissions and flipping strategy are
checked in the client application.

The client calls `<root>/store/features/{uid}` and `<root>/propertyStore/properties/{name}`, the
paths of both the Spring Boot REST API and `ff4j-webapi`. With the Spring Boot starter, the root
is `http://<host>:<port>/api/ff4j`.

## Usage

=== "Add the dependency"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-webapi-client</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

=== "Connect"

    ```java
    String api = "http://ff4j-server:8080/api/ff4j";

    FF4j ff4j = new FF4j();
    ff4j.setFeatureStore(new FeatureStoreHttp(api));
    ff4j.setPropertiesStore(new PropertyStoreHttp(api));

    ff4j.cache(new InMemoryCacheManager(60));   // read each feature at most once a minute

    if (ff4j.check("new-checkout")) {
      // ...
    }
    ```

=== "Authenticate"

    ```java
    // API key, sent in the Authorization header
    new FeatureStoreHttp(api, "my-api-key");

    // HTTP Basic
    new FeatureStoreHttp(api, "user", "password");
    ```

    `PropertyStoreHttp` has the same constructors. The Spring Boot REST API has no
    authentication of its own: protect it with Spring Security to use HTTP Basic. See
    [Web console & Spring Boot](../../../security/web-console/index.md), or
    [REST API (JAX-RS)](../../../security/rest-api/index.md) for `ff4j-webapi`.

## Key operations

??? abstract "Under the hood: one server, many clients"

    Source: [`ff4j-webapi-client`](https://github.com/ff4j/ff4j/tree/main/ff4j-webapi-client)

    ```mermaid
    %%{init: {"flowchart": {"curve": "linear"}}}%%
    flowchart LR
        A("<b>Service A</b><br/>FeatureStoreHttp + cache")
        B("<b>Service B</b><br/>FeatureStoreHttp + cache")
        S("<b>FF4j server</b><br/>REST API · Web Console")
        D("<b>Store</b><br/>JDBC · Mongo · Redis…")
        A -- "HTTP" --> S
        B -- "HTTP" --> S
        S --> D
    ```

    `FeatureStoreHttp` implements every `FeatureStore` method (read, create, enable, groups,
    roles…) as a REST call, so the clients can also change features.

??? warning "Common errors"

    - **Every `check` is slow**: no cache. Add `ff4j.cache(...)`.
    - **`FeatureNotFoundException`**: the feature isn't on the server, or the root URL is wrong.
      Open `<root>/store/features` in a browser to check.
    - **`FeatureAccessException` "Error when reaching API code:[…]"**: the server answered with
      another error, for example `401` or `403` when the credentials are missing or wrong.
