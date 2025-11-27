### Installation Guide for JCS (Java Central Station)

Since release [0.0.3](https://github.com/fransjacobs/model-railway/releases/tag/V0.0.3) a Java Runtime Environment is also included for Windows and Linux. For the Mac the JRE is not yet there due to notarising issues.\
JCS can be dowloaded as:\
* Universal jar file [jcs-0.0.3.jar](https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-0.0.3.jar)
* Windows with JRE included [jcs-jre-0.0.3-windows.zip](https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-jre-0.0.3-windows.zip)
* Windows without jre [jcs-0.0.3-windows.zip](https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-0.0.3-windows.zip)
* Linux with jre included [jcs-jre-0.0.3-linux.zip](https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-jre-0.0.3-linux.zip)
* Linux without jre [jcs-0.0.3-linux.zip](https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-0.0.3-linux.zip)
* MacOS without jre [jcs-0.0.3-mac.zip](https://github.com/fransjacobs/model-railway/releases/download/V0.0.3/jcs-0.0.3-mac.zip)
 
### Installation Steps

For the version with a JRE include, just unzip the file in a folder of your liking and start the executable file.\

For the version without a JRE you need to install a JRE yourself:\

**Java Development Kit (JDK)**: JCS requires JDK 21. An open-source distribution such as Temurin or BellSoft Liberica can be used.
  - [Temurin JDK 21](https://adoptium.net/temurin/releases/?version=21)
  - [BellSoft Liberica JDK 21](https://bell-sw.com/pages/downloads/#/java-21-lts)

#### 1. Install JDK 21

**Windows**:
1. Go to the [Temurin JDK 21 download page](https://adoptium.net/temurin/releases/?version=21).
2. Download the installer for Windows.
3. Run the installer and follow the on-screen instructions to complete the installation.

**macOS**:
1. Go to the [BellSoft Liberica JDK 21 download page](https://bell-sw.com/pages/downloads/#/java-21-lts).
2. Download the installer for macOS.
3. Open the downloaded file and follow the installation instructions.

**Linux**:
1. Go to the [Temurin JDK 21 download page](https://adoptium.net/temurin/releases/?version=21).
2. Download the appropriate package for your Linux distribution.
3. Follow the installation instructions specific to your distribution (e.g., using `dpkg` for Debian-based systems or `rpm` for Red Hat-based systems).

#### 2. Download and Extract JCS

1. Visit the [JCS GitHub releases page](https://github.com/fransjacobs/model-railway/releases).
2. Download the zip file corresponding to your operating system.
3. Extract the downloaded zip file to a directory of your choice.

#### 3. Running JCS

**Windows**:
1. Navigate to the directory where you extracted `JCS-Windows.zip`.
2. Double-click on `JCS.exe` to run the application.

**macOS**:
1. Navigate to the directory where you extracted `JCS-MacOS.zip`.
2. Open `JCS.app` to run the application. (You may need to give permission to run the app from System Preferences > Security & Privacy if macOS blocks it.)

**Linux**:
TBW

***Universal JAR***:

    Navigate to the directory where you downloaded JCS.jar.
    Open a terminal and execute the following command to run JCS:

    bash

    java -jar JCS.jar

### Post-installation Configuration

    Initial Setup:
        Upon first launch, JCS may prompt you to configure some initial settings such as default directories or hardware settings.
        Follow the on-screen instructions to complete the initial setup.

    Verify Installation:
        To ensure JCS is properly installed, navigate through the menus and verify that the software recognises any connected hardware components.

By following these steps, you should be able to successfully install and run JCS on your system. If you encounter any issues during installation, refer to the Troubleshooting section of this manual or visit the JCS GitHub repository for support.