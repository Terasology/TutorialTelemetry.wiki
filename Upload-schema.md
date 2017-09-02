Introduction
------------
Iglu is the schema repository in snowplow: https://github.com/snowplow/iglu/wiki/Iglu-Central. A schema file corresponding a metric is necessary for the server to recognize this metric. 

Write a schema file
-------------------
In tutorials [Map type Metric](https://github.com/GabrielXia/TelemetryApiTest/wiki/Map-type-Metric) and [Non map type Metric](https://github.com/GabrielXia/TelemetryApiTest/wiki/Non-map-type-Metric), we implemented two metrics. We will try to write two schema for them. 

For the non map type metric such as `TelemetryApiMetric`, you could add field name to the properties. the file could be like:
~~~
{
  "$schema": "/schemas/org.terasology/telemetryApiTest/jsonschema/1-0-0#",
  "description": "A metric used to test the telemetry api",
  "self": {
    "vendor": "org.terasology",
    "name": "telemetryApiTest",
    "format": "jsonschema",
    "version": "1-0-0"
  },
  "type": "object",
  "properties": {
    "testField": {
      "type": "string"
    },
    "sayHello": {
      "type": "string"
    }
  },
  "minProperties": 0,
  "additionalProperties": true
}
~~~
For the map type metric such as `ApiTestMapMetric`, the file could be like:
~~~
{
  "$schema": "/schemas/org.terasology/apiTestMap/jsonschema/1-0-0#",
  "description": "A metric used to test the telemetry api",
  "self": {
    "vendor": "org.terasology",
    "name": "apiTestMap",
    "format": "jsonschema",
    "version": "1-0-0"
  },
  "type": "object",
  "properties": {
  },
  "minProperties": 0,
  "additionalProperties": true
}
~~~

To write a new schema, you could modify the schema to the schema string that you assign in your own `Metric.class`  

Upload a schema file
--------------------
You can upload the file to [telemetry repository](https://github.com/GabrielXia/telemetry/tree/master/docker/iglu/iglu-terasology/schemas/org.terasology) or to [GabrielXia's iglu repos](https://github.com/GabrielXia/iglu-central/tree/master/schemas/org.terasology). Developers will add the schema to the server **as soon as possible**.

If you are holding your own telemetry server, you can upload the schema file to path `docker/iglu/iglu-terasology/schemas/org.terasology`. **Note** iglu is strict on the path, please upload the file on the right path.

[Next: Send the metric](Track-Metric)