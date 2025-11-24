# Blokken en Routering in JCS

In **JCS** is een **blok** een stuk spoor dat **exact één trein** kan
bevatten.\
Een blok moet twee **sensoren** hebben:\
- één om te detecteren dat een trein het blok binnenrijdt,\
- en één om te detecteren dat de trein het blok bezet.

Een blok heeft **twee zijden**, die in de lay-outtekening worden
aangeduid met een **dikkere lijn**.\
De zijde met de dikkere lijn wordt ook wel de **positieve** of
**pluszijde (+)** genoemd van het blok.

<img width=221 height=44 alt=block-with-2-sensors src=https://github.com/user-attachments/assets/1f77110a-1502-4a43-9392-5e2145a3cfb9 />

### Blokeigenschappen

Een bloktegel krijgt automatisch een ID toegewezen (bijvoorbeeld
`bk-19`).\
Een blok heeft een **naam** (bijvoorbeeld *blok 19*).\
Een blok heeft twee sensoren: één aan de **pluszijde (+)** en één aan de
**minzijde (-)**.\
De sensoren kunnen automatisch worden gekoppeld door op de knop **Link**
te klikken.

<img width=450 height=275 alt=block-properties-edit src=https://github.com/user-attachments/assets/ff8e2e5f-4982-4799-bc75-503d4daa218e />

**OPMERKING**: De koppeling slaagt alleen als **beide
sensoreigenschappen zijn ingesteld**,\
dus wanneer beide sensortegels aan een fysieke sensor zijn gekoppeld.

#### Blokbesturingseigenschappen

Wanneer je klaar bent met het bewerken van de lay-out, schakel dan terug
naar de standaardweergave\
(**Home-knop** in de hoofdwerkbalk).\
Het raster verdwijnt.\
Wanneer je nu met de **rechtermuisknop** op een blok klikt, kun je de
**blokbesturingseigenschappen** bewerken.

#### Toewijzingen

<img width=410 height=331 alt=block-control-assignments src=https://github.com/user-attachments/assets/bbbd010c-7a71-4e8b-a24a-c3f3665316fc />

In het tabblad **Assignment** kun je een **locomotief aan een blok
toewijzen**.\
Je kunt ook een locomotief aan een blok toewijzen door in het
**locomotievenpalet**\
(aan de linkerkant van het scherm) op een locomotief te klikken,\
de **linkermuisknop ingedrukt te houden** en de locomotief naar het blok
te slepen.

Nadat een locomotief aan een blok is toegewezen, wordt het **icoon van
de locomotief** weergegeven\
en krijgt de **achtergrond van het blok** een **rode kleur**, wat
aangeeft dat het blok bezet is.

<img width=198 height=45 alt=block-occupied src=https://github.com/user-attachments/assets/894011ca-8392-4ea4-bdb8-2e2c4c4f4b43 />

#### Wachttijden

In het tabblad **Wait Time** kun je instellen of een locomotief moet
**wachten** of (indien mogelijk) **doorrijden**.\
- Wanneer het selectievakje **Always Stop** is aangevinkt, zal een
locomotief altijd stoppen.\
- Wanneer een locomotief stopt, kan het **minimale en maximale
wachttijdbereik** worden ingesteld.\
- Wanneer het selectievakje **Random Wait** is aangevinkt,\
wordt een **willekeurige wachttijd** gebruikt tussen de minimale en
maximale wachttijd.\
- Als de maximale wachttijd niet is ingesteld (`0`), wordt de minimale
wachttijd gebruikt.\
Wachttijden worden opgegeven in **seconden**.

<img width=410 height=331 alt=block-control-wait-times src=https://github.com/user-attachments/assets/d97b968c-d67f-427a-b636-b2615316fe8c />

#### Toegangsrechten

Toegangsrechten zijn een functie die bepaalt **welke treinen toegang
hebben tot een blok**,\
om zo de treinenstroom tijdens automatisch rijden te beïnvloeden.

<img width=410 height=331 alt=block-control-permissions src=https://github.com/user-attachments/assets/de80f240-3408-4a2b-a472-3cc8771e2540 />

Er zijn momenteel drie soorten **toegangsrechten**:

-   **Allow Non Commuters** -- wanneer aangevinkt, mag een
    *niet-pendeltrein* het blok inrijden; anders niet.\
-   **Allow Commuters** -- wanneer aangevinkt, mag een *pendeltrein* het
    blok inrijden; anders niet.\
-   **Allow Direction Change** -- wanneer aangevinkt, mag een
    *pendeltrein* van richting veranderen; anders niet.

## De baan routeren

Wanneer alle spoorcomponenten zijn geconfigureerd, kan de **baan worden
gerouteerd**.\
De router berekent dan de route van het ene blok naar het andere.\
Om de baan te routeren, moet je in de **lay-outbewerkingsmodus** zijn.

Klik in de bewerkingsmodus op de knop **Route**.

<img width=713 height=234 alt=routing-button src=https://github.com/user-attachments/assets/7b7fc89a-22ec-48c7-a149-8a0a6c697ab4 />

Het dialoogvenster **Routing** verschijnt:

<img width=1226 height=943 alt=empty-routes-dialog src=https://github.com/user-attachments/assets/d3b381a8-7b54-4edb-a36f-b04eec07afd4 />

Klik nogmaals op de knop **Route**:

<img width=193 height=240 alt=filled-route-dialog src=https://github.com/user-attachments/assets/5e983a86-2c31-43cb-adfe-3e66c365b14a />

Wanneer je een route selecteert in het dialoogvenster **Routes**,\
wordt de geselecteerde route gemarkeerd in de lay-out.

<img width=845 height=718 alt=displayed-routes src=https://github.com/user-attachments/assets/9c25945b-6f9d-46ca-a1bd-e1453c260848 />

Het **van-blok** krijgt een **groene achtergrond**,\
en het **naar-blok** krijgt een **paarse achtergrond**.