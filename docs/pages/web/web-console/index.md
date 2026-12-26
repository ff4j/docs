# Web Console

A web page to see and change your features and properties, live, on top of any store.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Module**: `org.ff4j:ff4j-web`, included in the Spring Boot **webmvc** starter
- **Servlet**: `FF4jDispatcherServlet`, by default at `/ff4j-web-console`
- **Pages**: Home, Features, Properties, Monitoring, Audit, Time series, Settings, About
- **Use it when**: people need to toggle features without a deploy, or to look at usage.

</div>

## What it is

The console is a single servlet that renders HTML pages with Thymeleaf. It works on the `FF4j`
bean you give it, so it reads and writes whatever [store](../../stores/overview/index.md) that
bean uses. A toggle in the console changes the store, and every application that shares the store
sees the change.

- **Home**: the stores, cache and audit in use, plus import, export, create schema and clear cache.
- **Features**: turn features on and off, create, edit, copy, rename and delete them, set roles,
  groups and strategies, and toggle a whole group.
- **Properties**: create, edit, copy, rename and delete properties, including their fixed values.
- **Monitoring**, **Audit** and **Time series**: usage charts and the event list, when
  [audit](../../about/advanced-concepts/audit/index.md) is on.
- **Settings**: turn audit on or off.

!!! warning "Add a login first"

    The console has no login of its own: anyone who reaches it can change every feature. Protect
    it before you deploy, as shown in
    [Web console & Spring Boot](../../security/web-console/index.md).

## Usage

=== "Spring Boot"

    ```xml title="pom.xml"
    <dependency>
      <groupId>org.ff4j</groupId>
      <artifactId>ff4j-spring-boot-starter-webmvc</artifactId>
      <version>${ff4j.version}</version>
    </dependency>
    ```

    ```yaml title="application.yml"
    ff4j:
      web-console:
        enabled: true                    # on when the key is missing
        context-path: /ff4j-web-console
    ```

    The starter registers the servlet on your `FF4j` bean. Open
    `http://localhost:8080/ff4j-web-console/`. The **webflux** starter has no console. More
    in [Spring Boot](../../about/advanced-concepts/spring-boot/index.md).

=== "Spring, no Boot"

    ```java
    @Bean
    public ServletRegistrationBean<FF4jDispatcherServlet> ff4jConsole(FF4j ff4j) {
        FF4jDispatcherServlet servlet = new FF4jDispatcherServlet();
        servlet.setFf4j(ff4j);
        ServletRegistrationBean<FF4jDispatcherServlet> bean =
                new ServletRegistrationBean<>(servlet, "/ff4j-web-console/*");
        bean.setLoadOnStartup(1);
        return bean;
    }
    ```

    With plain Spring MVC and no `ServletRegistrationBean`, register the same servlet from a
    `WebApplicationInitializer`.

=== "web.xml"

    ```java title="MyFF4jProvider.java"
    public class MyFF4jProvider implements FF4jProvider {

        private static final MyFF4jProvider INSTANCE = new MyFF4jProvider();

        private final FF4j ff4j = new FF4j("ff4j.xml");

        public static MyFF4jProvider getInstance() {      // the servlet calls this
            return INSTANCE;
        }

        @Override
        public FF4j getFF4j() {
            return ff4j;
        }
    }
    ```

    ```xml title="web.xml"
    <servlet>
      <servlet-name>ff4j-console</servlet-name>
      <servlet-class>org.ff4j.web.FF4jDispatcherServlet</servlet-class>
      <init-param>
        <param-name>ff4jProvider</param-name>
        <param-value>com.example.MyFF4jProvider</param-value>
      </init-param>
      <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
      <servlet-name>ff4j-console</servlet-name>
      <url-pattern>/ff4j-web-console/*</url-pattern>
    </servlet-mapping>
    ```

=== "Import and export"

    From **Home**, **Import Config** uploads an `.xml`, `.yml`, `.yaml` or `.properties` file.
    **Export Config** downloads the current features and properties. Exports are plain URLs too:

    ```bash
    curl -o ff4j.xml http://localhost:8080/ff4j-web-console/api/export/xml
    curl -o ff4j.yml http://localhost:8080/ff4j-web-console/api/export/yml
    ```

## Key operations

- **Toggle**: the switch on the Features page turns a feature on or off at once. **Toggle Group**
  does the same for every feature of a group.
- **Import** merges: features and properties in the file are created or updated, and nothing else
  is deleted. If the file turns on `audit` or `autocreate`, the console turns them on too.
- **Create schema** and **Clear cache** on Home call `createSchema()` on the stores and empty the
  [cache](../../about/advanced-concepts/caching/index.md), when there is one.
- **Read-only users**: with an `AuthorizationsManager` and the `adminGroups` setting, only admins
  see the edit controls. See [Web console & Spring Boot](../../security/web-console/index.md).
- **Language**: add `?lang=fr` (or `en`, `de`, `es`, `pt`, `pt_br`, `ja`, `cn`, `ar`) to the URL,
  or use the flag menu.
- **In your own JSPs**: the same module has a tag library. The tags look for the `FF4j` bean in
  an attribute named `FF4J`, which the `web.xml` setup above stores in the servlet context.

    ```jsp
    <%@ taglib prefix="ff4j" uri="http://www.ff4j.org/taglibs/ff4j" %>

    <ff4j:enable featureid="new-checkout">
      <a href="/checkout/v2">Try the new checkout</a>
    </ff4j:enable>
    <ff4j:disable featureid="new-checkout">
      <a href="/checkout">Checkout</a>
    </ff4j:disable>
    ```

??? abstract "Under the hood: how the console is served"

    - `FF4jDispatcherServlet` routes on the first part of the path: `/features`, `/properties`,
      `/settings` and so on, each handled by its own controller. `/static/...` serves CSS and
      JavaScript from the jar, and `/api/...` returns JSON for the charts and the exports.
    - The pages are Thymeleaf templates in `views/view-*.html` inside the jar, and the text comes
      from `ff4j-messages_<lang>.properties`.
    - Without an `FF4j` set on it, the servlet builds one at start-up from the `ff4jProvider`
      init parameter. It calls the class's static `getInstance()`, then `getFF4j()`.
    - Changes go straight to the stores through the `FF4j` bean. With audit on, the store is
      wrapped, so each change is recorded.

??? warning "Common errors"

    - **404 on the console**: the path is `/ff4j-web-console` (or your `context-path`), and the
      webflux starter has no console. A URL without the final `/` is redirected to one with it.
    - **`Console Servlet has not been initialized, please set 'load-at-startup' to 1`**: the
      servlet hasn't started yet. Set load-on-startup, or call `setFf4j(...)` before the first
      request.
    - **`No static method getInstance in ...`**: the `ff4jProvider` class needs a
      `public static getInstance()` that returns the provider.
    - **`Cannot find FF4J bean as attribute (FF4J) in any scope`** in a JSP: the tags didn't find
      the bean. With Spring Boot, set the attribute yourself:
      `servletContext.setAttribute("FF4J", ff4j)`.
    - **Import fails with "no multi-part configuration"**: the servlet container hasn't enabled
      file uploads for the console servlet. In a `web.xml`, add `<multipart-config/>` to the
      servlet. With Spring Boot's Tomcat, set `allowCasualMultipartParsing` with a
      `TomcatContextCustomizer`.
    - **The `.properties` export contains YAML**: the console writes the properties format with
      the YAML exporter. Export YAML or XML instead.
    - **Monitoring and Audit are empty**: audit is off. Turn it on in **Settings**, or with
      `ff4j.audit(true)`.
