# D.B.A: Despeñaperros Battle Arena

An auto-battler where legends from Andalusia and Castilla-La Mancha fight over Despeñaperros, the mountain pass between them. Pick a side, place your units and see who wins.

Made with Unity in November 2026 for the 9th Cultura Abierta jam. **[Play it in your browser](https://jorge-juma.itch.io/dba-despeaperros-battle-arena)**.

## The armies

- **Andalusia** hits harder but has less health and defence: Mono Careto, Saetón and Tragantía.
- **Castilla-La Mancha** takes more damage but hits softer: Martinico, Basilisco and Mano Negra.

Each side has three levels that get harder as you go.

## Controls

| Action | Input |
|---|---|
| Select / deselect a unit | Left click on its card |
| See unit info | Hover over a card |
| Buy and place the unit | Left click on the board |
| Rotate before placing (not commanders) | Mouse wheel or R |
| Remove a unit and get the money back | Right click on it |

Press the Fight button when you are ready.

## The code

The project is in `SampleProject`. [ARCHITECTURE.md](ARCHITECTURE.md) explains the base it is built on: an event bus, scene loading and level data in ScriptableObjects.

The combat AI is in `Assets/Scripts/AI`. Each squad picks the closest enemy squad and sticks with it while fighting, and each unit decides whether to move or attack four times per second. To see it working, turn on Gizmos in the editor: yellow lines are units moving to a target, and red lines are units attacking.

Made with Unity 6000.3.6f1.

## Team

- Jorge Jurado, Eduardo Yergas and Carlos Suárez: game design
- Martín do Río: UI programming
- Nacho Martí: AI, gameplay and integration programming
- Pablo Zapico: gameplay and integration programming
- Anabel Díaz: 3D and 2D art
- Enrique Vaquero: 3D art and rigging
- Edgar Obrador: technical art
- Alejandro Navarro: 3D animation
