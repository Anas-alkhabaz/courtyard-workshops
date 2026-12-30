# The Courtyard Workshops

A same-screen browser game for 2–4 players set in an old-city courtyard. Gather olive wood,
indigo, copper, glass and spice; open workshops that give permanent discounts; win over
patrons; reach 15 prestige.

## Play online with friends (quick version)
1. Put the game on GitHub Pages (steps at the bottom). You get a link like
   `https://<your-username>.github.io/courtyard-workshops/`.
2. Open the link, type your name and press **Create a new room**. You get a 4-letter code
   and an invite link.
3. Send the invite link to your friends. They open it, type their name and press **Join**.
4. When everyone is in the room (2–4 players), press **Start game**.

Good to know:
- The host's browser runs the game, so **the host must keep the page open** until the game ends.
- If someone's page refreshes or their wifi drops, they reopen the invite link and join again
  with **the same name**. They get their seat back.
- If the host's page refreshes, the host presses **Resume hosting room ABCD**, and everyone else
  presses **Reconnect**.
- Players connect to each other directly using the free PeerJS service. Very strict networks
  (some offices or universities) can block this. If a friend can't connect, try a home
  network or a phone hotspot.

## How to play it on one screen
1. Unzip the folder. Keep `index.html` and the `assets` folder together; the game needs both.
2. Double-click `index.html`. It opens in Chrome, Firefox, Safari or Edge, with no installation.

The full rules are under the **Rules** button. The game saves itself in your browser, so
refreshing the page doesn't lose your progress.

## What's in the folder
- `index.html`: the whole game (styles, card data, rules, online play, screen).
- `lib/peerjs.min.js`: the PeerJS library (MIT license) that connects browsers for online play.
- `assets/cards/`: 16 workshop illustrations cut from the card sheet.
- `assets/icons/`: resource icons, the gold coin and the prestige emblem.
- `assets/ui/`: courtyard background, card back, patron portraits, corners and patterns.
- `generated_images/`: the original reference sheets (not used directly by the game).
- `ART_DIRECTION.md`: the art direction.

## How the code is organized (inside `index.html`)
1. **STYLES**: colors and layout. The resource colors are at the top (`--olive`, `--indigo`...).
2. **PART 1, GAME DATA**: card costs, points, patrons, and which illustration goes with which resource.
3. **PART 2, GAME RULES**: functions that change the game state. Every move goes through `applyAction`.
4. **PART 3, ONLINE PLAY**: rooms, joining, and sending moves between players.
5. **PART 4, SCREEN**: draws the board and responds to clicks.

## Putting it online with GitHub Pages (free)
1. Create a repository on GitHub (e.g. `courtyard-workshops`, Public).
2. Click **uploading an existing file** and drag in **everything in the folder**, including the `assets` and `lib` folders. Then click **Commit changes**.
3. Open **Settings → Pages**. Under "Branch", choose `main`, then click **Save**.
4. After a minute the game is live at `https://<your-username>.github.io/courtyard-workshops/`.
