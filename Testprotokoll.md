# Testprotokoll: Blackbox‐Testing (Systemtest)
In dieser Sektion werden die Ergebnisse der funktionalen Blackbox-Tests dokumentiert, die auf Basis der im Testkonzept definierten User Stories und Szenarien durchgeführt wurden.

### Test-Übersicht
- **Projekt**: Cal-Culator
- **Getestete Version**: 1.0.0
- **Tester**: Micha Beyeler
- **Testumgebung**: Android 16.0.1
- **Datum**: 23.12.2025

---

## Testerggebnisse im Überblick

Die folgende Tabelle fasst die Durchführung der im Testkonzept festgelegten Szenarien zusammen.

| Testfall | Beschreibung (Szenario) | Status | Ergebnis | Testdaten |
| --- | --- | --- | ---- | --- |
| **TF 1: Bilderkennung** | Automatische Analyse eines Lebensmittel-Fotos via OpenAI API. | ✅Bestanden | Korrekte Identifikation auch unter variierenden Lichtverhältnissen. | [->](#testfall-1-bilderkennung-tf-1) |
| **TF 2: Datenmanipulation** | Manuelle Korrektur und Speicherung von Nährwerten (Kalorien, Protein etc.). | ✅Bestanden | Werte wurden im Speicher übernommen und im Fortschritt aktualisiert. | [->](#testfall-2-datenmanipulation-tf-2) |
| **TF 3: Offline-Nutzung** | Zugriff auf bereits analysierte Bilder und Daten ohne Internetverbindung. | ✅Bestanden | Lokale Daten (AsyncStorage) bleiben vollständig sichtbar und korrekt. | - |
| **TF 4: Gesamtwerte** | Kontrolle der aufsummierten Tageswerte für Kalorien und Makronährstoffe. | ✅Bestanden | Anzeige von Ring und Balken entspricht den gespeicherten Mahlzeiten. | - |
| **TF 5: Zielsetzung** | Festlegung individueller Ziele für Kalorien und Makros über Schieberegler. | ✅Bestanden | Die App berechnet die Ziele korrekt und speichert diese für die Übersicht. | - |

---

## Verwendete Testdaten

### Testfall 1: Bilderkennung (TF 1)

Für die Durchführung des Tests zur automatischen Bilderkennung wurde folgendes Testmaterial verwendet:

- **Testbild**: Foto von zwei reifen Bananen  
- **Aufnahmesituation**:
  - Smartphone-Aufnahme
  - Innenraum (Küche)
  - Natürliches Tageslicht
  - Leichte Schattenbildung
- **Bildinhalt**:
  - Lebensmittel klar und vollständig sichtbar
  - Kein Verpackungsmaterial
  - Neutraler Hintergrund (Küchenoberfläche)

**Automatisch erkannte Nährwerte (Systemvorschlag):**

| Nährwert | Wert |
| --- | --- |
| Kalorien | 210 kcal |
| Protein | 2.6 g |
| Fett | 0.6 g |
| Kohlenhydrate | 54 g |

---

### Testfall 2: Datenmanipulation (TF 2)

Basierend auf den in Testfall 1 ermittelten Daten wurden die Nährwerte manuell angepasst, um die Änderungs- und Speicherfunktion der App zu testen.

**Ausgangsdaten (aus TF 1):**

| Nährwert | Wert |
| --- | --- |
| Kalorien | 210 kcal |
| Protein | 2.6 g |
| Fett | 0.6 g |
| Kohlenhydrate | 54 g |

**Manuell angepasste Testwerte (erfundene Werte zu Testzwecken):**

| Nährwert | Neuer Wert |
| --- | --- |
| Kalorien | 230 kcal |
| Protein | 3.0 g |
| Fett | 1.0 g |
| Kohlenhydrate | 58 g |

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
