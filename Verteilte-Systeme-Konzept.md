# Cal-Culator — Projektdokumentation

## 1. Projektbeschreibung und geplantes Vorgehen (Dokumentation)

### Projektbeschreibung

Cal-Culator ist eine mobile Ernährungs-Tracking-App, die mithilfe von Künstlicher Intelligenz (OpenAI Vision) Mahlzeiten analysiert. Benutzer können ein Foto ihres Essens aufnehmen, und die App erkennt automatisch Kalorien, Makronährstoffe und Inhaltsstoffe. Zusätzlich bietet die App Allergie-Warnungen, Halal-Erkennung, Wasser- und Schritt-Tracking sowie ein Gamification-System mit XP, Levels und Badges.

### Geplantes Vorgehen

| Phase | Zeitraum | Samim | Prashanth | Micha | Bemerkung |
|-------|----------|-------|-----------|-------|-----------|
| Phase 1 | KW 09–10 | Splash Screen, Onboarding-Flow, Dark/Light Mode | Monolith in Microservices aufteilen, MongoDB-Setup, Food Service erstellen | Auth Service (separater Service), API Gateway Routing | |
| Phase 2 | KW 11–12 | Gamification-UI (XP, Levels, Badges, Animationen) | Nutrition Service, separate Datenbanken pro Service | JWT-Zentrale Authentifizierung, RabbitMQ-Setup | Samim: IPA (KW 11–13) |
| Phase 3 | KW 13–17 | Allergie/Halal-UI, Warnungen auf Meal Cards | RabbitMQ-Events, Allergie- & Halal-Erkennung (Backend) | User Service, Stripe-Integration, RabbitMQ-Events | Micha: IPA (KW 12–14), Prashanth: IPA (KW 14–15) |
| Phase 4 | KW 18–19 | UI/UX-Polish, Barcode-Scanner UI, Kalender-Screen | API-Caching, Performance-Optimierung, Idempotenz | Docker-Compose, CORS-Konfiguration, Logging-Setup | |
| Phase 5 | KW 20–21 | App Store Vorbereitung, Screenshots | Logging & Monitoring (zentralisiert), Bugfixes | Testing (Postman/Bruno), Sicherheits-Audit | |
| Phase 6 | KW 22–23 | App Store Deployment (iOS & Android) | Dokumentation (Technologien, Architektur) | Dokumentation (Konfiguration, Sicherheit), finale QA | |

### Teamaufteilung

| Mitglied | Verantwortungsbereich |
|----------|----------------------|
| **Samim** | Frontend-Entwicklung (React Native/Expo), UI/UX-Design, App Store Deployment, Projektleitung |
| **Prashanth** | Backend-Entwicklung (Food Service, Nutrition Service), Datenbank-Design, externe API-Integration |
| **Micha** | Auth Service, API Gateway, Sicherheit (JWT, OAuth), Stripe-Zahlungen, Testing & QA |

### Priorisierung bei Ausfall

Falls ein Teammitglied ausfällt:
- **Beibehalten:** Kernfunktionen (Meal-Tracking, KI-Analyse, Login), Allergie-Warnungen, Halal-Erkennung, Pro-Abonnement
- **Weggelassen:** Gamification (XP, Badges), erweiterte Animationen

Alle Teammitglieder dokumentieren ihren Code über Git, sodass Aufgaben bei Bedarf übernommen werden können.

---

## 2. Technologien — Auswahl und Begründung

| Bereich | Technologie | Begründung |
|---------|-------------|------------|
| **Frontend** | React Native + Expo + TypeScript | Plattformübergreifend (iOS & Android) mit einer einzigen Codebasis. TypeScript bietet Typsicherheit und bessere Wartbarkeit. Expo vereinfacht Build- und Deployment-Prozesse. |
| **Backend Framework** | FastAPI (Python) | Hohe Performance durch asynchrone Verarbeitung (ASGI). Automatische OpenAPI-Dokumentation. Python ermöglicht einfache Integration mit KI-Libraries. |
| **Datenbank** | MongoDB | Flexible, schema-lose Dokumentenstruktur eignet sich ideal für unterschiedliche Datenmodelle (Benutzerprofile, Mahlzeiten, Nährwerte). Horizontale Skalierbarkeit. |
| **Message Queue** | RabbitMQ | Zuverlässige asynchrone Kommunikation zwischen Microservices. Unterstützt Event-basierte Architektur. Bewährte Technologie mit guter Python-Integration (aio-pika). |
| **KI / Fotoanalyse** | OpenAI GPT-4 Vision API | State-of-the-Art Bilderkennung. Kann Lebensmittel, Portionsgrössen und Inhaltsstoffe aus Fotos erkennen. Keine eigene ML-Infrastruktur nötig. |
| **Lebensmitteldaten** | USDA FoodData Central API | Umfangreiche, offizielle Nährwertdatenbank der US-Regierung. Kostenlos und zuverlässig. Als Fallback: Open Food Facts API. |
| **Authentifizierung** | Google OAuth 2.0 + JWT | Google OAuth für benutzerfreundlichen Social Login. JWT-Tokens für zustandslose, zentrale Authentifizierung über alle Services hinweg. |
| **Zahlungsabwicklung** | Stripe API | Branchenführende Zahlungsplattform. Einfache Integration von Abonnements (Pro-Plan CHF 4.99/Monat). PCI-DSS-konform. |
| **Containerisierung** | Docker + Docker Compose | Konsistente Entwicklungsumgebung. Einfaches Aufsetzen aller Services mit einem einzigen Befehl. |
| **Deployment** | Railway (Backend), EAS Build (Frontend) | Railway bietet einfaches Cloud-Deployment für Python-Services. EAS Build ermöglicht Cloud-basierte iOS/Android-Builds ohne lokale Xcode-Installation. |
| **Logging** | Python logging + zentraler Log-Collector | Strukturiertes Logging (JSON-Format) wird an einen zentralen Dienst weitergeleitet. |

