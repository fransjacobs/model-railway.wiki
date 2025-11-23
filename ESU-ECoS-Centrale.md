# ESU ECoS configureren

Kies **ESU ECoS**.\
JCS kan de **ESU ECoS** automatisch detecteren op het netwerk met behulp
van **mDNS**.

<img width=1400 height=690 alt=command-station-ECoS-pre src=https://github.com/user-attachments/assets/976f828b-475c-45cc-b8bc-4648f26c7d08 />
Klik op de knop **Discover** om het detectieproces te starten.\
Wanneer je JCS op **Windows** uitvoert, kun je de volgende
**beveiligingswaarschuwing** te zien krijgen:

![jcs-install-Windows-beveiligingsmelding](https://github.com/fransjacobs/model-railway/assets/41232225/b02c2c8f-59d9-4098-b171-0161f8ec856a)

Sta het gebruik van het netwerk toe.

Wanneer je JCS op **Linux** gebruikt, kan het nodig zijn om de
**firewall** aan te passen om de **mDNS-service** toe te staan.

`<img width=867 height=625 alt=linux-firewall-config src=https://github.com/user-attachments/assets/2ce71c07-4839-4a2a-b624-043785fb2208 />`{=html}

Wanneer de **ESU ECoS** is gedetecteerd, zou het **IP-adres** van de
centrale moeten verschijnen.

Klik op de knop **Check** om de verbinding te controleren.\
Als de verbinding succesvol is, verandert de achtergrond van het
IP-adres in **groen**.\
Klik vervolgens op de knop **Connect** om verbinding te maken met de
**ECoS**.\
Het scherm toont vervolgens de eigenschappen van de ECoS.

<img width=1400 height=690 alt=command-station-ECoS-discovered src=https://github.com/user-attachments/assets/cc27052d-ba33-4ce4-983e-14d530b73b8b />

JCS gaat ervan uit dat het aantal **terugmeldmodules (feedback
modules)** al is geconfigureerd op de ECoS.\
Klik op de knop **Update** om de terugmeldmodules tussen de **ECoS** en
**JCS** te synchroniseren.
