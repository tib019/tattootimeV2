# ADR-002: React als Frontend-Framework

**Status:** Accepted  
**Datum:** 2025

## Kontext
Die Buchungs-App benötigt eine interaktive, komponentenbasierte UI für Kalenderansicht, Terminbuchung und Admin-Dashboard.

## Entscheidung
React (Create React App / Vite) wurde als Frontend-Framework gewählt.

## Abgewogene Alternativen
- **Vue.js:** Ähnlicher Ansatz, aber kleineres Ökosystem für Firebase-Integrationen
- **Next.js:** SSR wäre für eine Booking-App unnötig komplex
- **Vanilla JS:** Zu viel manueller Aufwand für State Management

## Konsequenzen
**Positiv:**
- Umfangreiches Ökosystem (react-firebase-hooks, react-router)
- Komponenten-Wiederverwendbarkeit für Kalender und Formulare
- Großes Community-Support

**Negativ:**
- Build-Komplexität (Webpack/Vite Konfiguration)
- Lernkurve für Firebase-React-Integration
