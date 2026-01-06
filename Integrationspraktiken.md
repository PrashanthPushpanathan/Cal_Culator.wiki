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