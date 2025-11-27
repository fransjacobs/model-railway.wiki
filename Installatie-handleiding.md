### Installatiehandleiding voor JCS (Java Central Station)

Vanaf release **0.0.3** wordt een **Java Runtime Environment (JRE)**
meegeleverd voor **Windows** en **Linux**.\
Voor **macOS** is de JRE nog niet inbegrepen vanwege
notarisation-problemen.

JCS kan worden gedownload als:

-   Universeel JAR-bestand:\
    https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-0.0.3.jar
-   Windows met JRE inbegrepen:\
    https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-jre-0.0.3-windows.zip
-   Windows zonder JRE:\
    https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-0.0.3-windows.zip
-   Linux met JRE inbegrepen:\
    https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-jre-0.0.3-linux.zip
-   Linux zonder JRE:\
    https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-0.0.3-linux.zip
-   macOS zonder JRE:\
    https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-0.0.3-mac.zip

------------------------------------------------------------------------

### Installatiestappen

Voor versies **met JRE inbegrepen**:\
Pak eenvoudig het zip-bestand uit in een map naar keuze en start het
uitvoerbare bestand.

Voor versies **zonder JRE** moet je zelf een JRE installeren.

**Java Development Kit (JDK)**: JCS vereist **JDK 21**.

-   Temurin JDK 21: https://adoptium.net/temurin/releases/?version=21
-   BellSoft Liberica JDK 21:
    https://bell-sw.com/pages/downloads/#/java-21-lts

------------------------------------------------------------------------

#### 1. Installeer JDK 21

**Windows**: 1. Ga naar de Temurin JDK 21 downloadpagina.\
2. Download de Windows-installer.\
3. Installeer de JDK.

**macOS**: 1. Ga naar de BellSoft Liberica downloadpagina.\
2. Download de installer.\
3. Installeer de JDK.

**Linux**: 1. Ga naar de Temurin downloadpagina.\
2. Download het pakket voor jouw distributie.\
3. Installeer het via dpkg/rpm of je pakketbeheer.

------------------------------------------------------------------------

#### 2. Download en pak JCS uit

1.  Ga naar de JCS GitHub releases-pagina.\
2.  Download het juiste zip-bestand.\
3.  Pak het uit in een map naar keuze.

------------------------------------------------------------------------

#### 3. JCS starten

**Windows**: 1. Open de map met de uitgepakte bestanden.\
2. Start `JCS.exe`.

**macOS**: 1. Open de map met de uitgepakte bestanden.\
2. Start `JCS.app`.\
(Geef toestemming via *Beveiliging & Privacy* als macOS deze blokkeert.)

**Linux**:\
TBW

**Universeel JAR-bestand**:

Open een terminal in de map met het JAR-bestand en voer uit:

``` bash
java -jar JCS.jar
```

------------------------------------------------------------------------

### Configuratie na installatie

**Eerste configuratie:**\
Bij de eerste keer starten vraagt JCS mogelijk om standaardmappen en
hardware-instellingen te configureren.

**Installatie controleren:**\
Controleer via de menu's of JCS aangesloten hardware herkent.

------------------------------------------------------------------------

Door deze stappen te volgen kun je JCS succesvol installeren en
starten.\
Bij problemen kun je de Troubleshooting-sectie raadplegen of de JCS
GitHub-pagina.
