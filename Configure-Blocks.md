In JCS a Block is a piece of track that can contain exactly one train. A Block must have 2 sensors, one to detect a train is entering the Block and one to detect a train is occupying the Block. A Block has 2 sides, which are marked in the layout drawing with a thicker line. The side with the thicker line is also called the positive or plus (+) side of the Block.

<img width="221" height="44" alt="block-with-2-sensors" src="https://github.com/user-attachments/assets/1f77110a-1502-4a43-9392-5e2145a3cfb9" />

### Block properties

The Block tile has an automatically generated id (bk-19)
A Block has a name (blok 19)
A Block has 2 sensors, one on the plus (+) side and on on the minus (-) side.
The sensors can be automatically linked by clicking on the Link Button 

<img width="450" height="275" alt="block-properties-edit" src="https://github.com/user-attachments/assets/ff8e2e5f-4982-4799-bc75-503d4daa218e" />

**NOTICE**: the link will only succeed when both sensor properties are set, i.e. both Sensor Tiles are linked to a physical Sensor.

#### Block Control Properties

When you are done editing the Layout switch to the default view (Home button in the main toolbar). De grid will disappear. When you now right click on a Block you can edit the Block Control Properties.

#### Assignments

<img width="410" height="331" alt="block-control-assignments" src="https://github.com/user-attachments/assets/bbbd010c-7a71-4e8b-a24a-c3f3665316fc" />

In the Assignment tab you can assign a Locomotive to the Block.
You can also assign a Locomotive to a Block by left clicking on a Locomotive in the Locomotive palette on the left side of the screen and wile having the Left mouse button pressed drag the Locomotive on the Block.

After a locomotive has be assigned to a Block the Icon of the Locomotive is show and the background of the Block will be Red to show the Block is Occupied.

<img width="198" height="45" alt="block-occupied" src="https://github.com/user-attachments/assets/894011ca-8392-4ea4-bdb8-2e2c4c4f4b43" />

#### Wait Times

In the Wait time tab you can set whether a locomotive must wait or should drive through (if possible).
When the selection box always stop is selected a locomotive will always stop.
When a Locomotive is stopped the minimal and maximal wait time range can be configured.
When the Random Wait selection box is selected a Random wait time is used between the min. and max. Wait time. When the Max. wait time is not set (0) the min. wait time is used. Wait times are in Seconds.

<img width="410" height="331" alt="block-control-wait-times" src="https://github.com/user-attachments/assets/d97b968c-d67f-427a-b636-b2615316fe8c" />

#### Permissions

Permissions ia a feature to allow or not allow trains in a block to influence the flow of trains during automatic driving.

<img width="410" height="331" alt="block-control-permissions" src="https://github.com/user-attachments/assets/de80f240-3408-4a2b-a472-3cc8771e2540" />

Currently there are 3 Permission types:

* Allow Non Commuters: when the selection box is ticked a non Commuter locomotive is allowed to enter the Block else not allowed.
* Allow Commuters: when the selection box is ticked a Commuter locomotive is allowed to enter the Block else not allowed.
* Allow Direction Change: when the selection box is ticked a Commuter locomotive is allowed to change direction else not.

## Routing the Layout

When all Track components are configured the Layout can be routed. The router will calculate the route from one Block to an other.
To Route the Layout you need to be in Layout Edit mode.

When in Edit mode Click on the Route Button.

<img width="713" height="234" alt="routing-button" src="https://github.com/user-attachments/assets/7b7fc89a-22ec-48c7-a149-8a0a6c697ab4" />

The Routing Dialog will appear:

<img width="1226" height="943" alt="empty-routes-dialog" src="https://github.com/user-attachments/assets/d3b381a8-7b54-4edb-a36f-b04eec07afd4" />

Click again on the Route Button:

<img width="193" height="240" alt="filled-route-dialog" src="https://github.com/user-attachments/assets/5e983a86-2c31-43cb-adfe-3e66c365b14a" />

When you select a route in the Routes Dialog the selected Route will be highlighted in the Layout.

<img width="845" height="718" alt="displayed-routes" src="https://github.com/user-attachments/assets/9c25945b-6f9d-46ca-a1bd-e1453c260848" />

The "from" block has a green background the "to" Block has a purple background.

