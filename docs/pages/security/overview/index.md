# Security

Security in FF4j covers two things: who a feature is on for, and who can change your features.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Feature permissions**: give a feature roles, then plug in an **`AuthorizationsManager`** so FF4j
  knows the current user. The feature is on only for users who hold one of its roles.
- **Protect endpoints**: the REST API and the web console can turn features on and off. Lock them
  down so only the right people can.
- FF4j has **no login of its own**: it reuses the user your security framework already knows.

</div>

## What it is

When you call `check("new-checkout")`, FF4j runs the steps below. Roles are checked only when a
manager is set and the feature has roles. A feature with no roles is open to everyone.

```mermaid
flowchart LR
    A["check(uid)"] --> B{"Enabled?"}
    B -- no --> OFF["false"]
    B -- yes --> C{"Manager set and<br/>feature has roles?"}
    C -- no --> D{"Strategy?"}
    C -- yes --> E{"User holds<br/>one of the roles?"}
    E -- no --> OFF
    E -- yes --> D
    D -- none --> ON["true"]
    D -- yes --> F["strategy.evaluate(...)"]
```

The manager has two other jobs. Its `getCurrentUserName()` is the user name written on every
[audit](../../about/advanced-concepts/audit/index.md) event. Its `getCurrentUserPermissions()` lets
the web console hide its edit controls from users who aren't admins (see
[Web console & Spring Boot](../web-console/index.md)).

!!! note "Two separate locks"

    Feature permissions decide what a user **sees** in your application. They don't stop anyone
    from opening the console or calling the REST API and turning the feature on for everyone.
    Protect those endpoints as well.

## Which one do I need?

Pick the manager that matches your security framework, then protect each endpoint you expose.

:material-account-key-outline: Feature permissions
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../spring/">
  <span class="cc-comp__icon">:material-leaf:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Spring Security <span class="cc-tag">roles</span> <span class="cc-tag">user name</span></span>
    <span class="cc-comp__desc">Uses the authorities of the current Spring <code>Authentication</code>.</span>
  </span>
</a>

<a class="cc-comp" href="../apache-shiro/">
  <span class="cc-comp__icon">:material-shield-key-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Apache Shiro <span class="cc-tag">permissions</span> <span class="cc-tag">user name</span></span>
    <span class="cc-comp__desc">Checks feature roles as Shiro permissions of the current <code>Subject</code>.</span>
  </span>
</a>

</div>

:material-lock-outline: Protect endpoints
{ .cc-group }

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp" href="../rest-api/">
  <span class="cc-comp__icon">:material-api:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">REST API (JAX-RS) <span class="cc-tag">roles declared</span></span>
    <span class="cc-comp__desc">Every resource needs <code>READ</code> or <code>WRITE</code>. You add a filter for API keys and HTTP Basic.</span>
  </span>
</a>

<a class="cc-comp" href="../web-console/">
  <span class="cc-comp__icon">:material-monitor-dashboard:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Web console & Spring Boot <span class="cc-tag">your framework</span></span>
    <span class="cc-comp__desc">No login of their own: protect the paths with Spring Security or the servlet container.</span>
  </span>
</a>

</div>

<div class="cc-components cc-components--group" markdown>

<a class="cc-comp cc-comp--core cc-comp--wide" href="../custom-manager/">
  <span class="cc-comp__icon">:material-puzzle-outline:</span>
  <span class="cc-comp__body">
    <span class="cc-comp__title">Another framework? Write your own manager</span>
    <span class="cc-comp__desc">Extend <code>AbstractAuthorizationManager</code> and write 3 methods.</span>
  </span>
</a>

</div>

`roles`: the user's roles are matched with the feature's roles. `permissions`: the feature's roles
are checked as permissions. `user name`: the user is recorded in audit. `roles declared`: FF4j says
which role each endpoint needs, and you check the credentials. `your framework`: you add the whole
login.
{ .cc-note }

## Usage

=== "Give a feature roles"

    ```xml title="ff4j.xml"
    <feature uid="new-checkout" enable="true">
      <security>
        <role name="ROLE_BETA" />
      </security>
    </feature>
    ```

    More in [Permissions](../../about/core-concepts/permissions/index.md).

=== "Plug a manager"

    ```java
    FF4j ff4j = new FF4j("ff4j.xml");
    ff4j.setAuthorizationsManager(new SpringSecurityAuthorisationManager());

    ff4j.check("new-checkout");   // true only for users with ROLE_BETA
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j() {
        FF4j ff4j = new FF4j("ff4j.xml");
        ff4j.setAuthorizationsManager(new SpringSecurityAuthorisationManager());
        return ff4j;
    }
    ```

## Key operations

- **Set a manager**: `ff4j.setAuthorizationsManager(...)`. With no manager, roles are kept in the
  store but ignored.
- **Read it back**: `ff4j.getAuthorizationsManager()`, or the `security` resource of the REST API,
  which returns the manager's class and `listAllPermissions()`.
- **Bypass the check**: `ff4j.getFeature(uid).isEnable()` reads the flag without asking the manager.

??? abstract "Under the hood: what `check` does"

    `FF4j.check(uid, context)` reads the feature, then:

    1. If the feature is disabled, the answer is `false`.
    2. If a manager is set, it calls `isAllowed(feature)`. That returns `true` when the feature has
       no roles. Otherwise it passes a **copy** of the roles to `manager.isAllowed(...)`.
    3. If the feature has a strategy, the strategy decides.
    4. With audit on, the result is published. `EventBuilder` asks the manager for
       `getCurrentUserName()` and writes it on the event.

    The manager is called on every `check`, so it should be fast: read the user from a thread-local
    or the request, never from a remote call.

??? warning "Common errors"

    - **Roles have no effect**: no manager is set. Call `setAuthorizationsManager(...)`.
    - **The feature is off for everyone**: the role names don't match. Spring authorities usually
      start with `ROLE_`; feature roles must match the authority string exactly.
    - **The feature is on in the console but off for a user**: that's expected. Enabled means
      "on for users who hold one of the roles".
    - **Anyone can turn features on**: the console or the REST API is exposed without a login. See
      [REST API](../rest-api/index.md) and [Web console & Spring Boot](../web-console/index.md).
