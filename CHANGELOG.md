# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden hier dokumentiert.

Das Format orientiert sich an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
die Versionierung folgt [Semantic Versioning](https://semver.org/lang/de/).

## [Unveröffentlicht]

## [1.0.0] – 2026-09-14

Erste versionierte Fassung. Sie fasst den bisherigen Entwicklungsstand zusammen: 51 Commits seit 2025-06-17.

### Hinzugefügt

- Add admin role functionality and fix Firebase Functions deployment
- Add calendar view with appointment display and improved appointment service
- Add user registration and update AuthContext
- Implement booking functionality with email notifications
- Implement email notifications for admin appointments and fix permission issues
- Erweiterte Features (Materialverwaltung, Zahlung, Review, Kundenhistorie) im Admin-Dashboard sichtbar gemacht
- **admin:** gebuchte Tage im Kalender für Admins dynamisch farbig hervorgehoben

### Behoben

- Set working directory for npm commands in GitHub Actions workflow
- Add ls -la and use npm install in GitHub Actions workflow
- Pass Firebase API key to frontend build in GitHub Actions
- Inject Firebase API key directly into frontend build command
- Configure all Firebase env variables in GitHub Actions build
- Correct storageBucket in Firebase configuration
- Update MUI date-pickers version for compatibility
- Update MUI package versions for compatibility
- Update @mui/x-date-pickers to v6.19.0 for compatibility
- Correct DateCalendar import path and theme type in Calendar.tsx
- Correct @mui/material/styles import path in Calendar.tsx
- Correct ESLint tsconfig path in Cloud Functions
- Remove unused variables and fix ESLint errors in Calendar component
- allow mail collection writes for all users and service accounts (Trigger Email Extension)
- Feature-Routen mit Dummy-Daten für Review, Payment, Materialverwaltung und Kundenhistorie eingebunden
- letzte Linter-Fehler (Non-Null-Assertion & Chip-Color) beseitigt
- Admin sieht Kalender, Nutzer sehen freie Tage als Liste (Calendar-Komponente)
- **admin:** klassische Kalenderansicht für Admins mit Termin-Dialog wiederhergestellt
- security updates, improved README and documentation
- security - update vulnerable dependencies to safe versions
- clean up leading spaces in log strings after emoji removal
- **functions:** Privilege Escalation — oeffentliche Admin-Endpunkte entfernt

### Geändert

- Integrate tattootime directory into main repository and update dependencies
- Linter-Fehler behoben (CI Build Fix)
- remove AI-generated emojis from source and documentation Strip emojis from code comments, log statements and markdown headings across all source and documentation files. Reduces visual noise and removes obvious AI-generation markers.

### Dokumentation

- add professional README
- ADR, UML und SCOPE Dokumentation ergänzt (additiv)

### Weitere Änderungen

- Add Firebase CLI installation step to GitHub Actions workflow
- Update workflow to use npm install instead of npm ci
- Add package-lock.json for npm ci compatibility and fix ESLint warnings
- Implement appointment type, color coding, and client details in AdminAppointments component
- Move Firebase API key to environment variable
- Restrict mail collection writes to authenticated users only
- 🎉 TattooTime App - Vollständig analysiert, getestet und produktionsbereit! ✅ 8 erweiterte Features implementiert ✅ Alle Fehler behoben ✅ Sichere Pipeline konfiguriert ✅ 100% Test-Coverage
- Trigger redeploy via GitHub Actions (fix Firebase API key issue)
- Fix: Konsistenz, Navigation, TypeScript und Lint-Fehler für Admin- und Dashboard-Navigation
- Fix: Abbrechen-Buttons führen zum Dashboard, TypeScript-Lint-Fehler beseitigt, Navigation konsistent
- Fix: Admin-Erkennung verbessert, Debug-Ausgaben, Syntax/TS/Lint geprüft, Build erfolgreich
- Fix: Kalender- und Termin-Komponenten lint- und typesicher, Profile für Admins, MyAppointments-Widget, Profiledit, Firestore-Integration
- Fix: CI/ESLint useEffect-Dependency, finaler Lint/TS/Build-Check, ready for deployment
- Add comprehensive test suite: unit, functional, regression tests (35 tests passing)
- Add iOS SwiftUI app (Xcode-ready)

[Unveröffentlicht]: https://github.com/tib019/tattootimeV2/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/tib019/tattootimeV2/releases/tag/v1.0.0
