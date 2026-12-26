# Spring Security

Turn features on per user with the roles Spring Security already knows.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-security-spring`
- **Classes**: `SpringSecurityAuthorisationManager` (spelled with an **s**)
- **Protects**: feature permissions; also gives audit the user name and the console the user's roles
- **Use it when**: your application signs users in with Spring Security, in Spring MVC or plain Spring.

</div>

## What it is

The manager reads the current `Authentication` from `SecurityContextHolder`. Each
`GrantedAuthority` of that user becomes one of their roles, and FF4j compares those roles with the
roles of the feature. The user name is `Authentication.getName()`, or `anonymous` for an anonymous
user.

FF4j compares the **full authority string**. `hasRole("BETA")` in Spring means the authority
`ROLE_BETA`, so the feature must declare `ROLE_BETA`.

!!! tip "Lock the console too"

    This manager decides what users **see**. To stop people from changing features, protect the
    console and the REST API with Spring Security as well: see
    [Web console & Spring Boot](../web-console/index.md).

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-security-spring</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    The module needs `spring-security-core`, which your application already has.

=== "Features"

    ```xml title="ff4j.xml"
    <feature uid="new-checkout" enable="true">
      <security>
        <role name="ROLE_BETA" />
        <role name="ROLE_ADMIN" />
      </security>
    </feature>
    ```

    A user needs **one** of the roles. A feature with no `<security>` block is on for everyone.

=== "Java"

    ```java
    FF4j ff4j = new FF4j("ff4j.xml");
    ff4j.setAuthorizationsManager(new SpringSecurityAuthorisationManager());

    // inside a request, after Spring Security signed the user in
    if (ff4j.check("new-checkout")) {
        // only users with ROLE_BETA or ROLE_ADMIN get here
    }
    ```

=== "Spring Boot"

    ```java
    @Bean
    public FF4j ff4j() {
        FF4j ff4j = new FF4j("ff4j.xml");
        ff4j.setAuthorizationsManager(new SpringSecurityAuthorisationManager());
        ff4j.audit(true);                           // audit events now carry the user name
        return ff4j;
    }
    ```

    Declaring your own `FF4j` bean replaces the starter's default one.

=== "Spring XML"

    ```xml title="applicationContext.xml"
    <bean id="ff4j" class="org.ff4j.FF4j">
      <property name="featureStore">
        <bean class="org.ff4j.store.InMemoryFeatureStore">
          <property name="location" value="ff4j.xml" />
        </bean>
      </property>
      <property name="authorizationsManager">
        <bean class="org.ff4j.security.SpringSecurityAuthorisationManager" />
      </property>
    </bean>
    ```

## Key operations

- **Roles**: every `GrantedAuthority` of the current user, as returned by `getAuthority()`.
- **User name**: `Authentication.getName()`, or `anonymous`.
- **All permissions**: `listAllPermissions()` returns the **current user's** roles only. Spring has
  no list of every role, so the REST API's `security` resource shows only what the caller holds.
- **Test it**: set an `Authentication` on the `SecurityContextHolder`, then call `check`.

    ```java
    SecurityContext ctx = SecurityContextHolder.createEmptyContext();
    ctx.setAuthentication(new UsernamePasswordAuthenticationToken(
            "alice", "n/a", List.of(new SimpleGrantedAuthority("ROLE_BETA"))));
    SecurityContextHolder.setContext(ctx);

    assertTrue(ff4j.check("new-checkout"));
    ```

??? abstract "Under the hood: `SpringSecurityAuthorisationManager`"

    The class extends `AbstractAuthorizationManager` and keeps the default `isAllowed`: the user
    must hold at least one of the feature's roles.

    ```java
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    if (!(auth instanceof AnonymousAuthenticationToken)) {
        for (GrantedAuthority a : auth.getAuthorities()) {
            roles.add(a.getAuthority());
        }
    }
    ```

    `SecurityContextHolder` is thread-local by default. FF4j sees the user only on the thread that
    handles the request.

??? warning "Common errors"

    - **`NullPointerException` in `getCurrentUserPermissions`**: there is no `Authentication` at
      all. That happens in a scheduled job, a message listener, a new thread, or a path that Spring
      Security doesn't filter. Only anonymous users are handled, not a missing one. Check features
      with roles only where a user is signed in, or use a
      [custom manager](../custom-manager/index.md) that returns an empty set.
    - **The feature is off for everyone**: the role is `BETA` in the feature but `ROLE_BETA` in
      Spring. Use the full authority string.
    - **The user is lost in `@Async` code**: the security context doesn't follow the call to
      another thread. Use `DelegatingSecurityContextExecutor`, or pass the answer of `check` along.
    - **It doesn't work in WebFlux**: reactive apps keep the user in `ReactiveSecurityContextHolder`,
      which this manager doesn't read. Write a [custom manager](../custom-manager/index.md).
    - **The `security` resource lists only my roles**: that's expected. See **All permissions** above.
