# Office hour

The feature is on only during the opening hours you set for each day of the week.
{ .cc-lead }

<div class="cc-glance" markdown>

- **Class**: `org.ff4j.strategy.time.OfficeHourStrategy`.
- **Parameters**: one per day (`monday` … `sunday`, e.g. `08:00-12:00,13:30-18:00`), plus optional `publicHolidays` and `specialOpenings`.
- **Context**: optional `overridedDate` (a `Calendar`) to test another date.
- **Use it when**: something must only work while a team is there, such as live chat or phone support.

</div>

## What it is

For each day you list the opening intervals, `HH:mm-HH:mm`, separated by commas. A day you leave
out or leave empty is closed. On a public holiday the feature is off all day. A special opening
replaces the normal hours for one date, and wins over a public holiday.

Times are read with the clock and time zone of the server running the check.

## Usage

=== "XML"

    ```xml title="ff4j.xml"
    <feature uid="live-chat" enable="true">
      <flipstrategy class="org.ff4j.strategy.time.OfficeHourStrategy">
        <param name="monday"    value="08:00-12:00,13:30-18:00" />
        <param name="tuesday"   value="08:00-12:00,13:30-18:00" />
        <param name="wednesday" value="08:00-12:00,13:30-18:00" />
        <param name="thursday"  value="08:00-12:00,13:30-18:00" />
        <param name="friday"    value="08:00-12:00,13:30-18:00" />
        <param name="saturday"  value="10:00-19:00" />
        <param name="publicHolidays"  value="2026-01-01,2026-05-01,2026-12-25" />
        <param name="specialOpenings" value="[09:00-12:00]@2026-12-24;[09:00-12:00]@2026-12-31" />
      </flipstrategy>
    </feature>
    ```

=== "YAML"

    ```yaml title="ff4j.yml"
    ff4j:
      features:
        - uid: live-chat
          enable: true
          flipstrategy:
            class: org.ff4j.strategy.time.OfficeHourStrategy
            param:
              - name: monday
                value: "08:00-12:00,13:30-18:00"
              - name: friday
                value: "08:00-12:00,13:30-18:00"
              - name: publicHolidays
                value: "2026-01-01,2026-12-25"
              - name: specialOpenings
                value: "[09:00-12:00]@2026-12-24"
    ```

=== "Java"

    There is no shortcut constructor: pass the parameters to `init`.

    ```java
    Map<String, String> hours = new HashMap<>();
    hours.put("monday", "08:00-12:00,13:30-18:00");
    hours.put("friday", "08:00-12:00,13:30-18:00");
    hours.put("publicHolidays", "2026-01-01,2026-12-25");

    OfficeHourStrategy strategy = new OfficeHourStrategy();
    strategy.init("live-chat", hours);

    Feature f = new Feature("live-chat", true);
    f.setFlippingStrategy(strategy);
    ff4j.createFeature(f);
    ```

=== "Pass context"

    Test the strategy at another date and time with `overridedDate`:

    ```java
    Calendar christmasEve = Calendar.getInstance();
    christmasEve.set(2026, Calendar.DECEMBER, 24, 10, 0);

    FlippingExecutionContext ctx = new FlippingExecutionContext();
    ctx.addValue("overridedDate", christmasEve);

    ff4j.check("live-chat", ctx);   // true: special opening 09:00-12:00
    ```

## Key operations

??? abstract "Under the hood: how it decides"

    Source: [`OfficeHourStrategy`](https://github.com/ff4j/ff4j/blob/main/ff4j-core/src/main/java/org/ff4j/strategy/time/OfficeHourStrategy.java)

    ```mermaid
    flowchart TD
        A("check: today's date") --> B{"Special opening<br/>today?"}
        B -- yes --> S{"Now inside its<br/>intervals?"}
        B -- no --> H{"Public holiday<br/>today?"}
        H -- yes --> OFF("OFF")
        H -- no --> W{"Now inside today's<br/>weekday intervals?"}
        S -- yes --> ON("ON")
        S -- no --> OFF
        W -- yes --> ON
        W -- no --> OFF
    ```

??? warning "Common errors"

    - **`IllegalArgumentException` "Invalid Syntax for <…> expected 'yyyy-MM-dd'"**: a date in
      `publicHolidays` or `specialOpenings` isn't written `yyyy-MM-dd`.
    - **`IllegalArgumentException` "Invalid syntax, expected HH:mm-HH:MM"**: an interval needs
      exactly one dash, such as `08:00-12:00`.
    - **`IllegalArgumentException` "Invalid Syntax"** on `specialOpenings`: each entry is
      `[intervals]@date`, and entries are separated by `;`.
    - **Off at the boundaries**: the start and end minutes are excluded. `08:00-12:00` is on from
      just after 08:00 until just before 12:00.
