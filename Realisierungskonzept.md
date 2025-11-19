
## Realisierungskonzept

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

---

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


---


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


---


### Benutzeroberfläche und Navigation

1. Login / Sign-up Bildschirm
   - Funktion:
     - Der Benutzer kann sich hier anmelden oder ein neues Konto erstellen.
   - Navigation:
     - Nach erfolgreichem Login oder Sign-up gelangt der Benutzer zum Heute-Bildschirm.

2. Heute Bildschirm (Heutiger Tag)
   - Funktion:
     - Zeigt alle relevanten Daten des aktuellen Tages, z. B. Nährwerte der bereits aufgenommenen Mahlzeiten.
   - Navigation:
     - Vom Heute-Bildschirm kann der Benutzer zu folgenden Bildschirmen navigieren:
       - Kalender
       - Ziele
       - Profil

3. Kalender Bildschirm (Tagesübersicht)
   - Funktion:
     - Zeigt eine Übersicht über alle vergangenen Tage.
     - Zeigt die zugehörigen Mahlzeiten mit ihren Nährwerten.
     - Gibt dem Benutzer einen Überblick über vergangene Einträge.
   - Navigation:
     - Vom Kalender kann der Benutzer:
       - Zu einem einzelnen Tag navigieren, um mehr Details zu den Mahlzeiten zu sehen.
       - Von dort aus zurück zum Heute-Bildschirm oder zu den Zielen wechseln.

4. Ziele Bildschirm
   - Funktion:
     - Zeigt die Ziele des Benutzers im Zusammenhang mit Ernährung oder Gesundheit.
     - Stellt einen Überblick über Fortschritt und zugehörige Nährwerte bereit.
   - Navigation:
     - Vom Ziele-Bildschirm kann der Benutzer:
       - Zum Profil
       - Zum Kalender
       - Zurück zum Heute-Bildschirm

5. Profil Bildschirm
   - Funktion:
     - Der Benutzer kann persönliche Daten (z. B. Name, Alter, Gewicht) einsehen und bearbeiten.
   - Navigation:
     - Vom Profil kann der Benutzer:
       - Zurück zum Heute-Bildschirm
       - Zu den Zielen wechseln

6. Kamera Bildschirm
   - Funktion:
     - Ermöglicht es dem Benutzer, Fotos von Mahlzeiten zu machen.
     - Die aufgenommenen Bilder werden analysiert, um Nährwerte zu ermitteln.
   - Navigation:
     - Nach der Aufnahme eines Fotos kann der Benutzer:
       - Zum Heute-Bildschirm zurückkehren
       - Zum Kalender wechseln, um die Nährwertdaten im Kontext der Tage zu sehen
       - Optional zu Zielen navigieren, um den Einfluss auf den Fortschritt zu sehen

#### Zusammengefasste Navigation

- Login / Sign-up → Heute
- Heute → Kalender → Ziele → Profil → Kamera  
  (mit Rücknavigation zu den vorherigen Bildschirmen)
- Kamera → Heute oder Kalender (zur Anzeige und Analyse des aufgenommenen Bildes)

#### Wichtige Merkmale der Benutzerschnittstelle

- Einfache und übersichtliche Navigation zwischen:
  - Heute
  - Kalender
  - Ziele
  - Profil
  - Kamera
- Der Benutzer kann jederzeit zu vergangenen Tagen zurückkehren und:
  - Mahlzeiten einsehen
  - Zugehörige Nährwerte überprüfen
- Die Kamera ist eine zentrale Funktion:
  - Ermöglicht das Fotografieren von Mahlzeiten
  - Liefert direkt im Anschluss Nährwertinformationen
- Die Benutzeroberfläche ist so gestaltet, dass der Benutzer:
  - Ohne unnötige Ablenkung seine Mahlzeiten aufnimmt
  - Nährwerte überwacht
  - Fortschritte in Bezug auf Ziele und vergangene Einträge verfolgen kann
