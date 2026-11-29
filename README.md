# VICE PD website

## Put it online with GitHub Pages
1. Create a new public repository on GitHub, for example `vice-pd`.
2. Choose **Add file > Upload files** and drag in everything inside this folder
   (`index.html` must be at the top level, not inside a subfolder). Commit.
3. Open **Settings > Pages**. Under **Build and deployment**, choose
   **Deploy from a branch**, then branch `main` and folder `/ (root)`. Save.
4. After a minute or two the site is at `https://YOUR-USERNAME.github.io/vice-pd/`.

## Edit it
- Discord and GitHub buttons: add the links at the top of `script.js`.
- Dispatch calls: text is in `script.js`; the list buttons are in `index.html`.
- Other text: `index.html`. Colors: top of `style.css`.
- For link previews on social sites, change `og:image` in `index.html` to the
  full address, ending in `/assets/social.png`.

## Turn on downloads
The download section is hidden while `downloads.json` says `"enabled": false`.

1. Upload your mod file, ideally as a GitHub release (**Releases > Draft a new release**,
   attach the zip, publish), then copy the file's link.
2. Copy the contents of `downloads.example.json` into `downloads.json`.
3. Replace every placeholder with real details and commit. `name` and `url` are
   required. `version`, `date`, `size`, `requirements` and `notes` are optional;
   delete any you don't use.
4. To list several versions, add more blocks inside `files`, newest first,
   separated by commas.

Turning it on also shows the Download buttons and updates the hero line, the
download question and the release stage. Also edit these in `index.html` by hand:
the two `description` tags near the top that say "in development", the FAQ answers
about platforms, and the note above the calls that says they are planned.

If the section doesn't appear, check the file for a missing comma or quote.
Opening `index.html` straight from your computer won't load the JSON; test on
GitHub Pages or run `python3 -m http.server` in this folder.
