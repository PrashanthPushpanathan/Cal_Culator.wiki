# Umgebungsvariablen – Cal-Culator

## 1. Build-/CI-Umgebungsvariablen

### NODE_OPTIONS

| Feld                   | Wert/Info                                                                                   |
|------------------------|---------------------------------------------------------------------------------------------|
| Name                   | `NODE_OPTIONS`                                                                              |
| Zweck                  | Aktiviert `--openssl-legacy-provider` für Node 20, um Kompatibilität mit älteren Dependencies sicherzustellen. |
| Kategorie              | `build`, `ci`                                                                               |
| Secret                 | nein                                                                                        |
| Typ / Format           | string                                                                                      |
| Pflicht                | ja, im CI (sonst können Builds mit Node 20 fehlschlagen).                                   |
| Default                | kein Default, explizit im GitHub Actions Workflow gesetzt.                                  |
| Gültige Werte          | z.B. `--openssl-legacy-provider`, andere Node-Options möglich.                              |
| Umgebungen             | CI (GitHub Actions), für Branches `main`, `master`, `tempdev_pp`.                           |
| Ort der Definition     | `.github/workflows/React Native Android CI/CD.yml`, globaler `env:`-Block.                  |
| Verwendung im Build    | Gilt für alle Steps im Workflow (z.B. `npm ci`, `expo prebuild`, Gradle-Build).             |
| Owner                  | Projekt-Team *Cal-Culator*.                                                                 |
| Besonderheiten         | Workaround; kann entfallen, wenn alle Dependencies mit neueren OpenSSL-Versionen kompatibel sind. |

---

## 2. Runtime-bezogene Secrets / Konfiguration

### GPT_TOKEN

| Feld                     | Wert/Info                                                                                                                                              |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Name                     | `GPT_TOKEN`                                                                                                                                            |
| Zweck                    | API-Token zur Authentifizierung gegenüber dem GPT/LLM-Dienst, der von der App verwendet wird.                                                         |
| Kategorie                | fachlich: `runtime`; technisch: beim **CI-Build** genutzt, um `expo.extra.GptToken` in `app.json` zu setzen.                                          |
| Secret                   | ja                                                                                                                                                     |
| Typ / Format             | string, API-/Bearer-Token.                                                                                                                             |
| Pflicht                  | ja, sofern GPT-Funktionen in der App genutzt werden sollen.                                                                                            |
| Default                  | keiner – ohne gesetztes Token stehen GPT-Funktionen nicht zur Verfügung (App sollte das sauber abfangen).                                             |
| Gültige Werte            | Gültiges Token des verwendeten GPT/LLM-Anbieters.                                                                                                      |
| Umgebungen               | - **CI/Build (GitHub Actions)** – Secret wird dort gesetzt und in die gebaute `app.json` geschrieben.<br>- **lokal** – optional lokal als Env-Var, falls GPT-Funktionen beim lokalen Entwickeln getestet werden. |
| Ort der Definition       | - GitHub Actions: Repository → *Settings → Secrets and variables → Actions → Secrets* → `GPT_TOKEN`                                                    |
| Verwendung im Build (CI) | Im Workflow wird `app.json` vor dem Build per `jq` angepasst, z.B.:<br>`jq '.expo.extra.GptToken = env.GPT_TOKEN' app.json > temp.json && mv temp.json app.json` |
| Verwendung zur Laufzeit  | Die App liest den Wert aus `app.json` unter `expo.extra.GptToken` (z.B. via `Constants.expoConfig?.extra?.GptToken`).                                 |
| Persistenz               | Der Token-Wert wird im CI in die **Build-Artefakte** geschrieben (APK/AAB), aber **nicht** ins Git-Repository eingecheckt.                             |
| Owner                    | Projekt-Team, das die GPT-Integration verantwortet (*Cal-Culator*).                                                                                   |
| Besonderheiten           | - Darf nicht im Klartext im Repo stehen; Rotation erfolgt über GitHub Secrets.<br>- Da der Token im Client-Build landet, kann er theoretisch extrahiert werden → langfristig ggf. Backend-Proxy-Lösung statt direkter Token-Nutzung in der App prüfen. |
