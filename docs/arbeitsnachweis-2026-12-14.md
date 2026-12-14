# Nachweis der Projektarbeit – NewBank (Stand: 14.12.2026)

**Wichtig:** Dies ist eine Auswertung des tatsächlichen GitHub-Verlaufs, **kein nachträglich erstelltes Sprint-Protokoll**. Die Dauer einzelner Arbeitseinheiten (z. B. zwei Lektionen) lässt sich aus Git-Commits nicht beweisen.

## Beiträge der Gruppe

| Mitglied | Sichtbare eigene Commits | Belegbare Beispiele |
| --- | ---: | --- |
| Thanos Kalfopoulos | 46 | REST-/Frontend-Umsetzung, UI-Refactoring, Tests, Dokumentation (bis 07.12.) |
| Artem Semerenko | 10 | Jugendkonto implementiert (21.09.), Kontotypen und Tests (22.09.), Singleton-Test |
| Lav Patil | 7 | HTTP-Integrationstests (19.10.), JPA-Persistenz und Validierung (19.10.) |

Gezählt aus den **74 zuletzt abrufbaren Commits** auf `main`, inklusive 11 Commits des Lehrpersonen-Accounts `bbwlc` (nicht den drei Gruppenmitgliedern zugerechnet). Zählung nach angezeigtem Git-Author; die tatsächliche Teamarbeit im Unterricht kann davon abweichen.

### Konkrete Commits

- Artem: [Jugendsparkonto implementiert](https://github.com/tkalfo21/new-bank/commit/44e79246), [Kontotypen und Tests](https://github.com/tkalfo21/new-bank/commit/e19055fc), [Singleton-Test mit assertSame](https://github.com/tkalfo21/new-bank/commit/7eea6c95).
- Lav: [HTTP-Integrationstests](https://github.com/tkalfo21/new-bank/commit/e0222583), [Persistenz und Validierung](https://github.com/tkalfo21/new-bank/commit/aac2a919), [JPA-Wiederherstellung testen](https://github.com/tkalfo21/new-bank/commit/9e5c1bac).
- Thanos: [Frontend-Implementierung und Refactoring](https://github.com/tkalfo21/new-bank/commits/main/frontend/).

## Sichtbare Projektphasen (keine behaupteten 2-Lektionen-Sprints)

| Zeitraum | Technische Arbeit laut Git-History |
| --- | --- |
| 21.–22.09.2026 | Kontoarten, Jugendkonto, Tests, Singleton-Überprüfung (Artem) |
| 19.10.2026 | Backend-REST, Persistenz, Validierung und Integrationstests (u. a. Lav); [PR #1](https://github.com/tkalfo21/new-bank/pull/1) |
| 04.–16.11.2026 | Bank- und HTTP-Tests, React/Vite-Frontend, Komponentenstruktur (Thanos) |
| 23.11.2026 | Zusätzliche CHF-Grenzfälle und lesbarere Kreditlimitfehler; [PR #2](https://github.com/tkalfo21/new-bank/pull/2), [PR #3](https://github.com/tkalfo21/new-bank/pull/3) |
| 07.12.2026 | Frontend-Testanleitung und zusätzliche Betragsprüfungen; [PR #4](https://github.com/tkalfo21/new-bank/pull/4) |

## Agiles Vorgehen – ehrliche Einordnung

Es sind mehrere Entwicklungsphasen, Commits, Tests und PRs belegt. **Nicht lückenlos belegt** sind kurze Planungssitzungen, 2-Lektionen-Sprintziele, Reviews, Retrospektiven und die gleichmässige Gruppenbeteiligung am React-Frontend. Die vorhandenen vier PRs wurden über unterschiedliche Termine verteilt erstellt; ihre reine Anzahl ersetzt keinen Nachweis durchgängiger Sprintarbeit.

## Für die Abgabe / das Fachgespräch

- GitHub-Commits, PRs und grüne GitHub-Actions-Läufe als technische Nachweise zeigen.
- Jedes Mitglied erklärt nur die Änderungen, an denen es tatsächlich beteiligt war.
- Für durchgeführte Sprint-Meetings oder Aufgabenverteilungen **nur echte, vorhandene Belege** ergänzen.
- Kein Rebasing, Backdating oder Eintragen von scheinbar historischen Sprint-Protokollen zur Notenverbesserung.

## Aktuelle technische Verifikation

CI: [GitHub Actions](https://github.com/tkalfo21/new-bank/actions). Bei einer neuen Änderung ist der aktuelle Lauf erneut zu prüfen.
