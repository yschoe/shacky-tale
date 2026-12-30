# Refactor, and generate multiple stages

I want to refactor a Javascript-based game ported from the Pascal original. It was a very simple game, so all of the game assets were hard coded into the js files. I want to refactor it to have separate data files for the assets so that we can create new stages more easily. Using the refactored code, I want to create n3-4 new stages.

The plot is to visit multiple landmarks in a sequence to reach the princess. Each stage will have the same plot line. To make the next stage necessary, we will use a plot twist that the princess will be kidnapped at the end, so we need to go on another quest to find the princess. 

One additional game mechanics to add is a method to replenish health. This could be done in two ways: when experience increases to reach 25%, 50%, 75% mark, etc., and when the player picks up a heart on the map (randomly spawned, at a sparing pace). 

1. Inspect ../shacky-web-3d/. Read the README.md and RECAP.md file.
2. Refactor the code. Create new files in this directory (shacky-web-3d-spin).
3. Create stages: stage 2. Consider addining new characters, landmark types, and stories. Each stage should have a distinct theme (1st stage was mostly forest, 2nd stage could be more mountaeous, etc.). Also consider different power items, e.g.,  heat resistent cape, mountain climing boots, invisible cloak, etc. Use your creative talent for the new stage design. 
4. Make sure to transition between stages when a stage is cleared. 

First refactor and set up stage 1 assets, and let me test. Then move on to the next stage.
