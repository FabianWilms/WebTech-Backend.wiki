## 1. Schritt (Entwicklungsumgebung einrichten):
* Installiere das Java SE Development Kit (es wird mindestens Java 8 benötigt):  
=> Oracle Download: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* Installiere eine Java IDE (z.B. Eclipse, Netbeans, IntelliJ, ...):  
=> Netbeans Download: https://netbeans.org/downloads/  
=> Eclipse Download: https://eclipse.org/downloads/  
=> ItelliJ Download: https://www.jetbrains.com/idea/download/#section=windows  

## 2. Schritt (Versionierungssystem einrichten und Repository auschecken):
* Installiere Git auf deinem Rechner  
=> Git Download: https://git-scm.com/downloads
* Einen neuen Ordner erstellen, in den dann das Projekt heruntergeladen wird
* Mit Rechtsklick im Ordner "Git Bash Here" die Git Bash öffnen
* Das Repository auschecken  
=> git clone https://github.com/FabianHoltkoetter/WebTech-Backend.git

## 3. Schritt (Projekt in IDE einbinden - Netbeans):
* File -> Open Project -> Ordner auswählen in dem das Projekt ausgecheckt wurde
* Rechtsklick auf das Projekt -> "Clean and Build" auswählen -> Projekt wird gebaut und alle nötigen Dependencies runtergeladen
* Wenn alles erfolgreich gebaut und die Tests erfolgreich durchlaufen sind ist das Ergebnis "Build Success"

## 4. Schritt (Projekt starten - Netbeans):
* Rechtsklick auf das Projekt -> "Run" auswählen -> "ItsApplication.java" als Startklasse auswählen
* Wenn alles erfolgreich gestartet werden konnte ist das Ergebnis "Started ItsApplication in .... seconds"
* Den Browser öffnen und als URL "localhost:8080" eintragen
* In der sich öffnenden Datei ist enthalten, welche "Entities (Tabellen) verfügbar sind"   
=> z.B. http://localhost:8080/associations
