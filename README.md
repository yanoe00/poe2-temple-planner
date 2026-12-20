# PoE2 Temple Planner

Plan your Vaal Temple (Atziri's Temple) in Path of Exile 2 from a screenshot.

**Use it here: https://yanoe00.github.io/poe2-temple-planner/**

1. Open the Temple Console in game and take a screenshot. Keep tooltips off the grid.
2. Paste it into the page with Ctrl+V.
3. Choose a goal: reach the Architect, kill Atziri, or copy another layout.
4. Place your cards in the numbered order. Dashed tiles show the rest of the route.

The page is in Italian and English. Everything runs in your browser and no image is uploaded.

## Bronzeworks farm

Choose **Copy a layout**, then **Use the Bronzeworks farm**. Cards that belong to the layout go to their tile and the others become decoys. If you already have a road, the farm is adapted to it. Wrong tiles are marked red. Don't kill the Architect or Atziri while you build it.

## Medallions

Add your medallions by hand in the side panel. The planner says which to use now, on which room, and which to keep. Medallions aren't read from the screenshot.

## How it handles destabilisation

The planner simulates the collapse that follows each run and puts spare rooms where they protect the route. It assumes that only loose tiles can be removed, that each of them is equally likely to go, and that about 12% of the temple falls after a normal run or 36% after the Architect. The percentages are estimates based on community findings, not official numbers.

## Known limits

- If a room is misread or shows a **?**, click the tile and choose the right one. The tool remembers that icon in your browser.
- On downscaled screenshots, check the open sides of the Path cards in your hand.

## Development

The whole tool is `index.html`. It has no build step and no dependencies.

Unofficial fan tool, not affiliated with Grinding Gear Games.
