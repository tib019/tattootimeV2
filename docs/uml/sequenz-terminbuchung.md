# Sequenzdiagramm — Terminbuchungsflow

```mermaid
sequenceDiagram
    participant K as Kunde
    participant UI as React UI
    participant FS as Firestore
    participant FN as Firebase Functions
    participant T as Tätowierer

    K->>UI: Kalender öffnen
    UI->>FS: Verfügbare Termine abfragen
    FS-->>UI: Termine zurückgeben
    UI-->>K: Kalender anzeigen
    K->>UI: Termin auswählen & Formular ausfüllen
    UI->>FS: Buchung speichern
    FS-->>FN: Trigger onWrite
    FN->>T: Email-Benachrichtigung senden
    FN-->>K: Bestätigungs-Email senden
    FS-->>UI: Buchungsbestätigung
    UI-->>K: Erfolgsanzeige
```
