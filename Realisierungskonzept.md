## Technologiestack und Architektur

### Systemübersicht:

1.	MobileApp:
•	Dies ist die Hauptkomponente, mit der der Benutzer interagiert. Sie stellt die Benutzeroberfläche und die Funktionen der App bereit.
2.	Benutzer:

•	Der Benutzer interagiert mit der App, um Bilder von Lebensmitteln aufzunehmen und die Analyse zu starten.

3.	Kamera:

•	Die Kamera wird vom Benutzer verwendet, um Bilder von Lebensmitteln aufzunehmen.

4.	ChatGPT (API):

•	ChatGPT wird als Schnittstelle zur Analyse der aufgenommenen Bilder verwendet. Hierbei handelt es sich um eine API, die die Bilddaten verarbeitet und eine Analyse (z. B. Nährwerte) bereitstellt.

5.	UserData DB:

•	Eine Datenbank, in der Benutzerdaten gespeichert werden, wie z. B. persönliche Informationen und gespeicherte Analysen.

6.	LocalStorage:

•	Hier werden die Bilder lokal gespeichert, um sie für die Analyse oder späteren Zugriff zwischenzuspeichern.

### Architektur

Die Architektur des Systems ist in drei Schichten unterteilt: 

Präsentationsschicht, Applikationsschicht und Persistenzschicht.

1.	Präsentationsschicht: 

•	Diese Schicht umfasst die Benutzeroberfläche und die Interaktion mit dem Benutzer. Sie enthält die Views wie „Ziele Übersicht“, „Kamera“, „Kalender“ und „Anmelde Formular“.

2.	Applikationsschicht: 

•	Diese Schicht enthält die Geschäftslogik und ist in verschiedene Pakete unterteilt: 
	Nahrungsverwaltung: Verwaltet die Interaktion mit Lebensmittelfotos und deren Nährwertanalyse.
	Kalender: Verwalten von Tagen und Nährwertdaten für jeden Tag.
	Zielverwaltung: Handhabt die Erstellung, Bearbeitung und Verfolgung von Zielen.
	Benutzerverwaltung: Verantwortlich für das Anmelden, Registrieren und die Verwaltung von Benutzerkonten.

3.	Persistenzschicht: 

•	Diese Schicht enthält die Datenbankkomponenten, welche die langfristige Speicherung der Daten sicherstellen, darunter Goals, Accounts, Days und Nutrients.

Das System folgt dem klassischen Drei-Schichten-Modell, wobei die Präsentationsschicht die Benutzerschnittstelle darstellt, die Applikationsschicht die Geschäftslogik kapselt und die Persistenzschicht die Daten speichert.


