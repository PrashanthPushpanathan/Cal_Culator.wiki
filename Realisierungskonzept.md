# Realisierungskonzept

## Systemübersicht

1. **Mobile App**
   - Hauptkomponente, mit der der Benutzer interagiert
   - Stellt die Benutzeroberfläche und die Funktionen der App bereit

2. **Benutzer**
   - Interagiert mit der App
   - Nimmt Bilder von Lebensmitteln auf und startet die Analyse

3. **Kamera**
   - Wird vom Benutzer verwendet, um Bilder von Lebensmitteln aufzunehmen

4. **ChatGPT (API)**
   - Schnittstelle zur Analyse der aufgenommenen Bilder
   - Verarbeitet Bilddaten und liefert eine Analyse (z. B. Nährwerte)

5. **UserData DB**
   - Datenbank zur Speicherung von Benutzerdaten
   - Enthält z. B. persönliche Informationen und gespeicherte Analysen

6. **LocalStorage**
   - Lokale Zwischenspeicherung der Bilder
   - Dient zur späteren Analyse oder zum erneuten Zugriff

---

## Architektur

Die Architektur des Systems ist in drei Schichten unterteilt: Präsentationsschicht, Applikationsschicht und Persistenzschicht.

### 1. Präsentationsschicht
- Umfasst die Benutzeroberfläche und die Interaktion mit dem Benutzer
- Enthält beispielsweise folgende Views:
  - Ziele-Übersicht
  - Kamera
  - Kalender
  - Anmeldeformular

### 2. Applikationsschicht
- Enthält die Geschäftslogik
- Aufgeteilt in folgende Pakete:
  - **Nahrungsverwaltung**
    - Verwaltet die Interaktion mit Lebensmittelfotos
    - Führt die Nährwertanalyse durch
  - **Kalender**
    - Verwaltet Tage
    - Speichert und verwaltet Nährwertdaten pro Tag
  - **Zielverwaltung**
    - Erstellt, bearbeitet und verfolgt Ziele
  - **Benutzerverwaltung**
    - Verantwortlich für Anmeldung und Registrierung
    - Verwaltung von Benutzerkonten

### 3. Persistenzschicht
- Enthält die Datenbankkomponenten zur langfristigen Speicherung
- Speichert unter anderem:
  - Goals
  - Accounts
  - Days
  - Nutrients

Das System folgt dem klassischen Drei-Schichten-Modell:
- **Präsentationsschicht:** Benutzerschnittstelle
- **Applikationsschicht:** Kapselt die Geschäftslogik
- **Persistenzschicht:** Verantwortlich für Datenspeicherung

---

## Sicherheit und Datenschutz

**Technologie:** OAuth 2.0 für Authentifizierung

### Authentifizierung & Autorisierung
- Nutzt JWT für sichere Nutzeranmeldungen
- Unterscheidet zwischen:
  - regulären Nutzern
  - Admins

### Verschlüsselung und Datensicherheit
- Alle gespeicherten Daten sind verschlüsselt
- Kommunikation zwischen App und Server erfolgt ausschliesslich über HTTPS
- Bilder werden nur temporär gespeichert und nach der Analyse gelöscht

---

## Benutzeroberfläche und Navigation

### 1. Login / Sign-up Bildschirm
- **Funktion:**
  - Der Benutzer kann sich hier anmelden oder ein neues Konto erstellen.
- **Navigation:**
  - Nach erfolgreichem Login oder Sign-up gelangt der Benutzer zum Heute-Bildschirm.

### 2. Heute Bildschirm (Heutiger Tag)
- **Funktion:**
  - Zeigt alle relevanten Daten des aktuellen Tages, z. B. Nährwerte der bereits aufgenommenen Mahlzeiten.
- **Navigation:**
  - Vom Heute-Bildschirm kann der Benutzer zu folgenden Bildschirmen navigieren:
    - Kalender
    - Ziele
    - Profil

### 3. Kalender Bildschirm (Tagesübersicht)
- **Funktion:**
  - Zeigt eine Übersicht über alle vergangenen Tage.
  - Zeigt die zugehörigen Mahlzeiten mit ihren Nährwerten.
  - Gibt dem Benutzer einen Überblick über vergangene Einträge.
