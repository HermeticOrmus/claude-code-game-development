# Prompts: how this Pong was built

This is the development log of [`index.html`](index.html). The game was built by Claude Code from the four prompts in [Build Your First Game in 10 Minutes](../../../docs/01-getting-started/first-game-in-10-minutes.md), word for word and in the tutorial's order. One Claude Code session took each prompt as its instruction for one step, edited the file, and ran a check in headless Chromium 152 before the next step. No other prompt was used. One small edit was made without a prompt; it is listed under [Changes made without a prompt](#changes-made-without-a-prompt).

The check loads the page from a `file://` address, presses keys, and reads the canvas and the game state. It is not in this repository.

| Step | Prompt | Lines in the file after it | What it changed in one line |
|------|--------|----------------------------|-----------------------------|
| 1 | The initial prompt | 243 | Made the whole game: two paddles, ball, walls, AI, scores, game loop |
| 2 | Visual enhancement | 329 | Gradient background, glow, trail, particles, cyan and white colors |
| 3 | Gameplay enhancement | 422 | Start screen, pause, speed-up, "GOAL!", victory at 5 points, restart |
| 4 | Sound | 475 | Four generated sound effects and the mute key |

## Step 1: the initial prompt

```
Create a complete Pong game in a single HTML file using HTML5 Canvas and vanilla JavaScript. Include:

1. Two paddles: left paddle (player-controlled with W/S keys), right paddle (AI-controlled)
2. A ball that bounces off paddles and top/bottom walls
3. Ball resets to center when it goes off left or right edges
4. Score tracking for both players (displayed on screen)
5. AI that follows the ball's Y position with slight delay for realism
6. Smooth 60 FPS gameplay using requestAnimationFrame
7. Simple, clean visual design with a black background

Make the code well-commented and easy to understand for a beginner.
```

**What it changed**: created the file with a playable game: the `player`, `ai` and `ball` objects, keyboard input, `updatePlayer`, `updateAI`, `updateBall`, `resetBall`, the drawing helpers, `render` and `gameLoop`.

**Result**: the game played after this one prompt. The check passed 12 of 12: the page loaded with 0 console errors and 0 page errors, the canvas was drawn, S and W moved the paddle, the AI moved, and a score changed when the ball passed the paddle that nobody moved.

**Choices the prompt left open**, and what Claude Code did with them:

- "Smooth 60 FPS": the game advances in fixed steps of 1/60 second, counted from the time between frames, so it does not run faster on a screen with a higher refresh rate. The tutorial's sample code moves the game once per frame.
- "Bounces off paddles": the ball is tested as a circle against the paddle as a rectangle, and a paddle is only tested while the ball moves toward it. The tutorial's sample code tests the ball's center against the paddle's height.
- "Slight delay": the AI is slower than the player (4 against 6 pixels per step) and ignores a ball within 20 pixels of its center.
- The tutorial names the file `pong.html`. Here it is `index.html`, the name the root README gives for this example.

## Step 2: visual enhancement

```
Enhance the visual appearance of this Pong game with:

1. A gradient background instead of solid black
2. Glowing effect on the ball
3. Particle effects when ball hits paddles
4. Color scheme: dark blue background, cyan accents, white elements
5. Smooth motion trail effect on the ball

Keep all existing functionality. Update only the rendering code and add any necessary particle system.
```

**What it changed**: added the `COLORS` table, the `trail` and `particles` arrays with `updateTrail`, `spawnParticles` and `updateParticles`, and the drawing functions `drawTrail`, `drawParticles` and `drawBall`; `render` now paints a gradient, and the page around the canvas took the same colors.

**Result**: the check passed 12 of 12 again, so movement, AI and scoring were unchanged. The colors on the canvas went from 121 to 833, counted by the check.

**Note**: the prompt says "update only the rendering code". The trail and the particles need state that changes every step, so three small update functions were added and two existing functions call them. The physics was not touched.

## Step 3: gameplay enhancement

```
Add these gameplay features to the Pong game:

1. Start screen with "Press SPACE to start" message
2. Pause functionality (P key to pause/unpause)
3. Gradual ball speed increase after each paddle hit (cap at 2x original speed)
4. Display "GOAL!" text briefly when someone scores
5. Victory screen when a player reaches 5 points with "Press R to restart"

Maintain all existing code and visual effects.
```

**What it changed**: added the `game` object with its `state`, the SPACE, P and R keys, `ball.speedFactor`, `scorePoint`, `restart` and `drawOverlay`; `update` now does nothing unless the state is `'playing'`.

**Result**: the check passed 16 of 16. New in it: the start screen waits, SPACE starts, P freezes the ball and P resumes.

**Choices the prompt left open**:

- "Gradual": each paddle hit makes the ball 5% faster, and a point sets it back to serve speed.
- "Briefly": "GOAL!" shows for one second, and the ball waits in the center for that second while the paddles can move.
- R starts the next game at once, without going back to the start screen.

## Step 4: sound

```
Add sound effects to this Pong game using Web Audio API:

1. Paddle hit sound (higher frequency beep)
2. Wall hit sound (medium frequency beep)
3. Score sound (descending tone)
4. Game start sound (ascending tone)

Generate the sounds programmatically (no external audio files needed).
Add a mute/unmute toggle with M key.
```

**What it changed**: added `startAudio`, `playTone` and the `sounds` table, the calls to them at a paddle hit, a wall hit, a point, a start and a restart, the M key with `game.muted`, and the word "MUTED" at the bottom of the field.

**Result**: the full check passed 22 of 22. After the first key press the `AudioContext` reported the state `running`, and M switched `game.muted` on and off. The check cannot hear, so the pitch and the loudness of the four sounds were not judged by ear.

In the same run a small bot played the left paddle with real key presses, aiming the lower part of the paddle at the ball. It won 5 to 2 in 145 seconds, the victory screen stopped the ball, and R started a new game at 0 to 0. That is one run: it shows the AI can be beaten, not how often.

## Changes made without a prompt

One edit after step 4, made directly in the file: the vertical positions of the overlay texts in `drawOverlay` (the numbers added to `centerY`). A screenshot of the start screen showed "Press SPACE to start" drawn across the ball, so the titles moved up and the second lines moved down. Nothing else differs from what the four prompts produced.

## What this shows

- **One clear prompt gives a playable game.** The first prompt lists the objects, the controls and the rules as numbered points, and the result ran without a fix.
- **Each later prompt names what to keep.** "Keep all existing functionality" and "Maintain all existing code and visual effects" are the lines that let a check from the step before pass again after the change.
- **A prompt leaves choices open, and they are worth reading.** "Slight delay", "gradual" and "briefly" each became a number in the file. Those numbers are constants at the top of the script, where you can change them.
- **Run the game after every prompt.** A check after each step means a break is found in the step that made it.
- **Look at the screen too.** The overlapping text passed every check and was only found in a screenshot.
