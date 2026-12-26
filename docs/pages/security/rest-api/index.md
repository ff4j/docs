# REST API (JAX-RS)

Decide who can read and who can change features through the `ff4j-webapi` REST API.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-webapi` (JAX-RS, `jakarta.ws.rs`)
- **Classes**: `FF4jSecurityContext`, `ApiConfig`, roles `READ` and `WRITE` in `FF4jWebConstants`
- **Protects**: every resource of the API, with `@RolesAllowed`
- **Use it when**: you serve `ff4j-webapi` with Jersey or another JAX-RS runtime. For the Spring
  Boot REST API, see [Web console & Spring Boot](../web-console/index.md).

</div>

## What it is

Every resource of `ff4j-webapi` already says which role it needs: `READ` to look, `WRITE` to
change. The API doesn't sign anyone in, though. You add two things to your JAX-RS application:

1. An **authentication filter** that reads the caller's credentials and sets a `SecurityContext`
   with their roles. `FF4jSecurityContext` is a ready-made one.
2. The runtime's **`@RolesAllowed` support**. In Jersey, that's `RolesAllowedDynamicFeature`.

The [remote client](../../about/advanced-concepts/remote-client/index.md) sends one of two
`Authorization` headers: `apiKey=<key>` for an application, or `Basic <base64>` for a person. A
filter that accepts both lets `FeatureStoreHttp` and `PropertyStoreHttp` connect.

!!! note "Coming from FF4j 2"

    FF4j 2 shipped these filters in `ff4j-webapi-jersey2x`, switched on with
    `ApiConfig.setAuthenticate(true)` and `setAutorize(true)`. That module isn't part of the
    FF4j 3 build. `ApiConfig` is still in `ff4j-core`, and the filter below reuses it.

## Usage

=== "Users and keys"

    `ApiConfig` keeps users, API keys and the roles of each:

    ```java
    ApiConfig api = new ApiConfig(ff4j);

    // createUser(name, password, read, write, extra roles)
    api.createUser("alice", "s3cret", true, true, null);   // READ + WRITE
    api.createUser("viewer", "s3cret", true, false, null); // READ only

    // createApiKey(key, read, write, extra roles)
    api.createApiKey("svc-orders-key", true, false, null);  // READ only
    ```

=== "Authentication filter"

    ```java title="FF4jApiAuthFilter.java"
    @Priority(Priorities.AUTHENTICATION)
    public class FF4jApiAuthFilter implements ContainerRequestFilter {

        private final ApiConfig api;

        public FF4jApiAuthFilter(ApiConfig api) {
            this.api = api;
        }

        @Override
        public void filter(ContainerRequestContext req) {
            String auth = req.getHeaderString(HttpHeaders.AUTHORIZATION);
            if (auth == null) {
                deny(req);
                return;
            }
            auth = auth.trim();                       // the client sends " Basic ..."

            if (auth.startsWith("apiKey=")) {
                String key = auth.substring("apiKey=".length());
                if (api.getApiKeys().contains(key)) {
                    signIn(req, key, FF4jSecurityContext.AUTH_SCHEME_APIKEY);
                    return;
                }
            } else if (auth.regionMatches(true, 0, "Basic ", 0, 6)) {
                String[] pair = new String(Base64.getDecoder().decode(auth.substring(6)),
                        StandardCharsets.UTF_8).split(":", 2);
                String expected = pair.length == 2 ? api.getUsers().get(pair[0]) : null;
                if (expected != null && MessageDigest.isEqual(
                        expected.getBytes(StandardCharsets.UTF_8),
                        pair[1].getBytes(StandardCharsets.UTF_8))) {
                    signIn(req, pair[0], FF4jSecurityContext.AUTH_SCHEME_BASIC);
                    return;
                }
            }
            deny(req);
        }

        private void signIn(ContainerRequestContext req, String who, String scheme) {
            req.setSecurityContext(
                    new FF4jSecurityContext(who, scheme, api.getPermissions().get(who)));
        }

        private void deny(ContainerRequestContext req) {
            req.abortWith(Response.status(Response.Status.UNAUTHORIZED)
                    .header(HttpHeaders.WWW_AUTHENTICATE, "Basic realm=\"ff4j\"").build());
        }
    }
    ```

=== "Register (Jersey)"

    In the `ResourceConfig` that serves the `ff4j-webapi` resources:

    ```java
    register(new FF4jApiAuthFilter(api));
    register(RolesAllowedDynamicFeature.class);   // enforces @RolesAllowed: 403 when missing
    ```

=== "Call it"

    ```bash
    # a person, with HTTP Basic
    curl -u alice:s3cret https://ff4j.example.com/api/ff4j/store/features/new-checkout

    # an application, with an API key
    curl -H "Authorization: apiKey=svc-orders-key" \
         https://ff4j.example.com/api/ff4j/store/features/new-checkout
    ```

    ```java
    // the remote client sends the same headers
    new FeatureStoreHttp("https://ff4j.example.com/api/ff4j", "svc-orders-key");
    new FeatureStoreHttp("https://ff4j.example.com/api/ff4j", "alice", "s3cret");
    ```

## Key operations

- **`READ`** on the class: `/ff4j`, `/ff4j/store`, `/ff4j/propertyStore`,
  `/ff4j/store/groups/{name}`. Also on `GET` of a single feature or property.
- **`WRITE`** on the class: `/ff4j/store/features/{uid}` and
  `/ff4j/propertyStore/properties/{name}` (create, update, delete, enable, disable, roles, groups).
  Also on group `enable` and `disable`.
- **Extra roles**: the last argument of `createUser` and `createApiKey` adds roles of your own.
  They don't open any API resource, but a manager can use them (below).
- **The caller as the FF4j user**: `GET` and `POST /ff4j/check/{uid}` save the request's
  `SecurityContext` in `FF4JSecurityContextHolder`. A manager that reads it checks feature
  permissions against the API caller:

    ```java
    public class ApiCallerAuthorizationsManager extends AbstractAuthorizationManager {
        @Override
        public String getCurrentUserName() {
            SecurityContext sc = FF4JSecurityContextHolder.getSecurityContext();
            return sc instanceof FF4jSecurityContext f ? f.getUserName() : "anonymous";
        }
        @Override
        public Set<String> getCurrentUserPermissions() {
            SecurityContext sc = FF4JSecurityContextHolder.getSecurityContext();
            return sc instanceof FF4jSecurityContext f && f.getUserRoles() != null
                    ? f.getUserRoles() : new HashSet<>();
        }
        @Override
        public Set<String> listAllPermissions() {
            return new HashSet<>();
        }
    }
    ```

??? abstract "Under the hood: how the roles are read"

    - `FF4jSecurityContext(userName, scheme, roles)` answers `isUserInRole(role)` from the set you
      give it, and `isSecure()` always returns `true`.
    - `RolesAllowedDynamicFeature` follows the JAX-RS rules: an annotation on the method replaces
      the one on the class. A method with no annotation uses the class's.
    - `ApiConfig.createUser` and `createApiKey` store the name or key in one map of roles, so a user
      and an API key must not share the same string.
    - `FF4JSecurityContextHolder` is a thread-local. Only the `check` resources fill it, and nothing
      clears it.

??? warning "Common errors"

    - **Every call returns 401**: the filter isn't registered, or the client sends no
      `Authorization` header.
    - **Signed in, but 403**: the user lacks `READ` or `WRITE`. Check the booleans passed to
      `createUser` or `createApiKey`.
    - **`@RolesAllowed` is ignored**: `RolesAllowedDynamicFeature` isn't registered. Without it,
      anyone who passes the filter can do everything.
    - **`READ` can clear the store**: `POST /ff4j/store/clear`, `/ff4j/store/createSchema` and
      `POST /ff4j/store/cache` have no role of their own, so they use the class's `READ`. The same goes
      for `/ff4j/propertyStore`. Give API keys only to trusted callers, or block those paths in your
      filter.
    - **Monitoring is open**: `/ff4j/monitoring` declares no role. Your filter still asks for
      credentials, but any valid user or key can read it.
    - **Basic fails from the remote client**: the client sends the header with a leading space,
      `" Basic ..."`. Trim it before parsing, as above.
    - **Passwords in clear text**: `ApiConfig` keeps them as given, and Basic sends them on every
      call. Serve the API over HTTPS, and load the passwords from a secret store.
