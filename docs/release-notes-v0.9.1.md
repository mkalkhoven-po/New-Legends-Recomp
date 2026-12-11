# New Legends Recomp 0.9.1 (preview)

A small fix for 0.9.0. You need the files from your own New Legends (USA) disc; see the
README.

## Fixed

- **The game could stop at startup with "vkCreateDevice ... failed: -7"** on computers with
  more than one graphics card or Vulkan driver, such as gaming laptops. The game now checks
  each graphics card before using it and prefers a dedicated one that can run the game.
- If no graphics card can run the game, a message now says why, instead of an internal error.

## New

- Setting `Gpu=` under `[Display]` in `newlegends.ini`: choose the graphics card yourself by
  part of its name, for example `Gpu=NVIDIA`. Leave it empty to let the game choose.
  Settings files from 0.9.0 keep working; add the line only if you need it.

## Known issues

- Nobody has played the whole game through on it yet; levels were tested with automated
  runs (random input and teleporting through each level). Bosses were not tested.
- On slower computers the game can pause for a second or two when you enter a new area.
- The compass in "Return to the Soo Kingdom" can show as a garbled square.
- No true widescreen (the game renders 4:3).
- A console window opens next to the game, and briefly again when a new level starts.
