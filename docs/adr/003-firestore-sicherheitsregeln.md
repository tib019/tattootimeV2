# ADR-003: Firestore Security Rules als Zugriffskontrolle

**Status:** Accepted  
**Datum:** 2025

## Kontext
Die App hat verschiedene Benutzerrollen (Admin/Tätowierer, Kunde). Datenzugriff muss serverseitig abgesichert werden.

## Entscheidung
Firestore Security Rules werden für rollenbasierte Zugriffskontrolle direkt in `firestore.rules` definiert.

## Abgewogene Alternativen
- **Firebase Functions als Proxy:** Alle Datenbankzugriffe durch serverseitige Functions leiten — sicherer aber langsamer
- **Custom claims via Admin SDK:** Ergänzend möglich, aber zu Beginn überdimensioniert

## Konsequenzen
**Positiv:**
- Zugriffskontrolle direkt bei der Datenbank ohne zusätzlichen Server-Hop
- Rules sind testbar mit Firebase Emulator
- Deklarative, lesbare Syntax

**Negativ:**
- Rules-Logik kann bei komplexen Anforderungen unübersichtlich werden
- Fehler in Rules sind schwer zu debuggen
