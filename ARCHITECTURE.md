# Cricket Battle — Architecture Overview

> Mobile-first, browser-based cricket game architecture. The diagram covers the current client experience and the documented boundary for an optional future multiplayer backend.

```mermaid
flowchart TD
    Player([Player])

    subgraph Client[Browser Client / PWA]
        UI[Responsive Web UI]
        PWA[PWA Shell<br/>Offline Cache + Install]
        Three[Three.js Stadium<br/>3D Pitch and Players]
        Game[Game Controller]
        Auction[Auction Module]
        Teams[Team Management]
        Match[Match Simulation<br/>Batting and Bowling]
        State[Local Game State]
        Storage[(Local Storage<br/>Progress and Settings)]
    end

    subgraph Backend[Optional Multiplayer Boundary]
        API[REST / WebSocket API]
        Room[Matchmaking and Rooms]
        Sync[Realtime State Sync]
        Store[(Cloud Persistence)]
    end

    CDN[Static Hosting / CDN]

    Player -->|Touch, keyboard, controls| UI
    Player -->|Install / use offline| PWA

    UI --> Game
    PWA --> CDN
    CDN -->|HTML, CSS, JS, assets| UI

    Three --> Game
    Game --> Auction
    Game --> Teams
    Game --> Match

    Auction --> State
    Teams --> State
    Match --> State
    State <--> Storage

    Game -->|Future multiplayer requests| API
    API --> Room
    API --> Sync
    Room --> Store
    Sync --> Store
    Store -->|Future state updates| API

    classDef client fill:#0b4f6c,stroke:#083344,color:#fff
    classDef gameplay fill:#f2a900,stroke:#9a6700,color:#111
    classDef backend fill:#5a4fcf,stroke:#332b85,color:#fff
    classDef player fill:#2e7d32,stroke:#1b4d1e,color:#fff

    class UI,PWA,Three,State,Storage client
    class Game,Auction,Teams,Match gameplay
    class API,Room,Sync,Store backend
    class Player player
```

## Component Summary

- **Browser Client / PWA:** Delivers the mobile-first interface and supports installable, cached gameplay.
- **Three.js Stadium:** Renders the 3D cricket environment, pitch, and player presentation.
- **Game Controller:** Coordinates navigation and the core gameplay loop.
- **Auction Module:** Manages player bidding and roster acquisition.
- **Team Management:** Handles squads, players, and team configuration.
- **Match Simulation:** Runs batting, bowling, scoring, and match-state logic.
- **Local Game State:** Keeps active-session and gameplay data synchronized between modules.
- **Local Storage:** Persists progress and settings on the player’s device.
- **Static Hosting / CDN:** Serves the deployable web assets.
- **Optional Multiplayer Backend:** Provides matchmaking, real-time synchronization, and cloud persistence when multiplayer is implemented.

## Architecture Notes

- The game is primarily a client-side application.
- The PWA shell can cache static assets for a reliable mobile and offline experience.
- Local storage is the current persistence boundary; network services are optional and not required for single-player use.
- Multiplayer features should remain behind an API boundary so the local and future cloud implementations can evolve independently.
