# Music box planner

A single-page planner for a 3D-printed 25-note paper-strip music box (G4 to G6 comb).

- 3D model of the box with a crank you can turn; strip pins turn the star wheels, which pluck the comb.
- Colour presets built from my own filaments, with a gram estimate per colour checked against stock.
- Text on the front of the base, with fonts that have Greek letters marked "Ελ".
- Songs written as text (one word per 16th note), played with a music-box sound and split into strips that fit the printer bed.
- A note editor ("Write music"): a grid of 16ths with the 25 comb notes, where you add, stretch, move, copy and delete notes, play them back, and see where each strip ends. It writes the same song text the planner uses. Songs are kept in the browser (My songs), autosaved, and can be saved to and opened from a file.
- A spec to copy into Claude, from which the print files are made.

The page is plain HTML and JavaScript with no build step. It loads three.js and Google Fonts from CDNs.

The 3D model is drawn by this page and does not use the designer's files. Those files are under MakerWorld's Standard Digital File License and are not in this repository.

## Shared song library

The same page is also served by the map workbench at
https://diplomacy-relief-map-workbench.onrender.com/musicbox. There, once signed in on
`/production`, songs are kept on the workbench's disk and stay in step on every device.
Anywhere else (this static site, a local file) songs stay in the browser; **Save to file**
and **Open file** move them between places.
