# Apache Shiro

Turn features on per user with the permissions of the current Shiro `Subject`.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-security-shiro` (Shiro 2)
- **Classes**: `ApacheShiroAuthorizationManager`
- **Protects**: feature permissions; also gives audit the user name
- **Use it when**: your application signs users in with Apache Shiro.

</div>

## What it is

The manager asks Shiro directly: for a feature with roles `a` and `b`, it calls
`SecurityUtils.getSubject().isPermitted("a", "b")`. The feature is on when the subject is permitted
**any** of them.

That means FF4j checks the feature's roles as **Shiro permissions**, not Shiro roles. In Shiro,
roles grant permissions, so give a role the permission and use the permission in the feature.
Wildcard permissions work: a subject with `feature:*` is permitted `feature:new-checkout`.

!!! tip "Name roles after features"

    A simple scheme is one permission per feature, such as `feature:new-checkout`. Then grant
    `feature:*` to admins and single features to testers.

## Usage

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-security-shiro</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    The module brings `shiro-core` 2.x.

=== "shiro.ini"

    ```ini title="shiro.ini"
    [users]
    alice = secret, beta
    bob   = secret, admin

    [roles]
    beta  = feature:new-checkout
    admin = feature:*
    ```

=== "Features"

    ```xml title="ff4j.xml"
    <feature uid="new-checkout" enable="true">
      <security>
        <role name="feature:new-checkout" />
      </security>
    </feature>
    ```

=== "Java"

    ```java
    // In a web app, Shiro's filter sets the subject for each request.
    // Standalone, set up Shiro once:
    SecurityUtils.setSecurityManager(
            new DefaultSecurityManager(new IniRealm("classpath:shiro.ini")));

    FF4j ff4j = new FF4j("ff4j.xml");
    ff4j.setAuthorizationsManager(new ApacheShiroAuthorizationManager());

    SecurityUtils.getSubject().login(new UsernamePasswordToken("alice", "secret"));
    ff4j.check("new-checkout");   // true: alice's role beta grants feature:new-checkout
    ```

=== "Spring"

    ```java
    @Bean
    public FF4j ff4j() {
        FF4j ff4j = new FF4j("ff4j.xml");
        ff4j.setAuthorizationsManager(new ApacheShiroAuthorizationManager());
        return ff4j;
    }
    ```

## Key operations

- **Check**: `isPermitted` on the current subject, with every role of the feature. One `true` is
  enough.
- **User name**: when the subject's principals include a `Map`, FF4j reads its `username` key.
  Otherwise it uses `getPrincipal().toString()`. With no principal, the name is `N/A`.
- **Roles and permission lists**: `getCurrentUserPermissions()` and `listAllPermissions()` both
  return the single value `Not supported`. Shiro can't list a subject's permissions.

??? abstract "Under the hood: `ApacheShiroAuthorizationManager`"

    The class extends `AbstractAuthorizationManager` and **overrides `isAllowed`**. Instead of
    comparing two sets of roles, it hands the feature's roles to Shiro:

    ```java
    boolean[] checks = SecurityUtils.getSubject()
            .isPermitted(permissions.toArray(new String[0]));
    for (boolean ok : checks) {
        if (ok) return true;
    }
    return false;
    ```

    Shiro resolves each string with its `PermissionResolver`: by default a `WildcardPermission`,
    so `:` separates parts and `*` matches any part. `SecurityUtils.getSubject()` reads the subject
    bound to the current thread.

??? warning "Common errors"

    - **The feature is off for everyone**: the feature lists a Shiro **role** name, such as
      `beta`. Use a permission the role grants, such as `feature:new-checkout`.
    - **`UnavailableSecurityManagerException`**: Shiro isn't set up on this thread. In a web app,
      check that Shiro's filter covers the URL. Standalone, call `SecurityUtils.setSecurityManager`.
    - **The console hides its edit controls**: the console compares the user's roles with its
      `adminGroups` setting, and this manager returns only `Not supported`. Leave `adminGroups`
      unset, or use a [custom manager](../custom-manager/index.md) that returns real roles.
    - **The user name is `N/A` in audit**: no one is signed in on the thread that called `check`.
