### Installatiehandleiding voor JCS (Java Control Software)

**Vereisten**:
- **Java Development Kit (JDK)**: JCS vereist JDK 21. Een open-source distributie zoals Temurin of BellSoft Liberica kan worden gebruikt.
  - [Temurin JDK 21](https://adoptium.net/temurin/releases/?version=21)
  - [BellSoft Liberica JDK 21](https://bell-sw.com/pages/downloads/#/java-21-lts)

**Ondersteunde Besturingssystemen**:
- Windows 10 of later
- macOS 10.15 (Catalina) of later
- Linux (elke moderne distributie)

**Download JCS**:
- Ga naar de [JCS GitHub repository](https://github.com/fransjacobs/model-railway/releases).
- Download het juiste bestand voor jouw besturingssysteem:
  - Windows: `JCS-Windows.zip`
  - macOS: `JCS-MacOS.zip`
  - Linux: `JCS-Linux.AppImage`
  - Universele JAR: `JCS.jar`

---

### Installatiestappen

#### 1. Installeer JDK 21

**Windows**:
1. Ga naar de [Temurin JDK 21 downloadpagina](https://adoptium.net/temurin/releases/?version=21).
2. Download de installer voor Windows.
3. Voer de installer uit en volg de instructies op het scherm om de installatie te voltooien.

**macOS**:
1. Ga naar de [BellSoft Liberica JDK 21 downloadpagina](https://bell-sw.com/pages/downloads/#/java-21-lts).
2. Download de installer voor macOS.
3. Open het gedownloade bestand en volg de installatie-instructies.

**Linux**:
1. Ga naar de [Temurin JDK 21 downloadpagina](https://adoptium.net/temurin/releases/?version=21).
2. Download het juiste pakket voor jouw Linux distributie.
3. Volg de installatie-instructies die specifiek zijn voor jouw distributie (bijvoorbeeld `dpkg` voor Debian-gebaseerde systemen of `rpm` voor Red Hat-gebaseerde systemen).

#### 2. Download en Pak JCS uit

1. Bezoek de [JCS GitHub releases pagina](https://github.com/fransjacobs/model-railway/releases).
2. Download het zip-bestand dat overeenkomt met jouw besturingssysteem:
   - **Windows**: `JCS-Windows.zip`
   - **macOS**: `JCS-MacOS.zip`
   - **Linux**: `JCS-Linux.AppImage`
   - **Universele JAR**: `JCS.jar` (platformonafhankelijk)

3. Pak het gedownloade zip-bestand uit in een map naar keuze.

#### 3. JCS Uitvoeren

**Windows**:
1. Navigeer naar de map waar je `JCS-Windows.zip` hebt uitgepakt.
2. Dubbelklik op `JCS.exe` om de applicatie te starten.

**macOS**:
1. Navigeer naar de map waar je `JCS-MacOS.zip` hebt uitgepakt.
2. Open `JCS.app` om de applicatie te starten. (Je moet mogelijk toestemming geven om de app te openen in Systeemvoorkeuren > Beveiliging en privacy als macOS het blokkeert.)

**Linux**:
1. Navigeer naar de map waar je `JCS-Linux.AppImage` hebt gedownload.
2. Maak de AppImage uitvoerbaar door de volgende opdracht in de terminal uit te voeren:
   ```bash
   chmod +x JCS-Linux.AppImage
Voer de AppImage uit door erop te dubbelklikken of door de volgende opdracht in de terminal uit te voeren:

bash

    ./JCS-Linux.AppImage

Universele JAR:

    Navigeer naar de map waar je JCS.jar hebt gedownload.
    Open een terminal en voer de volgende opdracht uit om JCS te starten:

    bash

    java -jar JCS.jar

***

### Post-installatie Configuratie

    Initiële Setup:
        Bij de eerste start kan JCS je vragen om enkele initiële instellingen te configureren, zoals standaardmappen of hardware-instellingen.
        Volg de instructies op het scherm om de initiële setup te voltooien.

    Verifieer Installatie:
        Om te controleren of JCS correct is geïnstalleerd, navigeer door de menu's en controleer of de software eventuele aangesloten hardwarecomponenten herkent.

Door deze stappen te volgen, zou je JCS succesvol moeten kunnen installeren en uitvoeren op jouw systeem. Als je problemen ondervindt tijdens de installatie, raadpleeg dan de Probleemoplossing sectie van deze handleiding of bezoek de [JCS GitHub repository](https://github.com/fransjacobs/model-railway) voor ondersteuning.