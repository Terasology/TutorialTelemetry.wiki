Introduction
------------
In this page, we will talk about how to develop a metric in a module.

1.Set up module
---------------
To get started, [create a new module](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules#create-a-new-module) called `TelemetryApiTest` (or any other name of your choosing). 

2.Create a metric
-----------------
1. Create a `metric class` called `TelemetryApiTestMetric` extends abstract `Metric`
2. Annotate the metric as `@TelemtryCategory`. Three fields need to be indicated:
    - `id`: the metric id, e.g. `telemetryApiTestMetric`
    - `displayName`: the metric name displayed on `Metrics Menu`. We should consider that the name could translate to other language. Let's create `menu.lang` and `menu_en.lang` file under `TelemetryApiTest/assets/i18n`. And add metric display name to the files and set the `displayName = "${TelemetryApiTest:menu#telemetry-api-test}"`.
    - `isOneMapMetric`: wether the telemtry field in this field is one map. e.g. In `BlockPlacedMetric`, the metric field is a map associate block name to placed blocks' number. In that case, we should set `isOneMapMetric = true`. In this tutorial, we are going to metric more than one telemetry fields, so we set `isOneMapMetric = false` instead.

Some now annotation is like:

```java
    @TelemetryCategory(id = "telemetryApiTestMetric",
        displayName = "${TelemetryApiTest:menu#telemetry-api-test}",
        isOneMapMetric = false
    )
```
In `menu.lang`:

~~~
{
    "telemetry-api-test": "telemetry-api-test"
}
~~~

In `menu_en.lang`:

~~~
{
 "telemetry-api-test": "Telemetry API"
}
~~~


3. The metric needs a register schema to let the server recognize it. You should upload the schema file to the [repository](). You can find the tutorial of uploading files in: In this tutorial, the schema is: 

~~~ java 
    public static final String SCHEMA_TELEMETRY_API = "iglu:org.terasology/telemetryApiTest/jsonschema/1-0-0";
~~~

4. All the field that you want to track should be annotated with `@TelemetryField`. The type of field is recommended to be String, Float, Integer. In this tutorial, we have one field `testField`:

~~~ java
    @TelemetryField
    private String testField;
~~~

5. 