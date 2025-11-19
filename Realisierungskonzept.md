
## Technologiestack und Architektur

### Systemübersicht

1. Mobile App
   - Hauptkomponente, mit der der Benutzer interagiert
   - Stellt die Benutzeroberfläche und die Funktionen der App bereit

2. Benutzer
   - Interagiert mit der App
   - Nimmt Bilder von Lebensmitteln auf und startet die Analyse

3. Kamera
   - Wird vom Benutzer verwendet, um Bilder von Lebensmitteln aufzunehmen

4. ChatGPT (API)
   - Schnittstelle zur Analyse der aufgenommenen Bilder
   - Verarbeitet Bilddaten und liefert eine Analyse (z. B. Nährwerte)

5. UserData DB
   - Datenbank zur Speicherung von Benutzerdaten
   - Enthält z. B. persönliche Informationen und gespeicherte Analysen

6. LocalStorage
   - Lokale Zwischenspeicherung der Bilder
   - Dient zur späteren Analyse oder zum erneuten Zugriff


### Architektur

Die Architektur des Systems ist in drei Schichten unterteilt: Präsentationsschicht, Applikationsschicht und Persistenzschicht.

1. Präsentationsschicht
   - Umfasst die Benutzeroberfläche und die Interaktion mit dem Benutzer
   - Enthält beispielsweise folgende Views:
     - Ziele-Übersicht
     - Kamera
     - Kalender
     - Anmeldeformular

2. Applikationsschicht
   - Enthält die Geschäftslogik
   - Aufgeteilt in folgende Pakete:
     - Nahrungsverwaltung
       - Verwaltet die Interaktion mit Lebensmittelfotos
       - Führt die Nährwertanalyse durch
     - Kalender
       - Verwaltet Tage
       - Speichert und verwaltet Nährwertdaten pro Tag
     - Zielverwaltung
       - Erstellt, bearbeitet und verfolgt Ziele
     - Benutzerverwaltung
       - Verantwortlich für Anmeldung und Registrierung
       - Verwaltung von Benutzerkonten

3. Persistenzschicht
   - Enthält die Datenbankkomponenten zur langfristigen Speicherung
   - Speichert unter anderem:
     - Goals
     - Accounts
     - Days
     - Nutrients

Das System folgt dem klassischen Drei-Schichten-Modell:
- Präsentationsschicht: Benutzerschnittstelle
- Applikationsschicht: Kapselt die Geschäftslogik
- Persistenzschicht: Verantwortlich für Datenspeicherung

### Sicherheit und Datenschutz

Technologie: OAuth 2.0 für Authentifizierung

#### Authentifizierung & Autorisierung
- Nutzt JWT für sichere Nutzeranmeldungen
- Unterscheidet zwischen:
  - regulären Nutzern
  - Admins

#### Verschlüsselung und Datensicherheit
- Alle gespeicherten Daten sind verschlüsselt
- Kommunikation zwischen App und Server erfolgt ausschliesslich über HTTPS
- Bilder werden nur temporär gespeichert und nach der Analyse gelöscht
