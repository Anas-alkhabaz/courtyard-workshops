# The Courtyard Workshops — art direction

## Visual identity
An original, welcoming tabletop strategy game set among makers and patrons in a Levantine old-city courtyard. Use warm limestone and parchment, indigo blue, olive green, copper, and terracotta. Illustrations should feel hand-painted with subtle paper texture and readable at small card size. Use original geometric tile, textile, and carved-wood patterns. Keep the setting focused on everyday craft, hospitality, gardens, and architecture.

## Generated reference sheets
- `generated_images/card-illustrations.png`: 4×4 sheet of sixteen craft, workshop, garden, and courtyard scenes. Crop individual panels for prototype card art; reuse scenes as needed.
- `generated_images/resource-and-pattern-icons.png`: 4×4 sheet of resource icons, patron/architecture emblems, corner ornaments, and pattern samples.
- `generated_images/courtyard-ui-and-patrons.png`: 2×2 sheet with a courtyard board background, card-back design, and two patron portraits.

These are sprite/reference sheets, not production-ready individual assets. For the prototype, use CSS cropping or `object-position` to show each panel. Do not put text inside the images; render card names, costs, bonuses, and points as HTML so they remain crisp and accessible.

## Suggested prototype mapping
- Olive wood: olive branch / woodcarving
- Indigo: dye pot and cloth / weaver
- Copper: ingot and hammer / coppersmith
- Glass: colored glass orb / glassblower
- Spice: spice bowl / spice merchant
- Gold wildcard: trade coin
- Prestige: patron tile or laurel-and-arch emblem

## Prompt for Claude Code
I’m a beginner. Build a small browser game prototype called “The Courtyard Workshops” using the artwork in `generated_images/` and this art direction file. First inspect the images and explain how you will crop the sprite sheets. Make a responsive game screen with a warm limestone courtyard background, original card frames, five resource types (olive wood, indigo, copper, glass, spice), and a gold wildcard. Use CSS/HTML text for all card information, never bake text into artwork. Make the interface readable and accessible with strong contrast and visible button labels. Start with a playable local prototype and a small set of cards; explain how I can run it. Do not add online multiplayer yet.
