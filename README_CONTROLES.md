# Combat Game — Controles de PC y Consolas

## PC

| Acción | Control |
|---|---|
| Moverse | **W A S D** |
| Sprint / correr | **Shift izquierdo** |
| Golpear | **Clic izquierdo** |
| Shift Lock | **Ctrl izquierdo** |
| Abrir tienda | Botón **TIENDA** |
| Espectar después de morir | Botón **ESPECTAR** |
| Cambiar objetivo al espectar | Botones ◀ / ▶ |
| Seleccionar mapa | Clic en el mapa durante la votación |

## Xbox

| Acción | Control |
|---|---|
| Moverse | **Stick izquierdo** |
| Sprint / correr | **L3** (presionar stick izquierdo) |
| Golpear | **RT / R2** |
| Espectar anterior | **D-Pad izquierda** |
| Espectar siguiente | **D-Pad derecha** |
| Seleccionar mapa | Botón de selección de la interfaz |

> El Shift Lock se controla con **Ctrl izquierdo en PC**. En consola no se fuerza ese atajo de teclado; la cámara normal de Roblox queda disponible.

## PlayStation

| Acción | Control |
|---|---|
| Moverse | **Stick izquierdo** |
| Sprint / correr | **L3** (presionar stick izquierdo) |
| Golpear | **R2** |
| Espectar anterior | **D-Pad izquierda** |
| Espectar siguiente | **D-Pad derecha** |
| Seleccionar mapa | Botón de selección de la interfaz |

## Móvil

- **GOLPEAR:** botón táctil rojo.
- **SPRINT:** botón táctil de sprint.
- **ESPECTAR:** aparece cuando eres eliminado mientras la ronda continúa.
- **Selección de mapa:** toca uno de los mapas mostrados.

## Selección de mapas

Durante la preparación de cada ronda aparece el menú **SELECCIÓN DE MAPA**. Los jugadores pueden votar por uno de los mapas disponibles. El mapa con más votos será elegido; si hay empate, se selecciona aleatoriamente entre los empatados.

Los mapas deben estar en:

```text
Workspace
└── Maps
    ├── Neon Arena
    │   └── ArenaSpawns
    ├── Volcano
    │   └── ArenaSpawns
    ├── Cyber City
    │   └── ArenaSpawns
    ├── Ruinas
    │   └── ArenaSpawns
    └── Sky Temple
        └── ArenaSpawns
```

Cada `ArenaSpawns` debe contener Parts como `Spawn1`, `Spawn2`, etc.

## Interfaz

La interfaz muestra:

- **Vida:** barra de vida del personaje.
- **Stamina:** energía disponible para sprint y golpes.
- **FireCoins:** moneda del jugador.
- **Mapa:** mapa elegido para la ronda.
- **Tienda:** acceso a los objetos comprables.

## Configuración

En `Config.lua` puedes cambiar, entre otras cosas:

```lua
Config.MAP_VOTE_TIME = 10
Config.MAP_VOTE_OPTIONS = 4
Config.SPRINT_WALKSPEED = 24
Config.STAMINA_MAX = 100
```

> Las Tools de la tienda continúan ubicándose en `ServerStorage/ShopTools` y sus precios se configuran en `Config.SHOP_ITEMS`.


## DASH
- PC: Q
- Xbox: B
- PlayStation: Círculo
- Móvil: botón ⚡ DASH en la esquina inferior derecha
- Cooldown: 15 segundos
- El servidor valida el cooldown y la participación en la ronda.
