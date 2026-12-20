# Nock World modPacks

Maps, game modes and weapons for Nock World. Each modPack sits in its own folder: add it, switch it off or delete it, and the rest of Nock World is unchanged.

**Get them in the Nock World Hub** (MODS): every modPack here is listed there, to install, update, or download again after you've deleted one.
Or download a `.nockmodpack` from [Releases](https://github.com/misguidedstudios/nock-world-modpacks/releases) and drop it on the Hub.

| modPack | Version | What's in it |
|---|---|---|
| **Baseball** | 0.4 | 2 game modes, 2 maps, 3 weapons. Baseball and the Home Run Derby. Baseball: bat against a team of bot fielders on the Baseball Field, with strikes, fouls, home runs and three outs an inning. Home Run Derby: an automatic pitcher throws fastballs, curveballs, sinkers and lobs on the Derby Field; hit as many home runs as you can. Both rule sets are built into Nock World, nothing extra to install. |
| **Padel** | 0.2 | 1 game mode, 1 map, 10 paddles. Experimental padel: the Padel Sky court with its glass walls and net, the Padel game mode, and ten paddles. |
| **Pokemon Stadium** | 0.2 | 5 maps. The Pokemon Stadium maps: the stadium, its skies, and Tangier by day and by night, played in Standard; and Tangier by night with a tall ceiling, played in Sky Goals. |
| **Ring & Hill** | 0.3 | 2 game modes, 1 map. Two team games in the Rumble Ring, a gladiators' colosseum around a sumo ring, 3 v 3 with bots: King of the Hill (bats only: knock the other team out, 2 shields and 1 life each, and hold the gold hill) and Sumo (push the other team out of the ring with the ball). The rules come with the NockArena mod. |
| **Spiral Climb** | 0.1 | 1 game mode, 1 map. A co-op climb up a spiral tower to a golden goal at its top: the Spiral Tower map and the Spiral Climb game mode. |
| **Spiral Courses** | 0.2 | 4 game modes, 4 maps. Four co-op climbs: First Climb (easy), The Gauntlet (hard, with a shortcut portal and a trap portal), Sprint Tower (against a three-minute clock) and Sky Citadel, a five-zone trial with 15 star rings, sweepers and medal times (its stars, sweepers and medals come with the NockSpiral mod). Each map comes with its own game mode. |

Nock World Rev 1.13 holds no modPacks: get the ones you want from the Nock World Hub's MODS page.

## For modders: which game mode a map lists

A map names the one game mode it's played in with `"gameMode"` in its `package.json` (it ships in the map's manifest, inside your modPack, so the rule goes
wherever the pack goes). Choosing that map switches to its mode, and choosing another mode moves players off the map, each with a prompt. A map with no `"gameMode"`
can be played in any mode a player picks.

| The map | List | Why |
|---|---|---|
| A standard-height court (the normal ceiling) | `"gameMode": "standard"` | Sky Goals raises the ceiling, which a standard-height map isn't made for: it mustn't be played in Sky Goals. |
| A tall court (`"ceilingScale": 2`, the tall ceiling) | `"gameMode": "sky_goals"` | A tall map is made for Sky Goals, and is played in it only. |
| An arena of its own shape (like Padel Sky) | its own mode, e.g. `"gameMode": "padel"` | Put the mode's file in your pack's `gamemodes` folder; it can name the map (`"map"`) and lock the weapon (`"weapon"`: `"paddle"`, `"sling"` or one weapon's id). |

Example: **Pokemon Stadium** lists `"standard"` on its four standard-height maps and `"sky_goals"` on Tangier Night Tall.

Today a map lists one mode, so `"standard"` also keeps any other mode off a standard-height map. A later Nock World will let a map list the modes it refuses instead,
so new modes can be played on standard-height maps. Name only your own pack's maps in your modes: Nock World's own maps and their modes change only with a Nock World update.