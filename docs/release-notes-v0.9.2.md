# New Legends Recomp 0.9.2 (preview)

A small fix for 0.9.1. You need the files from your own New Legends (USA) disc; see the
README.

## Fixed

- **The game could stop after a long session with "FATAL: commit ... failed".** Every level
  change (and every death) started the game again in a new process, and the old process kept
  its memory (about 650 MB each). After enough level changes a computer with 8 GB of memory
  ran out. The program you start now only supervises: the game runs in one process that is
  replaced on each level change, so memory use stays the same however long you play.
- If the computer does run out of memory, the message now says so and includes the Windows
  error code.

## Known issues

- Nobody has played the whole game through on it yet; levels were tested with automated
  runs (random input and teleporting through each level). Bosses were not tested.
- Some cutscenes in the middle of a level (door opening scenes) show a grey or black picture
  while the sound plays (#12).
- Floor textures can flash between solid and see-through in the first Forbidden City level
  (#18).
- In some pop-ups a character is in the window but does not speak or move (#17).
- On slower computers the game can pause for a second or two when you enter a new area.
- The compass in "Return to the Soo Kingdom" can show as a garbled square.
- No true widescreen (the game renders 4:3).
- A console window opens next to the game, and briefly again when a new level starts.
