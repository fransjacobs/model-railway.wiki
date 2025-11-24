# De baan tekenen en configureren in JCS

Voordat je de automatische rijfunctie van **JCS** kunt gebruiken, moet
je eerst je **baanplan tekenen en configureren**.\
De eerste stap is het maken van een (schematische) tekening van je
baan.\
De tweede stap is het configureren van de baanobjecten en het koppelen
ervan aan fysieke spoorobjecten zoals **sensoren** en **wissels**.

## De baan tekenen

Klik op de **potloodknop** om over te schakelen naar de
**bewerkingsmodus**.\
Er verschijnt dan een raster van 40 x 40 pixels. Aan de linkerkant van
het scherm verschijnt het **componentenpalet**.

<img width=1629 height=1026 alt=mainscreen-edit-layout-start src=https://github.com/user-attachments/assets/710edf01-1762-4939-b07c-81f1e9c27239 />

Je kunt een spoorobject in het palet selecteren en het naar de juiste
positie op het **canvas** slepen.\
Wanneer je met de **rechtermuisknop** op een component klikt, krijg je
de mogelijkheid om het object te **roteren**, **verwijderen** of (voor
sommige objecten) de **eigenschappen te configureren**.

<img width=540 height=196 alt=component-menu src=https://github.com/user-attachments/assets/bfebc5d6-aaf5-4319-966d-d79fb647d234 />

Elk object wordt een **"Tile"** genoemd; het volledige baanplan wordt
opgebouwd door tegels toe te voegen op het canvas.\
Wanneer een tegel is geselecteerd, wordt deze geel gemarkeerd.\
Een **linkerklik** selecteert een tegel.\
Wanneer je de **linkermuisknop ingedrukt houdt** en sleept, kun je de
tegel verplaatsen.\
Als je een tegel verplaatst naar een reeds bezette positie, wordt de
tegel **rood gemarkeerd**.

De laatst gekozen component wordt onthouden.\
Wanneer je op een lege positie in het canvas klikt, wordt de laatst
gebruikte component opnieuw toegevoegd.

## Componenteigenschappen configureren

Om een **spoorcomponent** te koppelen aan een **fysiek spoorobject**,
moet je eerst de\
[Accessoires
importeren](https://github.com/fransjacobs/model-railway/wiki/Import-Accessoires).

Klik met de rechtermuisknop op een **wissel** en kies **Eigenschappen**.

<img width=704 height=610 alt=component-menu-turnout src=https://github.com/user-attachments/assets/ea7e9e38-363a-4e23-8d5d-ac9ad950c1ef />

Er verschijnt een dialoogvenster voor **wisselselectie**.\
Selecteer de juiste wissel uit het keuzemenu.

<img width=640 height=614 alt=Turnout-properties src=https://github.com/user-attachments/assets/d9d0afcc-91c4-4a9f-ab74-da4fb05f1d30 />

Klik op de knop **Opslaan** om deze configuratie te gebruiken.\
Zodra een fysieke wissel is gekoppeld, verdwijnt deze uit de lijst
wanneer je de eigenschappen opent van een andere wissel,\
omdat je slechts één wissel kunt toewijzen aan een **Switch Tile**.

### Eigenschappen van sensoren

Wanneer je een [Command
Station](https://github.com/fransjacobs/model-railway/wiki/Configure-Java-Central-Station)
gebruikt,\
wordt aangenomen dat de **terugmeldmodules (feedback modules)** zijn
bijgewerkt.

Klik met de rechtermuisknop op een **sensorcomponent** en kies
**Eigenschappen**.

<img width=562 height=191 alt=sensor-component-properties src=https://github.com/user-attachments/assets/bce21b58-a809-4a87-b2e7-b6084e7478ed />

Het venster **Sensor­eigenschappen** verschijnt.

<img width=559 height=624 alt=sensor-properties src=https://github.com/user-attachments/assets/6a0d574a-b405-426c-bbb8-f9e0ef5d4f68 />

Kies de juiste **fysieke sensor-ID**.

Als je de exacte sensor-ID niet weet, heeft JCS een handige functie om
dit te achterhalen:\
het **Sensor Monitor-scherm**.\
Hiervoor moet je verbonden zijn met je **Command Station**.

<img width=713 height=320 alt=monitor-screen-button src=https://github.com/user-attachments/assets/4496a4a8-2ade-47fb-bc58-7c4064d3acbb />

Op het **Sensor Monitor-scherm** worden sensoren weergegeven die zijn
geactiveerd.\
Zo kun je eenvoudig het ID van een fysieke sensor achterhalen door een
locomotief eroverheen te laten rijden.

<img width=750 height=627 alt=sensor-monitor-with-active-sensor src=https://github.com/user-attachments/assets/61ba00c3-744c-42ba-a898-e9e8d8784660 />

**OPMERKING**: Configureer **alle sensoren** voordat je begint met het
configureren van je **blokcomponenten**!

De volgende stap is het instellen van de [blokken](https://github.com/fransjacobs/model-railway/wiki/Configureer-de-blokken).