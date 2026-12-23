# Iron Keep

![Iron Keep, played on autopilot](assets/gameplay.gif)

<video src="assets/gameplay.mp4" controls muted width="100%"></video>

The whole of floor 1, from the title screen to the tally: [assets/gameplay.mp4](assets/gameplay.mp4)

A first-person shooter in the classic raycaster style, written in Ura. You
break out of a keep, floor by floor: open doors, find the gold key, push
secret walls, shoot your way past guards and officers, and hit the exit switch.

Every wall, sprite, weapon and the face in the status bar is drawn from code:
the game loads no image files.

## Run

```
ura install
ura main.ura -O2
./main
```

Needs libsdl2.

## Controls

Three keys are all you need:

| key | |
|---|---|
| arrows (or W S) | walk and turn |
| SPACE | open a door, pull the switch, push a wall; with nothing in front, fire (hold it for the machine gun) |
| H | pause and show every key |

When something in front of you can be used, a hint like `SPACE  OPEN` shows above the status bar. Weapons switch by themselves: the machine gun when you pick it up, and your best gun again when a clip comes after the ammo ran out.

The other keys are optional:

| key | |
|---|---|
| A D, or ALT with the arrows | step aside |
| SHIFT | run |
| CTRL or F | fire |
| E | use (also closes an open door) |
| 1 2 3 | knife, pistol, machine gun |
| TAB or M | map |
| P or ESC | pause; ESC again quits |

## What is in it

- Two floors: the cells and the great hall. Each ends at an exit switch.
- Sliding doors that close behind you, a gold door that needs the key, and
  secret walls that slide two cells when pushed.
- Guards and faster officers. They stand until they see you or hear a shot,
  follow you through the halls, open doors, aim, then fire. Shots miss more
  often from far away and while you move.
- Knife, pistol and a machine gun. A guard who never saw you takes double damage.
- Food, medkits, clips, treasure and extra lives. A new life every 20000 points.
- The status bar: floor, score, lives, a face that looks around and bleeds
  with your health, health, ammo, the key and the weapon.
- A tally after each floor: kills, secrets, treasure and time.

## Tests

```
ura tests/_.ura -o check
./check
```

41 checks on the rules: doors, the gold key, guards waking and shooting,
kills and drops, pickups, the secret wall, the exit, lives and game over.
`SHOTS=/some/dir ./check` also saves screenshots as PPM files.

## Video

`tools/film.ura` plays floor 1 on autopilot. It holds the same keys a player would and lets the game's own rules play out, then writes every frame as raw RGB:

```
ura tools/film.ura -O2 -o film
./film | ffmpeg -f rawvideo -pix_fmt rgb24 -s 960x600 -r 30 -i - -pix_fmt yuv420p run.mp4
```

`DRY=1 ./film` plays the same run without painting it, in a fraction of a second, so you can check the route first.

## Layout

| file | |
|---|---|
| `main.ura` | the window, keys and the frame loop |
| `src/config.ura` | sizes, speeds and texture numbers |
| `src/level.ura` | the two floor plans, one character per cell |
| `src/game.ura` | the rules: moving, doors, secret walls, guards, pickups |
| `src/render.ura` | the 3D view: floor, walls and doors, sprites, the weapon |
| `src/hud.ura` | the status bar, the face, the map and the screens |
| `src/art.ura` | every texture and sprite, drawn in code |
| `src/font.ura` | a 5x7 pixel font |
