# Testprotokoll: Blackbox-Testing (Systemtest)

In dieser Sektion werden die Ergebnisse der funktionalen Blackbox-Tests dokumentiert, die auf Basis der im Testkonzept definierten User Stories und Szenarien durchgeführt wurden.

### Test-Übersicht
- **Projekt**: Cal-Culator
- **Getestete Version**: 1.0.0
- **Tester**: Prashanth Pushpanathan
- **Testumgebung**: iOS 18.4.1
- **Datum**: 23.05.2025

---

## Testerggebnisse im Überblick

Die folgende Tabelle fasst die Durchführung der im Testkonzept festgelegten Szenarien zusammen.

| Testfall | Beschreibung (Szenario) | Status | Ergebnis |
| --- | --- | --- | --- |
| **TF 1: Bilderkennung** | Automatische Analyse eines Lebensmittel-Fotos via OpenAI API. | ✅ Bestanden | Korrekte Identifikation auch unter variierenden Lichtverhältnissen. |
| **TF 2: Datenmanipulation** | Manuelle Korrektur und Speicherung von Nährwerten (Kalorien, Protein etc.). | ✅ Bestanden | Werte wurden im Speicher übernommen und im Fortschritt aktualisiert. |
| **TF 3: Offline-Nutzung** | Zugriff auf bereits analysierte Bilder und Daten ohne Internetverbindung. | ✅ Bestanden | Lokale Daten (AsyncStorage) bleiben vollständig sichtbar und korrekt. |
| **TF 4: Gesamtwerte** | Kontrolle der aufsummierten Tageswerte für Kalorien und Makronährstoffe. | ✅ Bestanden | Anzeige von Ring und Balken entspricht den gespeicherten Mahlzeiten. |
| **TF 5: Zielsetzung** | Festlegung individueller Ziele für Kalorien und Makros über Schieberegler. | ✅ Bestanden | Die App berechnet die Ziele korrekt und speichert diese für die Übersicht. |

---

## Detaillierte Befunde & Kommunikation an das Team

Obwohl alle spezifizierten Testfälle erfolgreich abgeschlossen wurden ("fulfilled"), ergaben sich aus der Testauswertung folgende Hinweise für die Entwicklung:

1. **Optimierung der Fehlermeldungen**
   - **Beobachtung**: Bei sehr unscharfen Bildern erscheint die vorgesehene Fehlermeldung.
   - **Kritik**: Die Meldung bietet derzeit keinen konkreten Bezug zum versuchten Produkt (kein Produkthintergrund).
   - **Empfehlung**: Die Rückmeldung an den User sollte spezifischer gestaltet werden, um die Usability bei Fehlversuchen zu erhöhen.

2. **Funktionale Einschränkung bei der Zielsetzung**
   - **Beobachtung**: Die Seite zur Zielsetzung erscheint derzeit nur bei der Initialisierung der App.
   - **Kritik**: Eine nachträgliche manuelle Änderung oder Neuberechnung der Ziele über ein Einstellungsmenü fehlt im aktuellen Build.
   - **Empfehlung**: Implementierung eines Menüpunkts "Ziele anpassen", um auf Veränderungen (z.B. Gewichtsverlust) reagieren zu können.

---

## Technische Stabilität

- **Die Kommunikation zwischen dem React-Native-Frontend und der OpenAI-Schnittstelle verlief stabil.**
- **Die lokale Datenhaltung via AsyncStorage erwies sich als konsistent, auch bei simulierten App-Neustarts.**
