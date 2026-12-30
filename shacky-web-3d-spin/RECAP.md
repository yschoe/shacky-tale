# Shacky Tale Isometric Spin Recap

*Written by ChatGPT Codex (GPT-6).*

## Play

Open [index.html](index.html) in a browser. The game and its assets run offline. Use the arrow keys, the `8`/`4`/`6`/`2` keys, or the on-screen controls to move. Bump into a monster to attack, and press `M` to open the world map.

The campaign starts in the Woodland. Add `?stage=2`, `?stage=3`, or `?stage=4` to the URL to start a fresh run in that stage. Clearing a stage lets you continue with your health and experience. Each stage has its own quest items.

| Stage | Route and quest gear |
| --- | --- |
| 1. Woodland | Follow the original landmark quest and earn winged shoes to cross water. |
| 2. Frostspine Pass | Bring a lift token to Tova, then use climbing boots to cross the Icefall Traverse. |
| 3. Ash Valley | Get a heatproof cape from Mara and cross the Cinder Ford to reach Blackglass Dock. |
| 4. Moonwake Strait | Repair Pell’s skiff, follow the shallows, and rescue the princess at Tideglass Fort. |

## Mechanics and files

- Monsters move north, south, east, or west using the same terrain checks as Shacky. Damage briefly flashes a red halo around Shacky.
- Each stage places ten hearts at random when it starts. Hearts appear in the playfield, stay in place until picked up, and restore up to 40 health. Experience milestones at 25%, 50%, 75%, and 100% also restore health.
- [Stage definitions and maps](stages/) hold the terrain, landmarks, dialogue, gear, encounters, and endings. [The world simulation](world.js), [browser controls](game.js), and [isometric renderer](isometric.js) consume those definitions. [Local assets](assets/) include the original offline audio and a portrait sheet for each stage. Built-in ImageGen created the portrait sheets for the three new stages.

## Verification

- Compared the Stage 1 refactor with the original map, encounters, and quest route before adding the new mechanics.
- Checked the four stage starts, the new quest routes and traversal gates, campaign transitions, the finale, and restart behavior in offline Chrome. Verified that the world map renders identically with or without hearts present.
