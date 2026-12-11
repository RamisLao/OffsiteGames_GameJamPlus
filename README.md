# Buriti

A 2D exploration and deck-building game, made in **48 hours** for [GameJamPlus 2022](https://itch.io/jam/gamejamplus22/rate/1749505) by the team at **Offsite Games**. It won **second place in the regional phase** of the jam.

**[▶ Play it on itch.io](https://ssaannttiibb.itch.io/buriti)** (Windows)

![Card battle](https://img.itch.zone/aW1hZ2UvMTc0OTUwNS8xMDI5Mzg0My5wbmc=/original/i7PU00.png)

## The game

Mauarí's curse is coming true, and the sacred palm tree groves of the Tapuias are dying. You play as **Master Buriti**, the spirit the god Tupã chose to protect them. Explore the grove, fight enemies in turn-based card battles, and build the strongest deck to reclaim the hallowed grove.

The jam's theme was **Retell a Tale**, and the game is based on Brazilian folklore.

| | |
|---|---|
| ![Exploring the grove](https://img.itch.zone/aW1hZ2UvMTc0OTUwNS8xMDI5NDc2My5wbmc=/original/fgp3lz.png) | ![A battle in the grove](https://img.itch.zone/aW1hZ2UvMTc0OTUwNS8xMDI5NDk1MS5wbmc=/original/9BridO.png) |

## What I built

I was one of the two programmers, and I wrote most of the game's systems:

- **Deck-building:** the deck, hand, draw and discard piles, and mana.
- **Data-driven cards:** every card is a ScriptableObject that designers fill in from the Inspector: cost, rarity, damage, healing, block, card draw and discard, and status effects. Each option only shows its value fields when it's turned on, so the team could design new cards without touching code.
- **Turn-based combat:** turns, health and block, and the status effects (stun, exposed, protected, absorb and sapling).
- **Enemy AI:** enemies use cards too, from their own decks. Each turn they pick an action and **show their intent** before acting, so the player can plan around it.
- **The architecture:** systems talk to each other through ScriptableObject **event channels, shared variables and runtime sets** instead of direct references, so the whole team could work in the same project for 48 hours without breaking each other's scenes. This is the same approach I later turned into [Noys Comms](https://github.com/Noys-Studio/Noys-Comms).
- **Audio:** music and sound effects across the game.

## Team

| | |
|---|---|
| Santiago Bañuelos | Designer |
| David Klassen | Designer |
| Ramis Lao | Programmer |
| Angel Ornelas | Programmer |
| Jimena Fernandez | Artist |
| Aldrich | Artist |
| Monica Lyrae | Music & Sound FX |
| Héctor Escajadillo | Producer |

## Running the project

Open the project with **Unity 2021.3.11f1**. The code is in [`Assets/Scripts`](Assets/Scripts). It uses the Universal Render Pipeline, Cinemachine, the Input System and Odin Inspector.

**Odin Inspector is not included**, because it's a paid plugin. To open the project, import your own copy of [Odin Inspector](https://odininspector.com/) from the Asset Store first.

This is jam code, written in 48 hours: it's here as a record of the game, not as a polished codebase.

## Built with

Unity · C# · URP · Cinemachine · Odin Inspector
