# Shacky Tale Isometric Edition

*Written by ChatGPT Codex (GPT-6).*

Play the original Stage 1 quest with a full-color isometric view, bump combat, and a journal that illustrates each landmark visit.

## Run locally

Open [index.html](index.html) from your local copy in a browser. The game, images, and audio all work offline.

You can also serve this directory over HTTP. From the repository root, run `python3 -m http.server 8000 --directory shacky-web-3d` and open [localhost:8000](http://localhost:8000/).

## Controls

| Input | Action |
| --- | --- |
| Arrow keys, `8`/`4`/`6`/`2`, or the on-screen buttons | Move along the isometric grid. |
| Move into a monster | Strike once per attempted step. Hold the direction to keep attacking. |
| `M` or **World map** | Open the map and pause the game. Use `M`, `Esc`, or **Close** to return. |
| **♪ Sound** | Mute or unmute music and effects. Audio starts with the first movement input. |
| `Esc` during play | End the current run. Choose **Play again** to start over. |

Step onto a landmark to update the quest journal. The latest entry and its portrait stay visible as you explore. The map marks all five landmarks and your current position.

## Artwork and audio

The five journal portraits are colorized, low-poly adaptations of the original `.fon` graphics from `shacky_t`, created with ImageGen. The looping woodland theme and the footsteps, sword hits, and discovery effects were created with Sound and bundled with the game for offline playback.
