Zusätzliches Setup auf dem Test-Server
======================================

Der Test-Server benötigt einige zusätzliche Setup-Schritte, damit die Appplikation korrekt läuft. Die Schritte 2 und 3 müssen im Repository gemacht werden, nicht direkt auf dem Server, sonst werden sie beim nächsten Deployment überschrieben.

1. Zusätzliche Bibliotheken hochladen:
    - Im Verzeichnis "~/jbossews" ein neues Unterverzeichnis "shared" anlegen
    - Lokal den build mit "mvn -Pdist" starten
    - Das tar-Archiv entpacken, z.B. in einen temporären Ordner
    - Den Inhalt der Verzeichnisse "shared/lib" und "common/lib" mit scp in den "shared"-Ordner auf dem Server laden
2. Zusätzliche Bibliotheken einbinden
    - Die Datei ".openshift/config/catalina.properties" editieren
    - In die Zeile shared.loader den Pfad zum neuen Verzeichnis einbinden: "{catalina.base}/shared/*.jar"
3. Entpacken von WAR-Dateien aktivieren
    - Die Datei ".openshift/config/server.xml" editieren
    - In der Zeile "<Host name=localhost ..." eintragen: unpackWARs="true"

Tomcat ggf. neu starten

~~~~~~
cd ~/jbossews/bin
./control restart
~~~~~~
