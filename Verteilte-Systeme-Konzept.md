# Cal-Culator — Projektdokumentation

## 1. Projektbeschreibung und geplantes Vorgehen (Dokumentation)

### Projektbeschreibung

Cal-Culator ist eine mobile Ernährungs-Tracking-App, die mithilfe von Künstlicher Intelligenz (OpenAI Vision) Mahlzeiten analysiert. Benutzer können ein Foto ihres Essens aufnehmen, und die App erkennt automatisch Kalorien, Makronährstoffe und Inhaltsstoffe. Zusätzlich bietet die App Allergie-Warnungen, Halal-Erkennung, Wasser- und Schritt-Tracking sowie ein Gamification-System mit XP, Levels und Badges.

### Geplantes Vorgehen

| Phase | Zeitraum | Beschreibung | Verantwortlich |
|-------|----------|--------------|----------------|
| Phase 1 | Woche 1–2 | Projektsetup, Docker-Compose, Datenbank-Design, CI/CD Pipeline | Alle |
| Phase 2 | Woche 3–4 | Auth Service, User Service, API Gateway mit JWT-Authentifizierung | Micha |
| Phase 3 | Woche 5–6 | Food Service (KI-Analyse, Lebensmittelsuche), Nutrition Service | Prashanth |
| Phase 4 | Woche 7–8 | Frontend (React Native), UI/UX-Design, Kamera-Integration | Samim |
| Phase 5 | Woche 9–10 | Gamification, Allergie/Halal-Erkennung, Stripe-Integration | Samim, Prashanth |
| Phase 6 | Woche 11–12 | Testing, Logging/Monitoring, Bugfixes, App Store Deployment | Alle |

### Teamaufteilung

| Mitglied | Verantwortungsbereich |
|----------|----------------------|
| **Samim** | Frontend-Entwicklung (React Native/Expo), UI/UX-Design, App Store Deployment, Projektleitung |
| **Prashanth** | Backend-Entwicklung (Food Service, Nutrition Service), Datenbank-Design, externe API-Integration |
| **Micha** | Auth Service, API Gateway, Sicherheit (JWT, OAuth), Stripe-Zahlungen, Testing & QA |

### Priorisierung bei Ausfall

Falls ein Teammitglied ausfällt:
- **Beibehalten:** Kernfunktionen (Meal-Tracking, KI-Analyse, Login)
- **Weggelassen:** Gamification (XP, Badges), erweiterte Animationen
- **Beibehalten:** Allergie-Warnungen, Halal-Erkennung, Pro-Abonnement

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
┌─────────────┐
│  Mobile App  │
│ (React Native)│
└──────┬──────┘
       │ HTTPS
       ▼
┌──────────────┐
│  API Gateway │
│   Port 8000  │
└──┬──┬──┬──┬──┘
   │  │  │  │  HTTP (synchron)
   ▼  ▼  ▼  ▼
┌────┐┌────┐┌────┐┌────┐
│Auth││User││Food││Nutr│
│8004││8001││8002││8003│
└─┬──┘└─┬──┘└─┬──┘└─┬──┘
  │     │     │     │
  ▼     ▼     ▼     ▼
┌─────────────────────────┐
│       RabbitMQ          │
│    (Message Broker)     │
└─────────────────────────┘
  │     │     │     │
  ▼     ▼     ▼     ▼