- **Navigation:**
  - Vom Kalender kann der Benutzer:
    - Zu einem einzelnen Tag navigieren, um mehr Details zu den Mahlzeiten zu sehen.
    - Von dort aus zurück zum Heute-Bildschirm oder zu den Zielen wechseln.

### 4. Ziele Bildschirm
- **Funktion:**
  - Zeigt die Ziele des Benutzers im Zusammenhang mit Ernährung oder Gesundheit.
  - Stellt einen Überblick über Fortschritt und zugehörige Nährwerte bereit.
- **Navigation:**
  - Vom Ziele-Bildschirm kann der Benutzer:
    - Zum Profil
    - Zum Kalender
    - Zurück zum Heute-Bildschirm

### 5. Profil Bildschirm
- **Funktion:**
  - Der Benutzer kann persönliche Daten (z. B. Name, Alter, Gewicht) einsehen und bearbeiten.
- **Navigation:**
  - Vom Profil kann der Benutzer:
    - Zurück zum Heute-Bildschirm
    - Zu den Zielen wechseln

### 6. Kamera Bildschirm
- **Funktion:**
  - Ermöglicht es dem Benutzer, Fotos von Mahlzeiten zu machen.
  - Die aufgenommenen Bilder werden analysiert, um Nährwerte zu ermitteln.
- **Navigation:**
  - Nach der Aufnahme eines Fotos kann der Benutzer:
    - Zum Heute-Bildschirm zurückkehren
    - Zum Kalender wechseln, um die Nährwertdaten im Kontext der Tage zu sehen
    - Optional zu Zielen navigieren, um den Einfluss auf den Fortschritt zu sehen

---

### Zusammengefasste Navigation
- Login / Sign-up → Heute
- Heute → Kalender → Ziele → Profil → Kamera  
  (mit Rücknavigation zu den vorherigen Bildschirmen)
- Kamera → Heute oder Kalender (zur Anzeige und Analyse des aufgenommenen Bildes)

### Wichtige Merkmale der Benutzerschnittstelle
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

---

## Farben und Typografie

### Farbpalette

Die Farbpalette definiert die Haupt- und Akzentfarben der App und sorgt für Konsistenz im Design. Sie wird in allen UI-Komponenten verwendet, um eine einheitliche und benutzerfreundliche Benutzeroberfläche zu gewährleisten.

#### Primärfarben:

- **Hauptfarbe (Primärfarbe):**  
  - **Hex:** #FF5722  
  - **RGB:** rgb(255, 87, 34)  
  - **Verwendung:** Wird für Buttons, Header und Hauptaktionen verwendet.

- **Sekundärfarbe:**  
  - **Hex:** #4CAF50  
  - **RGB:** rgb(76, 175, 80)  
  - **Verwendung:** Wird für Bestätigungsmeldungen und positive Benachrichtigungen verwendet.

#### Akzentfarben:

- **Akzentfarbe 1:**  
  - **Hex:** #3F51B5  
  - **RGB:** rgb(63, 81, 181)  
  - **Verwendung:** Wird für Links, Icons und sekundäre Buttons verwendet.

- **Akzentfarbe 2:**  
  - **Hex:** #FFC107  
  - **RGB:** rgb(255, 193, 7)  
  - **Verwendung:** Wird für Benachrichtigungen und Call-to-Action-Elemente verwendet.

#### Hintergrundfarben:

- **Primärer Hintergrund:**  
  - **Hex:** #FFFFFF  
  - **RGB:** rgb(255, 255, 255)  
  - **Verwendung:** Wird als Hintergrundfarbe für den gesamten Hauptinhalt verwendet.

- **Sekundärer Hintergrund:**  
  - **Hex:** #F5F5F5  
  - **RGB:** rgb(245, 245, 245)  
  - **Verwendung:** Wird für sekundäre Bereiche wie Formulare und Karten verwendet.

#### Textfarben:

- **Primäre Textfarbe:**  
  - **Hex:** #212121  
  - **RGB:** rgb(33, 33, 33)  
  - **Verwendung:** Wird für den Haupttext verwendet.

- **Sekundäre Textfarbe:**  
  - **Hex:** #757575  
  - **RGB:** rgb(117, 117, 117)  
  - **Verwendung:** Wird für weniger wichtige Texte wie Labels oder Hilfetexte verwendet.

---

### Typografie

