```markdown
## 4.4 Integrationspraktiken (CI/CD)

Dieses Projekt verwendet Continuous Integration (CI) und – wo sinnvoll – Continuous Delivery (CD), um eine hohe Codequalität und eine reproduzierbare Build‑Pipeline sicherzustellen. Die folgenden Richtlinien gelten für alle Teammitglieder.

---

### 4.4.1 Continuous Integration (CI)

**Ziel:** Jede relevante Änderung im Repository wird automatisch gebaut und geprüft, um Integrationsfehler frühzeitig zu erkennen.

**Technologie:**  
- CI-System: GitHub Actions  
- Konfiguration: `.github/workflows/*.yml`

**Auslöser (Triggers):**

- **Pull Requests** auf den Hauptentwicklungszweig (z. B. `main`/`develop`)
- **Pushes** auf definierte Branches (z. B. `main`, `develop`, Feature-Branches)

**Typischer CI-Workflow (vereinfacht):**

1. **Checkout des Codes**  
   - `actions/checkout` holt den aktuellen Stand des Repositories.

2. **Set-up der Build-Umgebung**  
   - Installation der benötigten Java-/Android-/Node-Versionen (z. B. via `actions/setup-java`, `actions/setup-node`).
   - Setzen von Umgebungsvariablen und Zugriff auf Secrets (z. B. API-Keys, Signing-Infos).

3. **Abhängigkeiten installieren**  
   - `npm install` oder `yarn install` im Projektroot.

4. **Qualitätssicherung**  
   - Linter/Formatter (z. B. `npm run lint`).
   - Unit- und ggf. Integrationstests (z. B. `npm test` oder projektspezifische Befehle).

5. **Build**  
   - Android-Build mit Gradle im `android`-Verzeichnis, z. B.:
     - `./gradlew :app:assembleDebug` (Entwicklungs-Build)
     - optional `./gradlew :app:assembleRelease` (Release-Build)
   - Erzeugte Artefakte (APKs, Bundles) werden als GitHub Actions Artifacts gespeichert.

6. **Ergebnis**  
   - Jeder Job zeigt klaren Status: ✅ erfolgreich / ❌ fehlgeschlagen.
   - Bei Fehlern wird der Build abgebrochen; die Logs dienen als Grundlage zur Fehleranalyse.

---

### 4.4.2 Continuous Delivery (CD)

**Ziel:** Möglichst automatisierte Bereitstellung von lauffähigen Artefakten auf Test- oder Produktivumgebungen.

Aktueller Stand in diesem Projekt (anpassen, falls ihr mehr macht):

- **Automatisierte Artefakt-Erstellung**  
  - Bei bestimmten Branches/Tags werden APKs automatisch gebaut und als Artifacts bereitgestellt (z. B. `app-dev-debug.apk`).
- **Manuelle Verteilung**  
  - Die Verteilung auf Tester oder Stores (z. B. Upload zu einem internen Tester-Portal oder Google Play) erfolgt derzeit manuell auf Basis der erzeugten Artefakte.

Optional (falls eingerichtet, hier ergänzen):

- **Automatischer Upload** zu Testkanälen (z. B. Firebase App Distribution, Play Store Internal Track).
- **Release-Management** anhand von Git-Tags (z. B. `v1.0.0` triggert Release-Workflow).

---

### 4.4.3 Best Practices für Integration

Um die CI/CD-Pipeline effektiv zu nutzen, gelten folgende Regeln:

1. **Kleine, häufige Commits**
   - Änderungen in überschaubaren Einheiten committen.
   - So lassen sich Fehler schneller zuordnen und Builds bleiben übersichtlich.

2. **Pull-Request-Prinzip**
   - Änderungen auf Feature-Branches entwickeln.
   - PRs gegen `main`/`develop` erstellen.
   - CI muss für den PR **grün** sein, bevor gemergt wird.

3. **Roter Build = höchste Priorität**
   - Schlägt der CI-Build fehl, wird das **sofort** analysiert und behoben.
   - Keine weiteren Features auf einen Branch pushen, solange der Build rot ist.

4. **Gleiche Umgebung lokal und im CI**
   - Lokale Builds möglichst nah an der CI-Umgebung halten (Java-/Node-/Gradle-Versionen).
   - Wo möglich, dieselben npm/Gradle-Skripte lokal ausführen wie im CI.

5. **Konfiguration über Code**
   - Build-Konfigurationen (Gradle, npm-Skripte, Linter-Regeln etc.) werden versioniert im Repo gehalten.
   - Änderungen an Build-/CI-Konfiguration (z. B. `.github/workflows/*.yml`, `android/build.gradle`, `android/app/build.gradle`) erfolgen ebenfalls per PR.

6. **Secrets und sensible Daten**
   - Keine Secrets (Passwörter, API-Keys, Keystore-Passwörter) im Git-Repo.
   - Verwendung von GitHub Secrets für alles, was vertraulich ist.
   - Dokumentation, welche Secrets im CI verwendet werden (Name, Zweck), aber nicht deren Werte.

---

### 4.4.4 Sicherstellen, dass alle Teammitglieder die Praktiken kennen

Damit alle im Team die Integrationspraktiken verstehen und anwenden:

- **Dokumentation im Repo**  
  - Diese Sektion (`4.4 Integrationspraktiken`) ist Teil der offiziellen Projekt-Dokumentation (z. B. in `README.md` oder `docs/integration.md`).
- **Onboarding**  
  - Neue Teammitglieder erhalten bei Projektstart einen Hinweis auf:
    - CI/CD-Konventionen,
    - relevante Workflow-Dateien in `.github/workflows`,
    - Standard-Build- und Testbefehle.
- **Regelmässige Anpassung**  
  - Änderungen an CI/CD (z. B. neue Jobs/Checks) werden:
    - kurz im Team kommuniziert,
    - hier dokumentiert (Was wird geprüft? Wann läuft der Job?).

---

### 4.4.5 Überblick: Dateien & Pfade

- **GitHub Actions Workflows**:  
  - `.github/workflows/*.yml` – beschreibt, wann und wie Builds/Tests laufen.
- **Android Build-Konfiguration**:  
  - `android/build.gradle` – Root-Konfiguration für das Android-Projekt.  
  - `android/settings.gradle` – Definition der Module und Plugins (React Native, Expo).  
  - `android/app/build.gradle` – App-spezifische Build-Konfiguration (Plugins, `android {}`, Dependencies).

Diese Struktur stellt sicher, dass die Integration reproduzierbar, transparent und für alle Teammitglieder nachvollziehbar ist.
```