# Pong

A one-file Pong for the browser: you play the left paddle with W and S, the computer plays the right one, and the first side to reach 5 points wins. The whole game is [`index.html`](index.html): HTML5 Canvas and plain JavaScript, 475 lines with comments, no library, no build step and no network request.

It is the game that [Build Your First Game in 10 Minutes](../../../docs/01-getting-started/first-game-in-10-minutes.md) builds. The four prompts of that tutorial were given to Claude Code in order, and [`PROMPTS.md`](PROMPTS.md) lists them with what each one changed.

## How to run it

Open `index.html` in a browser, for example by double-clicking it. The address bar then shows a `file://` address.

A local server is not needed: the page asks for nothing but itself. The tutorial uses a local server because it is the habit you will want for bigger games; this file works without one.

It was checked in headless Chromium 152 on Linux. It has not been checked in Firefox or Safari.

## Controls

| Key | What it does |
|-----|--------------|
| W / S | Move your paddle up / down |
| SPACE | Start the game from the start screen |
| P | Pause and resume |
| M | Mute and unmute the sound |
| R | Start a new game from the victory screen |

Sound starts with your first key press, because a browser does not let a page play sound before the user has done something.

## What you can learn from it

- How a game loop separates updating the game from drawing it, and why the update runs in fixed steps.
- How to keep all game state in a few plain objects.
- How to read the keyboard for held keys (movement) and for single presses (start, pause, mute, restart).
- How to test a circle against a rectangle, and how to stop one touch from counting twice.
- How a very small rule set gives an opponent that tracks the ball and still loses points.
- How a state value (`'start'`, `'playing'`, `'paused'`, `'gameover'`) decides what updates and what is drawn.
- How to draw a gradient, a glow, a motion trail and particles with the Canvas 2D API.
- How to make sound effects with the Web Audio API and no audio file.

## Architecture

The script in `index.html` has seven parts, in this order, each under a `// ----- Name -----` comment: Setup, State, Sound, Input, Update, Render, Game loop. Nothing is hidden in a class or a module. Every function reads and writes the same few objects.

### State

All state lives in plain objects and two arrays at the top of the script:

| Name | What it holds |
|------|---------------|
| `player` | The left paddle: `x`, `y`, `width`, `height`, `speed` (6 pixels per step), `score` |
| `ai` | The right paddle, with the same fields and `speed` 4 |
| `ball` | `x`, `y`, the velocity `dx` and `dy`, `radius`, and `speedFactor` (1 at the serve, up to 2) |
| `game` | `state`, `goalSteps` (steps left to show "GOAL!"), `winner` (the victory text), `muted` |
| `audio` | `ctx`, the `AudioContext`, or `null` until the first key press |
| `keys` | Which keys are held down right now, by lower-case name |
| `trail` | The last 12 positions of the ball |
| `particles` | The sparks from paddle hits, each with a position, a velocity and a `life` from 1 down to 0 |

The numbers that tune the game are constants at the top of Setup (`PADDLE_HEIGHT`, `BALL_START_DX`, `SPEED_UP_PER_HIT`, `MAX_SPEED_FACTOR`, `WIN_SCORE`, `AI_DEAD_ZONE` and the rest), so you can change the feel of the game without reading the functions.

### Game loop

`gameLoop(now)` is called by `requestAnimationFrame` once per screen refresh. It does not move the game once per call. It adds the time since the last call to a counter, `unsimulated`, and runs `update()` once for every 1/60 second in that counter. Then it calls `render()` once.

```javascript
while (unsimulated >= STEP) {
  update();
  unsimulated -= STEP;
}
render();
requestAnimationFrame(gameLoop);
```

This is a fixed time step. All speeds in the file are in pixels per step, and a step is always 1/60 second, so the ball crosses the field in the same time on a 60 Hz screen and on a 144 Hz screen. The time added per call is capped at 0.25 second, so a tab that was in the background does not run hundreds of steps at once when you come back to it.

`update()` does one step. It returns at once unless `game.state` is `'playing'`, which is how the start screen, the pause and the victory screen freeze the game with one line. While playing it calls `updatePlayer()`, `updateAI()`, then `updateBall()` and `updateTrail()`, then `updateParticles()`. While "GOAL!" is on screen (`game.goalSteps` above 0) the ball and the trail are skipped: the ball waits in the center for 60 steps and the paddles can still move.

### Input

One `keydown` listener and one `keyup` listener keep `keys` up to date. `updatePlayer()` reads `keys['w']` and `keys['s']` on every step, so the paddle moves for as long as a key is held.

The `keydown` listener also handles the keys that act once per press: SPACE, P, M and R. It ignores the repeats that the browser sends while a key is held (`e.repeat`), and it calls `startAudio()` first. Each of these keys checks `game.state` before it acts: SPACE only works on the start screen, P only switches between `'playing'` and `'paused'`, R only works on the victory screen. M works in every state.

### The AI

`updateAI()` is five lines of logic:

