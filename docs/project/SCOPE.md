# Projektscope — TattooTimeV2

## Problem
Tätowierer verwalten Kundentermine manuell per Telefon, WhatsApp oder Papier. Das führt zu Doppelbuchungen, verpassten Terminen und hohem Verwaltungsaufwand.

## Lösung
TattooTimeV2 ist eine webbasierte (und iOS-kompatible) Buchungsplattform, auf der Kunden eigenständig Termine buchen können und Tätowierer ein Admin-Dashboard zur Verwaltung erhalten.

## In Scope
- Online-Terminbuchung über Kalenderoberfläche
- Benutzerregistrierung und -login (Firebase Auth)
- Admin-Dashboard für Tätowierer (Buchungsübersicht, Verfügbarkeit)
- Email-Benachrichtigungen bei Buchung/Stornierung
- Firestore-basierte Echtzeit-Datensynchronisierung
- Firebase Hosting (Web-Deployment)
- iOS-App (grundlegende Funktionalität)

## Out of Scope
- Zahlungsabwicklung / Online-Bezahlung
- Chat-Funktion zwischen Kunde und Tätowierer
- Portfolio-/Galerie-Funktion für Tattoo-Motive
- Multi-Standort-Verwaltung

## Technologie-Stack
| Schicht | Technologie |
|---------|-------------|
| Frontend | React, Firebase SDK |
| Backend | Firebase (Firestore, Auth, Functions) |
| Hosting | Firebase Hosting |
| Mobile | iOS (natives App-Projekt) |
| Sprache | JavaScript / TypeScript |
