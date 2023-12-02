# Example flow
An example flow to calculate and set a battery Time-of-Use schedule

[battery_schedule_flow.json](https://github.com/enell/node-red-contrib-genetic-charging-scheduler/files/13533994/battery_schedule_flow.json)

## Requirements:
 - [node-red-contrib-genetic-charging-scheduler](https://github.com/enell/node-red-contrib-genetic-charging-scheduler)
 - [Huawei Solar](https://github.com/wlcrs/huawei_solarl)
 - [node-red-contrib-tibber-api](https://github.com/bisand/node-red-contrib-tibber-api)

## Before you execute the flow:
1. Set your Tibber home id in the "Set tibber payload" node
2. Set you Huawei Solar device id in the "Set ToU period" node

## Flow breakdown:
1. Fetch price information for current and next day
3. Modify payload to specify import and export price and add the current battery SoC
4. Run the schedule calculator based on a 5 kWh battery
5. Convert the result to a ToU pattern that Huawei batteries excepts
6. Call the set_tou_periods service from Huawei Solar

## FAQ:
### How do I get my Tibber home id?
Open [Tibber API Explorer](https://developer.tibber.com/explorer) and execute this query
`{viewer {homes {id}}}`

### How do I get my battery device id?
1. Go to Developer Tools-> Services
2. Find "Huawei Solar: Set TOU Periods"
3. Choose you battery in the drop-down
4. Switch to yaml and you will see the id