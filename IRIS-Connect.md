[Gesamte Doku](https://github.com/iris-connect/iris-documentation)

* Gesundheitsämter sollen Daten für Kontaktverfolgung anfordern und empfangen können
* open source, Initiative des Innovationsverbundes Öffentliche Gesundheit, finanziert durch die Björn Steiger Stiftung
* Seid 17.6 in Betrieb
* Recover, Gastident, E guest, Darfichrein arbeiten an Iris Anbindung
* In NRW und Thüringen erste Pilotprojekte mitte Juni gestartet, Hessen, Sachsen haben sich ausgesprochen Iris ebenfalls in Gesundheitsämter implementieren zu wollen
* Baden-Württemberg setzt bislang auf Luca, alle 38 Gesundheitsämter an an Luca-System bereits angebunden
* IRIS connect ist unabhängig con SORMAS, der passende Datenexport für SORMAS, wird ermöglicht, funktioniert aber auch ohne SORMAS. Iris kann für jedes Gesundheitsamt individuell konfiguriert werden
* Iris ist unterteilt in 2 seperate repos, einmal der Iris-Client und die endpoint server modules, um
unsere Anwendung mit der IRIS Schnittstelle zur Kontakterfassung zu verknüpfen.

## Iris-Client für Gesundheitsämter
* Webanwendung, durch die Mitarbeitende digital erfasste Daten der Bürger:innen und Einrichtungen aus ihrem Webbrowser heraus anfragen und abrufen können
Die Einrichtung des IRIS-Clients gliedert sich in 2 Schritte:
1. Beantragung digitaler Zertifikate
Die [Doku](https://github.com/iris-connect/irisclient/) geht davon aus, dass IRIS über das jeweilige Bundesland gebündelt für alle Gesundheitsämter zusammen bezogen werden, die Schritte für GÄ die sich selbstständig, unabhängig vom Land an IRIS anschließen unterscheiden sich stellenweise.
2. Die [Installation](https://github.com/iris-connect/irisclient/):
Hier gibt es 2 Varianten, einmal mit Docker und einmal als Standalone, wobei die Docker-
Variante ausdrücklich empfohlen wird, da die Konfiguration so deutlich leichter ist.

## Anbindung Kontaktverfolgungs-Apps an IRIS-connect
### Vorraussetzungen
* DSGVO Kompatibel
* Code of conduct => Vollständige Doku, Transparenz, bestenfalls Open Source, Datensparsamkeit (es dürfen lediglich Daten erhoben werden die für den Betrieb unbedingt notwendig sind), Zugriff auf Personenbezogenen Daten darf nur den Gesundheitsbehörden im falle einer Infektion gewährt werden, es darf kein "Generalschlüssel" für den Zugriff auf alle Daten geben Barrierefreiheit, für Benutzer mit unterschiedlichen Endgeräten bedienbar 
###nicht technische Aufgaben 
* Zustimmung zu den AGBs
* Einreichung Dokumentation, Datenschutz-Konzept, IT-Sicherheits-Konzept, Technisches Whitepaper, Code of Conduct)
### [technische Aufgaben](https://github.com/iris-connect/irisdocumentation/blob/main/connect_your_app_to_IRIS/technical_details/app_onboarding.md)

1. Zertifikaterstellung und -registrierung
2. EPS lokal zum Laufen bringen (über Linux command line or Desktop GUI
3. Testen, ob Verbindung zum EPS funktioniert
4. Schnittstellenmethoden des EPS implementieren
* * Raumdaten posten
* * createDataRequest() methode implementieren um Datenanfragen zu bearbeiten
* * submitGeustList() methode implementiern um Daten an das Gesundheitsamt zu senden
5. Implementierung testen

