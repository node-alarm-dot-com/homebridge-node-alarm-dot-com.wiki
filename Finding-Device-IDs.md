You may need to find an accessory's ID for troubleshooting or to add the device to your ignored devices list. There are two ways to go about this:

## Homebridge UI X (Recommended)
1. Open Homebridge UI X in your web browser. Log in and go to the "Accessories" tab.
2. Mouse over an accessory and click on the gear that appears in the top right of an accessory's tile.
<img width="832" alt="accessory-list" src="https://github.com/node-alarm-dot-com/homebridge-node-alarm-dot-com/assets/6013163/6b4d8983-8cb8-4bfb-a221-52ac4c9b4e9e">

3. In the accessory detail window that appears, scroll until you see the Serial Number. This is the accessory's ID.
<img width="832" alt="accessory-info" src="https://github.com/node-alarm-dot-com/homebridge-node-alarm-dot-com/assets/6013163/b61bc333-cd03-4f66-8305-4c2a514db1bd">

## Homebridge Log
Upon startup, a list of the found accessory names and IDs will be output to the log. You can use this to find the necessary IDs. Note you may need to increase your logging level to see this output.