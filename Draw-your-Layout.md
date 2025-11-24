Before you can use the automatic drive functionality of JCS you need to draw and configure your Layout.
The First step is to make a (schematic) drawing of your layout.
The Second Step is to configure the layout objects and link them to physical track objects like Sensors and Turnouts.

## Draw the Layout

Click in the Pencil Button to switch to edit mode. A raster of 40 x 40 pixel will appear. In the left part of the screen the Component palette will appear.

<img width="1629" height="1026" alt="mainscreen-edit-layout-start" src="https://github.com/user-attachments/assets/710edf01-1762-4939-b07c-81f1e9c27239" />

You can select a Track object in the palette and drag it to the right position on the Canvas. When you right click ona Component you have the option to rotate, delete and for some objects to configure Properties. 

<img width="540" height="196" alt="component-menu" src="https://github.com/user-attachments/assets/bfebc5d6-aaf5-4319-966d-d79fb647d234" />

Each object is called a "Tile" the whole layout is build by adding Tiles on the Canvas. When a Tile is selected it will be highlighted in Yellow. When you Left click on a tile it will be selected. When you hold down the Left mouse button end drag you can move the Tile. When you move the tile to an already occupied position the Tile is highlighted in Red.

The last Tile Component selection is remembered. When you Left click on an empty position in the Canvas the last used Component is added again.

## Configure Component properties

To link a Track component to a physical track object you first have to import the [Accessories](https://github.com/fransjacobs/model-railway/wiki/Import-Accessoires). 

Right click on a turnout and select properties

<img width="704" height="610" alt="component-menu-turnout" src="https://github.com/user-attachments/assets/ea7e9e38-363a-4e23-8d5d-ac9ad950c1ef" />

A Turnout Selection Dialog will appear. Select the right turnout form the selection menu.

<img width="640" height="614" alt="Turnout-properties" src="https://github.com/user-attachments/assets/d9d0afcc-91c4-4a9f-ab74-da4fb05f1d30" />

Click on the Save Button to use this configuration. Once a physical Turnout is select it will disappear from the List when you open the Turnout properties on a other Turnout as you can only assign one turnout to a Switch Tile. 

### Sensor properties

When you choose the [Command station](https://github.com/fransjacobs/model-railway/wiki/Configure-Java-Central-Station) it is assumed that you have updated the Feedback modules.

Right click on a on Sensor Component and choose Properties 

<img width="562" height="191" alt="sensor-component-properties" src="https://github.com/user-attachments/assets/bce21b58-a809-4a87-b2e7-b6084e7478ed" />

The Sensor Properties Dialog will appear

<img width="559" height="624" alt="sensor-properties" src="https://github.com/user-attachments/assets/6a0d574a-b405-426c-bbb8-f9e0ef5d4f68" />

Choose the right physical Sensor Id.

In case you do not exactly know the Sensor ID JCS has convenient feature screen to figure out the physical sensor ID. This is the Sensor Monitor Screen. You have to be connected with your Command Station to enable this screen.

<img width="713" height="320" alt="monitor-screen-button" src="https://github.com/user-attachments/assets/4496a4a8-2ade-47fb-bc58-7c4064d3acbb" />

On The Sensor monitor screen Sensor which are once activated are shown. In this way you can easily figure out te ID of the physical sensor by activating it by running a locomotive over it.

<img width="750" height="627" alt="sensor-monitor-with-active-sensor" src="https://github.com/user-attachments/assets/61ba00c3-744c-42ba-a898-e9e8d8784660" />

**NOTICE**: Configure All Sensors before configuring your Block Components!

The next step is to configure the [Block](https://github.com/fransjacobs/model-railway/wiki/Configure-Blocks) components.