Die Typografie definiert die Schriftarten und deren Verwendung im gesamten Design. Sie sorgt für Lesbarkeit und Konsistenz auf allen Geräten und Bildschirmgrössen.

#### Primäre Schriftart:

- **Name:** Roboto  
- **Verwendung:** Wird für den gesamten Text im Hauptinhalt verwendet (Überschriften, Fliesstext, Buttons etc.).
- **Schriftstile:**  
  - **Regular** (normaler Text)  
  - **Bold** (fett für Überschriften und wichtige Hervorhebungen)  
  - **Italic** (kursiv für Zitate und besondere Betonungen)

#### Sekundäre Schriftart:

- **Name:** Arial  
- **Verwendung:** Wird für sekundäre Textelemente wie kleinere Beschriftungen, Fussnoten und Formulare verwendet.
- **Schriftstile:**  
  - **Regular**  
  - **Bold**

#### Schriftgrössen:

- **Hauptüberschrift (H1):**  
  - **Grösse:** 32px  
  - **Verwendung:** Wird für die Hauptüberschrift jeder Seite verwendet.

- **Unterüberschrift (H2):**  
  - **Grösse:** 24px  
  - **Verwendung:** Wird für sekundäre Überschriften und Abschnitte verwendet.

- **Fliesstext:**  
  - **Grösse:** 16px  
  - **Verwendung:** Wird für den Hauptinhalt und Beschreibungen verwendet.

- **Kleinere Texte (z.B. Fussnoten):**  
  - **Grösse:** 12px  
  - **Verwendung:** Wird für kleinere Texte wie Fussnoten und Hinweise verwendet.

#### Zeilenhöhe:

- **Standard:** 1.5  
- **Verwendung:** Wird für alle Texte verwendet, um ausreichenden Abstand zwischen den Zeilen zu gewährleisten und die Lesbarkeit zu verbessern.

---

### Anwendung der Farben und Typografie

- **Farben:** Die oben definierten Farben sollten in allen UI-Komponenten einheitlich angewendet werden. Primärfarben sollen für die wichtigsten Aktionen und visuelle Hervorhebungen verwendet werden, während Akzentfarben für Sekundärelemente genutzt werden.
- **Typografie:** Die Schriftarten und -grössen müssen in Übereinstimmung mit den Designrichtlinien verwendet werden, um Konsistenz zu gewährleisten und die Benutzerfreundlichkeit zu maximieren.


## 8. Technologiestack und Architektur

Die Anwendung basiert auf einer **Drei-Schichten-Architektur**, welche eine saubere Trennung von Darstellung, Logik und Datenhaltung ermöglicht.

### Architekturüberblick

- **Frontend**
  - Entwicklung mit **React Native**
  - Plattformübergreifend (iOS & Android)
  - Zuständig für UI und Benutzerinteraktion

- **Backend & Logik**
  - **Node.js**
  - Vermittelt zwischen App und KI-Analyse
  - Verantwortlich für Datenaufbereitung und Request-Handling

- **KI-Integration**
  - Nutzung der **OpenAI API (gpt-4.1-mini)**
  - Analyse von Bildern zur Erkennung von Mahlzeiten und Nährwerten

- **Datenhaltung**
  - **AsyncStorage**
  - Lokale, persistente Speicherung direkt auf dem Endgerät
  - Keine zentrale Cloud-Datenbank

---

## 9. Externe Abhängigkeiten

Zur Sicherstellung von Stabilität und Funktionalität werden folgende Libraries verwendet:

- **OpenAI SDK**
  - Kommunikation mit KI-Modellen zur Bildanalyse

- **Expo Camera**
  - Zugriff auf die Smartphone-Kamera

- **React Native AsyncStorage**
  - Lokale Speicherung strukturierter Daten

- **Expo FileSystem**
  - Speicherung und Verwaltung von Bilddateien

---

## 10. Datenmodell und Datenfluss (ERD & DSGVO)

### Datenmodell

Das System verwendet ein objektorientiertes Modell mit einer **1:1-Beziehung** zwischen Bild und Nährwerten.

- **PhotoItem**
  - `key` (ID)
  - `uri` (lokaler Dateipfad)
  - Eingebettetes `Nutrition`-Objekt

- **Nutrition**
  - `calories`
  - `protein`
  - `fats`
  - `carbs`

