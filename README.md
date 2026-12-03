# 🧭 AI Travel Planner – agent AI planujący podróże

Aplikacja webowa, w której użytkownik podaje cel podróży, termin, liczbę osób, budżet, preferencje i środek transportu, a **AI Agent** rozbija zadanie na mniejsze kroki, wywołuje narzędzia (tools) i zwraca kompletny plan wyjazdu: harmonogram dzień po dniu, mapę, kosztorys i możliwość modyfikacji planu w rozmowie.

> Przykład: *„Zaplanuj mi 4 dni w Barcelonie. Lubię architekturę, dobre jedzenie i plaże. Budżet 2500 zł bez lotów.”*

---

## Spis treści
1. [Zespół i podział ról](#1-zespół-i-podział-ról)
2. [Architektura](#2-architektura)
3. [Moduły aplikacji](#3-moduły-aplikacji)
4. [Narzędzia agenta (tools)](#4-narzędzia-agenta-tools)
5. [Zewnętrzne API](#5-zewnętrzne-api)
6. [Szczegółowy podział pracy](#6-szczegółowy-podział-pracy)
7. [Harmonogram (etapy)](#7-harmonogram-etapy)
8. [Kontrakty między osobami](#8-kontrakty-między-osobami)
9. [Struktura repozytorium](#9-struktura-repozytorium)
10. [Zasady pracy w zespole](#10-zasady-pracy-w-zespole)
11. [Uruchomienie](#11-uruchomienie)

---

## 1. Zespół i podział ról

| Osoba | Rola | Obszar odpowiedzialności | Moduły |
|---|---|---|---|
| **Osoba 1** | 🤖 AI / Agent Engineer | Główny agent, pętla tool-calling, prompty, planowanie harmonogramu, czat z asystentem | 3. AI Itinerary Planner, 6. AI Travel Assistant |
| **Osoba 2** | 🔌 Tools & Integrations | Implementacja narzędzi, integracje z zewnętrznymi API, logika budżetu i walut | 2. Destination Explorer, 5. Budget Manager |
| **Osoba 3** | 🖥️ Backend API & Frontend | REST API, baza danych, formularz, mapa, widoki planu i budżetu | 1. Trip Creator, 4. Interactive Map |

Każda osoba odpowiada też za **testy swojej części** i **fragment dokumentacji / prezentacji**.

---

## 2. Architektura

```
┌──────────────────────────┐
│   Frontend (React + Vite) │  Trip Creator · Mapa (Leaflet) · Plan dnia · Budżet · Czat
└────────────┬─────────────┘
             │ REST / JSON
┌────────────▼─────────────┐
│   Backend (FastAPI)       │  /trips · /trips/{id}/plan · /trips/{id}/chat
└────────────┬─────────────┘
             │
┌────────────▼─────────────┐        ┌──────────────────────────┐
│   Main AI Agent (LLM)     │◄──────►│   Tools (Python)          │
│   - analiza wymagań       │ tool   │   search_attractions      │
│   - plan działania        │ calls  │   get_weather · get_route │
│   - generowanie planu     │        │   convert_currency · ...  │
└────────────┬─────────────┘        └────────────┬─────────────┘
             │                                   │
      ┌──────▼──────┐                 ┌──────────▼───────────┐
      │ SQLite / DB │                 │ OpenTripMap, Open-Meteo,│
      │ (save_trip) │                 │ OSM/Nominatim, OSRM,   │
      └─────────────┘                 │ Frankfurter            │
                                      └────────────────────────┘
```

**Proponowany stack:** Python 3.11+, FastAPI, SQLite + SQLAlchemy, SDK wybranego LLM z obsługą tool calling, React + Vite, Leaflet (react-leaflet), pytest.

> Opcjonalnie: warstwę narzędzi można wystawić jako **serwer MCP**, dzięki czemu agent (lub dowolny klient MCP) korzysta z nich przez standardowy protokół. Wystarczy, że funkcje narzędzi będą czyste i niezależne od agenta (patrz sekcja 8).

---

## 3. Moduły aplikacji

| # | Moduł | Opis | Właściciel |
|---|---|---|---|
| 1 | **Trip Creator** | Formularz: cel, daty, liczba osób, budżet, preferencje, transport | Osoba 3 |
| 2 | **Destination Explorer** | Atrakcje, restauracje, muzea, miejsca mniej turystyczne, dopasowanie do zainteresowań | Osoba 2 |
| 3 | **AI Itinerary Planner** | Plan każdego dnia: kolejność, czas na atrakcje, przerwy, minimalizacja przejazdów | Osoba 1 |
| 4 | **Interactive Map** | Atrakcje, trasa zwiedzania, odległości, gastronomia i noclegi na mapie | Osoba 3 |
| 5 | **Budget Manager** | Szacowanie kosztów, podział na kategorie, przeliczanie walut, alert przekroczenia | Osoba 2 |
| 6 | **AI Travel Assistant** | Czat z agentem i modyfikacja planu (np. „drugiego dnia ma padać – zmień plan”) | Osoba 1 |

---

## 4. Narzędzia agenta (tools)

| Tool | Działanie | Źródło | Implementuje |
|---|---|---|---|
| `search_attractions` | Wyszukiwanie atrakcji turystycznych | OpenTripMap | Osoba 2 |
| `search_restaurants` | Wyszukiwanie restauracji i kawiarni | OSM (Overpass) | Osoba 2 |
| `get_weather` | Prognoza pogody | Open-Meteo | Osoba 2 |
| `get_route` | Trasy i odległości między punktami | OSRM | Osoba 2 |
| `convert_currency` | Przeliczanie walut | Frankfurter | Osoba 2 |
| `calculate_budget` | Kosztorys wyjazdu i kontrola budżetu | własna funkcja | Osoba 2 |
| `search_hotels` | Wyszukiwanie noclegów | OSM + mock cen | Osoba 2 |
| `search_flights` | Wyszukiwanie lotów | mock (JSON) | Osoba 2 |
| `generate_itinerary` | Generowanie harmonogramu dni | własna funkcja + LLM | Osoba 1 |
| `modify_itinerary` | Modyfikacja istniejącego planu | własna funkcja + LLM | Osoba 1 |
| `save_trip` | Zapis podróży do bazy | backend / DB | Osoba 3 |

---

## 5. Zewnętrzne API

| API | Zastosowanie | Klucz API |
|---|---|---|
| [OpenTripMap](https://dev.opentripmap.org/) | Atrakcje turystyczne | tak (darmowy) |
| [Open-Meteo](https://open-meteo.com/) | Prognoza pogody | nie |
| [OpenStreetMap / Nominatim / Overpass](https://wiki.openstreetmap.org/wiki/API) | Geokodowanie, restauracje, noclegi | nie (limity zapytań!) |
| [OSRM](https://project-osrm.org/) | Wyznaczanie tras | nie (publiczny demo-serwer) |
| [Frankfurter](https://www.frankfurter.app/) | Kursy walut (EBC) | nie |

> ⚠️ **Amadeus for Developers – nie używamy.** Portal self-service Amadeusa został wyłączony 17 lipca 2026 r. (klucze API dezaktywowane, zostało tylko płatne Enterprise). Dlatego `search_flights` i ceny w `search_hotels` na start działają na **danych mockowych** (pliki JSON z realistycznymi cenami). Wymianę na prawdziwe API można dodać później jako rozszerzenie – interfejs narzędzia się nie zmienia.

**Kolejność integracji:** atrakcje → pogoda → mapa/trasy → waluty → (później) loty i noclegi. Nie implementujemy rezerwacji.

---

## 6. Szczegółowy podział pracy

### 🤖 Osoba 1 – AI / Agent Engineer

**Cel:** agent, który z opisu użytkownika robi sensowny, wykonalny plan, korzystając z narzędzi.

- [ ] Wybór modelu LLM i konfiguracja SDK (klucz w `.env`)
- [ ] Pętla agenta: *prompt → tool call → wynik → kolejny krok → odpowiedź końcowa*
- [ ] Rejestr narzędzi: mapowanie schematów JSON (sekcja 8) na funkcje Pythona
- [ ] System prompt: analiza wymagań i plan działania w etapach
  - Etap 1 – zbieranie danych: `search_attractions`, `search_restaurants`, `get_weather`, `convert_currency`
  - Etap 2 – planowanie: `get_route`, `calculate_budget`, `generate_itinerary`
- [ ] `generate_itinerary` – układanie dni: grupowanie atrakcji wg odległości, czas zwiedzania, przerwy na posiłki, atrakcje „pod dachem” przy złej pogodzie
- [ ] `modify_itinerary` – zmiana planu na podstawie polecenia z czatu
- [ ] Walidacja odpowiedzi LLM (Pydantic) – plan zawsze w ustalonym formacie JSON
- [ ] Obsługa błędów narzędzi (timeout, brak danych) – agent nie może się „wysypać”
- [ ] Logowanie kroków agenta (które narzędzia, z jakimi argumentami) – przyda się do prezentacji
- [ ] Testy: scenariusze Rzym 5 dni / Barcelona 4 dni na zamockowanych narzędziach

**Deliverables:** `backend/agent/`, prompty, 3+ scenariusze testowe, opis działania agenta w dokumentacji.

---

### 🔌 Osoba 2 – Tools & Integrations

**Cel:** niezawodne, przetestowane narzędzia zwracające dane w ustalonym formacie.

- [ ] Wspólny klient HTTP (timeouty, retry, cache odpowiedzi np. w SQLite/plikach – oszczędza limity API)
- [ ] Geokodowanie miasta (Nominatim) → współrzędne dla pozostałych narzędzi
- [ ] `search_attractions` (OpenTripMap) – filtrowanie wg preferencji (`architecture`, `museums`, `beaches`, …), oznaczenie miejsc mniej turystycznych (niski `rate`)
- [ ] `search_restaurants` (Overpass) – restauracje/kawiarnie w promieniu od punktu
- [ ] `get_weather` (Open-Meteo) – prognoza dzienna + flaga „pogoda deszczowa”
- [ ] `get_route` (OSRM) – dystans i czas pieszo/autem między punktami, macierz odległości
- [ ] `convert_currency` (Frankfurter) – PLN ↔ EUR i inne
- [ ] `calculate_budget` – podział: transport / noclegi / jedzenie / atrakcje / rezerwa, wykrycie przekroczenia
- [ ] `search_hotels`, `search_flights` – wersje mock (JSON) z tym samym interfejsem co docelowe
- [ ] Testy jednostkowe każdego narzędzia (pytest + zamockowane odpowiedzi HTTP)

**Deliverables:** `backend/tools/`, `backend/tools/mocks/`, testy, tabela API z limitami w dokumentacji.

---

### 🖥️ Osoba 3 – Backend API & Frontend

**Cel:** użytkownik może przejść cały proces w przeglądarce: formularz → plan → mapa → budżet → czat.

**Backend:**
- [ ] Szkielet FastAPI, konfiguracja `.env`, CORS
- [ ] Modele bazy (SQLAlchemy): `Trip`, `ItineraryDay`, `Place`, `ChatMessage`
- [ ] Endpointy:
  - `POST /trips` – utworzenie podróży z formularza
  - `POST /trips/{id}/plan` – uruchomienie agenta
  - `GET /trips/{id}` – pobranie planu
  - `POST /trips/{id}/chat` – wiadomość do asystenta
  - `GET /trips` – lista zapisanych podróży
- [ ] `save_trip` – zapis/odczyt planu z bazy

**Frontend:**
- [ ] **Trip Creator** – formularz z walidacją (daty, budżet > 0, min. 1 osoba)
- [ ] Ekran ładowania z postępem pracy agenta („szukam atrakcji…”, „sprawdzam pogodę…”)
- [ ] **Widok planu** – zakładki dni, lista punktów z godzinami i opisem
- [ ] **Interactive Map** (Leaflet + OSM) – markery atrakcji, restauracji, noclegów; trasa dnia; odległości
- [ ] **Widok budżetu** – wykres podziału kosztów, alert przekroczenia
- [ ] **Czat z asystentem** – modyfikacja planu i odświeżenie widoku
- [ ] Lista zapisanych podróży

**Deliverables:** `backend/api/`, `backend/db/`, `frontend/`, zrzuty ekranu do dokumentacji.

---

## 7. Harmonogram (etapy)

| Etap | Czas | Osoba 1 (Agent) | Osoba 2 (Tools) | Osoba 3 (API/UI) |
|---|---|---|---|---|
| **0. Setup** | tydzień 1 | wybór LLM, prototyp pętli agenta | konta API, klient HTTP, geokodowanie | repo, szkielet FastAPI + React, CI |
| **1. MVP** | tyg. 2–3 | agent z 2–3 narzędziami, prosty plan | `search_attractions`, `get_weather`, `convert_currency` | formularz, `POST /trips`, `/plan`, prosty widok planu |
| **2. Planowanie** | tyg. 4–5 | `generate_itinerary`, walidacja JSON | `get_route`, `search_restaurants`, `calculate_budget` | mapa z trasą, widok budżetu, zapis do DB |
| **3. Asystent** | tyg. 6–7 | `modify_itinerary`, czat, scenariusz „pada deszcz” | mocki lotów i hoteli, cache | czat w UI, lista podróży, ekran postępu |
| **4. Finał** | tydzień 8 | testy scenariuszy, logi do demo | testy narzędzi, opis API | poprawki UI, zrzuty ekranu |
| **Wspólnie** | tydzień 8 | dokumentacja, prezentacja, demo end-to-end | | |

**Kamienie milowe:**
- ✅ **M1 (koniec tyg. 3):** Rzym, 5 dni → agent zwraca plan z atrakcjami i pogodą, widoczny w przeglądarce
- ✅ **M2 (koniec tyg. 5):** plan na mapie + kosztorys w PLN
- ✅ **M3 (koniec tyg. 7):** modyfikacja planu przez czat
- ✅ **M4 (tyg. 8):** gotowe demo i dokumentacja

---

## 8. Kontrakty między osobami

Żeby wszyscy mogli pracować równolegle, **w etapie 0 ustalamy formaty danych** i trzymamy je w `backend/schemas.py` (Pydantic). Osoba 1 i 3 do czasu gotowych narzędzi korzystają z mocków.

**Kontrakt narzędzia (Osoba 2 → Osoba 1):** każde narzędzie to czysta funkcja z typowanymi argumentami, zwracająca obiekt Pydantic, z docstringiem użytym jako opis dla LLM.

```python
def search_attractions(city: str, interests: list[str], limit: int = 20) -> list[Place]:
    """Wyszukuje atrakcje turystyczne w mieście dopasowane do zainteresowań."""
```

**Wspólne modele:**

```python
class Place(BaseModel):
    id: str
    name: str
    category: str            # attraction | restaurant | hotel | museum ...
    lat: float
    lon: float
    est_visit_min: int | None = None
    price_pln: float | None = None
    indoor: bool | None = None

class ItineraryItem(BaseModel):
    start: str               # "09:00"
    end: str                 # "11:00"
    place: Place
    note: str | None = None

class ItineraryDay(BaseModel):
    day: int
    date: str
    weather: str | None = None
    items: list[ItineraryItem]

class Budget(BaseModel):
    currency: str = "PLN"
    transport: float
    accommodation: float
    food: float
    attractions: float
    reserve: float
    total: float
    limit: float
    exceeded: bool

class TripPlan(BaseModel):
    trip_id: int
    destination: str
    days: list[ItineraryDay]
    budget: Budget
```

**Kontrakt agenta (Osoba 1 → Osoba 3):** `run_agent(trip_request) -> TripPlan` oraz `chat(trip_id, message) -> TripPlan` – backend tylko je wywołuje i zapisuje wynik.

---

## 9. Struktura repozytorium

```
ai-travel-planner/
├── backend/
│   ├── agent/            # Osoba 1 – pętla agenta, prompty, itinerary
│   │   ├── agent.py
│   │   ├── prompts.py
│   │   └── itinerary.py
│   ├── tools/            # Osoba 2 – narzędzia i integracje
│   │   ├── attractions.py
│   │   ├── weather.py
│   │   ├── routes.py
│   │   ├── currency.py
│   │   ├── budget.py
│   │   └── mocks/        # flights.json, hotels.json
│   ├── api/              # Osoba 3 – endpointy FastAPI
│   ├── db/               # Osoba 3 – modele i sesja bazy
│   ├── schemas.py        # WSPÓLNE – kontrakty danych
│   └── main.py
├── frontend/             # Osoba 3 – React + Vite + Leaflet
├── tests/
│   ├── agent/
│   ├── tools/
│   └── api/
├── docs/                 # dokumentacja, zrzuty ekranu, prezentacja
├── .env.example
└── README.md
```

---

## 10. Zasady pracy w zespole

- **Gałęzie:** `main` (zawsze działa) ← `dev` ← `feature/<osoba>-<opis>`, np. `feature/tools-weather`
- **Pull requesty:** każdy PR przegląda co najmniej jedna inna osoba; zmiany w `schemas.py` – wszyscy trzej
- **Commity:** `feat:`, `fix:`, `docs:`, `test:`, `refactor:`
- **Zadania:** GitHub Issues / Projects, etykiety `agent`, `tools`, `api`, `frontend`
- **Spotkania:** krótki sync 1–2× w tygodniu (co zrobione, co dalej, blokery)
- **Sekrety:** klucze tylko w `.env` (nigdy w repo), w repo `.env.example`
- **Definition of Done:** kod + testy + przegląd PR + krótki opis w `docs/`

---

## 11. Uruchomienie

```bash
# Backend
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp ../.env.example ../.env        # uzupełnij LLM_API_KEY, OPENTRIPMAP_API_KEY
uvicorn main:app --reload         # http://localhost:8000/docs

# Frontend
cd frontend
npm install
npm run dev                       # http://localhost:5173

# Testy
pytest -q
```

**`.env.example`**
```env
LLM_API_KEY=
LLM_MODEL=
OPENTRIPMAP_API_KEY=
DATABASE_URL=sqlite:///./travel.db
USE_MOCK_FLIGHTS=true
USE_MOCK_HOTELS=true
```
