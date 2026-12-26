# Write your own manager

Connect FF4j to any security framework, such as JWT tokens, Keycloak or your own sessions.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Class**: extend `org.ff4j.security.AbstractAuthorizationManager` (in `ff4j-core`)
- **Write**: `getCurrentUserName()`, `getCurrentUserPermissions()`, `listAllPermissions()`
- **Optional**: override `isAllowed(Set)` to change how roles match
- **Use it when**: Spring Security and Shiro don't fit, or you need reactive, token or custom rules.

</div>

## What it is

FF4j asks the `AuthorizationsManager` about the current user and leaves everything else to you:
where the user comes from, how they signed in, and where their roles live. A manager is three small
methods. `AbstractAuthorizationManager` already provides `toJson()`, used by the REST API's
`security` resource, and the interface provides a default `isAllowed`.

!!! tip "Keep it fast and local"

    FF4j calls the manager on every `check` of a feature that has roles. Read the user from memory
    (a thread-local, the request), never from a database or a remote call.

## Usage

=== "1. Hold the user"

    Most frameworks already keep the current user on the thread. If yours doesn't, a servlet
    filter can put it there for the length of the request:

    ```java title="CurrentUser.java"
    public final class CurrentUser {
        private static final ThreadLocal<CurrentUser> HOLDER = new ThreadLocal<>();

        public final String name;
        public final Set<String> roles;

        public CurrentUser(String name, Set<String> roles) {
            this.name = name;
            this.roles = roles;
        }

        public static void set(CurrentUser user) { HOLDER.set(user); }
        public static CurrentUser get()          { return HOLDER.get(); }
        public static void clear()               { HOLDER.remove(); }
    }
    ```

    ```java title="CurrentUserFilter.java"
    public class CurrentUserFilter implements Filter {
        @Override
        public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
                throws IOException, ServletException {
            try {
                CurrentUser.set(readFromToken((HttpServletRequest) req));   // your JWT or session
                chain.doFilter(req, res);
            } finally {
                CurrentUser.clear();                                         // threads are reused
            }
        }
    }
    ```

=== "2. Write the manager"

    ```java title="TokenAuthorizationsManager.java"
    public class TokenAuthorizationsManager extends AbstractAuthorizationManager {

        @Override
        public String getCurrentUserName() {
            CurrentUser user = CurrentUser.get();
            return user == null ? "anonymous" : user.name;
        }

        @Override
        public Set<String> getCurrentUserPermissions() {
            CurrentUser user = CurrentUser.get();
            return user == null ? new HashSet<>() : user.roles;   // never null
        }

        @Override
        public Set<String> listAllPermissions() {
            return Set.of("BETA", "ADMIN");                       // the roles you use in features
        }
    }
    ```

=== "3. Change the rule (optional)"

    The default rule is "the user holds one of the feature's roles". Override `isAllowed` for
    another rule, for example letting `ADMIN` see every feature:

    ```java
    @Override
    public boolean isAllowed(Set<String> featureRoles) {
        Set<String> mine = getCurrentUserPermissions();
        if (mine.contains("ADMIN")) {
            return true;
        }
        featureRoles.retainAll(mine);       // FF4j passes a copy: changing it is safe
        return !featureRoles.isEmpty();
    }
    ```

=== "4. Wire it"

    ```java
    FF4j ff4j = new FF4j("ff4j.xml");
    ff4j.setAuthorizationsManager(new TokenAuthorizationsManager());
    ```

    ```java title="Spring"
    @Bean
    public FF4j ff4j() {
        FF4j ff4j = new FF4j("ff4j.xml");
        ff4j.setAuthorizationsManager(new TokenAuthorizationsManager());
        return ff4j;
    }
    ```

=== "5. Test it"

    ```java
    class TokenAuthorizationsManagerTest {

        FF4j ff4j = new FF4j()
                .createFeature(new Feature("new-checkout", true, null, null, Set.of("BETA")));

        @BeforeEach
        void setUp() {
            ff4j.setAuthorizationsManager(new TokenAuthorizationsManager());
        }

        @AfterEach
        void tearDown() {
            CurrentUser.clear();
        }

        @Test
        void onlyBetaUsersSeeTheFeature() {
            CurrentUser.set(new CurrentUser("alice", Set.of("BETA")));
            assertTrue(ff4j.check("new-checkout"));

            CurrentUser.set(new CurrentUser("bob", Set.of("USER")));
            assertFalse(ff4j.check("new-checkout"));
        }

        @Test
        void noUserMeansNoAccess() {
            assertFalse(ff4j.check("new-checkout"));
        }
    }
    ```

## Key operations

- **`getCurrentUserName()`**: written on every audit event. Return a stable id, not a display name.
- **`getCurrentUserPermissions()`**: the roles of the current user. Return an **empty set** when no
  one is signed in, never `null`. The web console also reads it to decide whether to show its edit
  controls.
- **`listAllPermissions()`**: every role you use in features, returned by the REST API's `security`
  resource. Return an empty set if you can't list them.
- **`isAllowed(Set)`**: optional. FF4j passes a copy of the feature's roles, and calls it only when
  the feature is enabled and has roles.

??? abstract "Under the hood: the contract"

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
            toJson() String
            toString() String
        }
        AuthorizationsManager <|.. AbstractAuthorizationManager
        AbstractAuthorizationManager <|-- TokenAuthorizationsManager
    ```

    - The default `isAllowed` keeps only the feature roles the user holds
      (`permissions.retainAll(getCurrentUserPermissions())`) and returns `true` if any remain.
    - `toJson()` writes `{"type": "<class name>", "permissions": [...]}` from
      `listAllPermissions()`. `toString()` returns the same JSON.
    - `FF4j.isAllowed(feature)` short-cuts before your manager is called: no manager or no roles
      means `true`.
    - One manager instance serves every thread, so it must be thread-safe. Keep per-user state in
      the thread-local or the request, not in fields.

??? warning "Common errors"

    - **`NullPointerException` in `isAllowed`**: `getCurrentUserPermissions()` returned `null`.
      `retainAll(null)` throws. Return an empty set.
    - **One user sees another user's features**: the manager keeps the current user in a field.
      Use a thread-local or your framework's request context.
    - **A user from the last request leaks into the next**: the thread-local isn't cleared. Clear
      it in a `finally` block, since servers reuse threads.
    - **The user is missing in background work**: thread-locals don't follow `@Async`, executors or
      reactive pipelines. Pass the user along, or check the feature before handing off the work.
    - **Roles never match**: compare the exact strings. `ROLE_BETA` and `BETA` are different roles,
      and so are `beta` and `BETA`.
