Test-Server
===========

Die Testserver des Projekts werden bei Openshift gehostet. Es gibt zwei Server:
- Development-Server: <http://dev-pfssite.rhcloud.com/>
- Test-Server: <http://test-pfssite.rhcloud.com/>

Was ist der Unterschied?
------------------------

Auf dem Dev-Server liegt der jeweils aktuellste Codestand aus dem Code-Repository. Wenn ein neuer Stand commited wird, dann wird dieser automatisch gebaut und auf den Dev-Server geladen. *Dieser Teil des Setups ist noch in Arbeit...*

Auf dem Test-Server hingegen liegt ein (halbwegs) stabiler Coding-Stand, auf dem z.B. Acceptance-Tests oder Demos durchgeführt werden können. Er wird manuell aktualisiert, z.B. am Ende eines Sprints oder eines internen Releases. Der Vorgang zum Aktualisieren ist weiter unten auf dieser Seite beschrieben.

[[Zusätzliches Setup]]

Aktualisieren des Haupt-Test-Servers
====================================

Der Haupt-Testsserver wird nicht aus dem Repository bedient. Statt dessen werden die Webapps fertig kompiliert hochgeladen. Zum aktualisieren des Testservers sind folgende Befehle notwendig:

Wenn dies das erste Mal ist muss zunächst das Repository geklont werden:

~~~~~~
git clone ssh://550c8686e0b8cd9ea00000d4@test-pfssite.rhcloud.com/~/git/test.git/
~~~~~~

Andernfalls genügt eine Aktualiserung des Repositries:

~~~~~~
git pull origin master
~~~~~~

Dann kann das Aktualisierungsskript gestartet werden:

~~~~~~
./updateTest.sh
~~~~~~

Das Aktualisierungsskript erwartet die kompilierten Dateien im Standardverzeichnis der VM. Sollten sie an einem anderen Pfad zu finden sein, so kann das Verzeichnis folgendermaßen angegeben werden:

~~~~~~
./updateTest.sh <Pfad zum Wurzelverzeichnis des Projekts>
~~~~~~

Dadurch werden die Webapps durch die aktuelle Version ersetzt. Selbstverständlich muss das Projekt vorher mit Maven gebaut werden. Zum Schluss kann das Verzeichnis wieder auf den Server übertragen werden:

~~~~~~
git commit -am "<Commit-Nachricht>"
git push origin master
~~~~~~

Achtung: Die kompilierten Webapps sind sehr groß (>80MB), der Upload nimmt also einiges an Zeit in Anspruch.