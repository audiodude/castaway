# Castaway

A small gather-and-craft game for the browser. You're stranded on an island, and a storm hits at the end of day 7. Gather resources, craft tools that open new parts of the island, and build a four-part raft to escape before it arrives.

## Run

Open `index.html` in a browser. It's a single file with no build step and no dependencies. Progress saves to `localStorage`.

## Deploy

Hosted on GitHub Pages from the root of the `release` branch at https://castaway.audiodude.xyz/. To deploy, merge `main` into `release` and push (`git checkout release && git merge main && git push`). Pushes to `main` don't deploy. DNS is a Cloudflare CNAME (DNS only, not proxied) pointing `castaway` to `audiodude.github.io`.

## How it plays

- **The island:** an illustrated scene at the top shows the game state. Your castaway walks to whatever you're gathering. Mist hides zones you can't reach yet. Tools appear at camp as you craft them, and the raft fills in part by part. The sky darkens toward dusk as you use up energy, and the storm moves closer each day.
- **Gather:** click a resource in the scene or in the Island panel. Each gather costs 1 energy and takes a moment.
- **Craft:** a recipe shows up once you've found all of its ingredients. Tools give you more per gather, speed gathering up, or unlock a zone: the axe opens the forest, the spear opens the reef, and the pickaxe opens the cliffs.
- **Night:** when your energy runs out, the day ends. Dinner sets how much energy you wake up with: cooked fish gives 14, two coconuts or fish give 12, and going hungry gives 7.
- **Win:** build the hull, mast & sail, water supply, and provisions. Your best escape day is saved.

## Tuning

All of the content is in data tables at the top of the script: `ITEMS`, `ZONES`, `GATHER` (time per gather and tool boosts), `RECIPES`, `RAFT`, `MEALS`, `DAYS`, and `START_ENERGY`. The scene is inline SVG in `index.html`. `SPOTS` sets where the castaway stands for each activity. Playing efficiently takes about 60 gathers, which gets you off the island on day 5 or 6. A full 7 days, eating every night, gives about 84 energy.