┌────┐┌────┐┌────┐┌────┐
│DB 1││DB 2││DB 3││DB 4│
└────┘└────┘└────┘└────┘
```

---

## 4. Authentifizierung und Sicherheit

### Zentrale Authentifizierung

Die Authentifizierung wird **zentral** über den **Auth Service** abgewickelt. Kein anderer Service implementiert eigene Login-Logik.

**Ablauf:**
1. Der Benutzer meldet sich über Google OAuth 2.0 an (Mobile App).
2. Die App sendet den Google-Token an `POST /auth/google` via API Gateway.
3. Der Auth Service validiert den Google-Token, erstellt/aktualisiert den Benutzer in der Datenbank und gibt einen **JWT-Token** zurück.
4. Alle weiteren Anfragen enthalten den JWT-Token im `Authorization: Bearer <token>` Header.
5. Das API Gateway leitet den Header an alle nachgelagerten Services weiter.
6. Jeder Service kann den JWT-Token selbstständig validieren (shared secret), ohne den Auth Service erneut aufrufen zu müssen.

### Sicherheitsaspekte

| Massnahme | Beschreibung |
|-----------|-------------|
| **JWT mit Ablaufzeit** | Tokens haben eine begrenzte Gültigkeit (24h). Nach Ablauf muss sich der Benutzer erneut anmelden. |
| **HTTPS** | Alle Kommunikation zwischen App und Backend erfolgt verschlüsselt über HTTPS. |
| **Passwort-Hashing** | Passwörter werden mit bcrypt gehasht gespeichert (für zukünftige Email/Passwort-Anmeldung). |
| **Input Validation** | Alle Eingaben werden serverseitig mit Pydantic-Modellen validiert. |
| **Rate Limiting** | API Gateway implementiert Rate Limiting, um Brute-Force-Angriffe zu verhindern. |
| **CORS** | Nur erlaubte Origins dürfen auf die API zugreifen (siehe Punkt 10). |
| **Secure Storage** | JWT-Tokens werden im Frontend mit expo-secure-store sicher auf dem Gerät gespeichert. |

---

## 5. Tests (Postman/Bruno)

Die Funktionalität aller Microservices wird mit **Postman** (oder Bruno) überprüft. Für jeden Service werden Collections erstellt:

### Auth Service Tests
| Test | Methode | Endpoint | Erwartetes Ergebnis |
|------|---------|----------|-------------------|
| Google Login | POST | /auth/google | 200 + JWT Token |
| Ungültiger Token | POST | /auth/google | 401 Unauthorized |
| Token Refresh | POST | /auth/refresh | 200 + Neuer Token |

### User Service Tests
| Test | Methode | Endpoint | Erwartetes Ergebnis |
|------|---------|----------|-------------------|
| Profil abrufen | GET | /profile | 200 + User-Daten |
| Profil aktualisieren | PUT | /profile | 200 + Aktualisierte Daten |
| Allergien setzen | PUT | /profile | 200 + Allergien gespeichert |
| Ohne Auth-Header | GET | /profile | 401 Unauthorized |

### Food Service Tests
| Test | Methode | Endpoint | Erwartetes Ergebnis |
|------|---------|----------|-------------------|
| Foto analysieren | POST | /analyze-food | 200 + Nährwerte, Allergiewarnungen |
| Lebensmittel suchen | GET | /food/search?query=apple | 200 + Ergebnisliste |
| Leere Suche | GET | /food/search?query= | 400 Bad Request |

### Nutrition Service Tests
| Test | Methode | Endpoint | Erwartetes Ergebnis |
|------|---------|----------|-------------------|
| Mahlzeit erstellen | POST | /meals | 201 + Meal-ID |
| Tagesübersicht | GET | /nutrition/daily | 200 + Kalorien, Makros |
| Mahlzeit löschen | DELETE | /meals/{id} | 200 + Bestätigung |
| Doppelte Löschung (Idempotenz) | DELETE | /meals/{id} | 200 (kein Fehler) |

---

## 6. Logging und Monitoring

### Logging-Strategie

Alle Microservices verwenden **strukturiertes Logging** im JSON-Format mit Pythons `logging`-Modul:

```json
{
  "timestamp": "2026-02-17T14:30:00Z",
  "service": "food-service",
  "level": "INFO",
  "message": "Food analysis completed",
  "request_id": "abc-123",
  "user_id": "user_456",
  "duration_ms": 2340
}
```

### Zentralisierter Log-Collector

Alle Log-Daten werden an einen **zentralen Logging-Dienst** weitergeleitet:

```
Auth Service    ──┐
User Service    ──┤
Food Service    ──┼──→  Zentraler Log-Collector  ──→  Log-Dashboard
Nutrition Service ┤
API Gateway     ──┘
```

- Jeder Service schreibt Logs im JSON-Format auf stdout.
- Docker Compose konfiguriert einen zentralen Log-Driver, der alle Container-Logs sammelt.
- Logs enthalten eine eindeutige `request_id`, um Anfragen über mehrere Services hinweg nachverfolgen zu können (Distributed Tracing).

### Monitoring

- **Health Checks:** Jeder Service bietet einen `GET /health` Endpoint, der den Status und die Datenbankverbindung prüft.
- **Metriken:** Response-Zeiten, Fehlerquoten und Anfragezahlen werden pro Service erfasst.

---

## 7. Datenbanken — Separate Datenbanken

Jeder Microservice verfügt über eine **eigene, separate Datenbank** (Database-per-Service Pattern):

| Service | Datenbank | Collections / Beschreibung |
|---------|-----------|---------------------------|
| **Auth Service** | `cal-culator_auth` | `sessions` — Aktive Sitzungen und Refresh-Tokens |
| **User Service** | `cal-culator_users` | `users` — Profile, Allergien, Halal-Präferenzen, Abonnements |
| **Food Service** | `cal-culator_food` | `food_cache` — Zwischengespeicherte Suchergebnisse, Analyse-Resultate |
| **Nutrition Service** | `cal-culator_nutrition` | `meals` — Mahlzeiten, `daily_nutrition` — Tageswerte, `progress` — XP, Streaks, Badges |

### Begründung

- **Lose Kopplung:** Jeder Service kann seine Datenbankstruktur unabhängig ändern.
- **Unabhängige Skalierung:** Services mit hohem Datenaufkommen (z.B. Nutrition Service) können separat skaliert werden.
- **Ausfallsicherheit:** Der Ausfall einer Datenbank betrifft nur den zugehörigen Service.

---

## 8. Konfiguration

### Umgebungsvariablen

Alle Microservices werden über **Umgebungsvariablen** konfiguriert. Keine Konfiguration ist hart codiert.

| Variable | Service | Beschreibung |
|----------|---------|-------------|
| `MONGODB_URI` | Alle | Verbindungs-URL zur MongoDB-Instanz |
| `JWT_SECRET` | Alle | Gemeinsames Geheimnis für JWT-Validierung |
| `GOOGLE_CLIENT_ID` | Auth Service | Google OAuth Client ID |
| `GOOGLE_CLIENT_SECRET` | Auth Service | Google OAuth Client Secret |
| `OPENAI_API_KEY` | Food Service | API-Key für OpenAI GPT Vision |
| `USDA_API_KEY` | Food Service | API-Key für USDA FoodData Central |
| `STRIPE_SECRET_KEY` | User Service | Stripe API-Key für Zahlungen |
| `RABBITMQ_URL` | Alle | Verbindungs-URL zum RabbitMQ-Server |
| `SERVICE_PORT` | Alle | Port, auf dem der Service lauscht |
| `LOG_LEVEL` | Alle | Logging-Stufe (DEBUG, INFO, WARNING, ERROR) |

### .env Datei (Beispiel)

```env
MONGODB_URI=mongodb://localhost:27017
JWT_SECRET=supersecretkey123
GOOGLE_CLIENT_ID=xxxx.apps.googleusercontent.com
OPENAI_API_KEY=sk-xxxx
USDA_API_KEY=xxxx
STRIPE_SECRET_KEY=sk_test_xxxx
RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672/
LOG_LEVEL=INFO
```

Docker Compose übergibt diese Variablen automatisch an die Container (via `env_file`).

---

## 9. Idempotenz

Mehrere Aufrufe derselben Operation führen zu **keinen unerwünschten Nebeneffekten**:

| Operation | Methode | Idempotenz-Strategie |
|-----------|---------|---------------------|
| Profil abrufen | GET /profile | Lesend — von Natur aus idempotent |
| Profil aktualisieren | PUT /profile | PUT ersetzt den gesamten Datensatz — gleiches Ergebnis bei Wiederholung |
| Mahlzeit erstellen | POST /meals | Jede Mahlzeit erhält eine eindeutige `meal_id`. Duplikat-Prüfung über `taken_at` + `user_id` Kombination innerhalb eines Zeitfensters (30 Sekunden). |
| Mahlzeit löschen | DELETE /meals/{id} | Erste Löschung entfernt die Mahlzeit. Weitere Aufrufe geben `200 OK` zurück (kein Fehler, da bereits gelöscht). |
| XP gutschreiben | Event: meal.logged | Idempotency-Key basierend auf `meal_id` — XP wird nur einmal pro Mahlzeit vergeben, auch bei mehrfacher Event-Zustellung. |
| Wasser hinzufügen | POST /water | Jeder Eintrag erhält eine eindeutige ID. Frontend sendet eine Client-generierte `request_id` mit, um Duplikate zu erkennen. |

### Implementierung

- **GET, PUT, DELETE** sind von Natur aus idempotent.
- **POST**-Anfragen verwenden eine Kombination aus Zeitfenster und eindeutigen IDs, um Duplikate zu verhindern.
- **RabbitMQ Events** verwenden eine `event_id`, die vom Consumer gespeichert wird — bereits verarbeitete Events werden ignoriert.

---

## 10. CORS — Cross-Origin Resource Sharing

CORS wird im **API Gateway** zentral konfiguriert. Die nachgelagerten Services müssen kein eigenes CORS implementieren, da alle Anfragen über das Gateway laufen.

### Konfiguration

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://cal-culator.app",
        "exp://localhost:8081",        # Expo Dev
        "http://localhost:19006",       # Expo Web
    ],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE", "PATCH"],
    allow_headers=["Authorization", "Content-Type"],
)
```

