# Abdullah Khalid — The Press Run

One self-contained page: `index.html`. No build step and no libraries. Fonts and artwork are embedded.

## Edit the content

Open `index.html` in a text editor and find `const CONFIG = {` near the bottom.

- `role`, `studio`, `where`, `tools`, `email`, `phone`: the facts shown on the sheet and the ticket
- `intro`, `about`, `sentences`: the opening line, the About paragraph and the sentences set in metal type (wrap a word in `*stars*` to cast it in pink)
- `works`: each piece has `src`, `title`, `set`, `kind` and `note`. To swap a piece, put an image next to `index.html` (for example `work/01.jpg`) and set `src: 'work/01.jpg'`
- `feature`: which piece lifts apart into colour layers
- `loupeSet`: which pieces hang on the loupe wall
- `game`: the Hollow Creek text, progress list and `shot` (path to a screenshot shown under the torn notice)

## Run it locally

Double-click `index.html`.

## Licence

Code: Apache-2.0 (see `LICENSE`). Fonts: Anton, IBM Plex Mono and Alfa Slab One, SIL Open Font License 1.1.
The artwork is Abdullah Khalid's own and is not covered by the code licence.
