# RESTful API

Read, check and change features and properties over HTTP, from any language.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: the Spring Boot starters (`ff4j-spring-rest-api`), or `org.ff4j:ff4j-webapi` for JAX-RS
- **Root**: `/api/ff4j` with Spring Boot, set by `ff4j.api.context-path`
- **Format**: JSON in and out; `check` also takes form parameters
- **Use it when**: non-Java services need feature states, or scripts and pipelines toggle features.

</div>

## What it is

The API exposes the `FF4j` bean of one application, the FF4j server, over HTTP. Other services can
ask whether a feature is on, and tools can create, toggle and delete features and properties. Java
applications can also use it as a store, through the
[remote client](../../about/advanced-concepts/remote-client/index.md).

There are two implementations with the same resource paths:

- **Spring Boot**: both starters, webmvc and webflux, add it. This is the one shown on this page.
- **JAX-RS**: `ff4j-webapi`, for Jersey or another JAX-RS runtime. See the last tab.

!!! warning "Add a login first"

    The API has no login of its own: anyone who reaches it can change every feature. See
    [Web console & Spring Boot](../../security/web-console/index.md), or
    [REST API (JAX-RS)](../../security/rest-api/index.md) for `ff4j-webapi`.

## Usage

=== "Spring Boot"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-spring-boot-starter-webmvc</artifactId>   <!-- or -webflux -->
      <version>${ff4j.version}</version>
    </dependency>
    ```

    ```yaml title="application.yml"
    ff4j:
      api:
        context-path: /api/ff4j          # the root of every path below
        spring-doc:
          enabled: true                  # list the endpoints in Swagger UI
    ```

    With springdoc on the classpath, the endpoints appear in Swagger UI at
    `/swagger-ui/index.html`. More in [Spring Boot](../../about/advanced-concepts/spring-boot/index.md).

=== "Check a feature"

    ```bash
    # on or off for this call
    curl http://localhost:8080/api/ff4j/check/new-checkout
    # true

    # with a flipping context: each form field becomes a context value
    curl -X POST http://localhost:8080/api/ff4j/check/new-checkout \
         -d user=alice -d region=EU

    # several features at once
    curl -X POST "http://localhost:8080/api/ff4j/check?user=alice" \
         -H "Content-Type: application/json" \
         -d '["new-checkout", "dark-mode"]'
    # {"new-checkout":true,"dark-mode":false}
    ```

=== "Change features"

    ```bash
    F=http://localhost:8080/api/ff4j/store/features

    # create or replace: 201 when created, 204 when updated
    curl -X PUT $F/new-checkout -H "Content-Type: application/json" -d '{
      "uid": "new-checkout",
      "enable": false,
      "description": "The new checkout flow",
      "group": "checkout",
      "permissions": ["ROLE_BETA"]
    }'

    curl -X POST $F/new-checkout/enable          # 202
    curl -X POST $F/new-checkout/disable         # 202
    curl -X DELETE $F/new-checkout               # 204

    # a whole group
    curl -X POST http://localhost:8080/api/ff4j/store/groups/checkout/enable
    ```

=== "Properties"

    ```bash
    P=http://localhost:8080/api/ff4j/propertyStore/properties

    curl -X PUT $P/max-items -H "Content-Type: application/json" -d '{
      "name": "max-items",
      "type": "org.ff4j.property.PropertyInt",
      "value": "20"
    }'

    curl $P/max-items                             # read it
    curl -X POST $P/max-items/update/50           # change the value: 202
    curl -X DELETE $P/max-items                   # 204
    ```

=== "JAX-RS (ff4j-webapi)"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-webapi</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    The resources are in `org.ff4j.web.api.resources` and get the `FF4j` bean through `@Context`.
    In Jersey, register the package and bind your bean:

    ```java
    public class FF4jApiApplication extends ResourceConfig {
        public FF4jApiApplication(FF4j ff4j) {
            packages("org.ff4j.web.api.resources");
            register(FF4jJacksonMapper.class);
            register(new AbstractBinder() {
                @Override
                protected void configure() {
                    bind(ff4j).to(FF4j.class);
                }
            });
        }
    }
    ```

    The paths start with `/ff4j`, below the path where you mount the application. Mount it on
    `/api` to get the same URLs as Spring Boot. Store-wide actions use `POST`, not `DELETE`: see
    **Key operations**.

## Key operations

Paths are relative to the root, `/api/ff4j` by default.

- **FF4j**
    - `GET /`: status: version, uptime, autocreate, the feature store, the event repository and
      the security manager.
    - `GET /security`: the `AuthorizationsManager` and its permissions, or 404 when none is set.
    - `GET /check/{uid}`, and `POST /check/{uid}` with form fields as the context.
    - `POST /check`: a JSON list of uids, answered with a map of uid to `true` or `false`. Unknown
      uids answer `false`.
- **Feature store**: `/store`
    - `GET /store`, `GET /store/features`, `GET /store/groups`, `GET /store/cache`
    - `DELETE /store/clear` deletes **every feature**. `DELETE /store/clearCache` empties the cache.
- **One feature**: `/store/features/{uid}`
    - `GET`, `PUT` (create or replace), `DELETE`
    - `POST .../enable`, `.../disable`
    - `POST .../grantrole/{role}`, `.../removerole/{role}`
    - `POST .../addGroup/{group}`, `.../removeGroup/{group}`
- **Groups**: `GET /store/groups/{group}`, `POST .../enable`, `POST .../disable`
- **Property store**: `GET /propertyStore`, `GET /propertyStore/properties`,
  `GET /propertyStore/cache`, `DELETE /propertyStore/clear`, `DELETE /propertyStore/clearCache`
- **One property**: `/propertyStore/properties/{name}`: `GET`, `PUT`, `DELETE`, and
  `POST .../update/{value}` to change the value
- **Monitoring**: `GET /monitoring`: the audit counters, when audit is on.
- **JAX-RS differences**: `ff4j-webapi` clears the stores with `POST /store/clear`, creates the
  schema with `POST /store/createSchema`, and reads or clears the cache with `GET` or
  `POST /store/cache`. The same goes for `/propertyStore`.

??? abstract "Under the hood: how the API is built"

    ```mermaid
    flowchart LR
        C["HTTP client"] --> R["Resources<br/>ff4j-spring-rest-api"]
        R --> S["Services<br/>ff4j-spring-services"]
        S --> F["FF4j bean"]
        F --> FS["Feature store"]
        F --> PS["Property store"]
    ```

    - The resources are Spring controllers. Their paths start with `${ff4j.api.context-path}`,
      so changing that property moves the whole API.
    - The services check the input, then call the `FF4j` bean and its stores. `check` goes
      through `ff4j.check(...)`, so permissions and flipping strategies apply. Form fields become
      string values of a `FlippingExecutionContext`.
    - Features and properties are sent as JSON beans: `FeatureApiBean` (`uid`, `enable`,
      `description`, `group`, `permissions`, `flippingStrategy`, `customProperties`) and
      `PropertyApiBean` (`name`, `type`, `value`, `description`, `fixedValues`).
    - Errors come back as a `ProblemDetail` with status 400 or 404.

??? warning "Common errors"

    - **404 `feature not found`**: the uid doesn't exist in the store. `check` doesn't
      auto-create features.
    - **400 on `PUT`**: the `uid` in the body is blank, or differs from the uid in the path. The
      same goes for a property's `name`.
    - **400 on a property**: `type` must be a property class name, such as
      `org.ff4j.property.PropertyInt`, and `value` must fit that type.
    - **404 on `/security`**: no `AuthorizationsManager` is set. That's expected.
    - **404 on the cache endpoints**: the stores aren't wrapped in a
      [cache](../../about/advanced-concepts/caching/index.md).
    - **The whole API is 404**: check `ff4j.api.context-path`. The Spring Boot paths have no extra
      `/ff4j` part: it's `/api/ff4j/store/features`, not `/api/ff4j/ff4j/store/features`.
