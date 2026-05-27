# Komponentendiagramm — TattooTimeV2

```mermaid
graph TB
    subgraph Client ["React Frontend (SPA)"]
        UI[UI-Komponenten]
        Router[React Router]
        Auth[Auth Context]
        Hooks[Firebase Hooks]
    end

    subgraph Firebase ["Firebase Backend"]
        FAUTH[Firebase Auth]
        FS[Firestore DB]
        FN[Firebase Functions]
        FH[Firebase Hosting]
    end

    subgraph iOS ["iOS App (Nativ)"]
        IOSApp[iOS Applikation]
    end

    UI --> Router
    UI --> Auth
    Auth --> FAUTH
    Hooks --> FS
    UI --> FN
    FH --> Client
    IOSApp --> FAUTH
    IOSApp --> FS
```
