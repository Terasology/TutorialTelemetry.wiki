Introduction
------------

In the previous two pages, we talked about develop a metric class. In this tutorial, we will try to send metric. 

Track the metric
----------------

The `fetchMetricAndSend` method in `TelemetryUtils` could be used in modules. We will create a `ComponentSystem` and track the metric in this system.

1. Create a new [ComponentSystem](https://github.com/MovingBlocks/Terasology/wiki/Entity-System-Architecture#systems)
~~~ java
@RegisterSystem
public class TelemetryApiTestSystem extends BaseComponentSystem {
}
~~~

2. Get the namespace of the tracking class
~~~ java
    private final String trackerNamespace = this.getClass().toString();
~~~

3. The emitter, metrics is in game `Context`, we need to inject `TelemetryConfiguration` and `Context` instance.
~~~ java
    @In
    private TelemetryConfiguration telemetryConfiguration;

    @In
    private Context context;

~~~

4. We'd like to send the `TelemetryApiTestMetric` and `ApiTestMapMetric` that we created in the previous tutorials when game beginning. Using `TelemetricUtils`, we need simply:
~~~ java
    @Override
    public void postBegin() {
        if (telemetryConfiguration.isTelemetryEnabled()) {
            TelemetryUtils.fetchMetricAndSend(context, TelemetryApiTestMetric.class, trackerNamespace);
            TelemetryUtils.fetchMetricAndSend(context, ApiTestMapMetric.class, trackerNamespace);
        }
    }
~~~

5. Et voila! When you game begins, you will find in the log
~~~
[pool-2-thread-2] INFO  o.t.telemetry.TelemetryEmitter - Success sent, successCount: 1
[pool-2-thread-2] INFO  o.t.telemetry.TelemetryEmitter - Success sent, successCount: 1
~~~ 
You can also find metrics in the server http://utility.terasology.org:5601

![](https://github.com/GabrielXia/TelemetryApiTest/blob/master/img/kibana1.png)
![](https://github.com/GabrielXia/TelemetryApiTest/blob/master/img/kibana2.png)