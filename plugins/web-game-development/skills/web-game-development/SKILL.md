---
name: web-game-development
description: "Phaser 3 and Three.js reference patterns for browser games: Phaser game config, scene lifecycle, Arcade and Matter.js physics, sprite sheet and atlas animations, Tiled tilemaps, and mobile scaling; Three.js scene, camera, renderer, lighting, materials, camera controls, a fixed timestep loop, and cannon-es physics sync. Use when writing or reviewing a Phaser 3 or Three.js game."
---

# Web game development pattern library

Reference patterns for browser games in Phaser 3 (2D) and Three.js (3D). Every pattern here is taken from two chapters of the manual, which hold the full examples, including a complete platformer and a complete third-person action game:

- Phaser: [docs/08-game-engines/phaser-integration.md](https://github.com/HermeticOrmus/claude-code-game-development/blob/main/docs/08-game-engines/phaser-integration.md)
- Three.js: [docs/08-game-engines/three-js-games.md](https://github.com/HermeticOrmus/claude-code-game-development/blob/main/docs/08-game-engines/three-js-games.md)

## Which library

| Need | Use |
|---|---|
| A 2D game with scenes, loader, physics, input, and sound provided | Phaser 3 |
| A custom 3D game where you write the structure yourself | Three.js |
| A complete, opinionated 3D engine with integrated physics and built-in scene management | Babylon.js (not covered by this skill) |

## Phaser 3

### Game config

```typescript
import Phaser from 'phaser';

const config: Phaser.Types.Core.GameConfig = {
  type: Phaser.AUTO, // WebGL if available, Canvas as the fallback
  width: 800,
  height: 600,
  parent: 'game-container',
  scale: {
    mode: Phaser.Scale.FIT,
    autoCenter: Phaser.Scale.CENTER_BOTH
  },
  physics: {
    default: 'arcade',
    arcade: { gravity: { y: 300 }, debug: false }
  },
  scene: [BootScene, GameScene]
};
```

With Vite, split Phaser into its own chunk:

```javascript
// vite.config.js
export default defineConfig({
  build: {
    rollupOptions: {
      output: { manualChunks: { phaser: ['phaser'] } }
    }
  }
});
```

### Scene lifecycle

| Method | When it runs | Put here |
|---|---|---|
| `init(data)` | Once, when the scene is created | Reset state; read the data passed by `scene.start` |
| `preload()` | Before `create` | `this.load.image`, `spritesheet`, `atlas`, `audio`, `tilemapTiledJSON` |
| `create()` | After loading | Game objects, animations, colliders, input, UI text |
| `update(time, delta)` | Every frame | Input checks, movement |
| `shutdown()` | When the scene shuts down | Destroy sprites, remove event listeners |

Change scene with `this.scene.start('GameScene', { difficulty: 'normal' })`; restart the current one with `this.scene.restart()`.

### Arcade or Matter.js

| Case | Choose |
|---|---|
| Platformer, shooter, pickups: simple and fast | Arcade Physics |
| Compound bodies, sensors, joints and springs: complex and realistic | Matter.js |

### Arcade Physics

```typescript
const platforms = this.physics.add.staticGroup();
platforms.create(400, 568, 'ground').setScale(2).refreshBody(); // refreshBody after scaling

this.player = this.physics.add.sprite(100, 450, 'player');
this.player.setBounce(0.2);
this.player.setCollideWorldBounds(true);

this.stars = this.physics.add.group({
  key: 'star',
  repeat: 11,
  setXY: { x: 12, y: 0, stepX: 70 }
});

this.physics.add.collider(this.player, platforms);            // physical response
this.physics.add.overlap(this.player, this.stars, this.collectStar, undefined, this); // detection only
```

Movement and jump in `update`:

```typescript
if (this.cursors.left.isDown) {
  this.player.setVelocityX(-160);
  this.player.anims.play('left', true);
} else if (this.cursors.right.isDown) {
  this.player.setVelocityX(160);
  this.player.anims.play('right', true);
} else {
  this.player.setVelocityX(0);
  this.player.anims.play('turn');
}

if (this.cursors.up.isDown && this.player.body!.touching.down) {
  this.player.setVelocityY(-330);
}
```

Take an object out of play with `disableBody(true, true)`; put it back with `enableBody(true, x, y, true, true)`. Stop everything with `this.physics.pause()`.

### Matter.js

```typescript
constructor() {
  super({
    key: 'MatterPhysicsExample',
    physics: { default: 'matter', matter: { gravity: { y: 1 }, debug: true } }
  });
}

create() {
  const player = this.matter.add.sprite(100, 100, 'player');
  player.setFriction(0.05);
  player.setBounce(0.2);
  player.setMass(5);

  // Sensor: collision detection without a physics response
  this.matter.add.rectangle(400, 300, 100, 100, { isSensor: true, isStatic: true });

  this.matter.world.on('collisionstart', (event: any) => {
    event.pairs.forEach((pair: any) => {
      const { bodyA, bodyB } = pair;
    });
  });

  // Constraint between a static anchor and a ball
  const anchor = this.matter.add.rectangle(400, 100, 20, 20, { isStatic: true });
  const ball = this.matter.add.sprite(400, 200, 'ball');
  this.matter.add.constraint(anchor, ball, 100, 0.5);
}
```

### Sprites and animation

```typescript
// preload
this.load.spritesheet('hero', 'assets/hero.png', { frameWidth: 64, frameHeight: 64 });
this.load.atlas('characters', 'assets/characters.png', 'assets/characters.json'); // more efficient

// create
this.anims.create({
  key: 'walk',
  frames: this.anims.generateFrameNumbers('hero', { start: 0, end: 7 }),
  frameRate: 10,
  repeat: -1 // loop
});

this.anims.create({
  key: 'mage-idle',
  frames: this.anims.generateFrameNames('characters', {
    prefix: 'mage-idle-', start: 0, end: 3, zeroPad: 2
  }),
  frameRate: 8,
  repeat: -1
});

const player = this.add.sprite(400, 300, 'hero');
player.play('walk');
player.on('animationcomplete-attack', () => player.play('walk'));
```

### Tilemaps (Tiled JSON)

```typescript
// preload
this.load.image('tiles', 'assets/tilesets/dungeon.png');
this.load.tilemapTiledJSON('level1', 'assets/tilemaps/level1.json');

// create
this.map = this.make.tilemap({ key: 'level1' });
const tileset = this.map.addTilesetImage('dungeon', 'tiles');
const platformLayer = this.map.createLayer('Platforms', tileset!, 0, 0);

platformLayer?.setCollisionByProperty({ collides: true });
// or by tile index: platformLayer?.setCollisionBetween(1, 100);

if (platformLayer) {
  this.physics.add.collider(this.player, platformLayer);
}

this.cameras.main.startFollow(this.player);
this.cameras.main.setBounds(0, 0, this.map.widthInPixels, this.map.heightInPixels);

const spawnPoint = this.map.findObject('Objects', obj => obj.name === 'Spawn');
if (spawnPoint) {
  this.player.setPosition(spawnPoint.x!, spawnPoint.y!);
}

const enemies = this.map.createFromObjects('Objects', { name: 'enemy', key: 'enemy' });
this.physics.world.enable(enemies);
```

### Camera feedback and UI

- Hit feedback: `this.cameras.main.shake(200, 0.01)` and `this.cameras.main.flash(200)`.
- Text: `this.add.text(16, 16, 'Score: 0', { fontSize: '32px', color: '#fff' })`, updated with `setText`.
- A text button: `.setOrigin(0.5).setInteractive({ useHandCursor: true })`, then `on('pointerdown', ...)`.
- Music: `this.sound.add('bgm', { loop: true, volume: 0.5 }).play()`; one-shot sounds: `this.sound.play('jump')`.

### Mobile

```typescript
const isMobile = /Android|iPhone|iPad|iPod/i.test(navigator.userAgent);

scale: {
  mode: Phaser.Scale.FIT,
  autoCenter: Phaser.Scale.CENTER_BOTH,
  width: isMobile ? 375 : 800,
  height: isMobile ? 667 : 600
}

// Touch control: a flag set while the button is held
this.add.image(50, 550, 'button-left')
  .setInteractive()
  .on('pointerdown', () => this.moveLeft = true)
  .on('pointerup', () => this.moveLeft = false);
```

### Phaser performance

1. Use texture atlases: combining images into atlases reduces draw calls.
2. Pool objects: reuse game objects instead of creating and destroying them.
3. Turn physics off for static objects that do not need it.
4. Keep particle counts conservative.
5. Use physics groups; they are more efficient than individual objects.

### Phaser common mistakes

| Mistake | Fix |
|---|---|
| Not cleaning up | Destroy sprites and remove event listeners in the scene's `shutdown` |
| Static physics object scaled without a refresh | Call `refreshBody()` after scaling a static physics object |
| Heavy logic in `create()` | Move heavy initialization to `preload()` or `init()` |
| Missing texture | Check that the asset key matches a loaded asset |
| Physics body sizing | Set a custom physics body size when sprite frames vary |

## Three.js

### Scene, camera, renderer

```typescript
import * as THREE from 'three';

this.scene = new THREE.Scene();
this.scene.background = new THREE.Color(0x87ceeb);
this.scene.fog = new THREE.Fog(0x87ceeb, 10, 100);

const aspect = window.innerWidth / window.innerHeight;
this.camera = new THREE.PerspectiveCamera(75, aspect, 0.1, 1000);
this.camera.position.set(0, 5, 10);
this.camera.lookAt(0, 0, 0);

this.renderer = new THREE.WebGLRenderer({ antialias: true });
this.renderer.setSize(window.innerWidth, window.innerHeight);
this.renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
this.renderer.shadowMap.enabled = true;
this.renderer.shadowMap.type = THREE.PCFSoftShadowMap;
container.appendChild(this.renderer.domElement);

window.addEventListener('resize', () => {
  this.camera.aspect = window.innerWidth / window.innerHeight;
  this.camera.updateProjectionMatrix();
  this.renderer.setSize(window.innerWidth, window.innerHeight);
});
```

### Lights

| Light | Use for |
|---|---|
| `AmbientLight` | Soft global illumination |
| `DirectionalLight` | The sun; set its shadow camera box and `shadow.mapSize` |
| `PointLight` | A torch or lamp |
| `SpotLight` | A flashlight; `angle`, `penumbra`, `decay`, `distance` |

```typescript
const sun = new THREE.DirectionalLight(0xffffff, 0.8);
sun.position.set(50, 100, 50);
sun.castShadow = true;
sun.shadow.camera.left = -50;
sun.shadow.camera.right = 50;
sun.shadow.camera.top = 50;
sun.shadow.camera.bottom = -50;
sun.shadow.mapSize.width = 2048;
sun.shadow.mapSize.height = 2048;
scene.add(sun);
```

The manual's shadow setup has three parts: the renderer's shadow map enabled, `castShadow` on the light, and `castShadow` or `receiveShadow` on the meshes.

### Meshes

```typescript
const geometry = new THREE.BoxGeometry(size, size, size);
const material = new THREE.MeshStandardMaterial({ color: 0x00ff00, metalness: 0.3, roughness: 0.7 });
const mesh = new THREE.Mesh(geometry, material);
mesh.castShadow = true;
mesh.receiveShadow = true;

// Ground
const ground = new THREE.Mesh(
  new THREE.PlaneGeometry(100, 100),
  new THREE.MeshStandardMaterial({ color: 0x3a8f3a, roughness: 0.9 })
);
ground.rotation.x = -Math.PI / 2;
ground.receiveShadow = true;

// Tiled texture
const texture = new THREE.TextureLoader().load(texturePath);
texture.wrapS = THREE.RepeatWrapping;
texture.wrapT = THREE.RepeatWrapping;
texture.repeat.set(4, 4);
```

### Camera controls

| Camera | Use |
|---|---|
| Orbiting third person | `OrbitControls` from `three/examples/jsm/controls/OrbitControls` with `enableDamping`, `minDistance`, `maxDistance`, `maxPolarAngle` |
| First person | `PointerLockControls` from `three/examples/jsm/controls/PointerLockControls`; call `controls.lock()` on click |
| Follow camera | Custom, below |

```typescript
const idealOffset = offset.clone();
idealOffset.applyQuaternion(target.quaternion);
idealOffset.add(target.position);

const t = 1 - Math.pow(0.001, deltaTime);
camera.position.lerp(idealOffset, t);

const lookAtPosition = target.position.clone();
lookAtPosition.y += 1;
camera.lookAt(lookAtPosition);
```

### Fixed timestep loop

```typescript
export class GameLoop {
  private lastTime = 0;
  private accumulator = 0;
  private readonly fixedDeltaTime = 1 / 60;
  private readonly maxSubSteps = 3;

  constructor(
    private updateCallback: (deltaTime: number) => void,
    private renderCallback: () => void
  ) {}

  public start() {
    this.lastTime = performance.now();
    this.loop();
  }

  private loop = () => {
    requestAnimationFrame(this.loop);

    const currentTime = performance.now();
    const deltaTime = Math.min((currentTime - this.lastTime) / 1000, 0.1);
    this.lastTime = currentTime;
    this.accumulator += deltaTime;

    let steps = 0;
    while (this.accumulator >= this.fixedDeltaTime && steps < this.maxSubSteps) {
      this.updateCallback(this.fixedDeltaTime);
      this.accumulator -= this.fixedDeltaTime;
      steps++;
    }

    this.renderCallback();
  };
}
```

### Physics with cannon-es

```typescript
import * as CANNON from 'cannon-es';

const world = new CANNON.World({ gravity: new CANNON.Vec3(0, -9.82, 0) });

const defaultMaterial = new CANNON.Material('default');
const contact = new CANNON.ContactMaterial(defaultMaterial, defaultMaterial, {
  friction: 0.3,
  restitution: 0.3
});
world.addContactMaterial(contact);
world.defaultContactMaterial = contact;

// Static ground
const groundBody = new CANNON.Body({ type: CANNON.Body.STATIC, shape: new CANNON.Plane() });
groundBody.quaternion.setFromEuler(-Math.PI / 2, 0, 0);
world.addBody(groundBody);

// Dynamic body for a mesh
const body = new CANNON.Body({ mass: 1, shape: new CANNON.Sphere(radius) });
body.position.copy(mesh.position as any);
world.addBody(body);

// Each update: step, then sync mesh to body
world.step(deltaTime);
mesh.position.copy(body.position as any);
mesh.quaternion.copy(body.quaternion as any);
```

| Body | Settings |
|---|---|
| Static obstacle | `mass: 0` |
| Player | `fixedRotation: true`, `linearDamping`, a `Cylinder` shape under a `CapsuleGeometry` mesh |
| Enemy | A `Sphere` shape matching the `SphereGeometry` radius |

### Picking and removal

```typescript
const raycaster = new THREE.Raycaster();
raycaster.setFromCamera(new THREE.Vector2(0, 0), camera); // screen center
const intersects = raycaster.intersectObjects(enemies.map(e => e.mesh));

// Remove from both worlds
scene.remove(enemy.mesh);
physicsWorld.removeBody(enemy.body);
```

### Three.js or Babylon.js

| Feature | Three.js | Babylon.js |
|---|---|---|
| Philosophy | Library (bring your own structure) | Complete engine (opinionated) |
| Physics | External (Cannon, Ammo) | Integrated |
| Scene management | Manual | Built-in |
| VR/AR | WebXR Device API | Built-in WebXR |
| Best for | Custom experiences | Complete games |

## Prompts from the manual

- `Create a Phaser 3 platformer game with player movement, jumping, collectibles, and enemies`
- `Add tilemap support to my Phaser game using Tiled JSON format`
- `Add touch controls for mobile support in my Phaser platformer`
- `Create a Three.js third-person game with physics and camera controls`
- `Add post-processing effects to my Three.js game`
