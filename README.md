# Profile site: going live on GitHub Pages (free)

The whole site is one file, `index.html`. No build step, no Node.js. three.js loads from cdnjs.

## One-time setup (about 10 minutes)

1. Sign in to GitHub (or create a free account) at https://github.com.
2. Create a new **public** repository named exactly `<your-username>.github.io`.
   Using that name gives you the address `https://<your-username>.github.io`.
   Any other repo name works too; the address then becomes `https://<your-username>.github.io/<repo-name>/`.
3. In the new repo, click **Add file > Upload files**, drag in `index.html` from this folder, and click **Commit changes**.
4. Go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, and click Save.
5. Wait 1 to 2 minutes, then open the address shown at the top of the Pages settings.

## Updating later

Edit `index.html` here, then upload it to the repo again (same Upload files button; it replaces the old one).
The site refreshes within a couple of minutes.

## Where things live in index.html

- Story chapters: the `<section class="stop">` blocks, one per station, in order (Mphasis, Ricoh, BPOST, Proximus interchange, Moody's, Coming home).
- Skills, certifications, talks and contact: the `<section ... id="glance">` block.
- Chapter scenes in the script: data blocks (Chapter 1), `regions` (Ricoh branches), the viaduct and `team` (BPOST), `pads`/`squads` (Moody's silos that couple into the train), `house` and `future` (Coming home).
- Route shape: `const way=[...]` (points marked `,1` are stations).
- `_old/index_v1.html` is the first version (job cards). Don't upload it.

## Link preview (LinkedIn, WhatsApp, X)

`index.html` has Open Graph tags pointing at `https://plrjbp.github.io/preview.png`, so `preview.png` must be uploaded to the repo too.
The image is a 1200x630 capture of the map overview with name and title. If you change the headline, ask Claude to regenerate it.
LinkedIn caches previews: after changing them, paste the URL into https://www.linkedin.com/post-inspector/ to refresh.

## Before you share it

- The page shows your email and LinkedIn; your phone number is left off on purpose.
- Add the link to your LinkedIn "Contact info > Website" and to your CV header.

## Preview locally

From the `Job Search 2026` folder: `python -m http.server 8765 --directory Profile_Site`, then open http://localhost:8765.
Opening `index.html` straight from disk may show the text without the 3D scene in some browsers.
