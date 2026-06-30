# Maze Runner (working title) — Design Doc

**Platform target:** CrazyGames (web/HTML5) — fast load, instant play, endless high-score loop.
**Engine:** Godot 4.x — **3D project with a top-down/overhead camera** (looking down on the maze).
**Graphics:** Code-only (3D primitives — boxes for walls, a simple car from primitives, primitive chasers, no imported assets).
**Genre:** Maze-chase survival. You drive a car through a maze, collect pickups for points, and survive as long as you can while enemies chase you. Touch a chaser = game over.
**Inspiration:** the maze-chase *genre* (drive, collect, dodge). NOT a copy of Pac-Man — see Section 10.

> **Scope reality check:** This is Deflect-sized-PLUS. The 3D-overhead choice (over 2D) adds real work — more complex collision and web-performance considerations — so it's slightly above Deflect's weight class but still firmly a "small, finishable" game. The hard Definition of Done (Section 6) is what keeps it that way. Build core-first, test each piece, resist scope creep.
>
> **THE #1 LESSON FROM PAST PROJECTS: test after every build chunk before running the next prompt. Building fast without testing is what broke the previous games. Do not skip testing.**

---

## 1. The Game in One Sentence
You drive a car through a top-down maze, grabbing pickups to rack up points, while enemy chasers hunt you — survive as long as possible without being caught.

## 2. Core Mechanic (the ONE thing)
- A **maze** of walls (the play area), viewed from above.
- The player drives a **car** through the maze corridors. The car can't pass through walls.
- **Pickups** (e.g. glowing orbs/coins) are scattered through the maze. Driving over one collects it = points. Collected pickups respawn elsewhere (or new ones spawn) so the maze never runs empty — it's endless.
- **Chasers** (enemy cars/shapes) move through the maze trying to reach the player. If a chaser touches the player = GAME OVER.
- **Score** = pickups collected (and/or survival time). Endless — play until caught.

That's the whole loop: drive → collect → dodge chasers → don't get caught → beat your high score.

## 3. Controls
- **WASD / arrow keys**: drive the car (turn + move through the maze). Movement is relative to the maze/overhead view.
- Driving feel: decide during build whether it's tank-style (turn + forward) or directional (press a direction = go that way). Directional is simpler and more arcade-friendly; lean that way unless car-style turning feels better.
- That's it. One set of movement inputs. Instantly understandable.

## 4. The Maze, Pickups & Difficulty
- **Maze:** a grid of corridors and walls (primitive boxes for walls, a flat floor). Can be one fixed maze layout for v1 — does NOT need procedural generation (that's scope creep; one good maze is plenty).
- **Pickups:** scattered through the corridors; collecting one scores points and spawns a new one elsewhere so the maze stays populated.
- **Chasers:** start with 1-2. Over time (as score/survival increases), MORE chasers appear and/or they speed up — this is the difficulty ramp that ends every run eventually and drives the "one more try" loop.
- **Chaser AI:** simple — move toward the player through the maze (basic pathfinding or a simple "head toward player, follow corridors" logic). Does NOT need to be smart; it needs to be a credible threat. Keep it cheap.

## 5. Visual Style (code-only)
- Maze walls: simple colored boxes (e.g. blue/neon walls on a dark floor for an arcade look).
- Player car: a simple primitive car (a box body + smaller box/cylinder details), a distinct bright color.
- Chasers: primitive shapes/cars in a threatening color (e.g. red), visually distinct from the player.
- Pickups: bright glowing small shapes (spheres/coins) that stand out against the floor.
- Camera: top-down/overhead, either fixed over the whole maze or following the car (decide during build — following is more dramatic, fixed is simpler).
- Juice (matters for arcade feel): a pickup-collect pop/particle + sound-style flash, a satisfying game-over effect (screen shake / flash) when caught, maybe a speed-blur feel. This game feel is what makes simple arcade games addictive.

## 6. Definition of Done (Phase 1 — SHIP THIS)
DONE when:
- [ ] A 3D maze with walls (collision) and a flat floor exists, viewed from a top-down/overhead camera.
- [ ] The player drives a car with WASD/arrows; the car cannot pass through walls.
- [ ] Pickups exist in the maze; driving over one scores points and a new one appears.
- [ ] A score counter is displayed and increases on pickup.
- [ ] At least one chaser hunts the player through the maze; touching the player = game over.
- [ ] Difficulty escalates: more chasers and/or faster chasers over time.
- [ ] Game over screen showing final score + high score + a "Play Again" button.
- [ ] A locally-stored high score that persists between sessions and is shown.
- [ ] A start screen (click to play).
- [ ] Basic juice: a pickup-collect effect and a game-over effect (screen shake/flash).

**When all boxes are checked, the game is shippable. STOP adding features and ship it.**

## 7. Explicitly OUT of Scope for Phase 1 (resist these!)
- Multiple maze levels / procedural maze generation (one fixed maze is enough)
- Power-ups (including any "turn the tables and chase them back" mechanic — keep chasers purely lethal for v1)
- Multiplayer
- Multiple playable cars / car customization beyond skins-if-trivial (skip skins for v1 unless trivial)
- Weapons / shooting
- Sound/music (adds juice later; not required to ship)
- Mobile/touch controls
- Anything not in the Definition of Done

## 8. Performance Watch
3D + web export means keep it light: simple primitive maze and cars, cheap chaser AI, few unique materials. Use Godot's Compatibility renderer (best for web). If framerate dips, simplify geometry and AI before adding visual flair. Test performance with all chasers active, not just one.

## 9. Build Plan (chunks — TEST EACH BEFORE THE NEXT)
This is the part that broke past projects. Build in order, and PLAY-TEST each chunk before running the next prompt:
1. **Core:** maze with wall collision + overhead camera + drivable car that can't pass walls. (Test: driving feels right, walls block you.)
2. **Pickups + score:** collectible pickups, score counter, respawning. (Test: collecting works, score climbs.)
3. **Chasers:** 1-2 chasers that hunt you; touch = game over + game over screen. (Test: they're a real threat, game over works.)
4. **Difficulty + polish + menus:** escalating chasers, start screen, high score persistence, juice. (Test: full loop, difficulty ramps, high score sticks.)

Four chunks. Test each. Do not run the next prompt until the current chunk actually works when you play it.

## 10. Legal / Originality Note
This is a maze-chase game in the broad genre, NOT Pac-Man. Do not use: the name Pac-Man, the Pac-Man character or its shape, the named ghosts or their designs, or the specific Pac-Man maze. Use original art (a car, original maze, original chaser designs) and an original name. The genre is free to use; the specific Pac-Man IP is not.

## 11. The One Rule
This project exists to be FINISHED and SHIPPED — like Deflect. Scope creep is the enemy, and skipping testing is what wrecked the bigger projects. One fixed maze, endless survival, lethal chasers, a high score. Build in chunks, test each chunk. When in doubt, CUT, don't add.
