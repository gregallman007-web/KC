# Kiln & Canopy: homepage hero prototype

A working prototype of the interactive homepage hero for Kiln & Canopy. It is a design visual for internal review. All imagery is AI-generated placeholder and will be replaced by CGI renders.

## What it shows

- **Model:** the terrace seen from above, with switches for fire, lights, louvres, heaters and the table, and a day and night control.
- **Walk:** six eye-level views with their own switches. By day, picking the next view in the list plays a short camera move.
- **Build:** the terrace assembling in five stages.

On a phone the picture is cropped to a square. Drag it sideways to look round.

## Putting it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload everything in this folder to the top level of the repository, keeping the `img` and `clips` folders as they are. `index.html` must sit at the top level.
3. In the repository, open **Settings**, then **Pages**. Under **Build and deployment**, set the source to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and save.
4. After a minute or two the page is live at `https://<your-username>.github.io/<repository-name>/`.

GitHub Pages on a free account needs a public repository, so anyone with the link can open the page. The page asks search engines not to index it, but the link itself is not private.

## Opening it on your own computer

Double-clicking `index.html` shows a static picture only, because browsers block the image compositing for pages opened straight from disk. To see it working locally, serve the folder:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## What is in the folder

| Path | Contents |
| --- | --- |
| `index.html` | The whole page: markup, styles and script in one file |
| `img/` | 40 stills at 1920 x 1080 (model view, build stages, six walk views, and their switch variants) |
| `clips/` | 6 walk moves, 1280 x 720 MP4, no audio |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

Total size is about 24 MB. Fonts load from Google Fonts.

## Known limits

- Tested in desktop and phone-sized Chrome. Not yet tested in Safari.
- The walk moves are AI-generated and imperfect; they play forwards through the list and by day only. Any other move dissolves between stills.
- Headline, captions and hotspot notes are placeholder copy.
- The build stages are assumed and have not been checked by a builder.