### Sicherheitsregeln

| Regel | Wert | Begründung |
|-------|------|------------|
| `allow_origins` | Whitelist | Nur explizit erlaubte Domains dürfen zugreifen. Kein Wildcard (`*`) in Produktion. |
| `allow_credentials` | True | Ermöglicht das Senden von JWT-Tokens im Header. |
| `allow_methods` | Explizite Liste | Nur benötigte HTTP-Methoden sind erlaubt. |
| `allow_headers` | Authorization, Content-Type | Nur benötigte Headers sind erlaubt. |

---

## 11. Docker-Compose

Die gesamte Umgebung wird mit **Docker Compose** aufgesetzt und gestartet. Ein einziger Befehl startet alle Services:

```bash
docker-compose up --build
```

### docker-compose.yml

```yaml
version: "3.8"

services:
  gateway:
    build: ./gateway
    ports:
      - "8000:8000"
    env_file: .env
    depends_on:
      - rabbitmq
      - auth-service
      - user-service
      - food-service
      - nutrition-service

  auth-service:
    build: ./auth_service
    ports:
      - "8004:8004"
    env_file: .env
    depends_on:
      - mongodb-auth
      - rabbitmq

  user-service:
    build: ./user_service
    ports:
      - "8001:8001"
    env_file: .env
    depends_on:
      - mongodb-users
      - rabbitmq

  food-service:
    build: ./food_service
    ports:
      - "8002:8002"
    env_file: .env
    depends_on:
      - mongodb-food
      - rabbitmq

  nutrition-service:
    build: ./nutrition_service
    ports:
      - "8003:8003"
    env_file: .env
    depends_on:
      - mongodb-nutrition
      - rabbitmq

  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"

  mongodb-auth:
    image: mongo:7
    volumes:
      - auth_data:/data/db

  mongodb-users:
    image: mongo:7
    volumes:
      - users_data:/data/db

  mongodb-food:
    image: mongo:7
    volumes:
      - food_data:/data/db

  mongodb-nutrition:
    image: mongo:7
    volumes:
      - nutrition_data:/data/db

volumes:
  auth_data:
  users_data:
  food_data:
  nutrition_data:
```

### Starten und Stoppen

```bash
# Gesamte Umgebung starten
docker-compose up --build

# Im Hintergrund starten
docker-compose up -d

# Stoppen
docker-compose down

# Stoppen und Daten löschen
docker-compose down -v
```

Jeder Service hat ein eigenes `Dockerfile` in seinem Verzeichnis, das die Python-Abhängigkeiten installiert und den FastAPI-Server startet.
