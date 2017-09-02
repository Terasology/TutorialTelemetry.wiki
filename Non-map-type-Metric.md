Introduction
------------
In this page, we will talk about how to develop a metric in a module. **This metric contains several telemetry fields. However, the field is not a map type. (`isOneMapMetric = false`, we will talk about it after)**

1.Set up module
---------------
To get started, [create a new module](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules#create-a-new-module) called `TutorialTelemetry` (or any other name of your choosing). 

2.Create a metric
-----------------
1. Create a `metric class` called `NonMapMetric` extends abstract `Metric`
2. Annotate the metric as `@TelemtryCategory`. Three fields need to be indicated:
    - `id`: the metric id, e.g. `nonMapMetric`
    - `displayName`: the metric name displayed on `Metrics Menu`. We should consider that the name could be translated to other languages. Let's create `menu.lang` and `menu_en.lang` file under `TelemetryApiTest/assets/i18n`. And add metric display name to the files and then set the `displayName = "displayName = "${TutorialTelemetry:menu#non-map-metric}"`
    - `isOneMapMetric`: wether the telemtry field in this field is one map. e.g. In `BlockPlacedMetric`, the metric field is a map associating block name to placed blocks' number. In that case, we should set `isOneMapMetric = true`. In this page, we are going to track more than one telemetry fields, so we set `isOneMapMetric = false` instead.

Some now annotation is like:

``` java
    @TelemetryCategory(id = "nonMapMetric",
        displayName = "${TutorialTelemetry:menu#non-map-metric}",
        isOneMapMetric = false
    )
```
In `menu.lang`:

~~~
{
    "non-map-metric": "non-map-metric"
}
~~~

In `menu_en.lang`:

~~~
{
    "map-metric": "Map metric",
    "non-map-metric": "Non map metric"
}
~~~


3. The metric needs a schema to let the server recognize it. You need to upload the schema file to the server. You can find the tutorial doc In [upload schema](Upload-schema). Let's set: 

~~~ java 
    public static final String SCHEMA_NON_MAP = "iglu:org.terasology/nonMap/jsonschema/1-0-0";
~~~

4. All the fields that you want to track should be annotated with `@TelemetryField`. The type of field is recommended to be String, Float, Integer. For example:
~~~ java
    @TelemetryField
    private String testField;

    @TelemetryField
    private String sayHello;
~~~

5. The `constructor` is recommended to have no parameter or only one parameter `Context`. Then this Metric instance will be initialized automatically in `Metrics.class`. Otherwise you need to initialize it and add the instance to `Metrics.class`. Here we will assign to the telemetry field in `constructor`. 
~~~ java
      public NonMapMetric(Context context) {
        this.context = context;
        testField = "This is a non map metric";
        sayHello = "Say hello";
    }
~~~

6. We will now implement the abstract `getUnstructuredMetric` method. 
     - The method `createTelemetryFieldToValue()` allows us to assign telemetry field as well as its value to `Map telemetryFieldToValue`. 
     - The `filterMetricMap(TelemetryConfiguration)` method returns a map covered the fields that the user doesn't want to send with String "Disabled Field".
     - The method `getUnstructuredMetric(String, Map)` will generate a object that snowplow tracker will send to the server.

~~~ java
    public Optional<Unstructured> getUnstructuredMetric() {
        createTelemetryFieldToValue();
        TelemetryConfiguration telemetryConfiguration = context.get(TelemetryConfiguration.class);
        Map<String, Object> filteredMap = filterMetricMap(telemetryConfiguration);
        return getUnstructuredMetric(SCHEMA_NON_MAP, filteredMap);
    }
~~~
 
Voilà! You have created a new metric. The new metric will be instantiated automatically. Go to `Metric Menu` and you will find the new metric. 

![](https://github.com/GabrielXia/TelemetryApiTest/blob/master/img/testAPI.png)

[Next: Upload schema](Upload-schema)
