# CLI

The FF4j CLI is an interactive shell for checking and toggling features across several environments from a terminal.
{ .cc-lead }

<div class="cc-glance" markdown>

- **One file**, `ff4j-cli-config.xml`, lists your environments (dev, int, prod…) as `FF4j` beans.
- **`connect`** to an environment, then **list**, **enable**, **disable**, **group**, **grant** and **update**.
- Optional **user and password** check before connecting.
- Runs from the `ff4j-cli` module with `org.ff4j.cli.MainCli`.

</div>

## What it is

The CLI loads a Spring XML context in which each `FF4j` bean is an environment. Each bean points
at that environment's stores, for example a JDBC store on the production database. In the shell
you connect to one environment and run commands. Changes go straight to its stores.

## Usage

=== "Configure environments"

    Put `ff4j-cli-config.xml` on the classpath. The bean id is the environment name.

    ```xml title="ff4j-cli-config.xml"
    <beans xmlns="http://www.springframework.org/schema/beans"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xmlns:util="http://www.springframework.org/schema/util"
           xsi:schemaLocation="
             http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
             http://www.springframework.org/schema/util  http://www.springframework.org/schema/util/spring-util.xsd">

      <!-- Optional: users allowed to connect (user = password) -->
      <util:map id="AUTHORIZED_USERS">
        <entry key="admin" value="admin" />
      </util:map>

      <!-- DEV: features from a file, with audit -->
      <bean id="dev" class="org.ff4j.FF4j">
        <constructor-arg index="0" value="ff4j-features.xml" />
        <property name="enableAudit" value="true" />
      </bean>

      <!-- INT: features from a store -->
      <bean id="int" class="org.ff4j.FF4j">
        <property name="featureStore" ref="intStore" />
      </bean>
      <bean id="intStore" class="org.ff4j.store.InMemoryFeatureStore">
        <constructor-arg index="0" value="ff4j-features.xml" />
      </bean>
    </beans>
    ```

=== "Start"

    Run the main class with the config file and your store modules on the classpath:

    ```bash
    java -cp "ff4j-cli.jar:libs/*:config/" org.ff4j.cli.MainCli
    ```

    Then, at the prompt:

    ```text
    ls                                  # list environments
    connect dev -u admin -p admin       # -u / -p only if AUTHORIZED_USERS is set
    ```

=== "Everyday commands"

    Once connected:

    ```text
    ls                                  # features and properties
    features                            # features only
    properties                          # properties only
    conf                                # environment summary

    enable -f new-checkout              # toggle a feature
    disable -f new-checkout
    enableGroup -g checkout             # toggle a group
    disableGroup -g checkout
    addToGroup -f new-checkout -g checkout
    removeFromGroup -f new-checkout -g checkout

    grant -r BETA-TESTER -f new-checkout
    revoke -r BETA-TESTER -f new-checkout

    enableAudit                         # turn audit on / off
    disableAudit
    update -p app.theme -v dark         # change a property value

    help                                # all commands
    quit                                # leave this environment
    exit                                # close the CLI
    ```

## Key operations

??? abstract "Under the hood: how the CLI works"

    Source: [`ff4j-cli`](https://github.com/ff4j/ff4j/tree/main/ff4j-cli)

    ```mermaid
    flowchart LR
        A("MainCli<br/>reads each line") --> B("FF4jCliProcessor<br/>parses the command")
        B --> C("FF4j bean of the<br/>connected environment")
        C --> D("Stores of that<br/>environment")
    ```

    At startup, `FF4jCliProcessor` loads `ff4j-cli-config.xml`, keeps every `FF4j` bean as an
    environment, and reads the optional `AUTHORIZED_USERS` map.

??? warning "Common errors"

    - **"Invalid command, expecting connect &lt;envName&gt; [-u user] [-p password]"**: give
      exactly one environment name, as listed by `ls`.
    - **"Invalid credentials, check users"**: the user or password isn't in `AUTHORIZED_USERS`.
    - **"Invalid command, not recognized"**: the command needs a connection first (only `ls`,
      `connect`, `help` and `exit` work before `connect`), or it's misspelled. Type `help`.
    - **The CLI doesn't start**: `ff4j-cli-config.xml` isn't on the classpath, or a store module
      used in it is missing.
