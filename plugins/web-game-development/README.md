# Web Game Development

> Browser games with Phaser 3 and Three.js: scenes, physics, animation, and tilemaps in 2D; scene setup, lighting, camera controls, a fixed timestep loop, and cannon-es physics in 3D.

## Overview

This plugin puts two chapters of this repo's manual in front of Claude while you work on a browser game:

- [Phaser 3 Integration Guide](https://github.com/HermeticOrmus/claude-code-game-development/blob/main/docs/08-game-engines/phaser-integration.md)
- [Three.js for Game Development](https://github.com/HermeticOrmus/claude-code-game-development/blob/main/docs/08-game-engines/three-js-games.md)

Every technical statement in the agent, the command, and the skill comes from those chapters. Where your question goes past them, the agent says so and points you to the library's own documentation.

## Install

```
/plugin marketplace add HermeticOrmus/claude-code-game-development
/plugin install web-game-development@claude-code-game-development
```

## Contents

### Agents

- **web-game-engineer** -- Designs, writes, and reviews Phaser 3 and Three.js games. Claude picks it when you work on Phaser scenes, Arcade or Matter.js physics, sprite animations, or Tiled tilemaps, or on a Three.js scene, lights, camera controls, game loop, or cannon-es physics.

### Commands

- **/web-game** -- `[phaser|three] [scaffold|scene|physics|tilemap|loop|review] <feature>`. Scaffolds a new game, writes a scene, sets up physics, wires a Tiled tilemap, writes a fixed timestep loop, or reviews existing code against the manual's pitfalls.

### Skills

- **web-game-development** -- Reference patterns with code: Phaser game config, scene lifecycle, Arcade and Matter.js physics, animations, tilemaps, mobile scaling, performance notes, and common mistakes; Three.js scene, camera, renderer, lights, meshes, camera controls, the fixed timestep loop, cannon-es physics sync, and a Three.js or Babylon.js table.

## How to call it

```
/web-game phaser scaffold a platformer with stars to collect and bombs to avoid
/web-game phaser tilemap load level1.json from Tiled and collide with the Platforms layer
/web-game three scaffold a third-person game with cannon-es physics
/web-game three loop move my update to a fixed timestep
/web-game review src/scenes/GameScene.ts
```

Or ask in plain words, for example "add Matter.js sensors to my Phaser scene" or "why do my Three.js shadows not show", and Claude routes to the agent or the skill by their descriptions.

## What it covers

- **Phaser 3**: installation and game config, Vite chunking, TypeScript config, scene lifecycle and scene changes, Arcade Physics, Matter.js, sprite sheets and atlases, animations, Tiled tilemaps, camera follow, project layout, mobile scaling and touch buttons
- **Three.js**: installation, scene, camera and renderer, lighting and shadows, geometry and materials, orbit, pointer lock and follow cameras, a fixed timestep loop, cannon-es physics, raycasting

## What it does not cover

- Babylon.js and PixiJS code. The manual has their own chapters; this plugin only carries the Three.js or Babylon.js comparison.
- Anything the two chapters do not hold, such as post-processing or custom shaders. The agent tells you when you reach that edge.
