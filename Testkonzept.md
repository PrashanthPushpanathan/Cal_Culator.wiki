Testkonzept und Qualitätssicherung

### Kritikalität der Funktionseinheiten
Die Kritikalität der Funktionseinheiten wurde gemeinsam im Team bewertet, um sicherzustellen, dass alle kritischen Funktionen abgedeckt sind. Besonders kritisch sind die folgenden Funktionseinheiten:

- **Bilderkennung und API-Kommunikation (OpenAI API):** Diese Funktion ist entscheidend für die Kernaufgabe der App, die Nährwertberechnung anhand von Lebensmitteln. Ein Fehler in dieser Funktion würde die Hauptfunktionalität der App erheblich beeinträchtigen.
- **Speicherung und Abruf von Nährwertdaten (AsyncStorage):** Wenn gespeicherte Mahlzeiten verloren gehen oder nicht korrekt angezeigt werden, ist die Nachverfolgung der Ernährung nicht möglich.
- **Manuelle Eingabe von Lebensmitteln:** Falls die Bilderkennung versagt, dient diese Funktion als Backup für die Datenerfassung und ist daher von hoher Bedeutung.

### Akzeptanzkriterien
Alle Akzeptanzkriterien aus den **User Stories** müssen durch die Tests abgedeckt werden. Dies umfasst insbesondere:

- Korrekte Erkennung von Lebensmitteln und Nährwerten.
- Ordentliche Speicherung und Anzeige von Nährwertdaten.
- Offline-Funktionalität und zuverlässige Datenabrufe.

### Anforderungen an die Tests
- **Vollständigkeit:** Alle Funktionseinheiten müssen getestet werden, insbesondere die kritischen Funktionen.
- **Reproduzierbarkeit:** Tests müssen unter den gleichen Bedingungen wiederholbar sein.
- **Korrektheit:** Alle getesteten Funktionen müssen den spezifizierten Anforderungen und Akzeptanzkriterien entsprechen.

### Testziele
Die Testziele umfassen:
- Sicherstellen, dass alle User Stories und deren Akzeptanzkriterien erfüllt werden.
- Identifikation von Fehlern und Abweichungen vom gewünschten Verhalten.
- Validierung der Systemstabilität und Benutzerfreundlichkeit, insbesondere bei unterschiedlichen Benutzerdaten und Umgebungsbedingungen.

## Testfälle

Die Testfälle sollen die folgenden Szenarien abdecken:

| Testfall                        | Beschreibung                                                                                              | Testmethode                                       | Erwartete Ergebnisse                                                                                              |
|----------------------------------|----------------------------------------------------------------------------------------------------------|---------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| **Bilderkennung**               | Test der korrekten Identifikation von Lebensmitteln unter verschiedenen Lichtbedingungen.                | Manuelle Tests, Bildanalyse                       | Korrekte Identifikation des Lebensmittels, auch unter variierenden Lichtverhältnissen.                             |
| **Datenmanipulation**           | Überprüfung der manuellen Eingabe und Bearbeitung von Nährwerten.                                          | Manuelle Tests, UI-Tests                          | Nährwertangaben können korrekt eingegeben und bearbeitet werden.                                                   |
| **Offline-Nutzung**             | Überprüfung, ob gespeicherte Nährwertdaten im Offline-Modus korrekt angezeigt werden.                     | Manuelle Tests, Offline-Test                       | Nährwertdaten bleiben auch im Offline-Modus sichtbar und korrekt, nachdem sie einmal heruntergeladen wurden.       |
| **Fehlermeldungen**             | Sicherstellen, dass Fehlermeldungen korrekt angezeigt werden, z.B. bei schlechten Bildern oder ungültigen Eingaben. | UI-Tests, Validierung der Fehlermeldungen | Fehlermeldungen erscheinen korrekt bei schlechten Bildern und ungültigen Eingaben, z.B. bei fehlenden Bildern. |

---

## Testdaten

Für die Durchführung der Tests werden folgende Testdaten benötigt:

| Testdaten                       | Beschreibung                                                                                              |
|----------------------------------|----------------------------------------------------------------------------------------------------------|
| **Beispielbilder von Lebensmitteln** | Bilder von verschiedenen Lebensmitteln wie Obst, Gemüse, Fertiggerichte (in verschiedenen Lichtverhältnissen) |
| **Nährwertangaben**             | Nährwertangaben für unterschiedliche Lebensmittel (z.B. Kalorien, Eiweiß, Fett, Kohlenhydrate)              |
| **Testbenutzerdaten**           | Benutzerdaten, die unterschiedliche Szenarien abdecken, wie z.B. verschiedene Kalorienziele oder Diäten     |

---

## Erwartete Testergebnisse

Die erwarteten Ergebnisse umfassen:

| Testergebnis                                          | Beschreibung                                                                                                                                       |
|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| **Korrekte Nährwertberechnung und Anzeige**          | Alle getesteten Lebensmittel sollten mit den richtigen Nährwerten berechnet und angezeigt werden.                                                  |
| **Korrekte Speicherung und Abruf der Nährwertdaten**  | Die Nährwertdaten sollten korrekt gespeichert und abgerufen werden, sowohl online als auch im Offline-Modus.                                        |
| **Fehlerbehandlung bei schlechten Bildern**           | Die App sollte Fehlermeldungen anzeigen, wenn ein Bild von schlechter Qualität hochgeladen wird oder ungültige Daten eingegeben werden.             |
| **Funktionierende Offline-Funktionalität**            | Die gespeicherten Nährwertdaten sollten im Offline-Modus korrekt angezeigt werden.                                                                  |

