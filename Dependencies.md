## Dependencies

### Analyse der Abhängigkeiten

Das Projekt besteht aus mehreren Software-Komponenten, die voneinander abhängig sind. Die wichtigsten Abhängigkeiten sind:

- **Frontend (React Native / Expo)**
  - Abhängig von Expo-Modulen wie `expo-camera`, `expo-router`, `expo-image-picker`
  - Abhängig von externen UI-Bibliotheken (z. B. `@expo/vector-icons`)
  - Abhängig von lokalen Utility-Modulen (z. B. `storage.ts` für LocalStorage)

- **Externe APIs**
  - Abhängigkeit zur **ChatGPT-API** für die Analyse von Bildern und Nährwerten
  - Verfügbarkeit und Antwortzeit der API beeinflussen direkt die App-Funktionalität

- **Persistenz**
  - Abhängigkeit zwischen App-Logik und **LocalStorage**
  - Optionale Abhängigkeit zu einer **UserData-Datenbank** für Benutzerprofile und Langzeitspeicherung

---

### Potenzielle Integrations- und Auslieferungsprobleme

Bei der Integration oder beim Deployment können folgende Probleme auftreten:

- Versionskonflikte zwischen React, React Native und Expo-Packages  
- Breaking Changes bei Updates von Expo oder Drittanbieter-Bibliotheken  
- Abhängigkeit von externer API-Verfügbarkeit (z. B. Rate Limits, Ausfälle)  
- Unterschiedliches Verhalten zwischen Entwicklungs-, Test- und Produktionsumgebung  
- Probleme bei Build- und Release-Prozessen (z. B. EAS Build Fehlschläge)

---

### Strategien zur Minimierung von Abhängigkeitsproblemen

Um Risiken durch Abhängigkeiten zu reduzieren, werden folgende Massnahmen eingesetzt:

- Verwendung fester Package-Versionen (`package-lock.json`) zur Sicherstellung reproduzierbarer Builds  
- Regelmässige, kontrollierte Updates von Abhängigkeiten  
- Trennung von Logik und externen Services (z. B. API-Zugriffe in separaten Modulen)  
- Fallback-Mechanismen bei API-Fehlern (z. B. Fehlermeldungen statt App-Absturz)  
- Automatisierte Tests im CI-Prozess zur frühzeitigen Erkennung von Integrationsproblemen  
- Nutzung von **EAS** für konsistente Build- und Deployment-Umgebungen  
