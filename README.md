# Park Heights Renaissance home page concept

Unofficial redesign concept by MossByte Agency. Not affiliated with or endorsed by Park Heights Renaissance, which owns its name, logo and photos.

Live preview: https://mossbytehq.github.io/park-heights-renaissance/

Open `index.html` in a browser. Styles are already built into `dist/styles.css`.

- `npm install`, then `npm run dev` rebuilds the CSS as you edit (`npm run build` for a one-off, minified build).
- Tailwind CSS v4. Brand colours and the font are tokens in `src/input.css` under `@theme`.
- `dist/fonts/` holds the self-hosted Archivo font (SIL Open Font License). Keep it next to `styles.css`.
- Homes chart: edit `data-homes`, `data-when`, `data-status` and `data-note` on the buttons in `#street`. Set `data-phase` to `completed`, `opened` or `building`. The buildings and the totals redraw. Update the source date under the chart when the figures change.
- Photos and logos load from boldnewheights.org, so the page needs a connection to show them.
