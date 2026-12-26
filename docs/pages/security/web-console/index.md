# Web console & Spring Boot

Put a login in front of the web console and the Spring Boot REST API: neither has one of its own.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: your framework: Spring Security, or the servlet container's security
- **Classes**: `FF4jDispatcherServlet` (console), the Spring Boot starters' REST API
- **Protects**: `/ff4j-web-console/**` and `/api/ff4j/**`, the default paths
- **Use it when**: you expose the console or the REST API anywhere but on your own laptop.

</div>

## What it is

Anyone who reaches the console or the REST API can turn every feature on or off. The Spring Boot
starters register them as they are, with no login, so you add one. With Spring Security, a
`SecurityFilterChain` covers both paths. In a plain servlet app, use a `<security-constraint>`.

Then plug in an `AuthorizationsManager` such as [Spring Security](../spring/index.md). Audit events
then record who did what, and the console can hide its edit controls from users who aren't admins.

!!! warning "The console changes features with GET requests"

    Turning a feature on or off in the console sends `GET ...?op=enable&uid=...`. Protect **every**
    method on the console path, not only `POST`.

## Usage

=== "Spring Security"

    ```java title="FF4jSecurityConfig.java"
    @Configuration
    @EnableWebSecurity
    public class FF4jSecurityConfig {

        @Bean
        public SecurityFilterChain ff4jSecurity(HttpSecurity http) throws Exception {
            http
                .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/ff4j-web-console/**").hasRole("ADMIN")
                    .requestMatchers(HttpMethod.GET, "/api/ff4j/**").hasAnyRole("READER", "ADMIN")
                    .requestMatchers("/api/ff4j/**").hasRole("ADMIN")
                    .anyRequest().permitAll())
                .formLogin(Customizer.withDefaults())       // people, in the console
                .httpBasic(Customizer.withDefaults())       // clients of the REST API
                .csrf(csrf -> csrf.ignoringRequestMatchers(
                    "/ff4j-web-console/**", "/api/ff4j/**"));
            return http.build();
        }
    }
    ```

    The console's forms send no Spring CSRF token, so the example leaves both paths out of CSRF
    protection. If you changed `ff4j.web-console.context-path` or `ff4j.api.context-path`, use your
    paths.

=== "Show the user"

    ```java
    @Bean
    public FF4j ff4j() {
        FF4j ff4j = new FF4j("ff4j.xml");
        ff4j.setAuthorizationsManager(new SpringSecurityAuthorisationManager());
        ff4j.audit(true);              // each change is recorded with the user name
        return ff4j;
    }
    ```

=== "Read-only console"

    ```yaml title="application.yml"
    server:
      servlet:
        context-parameters:
          adminGroups: ROLE_ADMIN       # comma-separated, case-insensitive
    ```

    With `adminGroups` set and a manager plugged in, the console shows its switches and edit
    buttons only to users who hold one of these roles. Everyone else gets a read-only view.

=== "Servlet container"

    ```xml title="web.xml"
    <security-constraint>
      <web-resource-collection>
        <web-resource-name>ff4j console</web-resource-name>
        <url-pattern>/ff4j-web-console/*</url-pattern>
      </web-resource-collection>
      <auth-constraint>
        <role-name>ff4j-admin</role-name>
      </auth-constraint>
      <user-data-constraint>
        <transport-guarantee>CONFIDENTIAL</transport-guarantee>
      </user-data-constraint>
    </security-constraint>

    <login-config>
      <auth-method>BASIC</auth-method>
    </login-config>

    <security-role>
      <role-name>ff4j-admin</role-name>
    </security-role>

    <context-param>
      <param-name>adminGroups</param-name>
      <param-value>ff4j-admin</param-value>
    </context-param>
    ```

    Use the URL pattern your `FF4jDispatcherServlet` is mapped to.

## Key operations

- **Paths**: the console is at `ff4j.web-console.context-path` (default `/ff4j-web-console`, webmvc
  only). The REST API is at `ff4j.api.context-path` (default `/api/ff4j`). See
  [Spring Boot](../../about/advanced-concepts/spring-boot/index.md).
- **Turn the console off**: `ff4j.web-console.enabled: false`, when only the API is needed.
- **Who changed it**: with a manager and audit on, every console or API change is an event
  carrying `getCurrentUserName()`. See [Audit](../../about/advanced-concepts/audit/index.md).
- **Remote clients**: `FeatureStoreHttp(url, user, password)` sends HTTP Basic, which the
  `httpBasic()` line above accepts. See
  [Remote client](../../about/advanced-concepts/remote-client/index.md).

??? abstract "Under the hood: what FF4j does and doesn't check"

    - The starter registers `FF4jDispatcherServlet` with a `ServletRegistrationBean` on
      `<context-path>/*`. It adds no filter and no security of its own.
    - Spring Security's filter chain runs in front of every servlet, so `requestMatchers` covers
      both the console servlet and the REST controllers.
    - The servlet reads `adminGroups` from the **servlet context** init parameters at start-up.
      For each page it sets `enableEdit` when `adminGroups` is empty, or when the user's
      `getCurrentUserPermissions()` contains one of the groups.
    - `adminGroups` **only hides controls**. The servlet still carries out any request it
      receives, so the login above is still needed.

??? warning "Common errors"

    - **403 on every console action**: Spring Security's CSRF protection rejects the console's
      forms. Leave the console path out of CSRF, as in the example.
    - **The console is still open**: the matcher doesn't match your path. Check
      `ff4j.web-console.context-path`, and that the pattern ends in `/**`.
    - **A reader can still toggle features**: you protected only `POST`. Toggles are `GET`
      requests, so protect the whole console path.
    - **Edit controls are gone for everyone**: `adminGroups` doesn't match the role strings.
      Spring roles are usually `ROLE_ADMIN`, not `ADMIN`. With
      [Apache Shiro](../apache-shiro/index.md), the roles are `Not supported`, so leave
      `adminGroups` unset.
    - **Remote clients get 401**: the chain has no `httpBasic()`, or the client uses an API key.
      The Spring Boot API accepts only what your `SecurityFilterChain` accepts.
