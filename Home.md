Welcome to the TelemetryApiTest wiki! This is a tutorial module to use a telemetry in [Terasology](https://github.com/MovingBlocks/Terasology).

The main Terasology wiki can be found at https://github.com/MovingBlocks/Terasology/wiki as well as https://oniatus.github.io/

You can find more information about the telemetry server at https://github.com/GabrielXia/telemetry/wiki

Overview
--------

Telemetry is a system in Terasology to track metrics and send them to [telemetry server](https://github.com/GabrielXia/telemetry). This system could help developers gather useful informations and improve our and improve the game. Now the server can be visited on http://utility.terasology.org:5601

The metrics existed now include system metric and gameplay metric. You can find engine metrics under [org.terasology.telemetry.metrics](https://github.com/MovingBlocks/Terasology/tree/develop/engine/src/main/java/org/terasology/telemetry/metrics) package 

When developing telemetry, we pay great attention to information security:
- We try our best to avoid sending user's sensitive information such ip address, name, etc. 
- Users are well informed about the telemetry system
- Users can see all the metrics in the `metrics menu` and turn on/off the telemetry. Users can even choose which fields they want to send