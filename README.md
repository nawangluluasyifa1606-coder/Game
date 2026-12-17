# Birthday Quest — Engine Foundation

Playable mobile-first 2D top-down adventure prototype.

## Run
Open `index.html` in a modern browser. For best results, serve this folder with a local static server.

## Current systems
- Fixed-resolution pixel canvas (480×270) with crisp scaling
- Frame loop, camera follow, tile world renderer
- Keyboard + touch movement
- Tile/world collision
- Character creator (name, hair and shirt colors)
- NPC dialogue state
- Collectibles and quest progression
- Small star-catching mini-game
- Local save/load using browser localStorage

## Architecture
- `src/engine.js`: render loop, camera, tile rendering, engine primitives
- `src/game.js`: world data, actor logic, collisions, interaction, quests, save state
- `src/style.css`: responsive game shell and original UI

## Asset pipeline direction
The supplied Stardew Valley Android archive contains XNB content files. Its manifest identifies MonoGame.Framework and xTile. This project does not load those proprietary game assets. The next pipeline step is to define a clean asset manifest and import original/licensed PNG sprite sheets and Tiled JSON maps into our own AssetManager.
