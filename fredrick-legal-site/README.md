# Fredrick Muli · Legal Notes — Website Source

A single-page personal content site: a scroll-driven 3D river scene (Three.js),
a recordings library with working audio players, a bilingual English / Kiswahili
toggle, topic cards, an About section built from the CV, and a contact section.

No build step, no framework, no backend. Plain HTML, CSS, and JavaScript.

## Files

```
index.html                     Whole site: markup, styles, and scripts
assets/logo-legal.jpeg         Brand mark (nav / avatar)
assets/recordings/recording-01.mp3   First recording player source
```

## Run locally

1. Unzip / open this folder.
2. Double-click `index.html` — it opens in your browser.
   - The 3D scene loads Three.js from a CDN, so keep an internet connection.
3. Optional local server (avoids any browser file-permission quirks):

```bash
cd fredrick-legal-site
python3 -m http.server 8000
# open http://localhost:8000
```

## Host it free (make it yours online)

- **Netlify Drop**: go to https://app.netlify.com/drop and drag this folder in. You get a public URL instantly.
- **GitHub Pages**: create a repo, push this folder, enable Pages in Settings → source `main` / root.
- **Vercel**: `npx vercel` in this folder, follow the prompt.

## Customization checklist

- **Title / name**: edit the `<title>` tag and the `.brand` text in the nav.
- **Contact details**: the `#contact` section (`tel:` and `mailto:` links).
- **About & facts**: the `#about` panel — education, languages, skills, qualities.
- **Add a recording**: drop the audio file into `assets/recordings/`, copy a
  `.r-card`, set its `<audio src="assets/recordings/your-file.mp3">`, and update
  the `data-en` / `data-sw` text.
- **Bilingual text**: every switchable text block carries both
  `data-en="..."` and `data-sw="..."`; edit either value and the toggle follows.
- **Colors**: edit the `:root` variables at the top of the `<style>` block
  (`--pri`, `--pri-2`, `--deep`, `--gold`).
- **Topics**: the six `.topic` cards in `#topics`.

## Turn it into a tech portfolio

To shift the site toward a tech portfolio:
1. Rename the hero to your name + one-line role.
2. Replace "Topic map" with a **Projects** grid (project name, what you built,
   tools, link).
3. Replace skills tags with technical tools (e.g., HTML/CSS/JS, Three.js,
   Office, research/writing).
4. Keep the recordings section as "Projects in progress" or a journal.

## Notes

- Audio works in all modern browsers as MP3 (the original 3GPP was converted).
- The 3D scene respects `prefers-reduced-motion` and renders a single frame for
  those visitors.
- All content text lives in `index.html`; search the file for a section id
  (`#recordings`, `#topics`, `#about`, `#contact`) to edit it.
