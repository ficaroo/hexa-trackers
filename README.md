# HEXA Trackers

Trackers for the MapleStory (GMS) HEXA Matrix, one per class. Each one follows a leveling order from the community, shows what to level next with its Sol Erda and fragment cost, and adds up what you've spent.

**Pick your class here: https://ficaroo.github.io/hexa-trackers/**

| Class | Open it | Order it follows | Updated for |
|---|---|---|---|
| Ark | [Ark tracker](https://ficaroo.github.io/hexa-trackers/ark/) | Fragment Efficiency Chart, Sol Hecate edition (author unknown) | GMS v.273 |
| Erel | [Erel tracker](https://ficaroo.github.io/hexa-trackers/erel/) | The [Erel Erda Link Tracker](https://docs.google.com/spreadsheets/d/1N7pKMWa8cscPa_MtbiqRQNycCR8jbemKoyla1Z-mgto/edit) sheet's order (as of Dec 22, 2026) | GMS v.273 |
| Hayato | [Hayato tracker](https://ficaroo.github.io/hexa-trackers/hayato/) | Luminescence's fragment-limited order for Level 4 Ring of Restraint (Aug 29, 2026) | GMS v.273 |
| Kanna | [Kanna tracker](https://ficaroo.github.io/hexa-trackers/kanna/) | Will (Lostara)'s hexacore leveling order (Dec 16, 2026) | GMS v.273 |
| Lethe | [Lethe tracker](https://ficaroo.github.io/hexa-trackers/lethe/) | RawrLikeGao and Kai's Erda Fragment Limited order from [Lethe's Dominium](https://docs.google.com/document/d/1udvx8ezFEYG5sCjXHGGcoCia6ix19Bf5mA0ICBAgmiI/edit) (as of Dec 17, 2026) | GMS v.273 |
| Night Lord | [Night Lord tracker](https://ficaroo.github.io/hexa-trackers/night-lord/) | Lukishi's Heroic (Frag/Piece Gated) KMS order from the [Night Lord Guide](https://docs.google.com/document/d/16GI6FLwcS3aunYHqXsOEuqQIZ3g5N8V3SHc--RyW8X8/edit) (Jul 24, 2026 data) | GMS v.273 |

## How to use a tracker

1. **Set your levels.** It starts fresh, with the Origin skill at Lv 1 (you get that with the 6th job) and every other node at 0. Tap a node in the matrix and type its level, then tap the next one. On a phone, tap the level box under the matrix to bring up the number pad. The − and + buttons still move it one level at a time. HEXA Stat is the bar under the matrix.
2. **Follow the order.** The big card shows the next node to level with its Sol Erda and fragment cost. Mark it done, level it one at a time, or skip it. It counts as done as soon as the node reaches that level, so anything you level ahead of the order counts too.
3. **Check off the order.** Tap any node in the grid to mark it done, skip it or set it back. Nodes you passed by are marked "Missed earlier".
4. **See what you've spent.** "Fragments spent" adds up fragments and Sol Erda from your node levels, with and without Sol Janus. The total without Sol Janus is also in the middle of the matrix, or above the board for Erel.

There's an Undo button at the top. "Reset to starting levels" at the bottom (click it twice) puts everything back to a fresh start.

## Saving

Progress is saved in your browser on this device, separately for each class. It doesn't sync between devices or browsers, and it's lost if you clear this site's data or use a private window.

## What's in here

| File or folder | What it is |
|---|---|
| `index.html` | The front page with a card per class |
| `ark/`, `erel/`, `hayato/`, `kanna/`, `lethe/`, `night-lord/` | One folder per class |
| `<class>/index.html` | The whole tracker in one file, icons included |
| `<class>/README.md` | Whose order it follows, and where its names, icons and costs come from |
| `<class>/matrix.png` | The picture on the front page and in link previews |

## Adding a class

1. Make a folder named after the class in lowercase, such as `adele` (two words get a hyphen, like `night-lord`), with its `index.html`, `README.md` and `matrix.png`.
2. In the top `index.html`, copy a card and change the folder name, title, order and patch. Cards go A to Z.
3. Add a row to the table at the top of this page.

Its address will be `https://ficaroo.github.io/hexa-trackers/<class>/`. Keep folder names as they are once a link is shared, because renaming a folder breaks its link.

## Credits

The orders belong to the players named above. Fan-made and not affiliated with Nexon. MapleStory and its skill icons belong to Nexon.
