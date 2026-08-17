# CombatGame FIX6

## Cambios importantes
- Se corrigió el orden de creación de `IsPlayerAliveInRound`, `IsRoundActive` e `IsLMSActive`. Ahora existen antes de iniciar el ciclo de rondas.
- Se corrigió el respawn entre rondas: los jugadores muertos reciben un personaje nuevo antes de volver a la arena.
- El ganador por tiempo/LMS se decide por la vida actual; si queda uno, gana ese jugador.
- Se limpian sprint, estado de espectador y atributos al terminar una ronda.
- La estatua del ganador se crea de forma segura y no contiene Humanoid ni scripts activos.
- Se evita que jugadores que se unieron a mitad de ronda aparezcan como objetivos del espectador.
- Se inicializan también los jugadores que ya estaban conectados cuando arrancó `RoundManager`.
- Los RemoteEvents/Bindables se crean sin duplicarse.
- Se mantiene la tienda, inventario persistente, FireCoins, mapas y votación.

## Estructura
```text
ReplicatedStorage
└── Config (ModuleScript)

ServerScriptService
├── RoundManager
└── CombatHandler

ServerStorage
└── ShopTools
    ├── Katana
    └── ...

StarterPlayer
└── StarterPlayerScripts
    ├── CombatClient
    ├── AnimationController
    └── RoundGuiClient

Workspace
├── Maps
│   ├── Neon Arena
│   │   └── ArenaSpawns
│   └── ...
└── WinnerStatueSpawn (Part invisible/anchored)
```
