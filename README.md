# Christmas card

A virtual nativity Christmas card. Type a name and the star lights up, snow falls, a music-box "Silent Night" plays, and the card opens with a message made out to that name.

It is one static page, `index.html`, with no build step, no server and no saved data. Names stay in the visitor's browser. Fonts load from Google Fonts and fall back to Georgia.

## Send it with a name filled in

Add the name to the end of the link, with hyphens for spaces: `#Aunt-Mary`

## Change the words

Edit these lists in the script at the bottom of `index.html`. `{name}` becomes the name that was typed.

- `MESSAGES`: the greetings
- `VERSES`: the Bible verses (RSV-CE) and their references
- `BLESSINGS`: what appears when the star is tapped

The signature is the line with `id="sign"`.

## Deploy with GitHub Pages

Settings > Pages > Deploy from a branch > `main`, `/ (root)`.
