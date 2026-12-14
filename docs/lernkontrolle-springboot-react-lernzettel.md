# Lernhilfe zur schriftlichen LK – Spring Boot + React (inoffiziell)

> **Keine offiziellen LK-Lernziele:** Dieses Blatt basiert auf `docs/exercises/10-Exercise-build-the-be.md`, dem vorhandenen React-Frontend und der Code-Struktur. Falls das Lehrer-Lernzielblatt vorliegt, muss es separat damit abgeglichen werden.

## 1. Backend: HTTP, REST und Controller

- **Spring Boot:** startet den Java-Webserver; REST-Controller bieten Endpunkte an.
- **GET:** Daten lesen, z. B. `GET /accounts/{id}/balance`.
- **POST:** Aktion oder Ressource erstellen, z. B. `POST /accounts/savings`, `POST /accounts/{id}/deposit`.
- **JSON:** Datenformat zwischen Frontend und Backend.
- **HTTP 200:** erfolgreich gelesen/ausgeführt; **400:** ungültige Eingabe; **404:** Konto nicht gefunden.
- **@RestController:** verbindet HTTP-Routen mit Java-Methoden.
- **@RequestMapping, @GetMapping, @PostMapping:** legen Pfade und HTTP-Methoden fest.

**Prüfungsfrage:** Warum liefert ein unbekanntes Konto 404, aber ein unerlaubter Überzug 400?
**Antwort:** Bei 404 existiert die angeforderte Ressource nicht. Bei 400 ist die Anfrage fachlich ungültig.

## 2. Schichten und Dependency Injection

Weg einer Einzahlung: `React-Komponente → bankApi.js → AccountController → BankService → Bank/Kontomodell → JPA/H2`.

- **Controller:** HTTP-Ein-/Ausgabe, keine eigentlichen Bankregeln.
- **Service:** koordiniert Bankfunktionen und Persistenz.
- **Domäne:** `SavingsAccount`, `PromoYouthSavingsAccount`, `SalaryAccount` prüfen Fachregeln.
- **Repository/JPA:** speichert Daten in H2; `@Transactional` markiert Transaktionsgrenzen.
- **Dependency Injection:** Abhängigkeiten werden von Spring bereitgestellt; erleichtert Austausch und Tests.

**Prüfungsfrage:** Weshalb sollte der Controller nicht direkt die Singleton-Bank verändern?
**Antwort:** Trennung der Verantwortlichkeiten und zentrale Koordination/Persistenz im Service.

## 3. DTO, Validierung, CORS

- **DTO:** speziell für HTTP bestimmte Anfrage-/Antwortstruktur; interne Account-Klassen nicht direkt übertragen.
- **Validierung:** schützt vor falschen Daten (negative Einzahlung, unerlaubte Kreditlimite).
- **@RestControllerAdvice:** wandelt erwartete Exceptions in einheitliche JSON-Fehlermeldungen um.
- **CORS:** Browser-Schutzregel; Backend erlaubt das lokale Frontend von `http://localhost:5173`.
- **Zeitstempel:** vom HTTP-Format ISO-8601 in das Domänenmodell umwandeln.

**Prüfungsfrage:** Warum brauchen wir CORS, obwohl Port 5173 und Port 8080 beide localhost sind?
**Antwort:** Unterschiedliche Ports bedeuten unterschiedliche Origins.

## 4. Frontend: React, Vite, API-Client

- **Vite:** Entwicklungsserver und Build-Werkzeug.
- **React-Komponente:** kapselt einen Teil der UI.
- **useState:** lokaler Zustand, etwa Eingabefelder oder Meldungen.
- **useEffect:** Nebenwirkungen, z. B. neue Buchungen laden, wenn sich die Kontonummer ändert.
- **bankApi.js:** zentraler Ort für `fetch`; Komponenten greifen nicht direkt auf HTTP zu.
- **VITE_API_BASE_URL:** konfiguriert Backend-Adresse statt hartkodierter URL in Komponenten.
- **Lade-/Fehlerzustände:** zeigen dem Benutzer, ob eine Anfrage läuft oder gescheitert ist.

**Prüfungsfrage:** Warum gehört die CHF-200-Limite des Jugendkontos nicht nur ins Frontend?
**Antwort:** Frontend-Prüfungen lassen sich umgehen; verbindliche Geschäftsregeln gehören ins Backend.

## 5. Fachliche Bankregeln und Tests

- **Sparkonto:** kein Überzug.
- **Jugendsparkonto:** kein Überzug und maximal CHF 200 Auszahlungen im Monat.
- **Lohnkonto:** Überzug nur bis zur Kreditlimite.
- **Millirappen:** im Java-Code ist CHF 1.00 = 100000 interne Einheiten.
- **JUnit / MockMvc:** Domänen- und REST-Verhalten testen.
- **Vitest:** z. B. CHF-Konvertierung und Validierung im Frontend testen.
- **GitHub Actions (CI):** führt Tests nach Änderungen automatisiert aus.

**Prüfungsfrage:** Lohnkonto bei CHF −300 und Kreditlimite CHF −500: Darf man CHF 250 auszahlen?
**Antwort:** Nein, es ergäbe CHF −550 und überschritte die Kreditlimite.

## 6. Git und agile Sprints

- **Commit:** versionierter Änderungsschritt mit verständlicher Nachricht.
- **Branch:** getrennte Entwicklung, ohne `main` sofort zu verändern.
- **Pull Request:** Änderung vergleichen, prüfen und nach Review mergen.
- **Sprint:** kurze Arbeitsphase mit Ziel, Aufgabenverteilung, Umsetzung und Kontrolle.
- **CI:** automatisierte Prüfung hilft, fehlerhafte Änderungen früh zu erkennen.

**Prüfungsfrage:** Warum beweisen drei PRs allein keine durchgängige Sprintarbeit?
**Antwort:** Es fehlen damit weiterhin konkrete Nachweise von Planung, Durchführung, Review und Beteiligung zu jedem Sprint.

## Kurzquiz

1. Welche Rolle hat `AccountController` gegenüber `BankService`?
2. Was unterscheidet HTTP 400 und HTTP 404?
3. Warum verwendet das Backend DTOs?
4. Was ist CORS?
5. Was macht `useState`?
6. Warum befindet sich `fetch` in `bankApi.js`?
7. Wie viele interne Einheiten sind CHF 19.95?
8. Warum ist es wichtig, Backend-Regeln unabhängig vom Frontend zu testen?

**Lösungen:** 1 HTTP vs Geschäftskoordination; 2 ungültig vs nicht gefunden; 3 kontrolliertes JSON statt interne Objekte; 4 Browser-Origin-Regel; 5 speichert Zustand; 6 zentrale Kommunikation/SRP; 7 1'995'000; 8 Frontend kann umgangen werden.
