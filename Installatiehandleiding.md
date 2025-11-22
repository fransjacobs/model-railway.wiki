### Installatiehandleiding voor JCS (Java Control Software)

**Vereisten**: - **Java Development Kit (JDK)**: JCS vereist JDK 21. Je
kunt een open-source distributie gebruiken zoals Temurin of BellSoft
Liberica.\
- [Temurin JDK 21](https://adoptium.net/temurin/releases/?version=21)\
- [BellSoft Liberica JDK
21](https://bell-sw.com/pages/downloads/#/java-21-lts)

**Ondersteunde besturingssystemen**: - Windows 10 of nieuwer\
- macOS 10.15 (Catalina) of nieuwer\
- Linux (elke moderne distributie)

**JCS downloaden**: - Ga naar de [JCS
GitHub-repository](https://github.com/fransjacobs/model-railway/releases).\
- Download het juiste bestand voor jouw besturingssysteem:\
- **Windows**: `JCS-Windows.zip`\
- **macOS**: `JCS-MacOS.zip`\
- **Linux**: `JCS-Linux.AppImage`\
- **Universeel JAR-bestand**: `JCS.jar`

------------------------------------------------------------------------

### Installatiestappen

#### 1. Installeer JDK 21

**Windows**: 1. Ga naar de [Temurin JDK 21
downloadpagina](https://adoptium.net/temurin/releases/?version=21).\
2. Download de installer voor Windows.\
3. Voer de installer uit en volg de aanwijzingen op het scherm om de
installatie te voltooien.

**macOS**: 1. Ga naar de [BellSoft Liberica JDK 21
downloadpagina](https://bell-sw.com/pages/downloads/#/java-21-lts).\
2. Download de installer voor macOS.\
3. Open het gedownloade bestand en volg de installatie-instructies.

**Linux**: 1. Ga naar de [Temurin JDK 21
downloadpagina](https://adoptium.net/temurin/releases/?version=21).\
2. Download het juiste pakket voor jouw Linux-distributie.\
3. Volg de installatie-instructies die specifiek zijn voor jouw
distributie (bijvoorbeeld `dpkg` voor Debian-gebaseerde systemen of
`rpm` voor Red Hat-gebaseerde systemen).

#### 2. Download en pak JCS uit

1.  Bezoek de [JCS
    GitHub-releasespagina](https://github.com/fransjacobs/model-railway/releases).\
2.  Download het zip-bestand dat overeenkomt met jouw besturingssysteem:
    -   **Windows**: `JCS-Windows.zip`\
    -   **macOS**: `JCS-MacOS.zip`\
    -   **Linux**: `JCS-Linux.AppImage`\
    -   **Universeel JAR-bestand**: `JCS.jar` (platformonafhankelijk)
3.  Pak het gedownloade zip-bestand uit in een map naar keuze.

#### 3. JCS uitvoeren

**Windows**: 1. Ga naar de map waar je `JCS-Windows.zip` hebt
uitgepakt.\
2. Dubbelklik op `JCS.exe` om de applicatie te starten.

**macOS**: 1. Ga naar de map waar je `JCS-MacOS.zip` hebt uitgepakt.\
2. Open `JCS.app` om de applicatie te starten.\
(Je moet mogelijk toestemming geven om de app uit te voeren via
**Systeemvoorkeuren \> Beveiliging en privacy** als macOS deze
blokkeert.)

**Linux**: 1. Ga naar de map waar je `JCS-Linux.AppImage` hebt
gedownload.\
2. Maak het AppImage uitvoerbaar met het volgende commando in de
terminal:

``` bash
chmod +x JCS-Linux.AppImage
```

3.  Voer het AppImage uit door erop te dubbelklikken of door het
    volgende commando uit te voeren in de terminal:

    ``` bash
    ./JCS-Linux.AppImage
    ```

**Universeel JAR-bestand**: 1. Ga naar de map waar je `JCS.jar` hebt
gedownload.\
2. Open een terminal en voer het volgende commando uit om JCS te
starten:

``` bash
java -jar JCS.jar
```

------------------------------------------------------------------------

### Configuratie na installatie

**Eerste installatie**: - Bij het eerste opstarten kan JCS je vragen
enkele initiële instellingen te configureren, zoals standaardmappen of
hardware-instellingen.\
- Volg de aanwijzingen op het scherm om de initiële configuratie te
voltooien.

**Installatie verifiëren**: - Om te controleren of JCS correct is
geïnstalleerd, navigeer door de menu's en controleer of de software
eventuele aangesloten hardwarecomponenten herkent.

------------------------------------------------------------------------

Door deze stappen te volgen, kun je JCS succesvol installeren en
uitvoeren op jouw systeem.\
Als je problemen ondervindt tijdens de installatie, raadpleeg dan de
sectie **Probleemoplossing** in deze handleiding of bezoek de [JCS
GitHub-repository](https://github.com/fransjacobs/model-railway) voor
ondersteuning.