---

## Testumgebung und Testinfrastruktur

| Testumgebung                               | Beschreibung                                                                                         |
|--------------------------------------------|-----------------------------------------------------------------------------------------------------|
| **Testgeräte**                             | Tests werden auf realen Android-Geräten und Emulatoren durchgeführt.                               |
| **Backend**                                | Das Backend wird lokal oder auf einem Testserver gehostet.                                           |
| **OpenAI API**                             | Die OpenAI API wird in einer Testumgebung aufgerufen, um die Funktionalität der Bilderkennung zu testen. |

---

## Testverfahren

| Testverfahren                  | Beschreibung                                                                                                                                                        |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Manuelle Tests**             | Durchführung von Tests durch das Testteam, basierend auf vordefinierten Testfällen. Diese Tests decken Interaktionen mit der Benutzeroberfläche und die Eingabe von Daten ab. |
| **Automatisierte Tests**       | Einige Testfälle, wie z.B. die Nährwertberechnung, werden durch automatisierte Tests abgedeckt. Diese Tests werden regelmäßig durchgeführt, um Regressionen zu vermeiden. |

### Testdaten
Für die Durchführung der Tests werden folgende Testdaten benötigt:
- Beispielbilder von Lebensmitteln (z.B. Obst, Gemüse, Fertiggerichte).
- Nährwertangaben für verschiedene Lebensmittel.
- Testbenutzerdaten, die unterschiedliche Szenarien abdecken (z.B. unterschiedliche Kalorienziele).

### Erwartete Testergebnisse
Die erwarteten Ergebnisse umfassen:
- Korrekte Nährwertberechnung und Anzeige für alle getesteten Lebensmittel.
- Korrekte Speicherung und Abruf der Nährwertdaten.
- Fehlerbehandlung in Szenarien mit schlechten Bildern oder ungültigen Eingaben.
- Funktionierende Offline-Funktionalität.

### Testumgebung und Testinfrastruktur
- **Testumgebung:** Die Tests werden auf realen Android-Geräten und Emulatoren durchgeführt.
- **Testinfrastruktur:** Das Backend wird lokal oder auf einem Testserver gehostet, die OpenAI API wird in einer Testumgebung aufgerufen.

### Testverfahren
Es werden folgende Testverfahren verwendet:
- **Manuelle Tests:** Durchführung von Tests durch das Testteam basierend auf vordefinierten Testfällen.
- **Automatisierte Tests:** Einige Testfälle, wie z.B. die Nährwertberechnung, werden durch automatisierte Tests abgedeckt, um Regressionstests zu erleichtern.

### Erstellung der Testdaten
Die Testdaten werden folgendermassen erstellt:
- **Lebensmittelbilder:** Manuell ausgewählte Bilder, die typische Lebensmittel aus dem Alltag repräsentieren.
- **Nährwertangaben:** Verwendung von verifizierten Quellen oder OpenFoodFacts API-Daten.
- **Benutzerdaten:** Beispielhafte Benutzerdaten, die verschiedene Alters- und Gewichtsklassen abdecken.

### Dokumentation der Testergebnisse
Die Testergebnisse werden im GitHub Wiki dokumentiert, indem für jeden Testfall folgende Informationen erfasst werden:
- **Ergebnis (Bestanden/Fehlgeschlagen)**
- **Bemerkungen (z.B. Fehlerbeschreibung oder spezifische Beobachtungen)**
- **Screenshots oder Logs:** Bei Fehlern wird die Ursache mit Screenshots oder Logs dokumentiert.


### Testarten
Es werden folgende Testarten durchgeführt:
- **Unit-Tests:** Überprüfen der Funktionalität einzelner Komponenten und Funktionen.
- **Systemtests:** Validierung des gesamten Systems in einer Testumgebung.
- **Akzeptanztests:** Überprüfung, ob die Anforderungen aus den User Stories und Akzeptanzkriterien erfüllt sind.

### Testaktivitäten
Die durchgeführten Testaktivitäten umfassen:
- **Vorbereitung:** Testplanung, Erstellung von Testdaten und Testfällen.
- **Durchführung:** Manuelle und automatisierte Tests gemäss den Testfällen.
- **Auswertung:** Protokollierung und Analyse der Testergebnisse, Identifikation von Problemen.

### Zeitplan der Tests
- **Frühe Tests:** Zu Beginn der Entwicklung werden grundlegende Funktionalitäten wie die Bilderkennung getestet.
- **Spätere Tests:** Nach Implementierung der kompletten Funktionen (z.B. Offline-Nutzung, Benutzerverwaltung) werden Systemtests und Akzeptanztests durchgeführt.

### Beteiligte Personen
Für die Durchführung der Tests werden folgende Personen benötigt:
- **Testmanager:** Verantwortlich für die Testplanung und -koordination. (Praschanth)
- **Tester:** Durchführung der Tests gemäss den Testfällen. (Samim)
- **Entwickler:** Unterstützung bei der Behebung von Fehlern und Anpassungen des Codes. (Alle)
- **Projektleiter:** Überwachung des Testfortschritts und Sicherstellung, dass alle Tests durchgeführt werden.(Micha)

