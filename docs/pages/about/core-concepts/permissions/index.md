# Permissions

Permissions limit a feature to the users who hold one of its roles.
{ .cc-lead }

<div class="cc-glance" markdown>

- Give a feature **roles**, such as `BETA-TESTER` or `ADMIN`.
- Plug in an **`AuthorizationsManager`** to tell FF4j who the current user is.
- A user needs **at least one** of the feature's roles. A feature with no roles is public.

</div>

## What it is

Permissions answer "on, but for whom?". FF4j doesn't manage users itself: it asks an
`AuthorizationsManager` for the roles of the current user, usually taken from your security
framework, and compares them with the roles of the feature.

Roles are checked only when a manager is set, and only for features that are enabled. Without a
manager, the roles are kept but ignored. FF4j provides managers for
[Spring Security](../../../security/spring/index.md) and
[Apache Shiro](../../../security/apache-shiro/index.md). The [Security](../../../security/overview/index.md)
section covers them, and how to protect the console and the REST API.

## Usage

=== "Declare roles"

    ```xml title="ff4j.xml"
    <feature uid="new-checkout" enable="true">
      <security>
        <role name="BETA-TESTER" />
        <role name="ADMIN" />
      </security>
    </feature>
    ```

    ```yaml title="ff4j.yml"
    ff4j:
      features:
        - uid: new-checkout
          enable: true
          permissions: [BETA-TESTER, ADMIN]
    ```

=== "Plug a manager"

    ```java
    // Spring Security (module ff4j-security-spring)
    ff4j.setAuthorizationsManager(new SpringSecurityAuthorisationManager());

    // Apache Shiro (module ff4j-security-shiro)
    ff4j.setAuthorizationsManager(new ApacheShiroAuthorizationManager());
    ```

=== "Write your own"

    ```java title="HeaderAuthorizationsManager.java"
    public class HeaderAuthorizationsManager extends AbstractAuthorizationManager {

        @Override
        public String getCurrentUserName() {
            return RequestContext.currentUser();
        }

        @Override
        public Set<String> getCurrentUserPermissions() {
            return RequestContext.currentRoles();      // roles of the current user
        }

        @Override
        public Set<String> listAllPermissions() {
            return Set.of("BETA-TESTER", "ADMIN");    // shown in the web console
        }
    }
    ```

    `RequestContext` stands for wherever your application keeps the current user. The full guide,
    with tests and pitfalls, is in [Write your own manager](../../../security/custom-manager/index.md).

## Key operations

??? abstract "Under the hood: the `AuthorizationsManager` interface"

    Source: [`org.ff4j.security.AuthorizationsManager`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/security/AuthorizationsManager.java)

    ```mermaid
    classDiagram
        class AuthorizationsManager {
            <<interface>>
            getCurrentUserName() String
            getCurrentUserPermissions() Set
            listAllPermissions() Set
            isAllowed(Set permissions) boolean
            toJson() String
        }
        class AbstractAuthorizationManager {
            <<abstract>>
        }
        AuthorizationsManager <|.. AbstractAuthorizationManager
        AbstractAuthorizationManager <|-- SpringSecurityAuthorisationManager
        AbstractAuthorizationManager <|-- ApacheShiroAuthorizationManager
    ```

    `isAllowed` has a default implementation: it returns `true` when the current user holds at
    least one of the given roles. `AbstractAuthorizationManager` provides `toJson()`, so a custom
    manager only implements the three methods shown in **Write your own**.