```javascript
const aiCenter = ai.y + ai.height / 2;
if (aiCenter < ball.y - AI_DEAD_ZONE) {
  ai.y += ai.speed;
} else if (aiCenter > ball.y + AI_DEAD_ZONE) {
  ai.y -= ai.speed;
}
```

The paddle moves its center toward the height of the ball. Two things make it beatable:

- **The dead zone.** It does not move while the ball is within 20 pixels of its center, so it does not line up exactly.
- **The speed.** It moves 4 pixels per step. A ball that leaves the very edge of your paddle moves between 5 and 10 pixels per step up or down, depending on how fast the rally has become, so a steep return outruns it.

It does not predict where the ball will be. It only looks at where the ball is now, also while the ball moves away from it.

### Collision

`updateBall()` moves the ball by its velocity and then checks three things in order.

**Walls.** If the ball crosses the top or the bottom edge, it is put back inside the field and its vertical direction is set (not flipped): `Math.abs(ball.dy)` at the top, `-Math.abs(ball.dy)` at the bottom. Setting the direction means a ball that is still past the edge on the next step cannot flip back and stick to the wall.

**Paddles.** `ballHitsPaddle(paddle)` tests a circle against a rectangle. It finds the point of the paddle that is closest to the center of the ball, by clamping the ball's `x` and `y` to the paddle's sides, and reports a hit when that point is closer than the radius:

```javascript
const nearestX = Math.max(paddle.x, Math.min(ball.x, paddle.x + paddle.width));
const nearestY = Math.max(paddle.y, Math.min(ball.y, paddle.y + paddle.height));
const distX = ball.x - nearestX;
const distY = ball.y - nearestY;
return distX * distX + distY * distY <= ball.radius * ball.radius;
```

The left paddle is only tested while the ball moves left, and the right paddle only while it moves right. Without that guard, a ball that overlaps a paddle for two steps would bounce twice and pass through it.

`bounceOffPaddle(paddle, direction)` sends the ball back. Where the ball hit decides the angle: `hitPosition` is -1 at the top edge of the paddle, 0 at its center and +1 at the bottom edge, and the new vertical speed is `hitPosition * MAX_BOUNCE_DY * ball.speedFactor`. Each hit multiplies `speedFactor` by 1.05, up to 2, so a long rally gets faster and a point resets it. At full speed the ball moves 10 pixels per step sideways, less than the 30 pixels of paddle width plus ball diameter, so it cannot jump over a paddle between two steps.

**Goals.** A ball that is fully past the left edge is a point for the AI, and past the right edge a point for the player. `scorePoint(scorer)` adds the point, plays the score sound, and then either ends the game (`game.state = 'gameover'` at 5 points) or starts the "GOAL!" second. `resetBall()` puts the ball in the center at serve speed, toward the side that scored, with a random vertical speed.

### Render

`render()` draws the whole frame from the state, back to front: the gradient background, the dashed center line, the trail, the particles, the paddles, the ball, the scores, and last the overlay. It changes no state.

- The **background** is a linear gradient that is built once, not every frame.
- The **glow** of the ball is a canvas shadow (`shadowBlur = 20`) in the accent color with no offset.
- The **trail** draws the 12 stored positions, older ones smaller and more transparent.
- The **particles** are 4 by 4 pixel squares whose `life` is used as their opacity. A paddle hit makes 14 of them.
- `drawOverlay()` draws the text for the current state: the title and "Press SPACE to start", "PAUSED", "GOAL!", or the winner with "Press R to restart".

### Sound

`playTone(startHz, endHz, duration)` makes one beep with an oscillator and a gain node, with the pitch sliding from the first frequency to the second. The four effects are four calls with different numbers:

| Effect | Tone |
|--------|------|
| Paddle hit | 880 Hz, 0.06 s |
| Wall hit | 440 Hz, 0.06 s |
| Score | 520 Hz down to 130 Hz, 0.4 s |
| Game start and restart | 260 Hz up to 780 Hz, 0.3 s |

`playTone` does nothing while `game.muted` is true or when there is no `AudioContext`, so the game plays in silence in a browser without Web Audio.

## Things to try

Each of these is one prompt to Claude Code with the file open. The tutorial's [Experiments and Variations](../../../docs/01-getting-started/first-game-in-10-minutes.md#experiments-and-variations) section has more.

- Change `ai.speed` or `AI_DEAD_ZONE` and feel how the difficulty moves.
- Make the right paddle a second player on the arrow keys.
- Add touch or mouse control, so the game can be played on a phone.
- Let the AI predict where the ball will cross its side, and give it a reaction delay instead of a dead zone.
- Add a power-up that makes a paddle longer for five seconds.
- Keep the best rally length in `localStorage` and show it on the start screen.

## What it does not do

- No touch or mouse control: it needs a keyboard.
- The canvas is 800 by 600 pixels. On a narrow window it is scaled down by CSS, and the game inside does not change.
- No difficulty setting. The AI has one speed.
