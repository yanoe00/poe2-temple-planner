# PoE2 Temple Planner

Plan your Vaal Temple (Atziri's Temple) in Path of Exile 2 from a screenshot.

**Use it here: https://yanoe00.github.io/poe2-temple-planner/**

1. Open the Temple Console in game and take a screenshot. Keep tooltips off the grid.
2. Paste it into the page with Ctrl+V.
3. Choose a goal: reach the Architect, kill Atziri, or copy another layout.
4. Place your cards in the numbered order. Dashed tiles show the rest of the route.

The page is in Italian and English. Everything runs in your browser and no image is uploaded.

## Bronzeworks farm guide

Choose **Build the Bronzeworks farm** and follow one instruction at a time:

1. Paste a screenshot of the Temple Console with your six cards and confirm what the tool read.
2. Place each card where the map shows. If the game refuses a move, press **The game won't let me** and you get another one.
3. Use medallions only when told to.
4. Enter, clear the rooms listed, leave, update your medallions and close the temple. Then repeat.

The panel also shows long-term goals and which medallions to keep. Don't kill the Architect or Atziri while you build. Progress is saved in your browser.

## Medallions

Medallions are read from a full-screen screenshot of the Temple Console. If one isn't recognised, choose it in the side panel. The planner says which to use now, on which room, and which to keep.

## Simulator

Open **Simulator**, draw a temple by painting rooms on the map, and see what it costs:

- **Minimum cost:** cards, runs and crystals if every card were right and nothing collapsed.
- **Realistic cost:** 48 simulated games of 60 runs each, played like the guide. You get the typical number of runs, crystals and maps to reach 50, 75, 90 and 100% of the rooms.
- **Cards you need** and roughly how often each one shows up.

You can start from an empty temple or from your current one, and change the collapse rate, crystals per map and medallion slots. Card odds and medallion drops are estimates, not official numbers. Hands you confirm in the guide refine the card odds in your browser. The simulation counts rooms, not tiers.

## How it handles destabilisation

The planner simulates the collapse that follows each run and puts spare rooms where they protect the route. It assumes that only loose tiles can be removed, that each of them is equally likely to go, and that about 12% of the temple falls after a normal run or 36% after the Architect. The percentages are estimates based on community findings, not official numbers.

## Known limits

- If a room is misread or shows a **?**, click the tile and choose the right one. The tool remembers that icon in your browser.
- On downscaled screenshots, check the open sides of the Path cards in your hand.

## Development

The whole tool is `index.html`. It has no build step and no dependencies.

Unofficial fan tool, not affiliated with Grinding Gear Games.
