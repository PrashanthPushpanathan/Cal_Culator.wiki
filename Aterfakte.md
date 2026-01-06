## 3.3 Artefaktverwaltung

### Evaluierung geeigneter Artefakt-Repositorien

Für das Projekt wurde **GitHub** als Artefakt-Repository verwendet. Alternative Lösungen wie Nexus oder Artifactory wurden evaluiert, jedoch aufgrund des Projektumfangs und des zusätzlichen Betriebsaufwands nicht eingesetzt.

**Begründung für GitHub:**
- Bereits bestehende Plattform für Quellcode und CI/CD
- Direkte Integration in GitHub Actions
- Kein zusätzlicher Infrastruktur- oder Wartungsaufwand
- Zentrale Ablage von Code und Build-Artefakten
- Für den Projektzweck funktional ausreichend

---

### Versionierungsstrategie der Artefakte

Die Versionierung der Build-Artefakte erfolgt nach dem **Semantic Versioning (SemVer)**-Schema:

```MAJOR.MINOR.PATCH```

Die Versionsnummer ist eindeutig einem Code-Stand zugeordnet und wird konsistent für Builds und Artefakte verwendet.

---

### Artefaktstruktur

Pro Build wird **eine ZIP-Datei** erzeugt, welche alle relevanten Build-Ausgaben enthält:
```
build-artifact.zip
├── app-dev.apk
├── app-prod.apk
└── app-release.aab
```

**Beschreibung:**
- `app-dev.apk`: Entwicklungsvariante für interne Tests
- `app-prod.apk`: Produktionsnahe APK für manuelle Tests
- `app-release.aab`: Android App Bundle für den Google Play Store

Durch die Bündelung in einer ZIP-Datei sind alle Build-Varianten eines Releases eindeutig versioniert und gemeinsam verfügbar.

---

### Dokumentation der Artefakt-Verwaltung und Integration

**Genutzte Lösung:** GitHub Actions Artifacts

**Kurzbeschreibung:**  
Im CI/CD-Prozess werden die APK- und AAB-Dateien automatisch erstellt, in einer ZIP-Datei zusammengefasst und als Build-Artefakt in GitHub gespeichert.

**Retention-Policy:**  
- Artefakte werden nach **90 Tagen automatisch gelöscht**
- Reduktion des Speicherbedarfs
- Fokus auf aktuelle und relevante Builds

---

### Integrations-Checkliste

- [ ] Automatischer Build über CI/CD
- [ ] Erstellung von dev-APK, prod-APK und AAB
- [ ] Bündelung in einer ZIP-Datei
- [ ] Ablage als GitHub Actions Artefakt
- [ ] Versionierung nach SemVer
- [ ] Automatische Löschung nach 90 Tagen
