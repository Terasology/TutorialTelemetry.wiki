Introduction
------------
In the [previous page](https://github.com/GabrielXia/TelemetryApiTest/wiki/No-map-type-Metric), we have talked about a non map type metric. In this page, we will develop a map telemetry field metric in a module. **The metric contains one map type telemetry field (`isOneMapMetric = true`, we will talk about it after)**

1.Set up module
---------------
To get started, [create a new module](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules#create-a-new-module) called `TelemetryApiTest` (or any other name of your choosing). 

2.Create a metric
-----------------
1. Create a `metric class` called `ApiTestMapMetric` extends abstract `Metric`
2. Annotate the metric as `@TelemtryCategory`. Three fields need to be indicated:
    - `id`: the metric id, e.g. `apiTestMapMetric`
    - `displayName`: the metric name displayed on `Metrics Menu`. We should consider that the name could translate to other language. Let's create `menu.lang` and `menu_en.lang` file under `TelemetryApiTest/assets/i18n`. And add metric display name to the files and set the `displayName = "${TelemetryApiTest:menu#api-test-map}"`.
    - `isOneMapMetric`: wether the telemtry field in this field is one map. e.g. In `BlockPlacedMetric`, the metric field is a map associate block name to placed blocks' number. In that case, we should set `isOneMapMetric = true`. In this tutorial, 
the telemetry is also a map object, so let's set `isOneMapMetric = true`

Some now annotation is like:

```java
    @TelemetryCategory(id = "apiTestMapMetric",
        displayName = "${TelemetryApiTest:menu#api-test-map}",
        isOneMapMetric = true
)
```
In `menu.lang`:

~~~
{
    "telemetry-api-test": "telemetry-api-test",
    "api-test-map": "api-test-map"
}
~~~

In `menu_en.lang`:

~~~
{
    "telemetry-api-test": "Telemetry API",
    "api-test-map": "Telemetry API Map"
}
~~~


3. The metric needs a register schema to let the server recognize it. You should upload the schema file to the server. You can find the tutorial of uploading files in:[upload schema](https://github.com/GabrielXia/TelemetryApiTest/wiki/Upload-schema). In this tutorial, let's set:

~~~ java 
    public static final String SCHEMA_API_TEST_MAP = "iglu:org.terasology/apiTestMap/jsonschema/1-0-0";
~~~

4. In the "map type" metric, the real telemetry field is `telemetryFieldToValue` map. However, we can add a "no use" telemetry field just for documentation.

~~~ java
    @TelemetryField
    private Map<String, String> testMap;
~~~

5. The `constructor` is recommended to have no parameter or only one parameter `Context`. Then this Metric instance will be initialized automatically in `Metrics.class`. Otherwise you need to initialize it and add the instance to `Metrics.class`. I
n this metric, we don't actually need to write constructor.

6. We will need to `override` `createTelemetryFieldToValue()` method to assign key and value to `telemetryFieldToValue`.
~~~ java
    @Override
    public Map<String, ?> createTelemetryFieldToValue() {
        telemetryFieldToValue.put("the first say", "hello");
        telemetryFieldToValue.put("the second say", "hi");
        return telemetryFieldToValue;
    }
~~~
7. We will now implement the abstract `getUnstructuredMetric` method. 
     - The method `createTelemetryFieldToValue()` allows us to assign telemetry field as well as its value to `Map telemetryFieldToValue`. 
     - The method `getUnstructuredMetric(String, Map)` will generate a object that snowplow tracker will send to the server.

~~~ java
    @Override
    public Optional<Unstructured> getUnstructuredMetric() {
        createTelemetryFieldToValue();
        return getUnstructuredMetric(SCHEMA_API_TEST_MAP, telemetryFieldToValue);
    }
~~~
 
Voilà! You have created a new metric. The new metric will be instantiated automatically. Go to `Metric Menu` and you will find the new metric.


![](https://github.com/GabrielXia/TelemetryApiTest/blob/master/img/map.png)

[Next: Track a metric](Track-Metric)