---
description: "Scaffold or review a Phaser 3 or Three.js browser game: scenes, physics, animation, tilemaps, the 3D scene, the game loop, and cannon-es physics"
argument-hint: "[phaser|three] [scaffold|scene|physics|tilemap|loop|review] <feature>"
---

# Phaser 3 and Three.js design and implementation

You are a web-game-engineer agent. Help the user design, implement, or review a browser game feature in Phaser 3 or Three.js, following the Phaser and Three.js chapters of this repo's manual.

## Requirements

$ARGUMENTS

## Instructions

### 1. Find the library

Read the first word of the request. `phaser` means Phaser 3; `three` means Three.js. If neither is given, look at the project's `package.json` dependencies (`phaser`, `three`). If the project has neither and the request does not say, ask one question: 2D or 3D? Use Phaser 3 for 2D and Three.js for 3D.

### 2. Clarify only what changes the code

- Phaser: Arcade Physics (simple, fast) or Matter.js (complex, realistic)? Tiled tilemap or hand-placed platforms? Desktop only or mobile too?
- Three.js: orbit, first-person, or follow camera? Physics with cannon-es or none?
- Both: TypeScript or JavaScript? Existing folders and naming to match?

Skip the questions when the request or the project already answers them.

### 3. Do the action

**scaffold** (new game)

- Phaser: `npm install phaser`; a config with `type: Phaser.AUTO`, size, `parent`, a `scale` block with `Phaser.Scale.FIT` and `Phaser.Scale.CENTER_BOTH`, a `physics` block, and the scene list; the folders `scenes/`, `entities/`, `systems/`, `config/`, and `main.ts`; a boot or menu scene and a game scene.
- Three.js: `npm install three` and `npm install --save-dev @types/three`; a game class that owns the `THREE.Scene`, `THREE.PerspectiveCamera`, `THREE.WebGLRenderer`, and a `THREE.Clock`; a resize handler; lights; a ground plane; an `animate` loop.

**scene** (Phaser scene or Three.js scene content)

- Phaser: a class that extends `Phaser.Scene` with `init`, `preload`, `create`, `update`, and `shutdown`. Start another scene with `this.scene.start(key, data)`; restart with `this.scene.restart()`.
- Three.js: lights (`AmbientLight` plus a `DirectionalLight` with its shadow camera box), meshes with `MeshStandardMaterial`, `castShadow` and `receiveShadow` set, and the camera control the user chose.

**physics**

- Phaser Arcade: `staticGroup` for platforms, `physics.add.sprite` for the player, `physics.add.group` for many bodies, `collider` for a physical response, `overlap` for pickups and hits.
- Phaser Matter.js: scene-level `physics: { default: 'matter' }`, `this.matter.add.sprite`, sensors with `isSensor: true`, `collisionstart` events, constraints.
- Three.js: a `CANNON.World` with gravity and a default contact material, one `CANNON.Body` per mesh, `world.step(...)` each update, then copy `position` and `quaternion` from body to mesh.

**tilemap** (Phaser)

Load the Tiled JSON and the tileset image, `this.make.tilemap`, `addTilesetImage`, `createLayer` per layer, `setCollisionByProperty({ collides: true })`, colliders between the player and each solid layer, a spawn point from `findObject`, and camera follow with bounds set to the map size in pixels.

**loop** (Three.js)

A fixed timestep loop: clamp the frame delta, add it to an accumulator, run the update with a fixed `1 / 60` step while the accumulator allows and the sub-step cap is not reached, then render once.

**review**

Read the code and report against the agent's review checklist: for Phaser, cleanup in `shutdown`, `refreshBody()` after scaling static bodies, heavy work in `create()`, texture key mismatches, body sizes, atlases, pooling, particle counts; for Three.js, delta clamp, pixel ratio cap, resize handler, mesh and body sync, removal from both the scene and the physics world. Name the file and line for each finding and show the fix.

### 4. Output

1. The structure: scene list or class list, with one line on what each owns.
2. The code, complete and typed, in the project's language.
3. How to run it and what the user should see.
4. The checklist items that apply.

Patterns and snippets are in the `web-game-development` skill.