---

### Datenfluss

1. **Erfassung**
   - Benutzer nimmt ein Foto auf

2. **Analyse**
   - Bild wird als Base64 an die OpenAI API gesendet

3. **Verarbeitung**
   - API liefert ein JSON-Objekt zurück

4. **Persistenz**
   - Speicherung von Bildpfad und Nährwerten lokal

---

### DSGVO und ISDS

- Speicherung erfolgt ausschliesslich lokal auf dem Endgerät
- Keine zentrale Speicherung personenbezogener Daten
- DSGVO-konforme Verarbeitung
- Volle Datenkontrolle beim Benutzer

---

## 11. Datenverschlüsselung

Zum Schutz der Daten werden folgende Massnahmen eingesetzt:

- **Encryption in Transit**
  - HTTPS (TLS/SSL) für alle API-Kommunikationen

- **Encryption at Rest**
  - Nutzung der Sicherheitsmechanismen von iOS und Android
  - Erweiterte Verschlüsselung der lokalen Datenbank geplant

---

## 12. Sicherheitsrichtlinien

- **Minimierung der Angriffsfläche**
  - Keine zentrale Cloud-Datenbank
  - Reduziertes Risiko von Massendatenlecks

- **Authentifizierung**
  - Bearer Tokens für API-Aufrufe
  - Geplante OAuth 2.0 / JWT-Integration

- **Notfallplanung**
  - Wiederherstellung nach App-Abstürzen
  - Sicherung des letzten Zustands

---

## 13. Interface, Layout und Prototypen

- **Layout**
  - Screens: Heute, Kalender, Ziele, Profil
  - Zentraler Kamera-Button für schnellen Zugriff

- **Farben**
  - Hauptfarbe: `#FF5722`
  - Erfolgsmeldungen: `#4CAF50`

- **Typografie**
  - Schriftart **Roboto**
  - Optimiert für mobile Displays

---

## 14. Projektorganisation und Ressourcen

### Rollen

- **Auftraggeber**
  - Beat Walter

- **Projektleitung**
  - Micha Beyeler (Initialisierung)
  - Samim Aslan (Realisierung)

- **Entwicklungsteam**
  - Samim Aslan
  - Prashanth Pushpanathan
  - Micha Beyeler
  - Angel Villalba

---

### Ressourcen

- **Microsoft Teams**
  - Kommunikation

- **OneDrive**
  - Dokumentenablage

---

## 15. Risikoidentifikation

| Risiko | Kritikalität | Gegenmassnahme |
|------|-------------|---------------|
| Technische Hürden | Hoch | Frühzeitige Tests und Backups |
| Personalausfall | Mittel | Dokumentation und flexible Aufgabenverteilung |
| Keine Internetverbindung | Mittel | Offline-Zugriff auf lokale Daten |

---

## 9. Wartungsplan und Supportstruktur

### Wartung

- Regelmässige Updates nach Go-Live
- Anpassungen an neue iOS- und Android-Versionen
- Monitoring typischer Fehler

### Support

- **First-Level-Support**
  - Benutzerhandbuch mit Tipps

- **Technischer Support**
  - Dokumentierte Fehlercodes

---

## 16. Release-Planung
### Von wo?
* Ein Release kann darf nur vom `main`-Branch passieren.
* Eine preRelease darf von jedem Branch aus erstellt werden.

### Wer?
Nur Mitglieder aus unserem [Team](./Unser-Team) sind befugt einen Release zu erstellen.

`bei einem preRelease sind ausnahmen gestattet (z.B. für eine Demo-Version oder protoTypen Manuelle Tests)`

### Release Workflow
Nach einem Release wird automatisch eine passende APK und ggf. eine AAB Datei erstellt mit dem [Release-Workflow](./Workflows#build--attach-assets-on-release-publish).

### Naming 
#### Release
Cal-Culator_v`tagname`

#### preRelease
Cal-Culator_dev_v`tagname`

#### Tags
Tags sind immer nach [SemVer](https://semver.org/) bennant.

```
It’s common practice to prefix your version names with the letter v. Some good tag names might be v1.0.0 or v2.3.4.

If the tag isn’t meant for production use, add a pre-release version after the version name. Some good pre-release versions might be v0.2.0-alpha or v5.9-beta.3.
```

