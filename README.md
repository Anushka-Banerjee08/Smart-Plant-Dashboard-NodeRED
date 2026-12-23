# Smart Plant Monitoring Dashboard

UNLOX IoT Week 5 minor project

Three Node-RED Inject nodes simulate soil moisture readings. The gauge shows the latest percentage, the chart records readings over time and the status tells the user when to water. No sensor or MQTT broker is required.

## Run locally

1. Start Node-RED with `node-red` and open [the editor](http://localhost:1880).
2. In Manage palette, install `@flowfuse/node-red-dashboard` if needed. The export uses version 1.41.0.
3. Choose Import, select [flows.json](flows.json) and click Import. Use a fresh Node-RED instance if another dashboard already uses the same path.
4. Click Deploy and open [Smart Plant Dashboard](http://localhost:1880/dashboard/smart-plant) on the same computer.
5. In the editor, click the buttons to the left of the three Inject nodes in order, a few seconds apart. Check the dashboard after each click.

## Test results

| Input | Gauge | Plant status |
| --- | --- | --- |
| 25% | Red | Water Needed |
| 45% | Yellow | Soil Moist |
| 75% | Green | Soil Moist |

The Switch routes values below 30% to Water Needed and values of 30% or higher to Soil Moist. At 60% the gauge turns green without changing the watering status.

The [project report](Smart_Plant_Dashboard.pdf) includes the complete flow and all three dashboard screenshots.
