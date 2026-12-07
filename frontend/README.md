# Frontend (Exercise 11)

React + Vite dient als Benutzeroberfläche für die REST-Schnittstelle aus dem Java-Spring-Boot-Projekt.

## Voraussetzungen
- Node.js LTS und npm
- Backend aus dem Projektverzeichnis gestartet (Port 8080)

## Start unter Windows / IntelliJ

Terminal 1 im Repository-Hauptordner:

```powershell
.\mvnw.cmd spring-boot:run
```

Terminal 2 im `frontend`-Ordner:

```powershell
cd frontend
npm install
npm run dev
```

Frontend im Browser: http://localhost:5173

`npm test` führt die automatisierten Umrechnungs-/Validierungstests mit Vitest aus.
`npm run build` prüft, ob das Frontend gebaut werden kann.

## Häufige Fehler
- **Backend nicht erreichbar:** Spring Boot im Repository-Hauptordner mit `./mvnw` (macOS/Linux) bzw. `.\mvnw.cmd` (Windows) starten und `http://localhost:8080/actuator/health` prüfen.
- **Ungültige Kontonummer (HTTP 404):** Eine zuvor erstellte Kontonummer verwenden.
- **Auszahlung abgelehnt (HTTP 400):** Kontoregeln beachten: Sparkonto nicht überziehen; Jugendsparkonto maximal CHF 200 monatlich auszahlen; Lohnkonto nur innerhalb seiner Kreditlimite überziehen.
- **CORS-Fehler im Browser:** Frontend über `http://localhost:5173` öffnen, Backend auf Port 8080 starten und `frontend/.env` kontrollieren.

## Technischer Prüfablauf
1. `npm test` und `npm run build` ausführen.
2. Einen neuen Account jeder Kontoart eröffnen und Saldo prüfen.
3. Sparkonto: CHF 500 einzahlen, CHF 200 auszahlen, Saldo CHF 300 überprüfen.
4. Jugendsparkonto: CHF 500 einzahlen, Auszahlung CHF 250 muss abgelehnt werden.
5. Lohnkonto mit Kreditlimite CHF −500: CHF 300 auszahlen (Saldo CHF −300); weitere CHF 250 müssen abgelehnt werden.
6. Unbekannte Kontonummer prüfen: API meldet HTTP 404.
7. In den Browser-Entwicklertools auf CORS-Fehler achten.

## Aufbau
- `src/api/bankApi.js`: Einziger Ort für HTTP-`fetch`-Aufrufe, Fehler aus dem Backend werden als Meldungen geworfen.
- `src/App.jsx`: Kleiner Einstiegspunkt, der das Dashboard lädt.
- `src/pages/Dashboard.jsx`: Koordiniert die Bankaktionen und Rückmeldungen.
- `src/components/`: Getrennte Komponenten für Kontoeröffnung, Bankgeschäfte, Übersicht, Buchungen und wiederverwendbare Meldungen.
- `src/utils/money.js`: Umrechnung CHF ↔ Millirappen (CHF 1.00 = 100000).
- `.env`: `VITE_API_BASE_URL=http://localhost:8080` (in React-Komponenten keine hartcodierte Backend-Adresse).
- `src/styles.css`: Responsives Layout ohne CSS-Framework.

## Manuelle Prüfung
1. Backend und Frontend starten.
2. Ein Sparkonto, ein Jugendsparkonto und ein Lohnkonto erstellen; jeweils unterschiedliche ID prüfen.
3. Eine Einzahlung tätigen und Saldo/Buchungen ansehen.
4. Zu viel Geld abheben: Backend-Fehler muss im Frontend erscheinen.
5. Falsche Kontonummer eingeben und Saldo prüfen: HTTP-404-Fehler wird angezeigt.
6. Im Browser mit F12 → Network kontrollieren: Aufrufe gehen an Port 8080, ohne CORS-Fehler.

**Wichtig:** Dies ist eine Demo-Anwendung ohne Anmeldung. Keine echten Bankdaten eingeben.
