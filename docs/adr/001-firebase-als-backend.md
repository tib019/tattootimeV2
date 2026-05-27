# ADR-001: Firebase als Backend-Plattform

**Status:** Accepted  
**Datum:** 2025

## Kontext
Für die TattooTime Buchungs-App wird ein Backend benötigt, das Authentifizierung, Echtzeit-Datenspeicherung und Hosting kombiniert, ohne einen eigenen Server zu betreiben.

## Entscheidung
Firebase (Firestore, Firebase Auth, Firebase Hosting, Firebase Functions) wurde als vollständige Backend-Plattform gewählt.

## Abgewogene Alternativen
- **Supabase:** Gute Postgres-Alternative, aber weniger native React-Integration zu Projektstart
- **Custom Node.js Backend:** Mehr Kontrolle, aber deutlich höherer Betriebsaufwand
- **AWS Amplify:** Vergleichbarer Umfang, aber komplexere Konfiguration

## Konsequenzen
**Positiv:**
- Echtzeit-Updates in Firestore ohne polling
- Integrierte Authentication mit Google/Email
- Serverless Functions für Backend-Logik
- Kostenloser Einstiegstarif (Spark Plan)

**Negativ:**
- Vendor Lock-in bei Google/Firebase
- Firestore-Abfragen weniger flexibel als SQL
- Cold Starts bei Firebase Functions