---

## 3. Microservices — Anzahl und Kommunikation

### Übersicht der Services

Es werden **5 Microservices** erstellt:

| Service | Port | Beschreibung |
|---------|------|-------------|
| **API Gateway** | 8000 | Zentraler Einstiegspunkt. Leitet Anfragen an die zuständigen Services weiter (Reverse Proxy). |
| **Auth Service** | 8004 | Authentifizierung: Google OAuth, JWT-Token-Erstellung und -Validierung, Login/Register. |
| **User Service** | 8001 | Benutzerprofilverwaltung, Einstellungen, Allergien, Halal-Präferenzen, Pro-Abonnement (Stripe). |
| **Food Service** | 8002 | KI-gestützte Fotoanalyse (OpenAI Vision), Lebensmittelsuche (USDA API), Barcode-Scanning. |
| **Nutrition Service** | 8003 | Mahlzeiten-CRUD, tägliche Nährwertberechnung, Wasser-/Schritt-Tracking, Gamification (XP, Levels, Badges). |

### Kommunikation

#### Synchrone Kommunikation (REST API)

Der API Gateway empfängt alle Anfragen vom Frontend und leitet sie per HTTP an den zuständigen Service weiter:

```
Mobile App → API Gateway → Auth Service      (POST /auth/login, POST /auth/google)
Mobile App → API Gateway → User Service      (GET/PUT /profile, POST /subscription)
Mobile App → API Gateway → Food Service      (POST /analyze-food, GET /food/search)
Mobile App → API Gateway → Nutrition Service  (POST /meals, GET /nutrition/daily)
```

Zusätzlich kommuniziert der Nutrition Service direkt mit dem Food Service, wenn eine Fotoanalyse während der Mahlzeitenerstellung benötigt wird.

#### Asynchrone Kommunikation (RabbitMQ)

Für Event-basierte Kommunikation wird RabbitMQ als Message Broker eingesetzt:

| Event | Producer | Consumer | Beschreibung |
|-------|----------|----------|-------------|
| `user.registered` | Auth Service | User Service | Neues Benutzerprofil wird automatisch erstellt |
| `user.login` | Auth Service | Nutrition Service | Login-Streak wird aktualisiert |
| `meal.logged` | Nutrition Service | User Service | XP wird dem Benutzer gutgeschrieben |
| `meal.analyzed` | Food Service | Nutrition Service | Analyseergebnis wird an Meal angehängt |
| `subscription.changed` | User Service | Alle Services | Pro-Status wird synchronisiert |

### Architekturdiagramm

```
┌───────────────┐
│   Mobile App  │
│ (React Native)│
└───────┬───────┘
        │  HTTPS
        ▼
┌──────────────────────┐
│     API Gateway      │
│      Port 8000       │
└───┬────┬────┬────┬───┘
    │    │    │    │   HTTP (synchron)
    ▼    ▼    ▼    ▼
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│ Auth │ │ User │ │ Food │ │ Nutr │
│ 8004 │ │ 8001 │ │ 8002 │ │ 8003 │
└─┬─┬──┘ └─┬─┬──┘ └─┬─┬──┘ └─┬─┬──┘
  │ │      │ │      │ │      │ │
  │ │      │ │      │ │      │ │
  │ ▼      │ ▼      │ ▼      │ ▼
  │┌──────┐│┌──────┐│┌──────┐│┌──────┐
  ││ DB 1 │││ DB 2 │││ DB 3 │││ DB 4 │
  │└──────┘│└──────┘│└──────┘│└──────┘
  │        │        │        │
  │        │        │        │
  ▼        ▼        ▼        ▼
┌───────────────────────────────┐
│            RabbitMQ           │
│         (Message Broker)      │
└───────────────────────────────┘

```

