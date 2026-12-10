# AI Tech Librarian · India Institutional Research Monitor (IIRM)

Website for the IIRM series: Scopus-based research performance profiles of Indian institutions.

*Independent AI Tech Librarian research analysis. Not an official institutional report or endorsement.*

## What is in this folder

| File or folder | What it is |
|---|---|
| `index.html` | Homepage: latest release, all releases, at-a-glance table |
| `iirm-001-jipmer.html` | IIRM 001: JIPMER Puducherry (updated edition) |
| `iirm-002-pgimer.html` | IIRM 002: PGIMER Chandigarh |
| `iirm-003-cmc-vellore.html` | IIRM 003: CMC Vellore, with the animated poster |
| `about.html` | About IIRM, method, limits and data-use policy |
| `site.css`, `*.jpg`, `*.mp4` | Stylesheet, infographic images and the video |
| `build.py` | Optional: regenerates all pages from the data at its top |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Put it online with GitHub Pages (one-time, about 10 minutes)

1. Create a free account at github.com (for example with aitechlibrarian@gmail.com).
2. Select **New repository**. Name it `aitechlibrarian.github.io` (use your GitHub username in place of `aitechlibrarian` if it differs). Set it to **Public**, then **Create repository**.
3. On the new repository page, select **uploading an existing file**.
4. Unzip this package on your computer, then drag **everything inside the folder** (not the folder itself) into the upload area, including the `assets` folder and the `.nojekyll` file. Select **Commit changes**.
   - If `.nojekyll` doesn't appear (hidden files), it's optional; the site works without it.
5. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/(root)**, then **Save**.
6. After a minute or two the site is live at `https://aitechlibrarian.github.io`.

## Adding the next release

Easiest: send the new infographic (and video, if any) and figures to Claude and ask for the updated site files, then upload the changed files in step 4 again (GitHub replaces files with the same name).

If you edit it yourself: add an entry to the `R` list at the top of `build.py`, put the images in `assets/img/` with the same naming pattern, and run `python3 build.py`.

## Your own domain (optional)

Buy a domain (for example `aitechlibrarian.in`), then in **Settings → Pages → Custom domain** enter it and follow GitHub's instructions for the DNS records at your domain registrar.

## Data-use policy

The site publishes only AI Tech Librarian's own aggregate figures, infographics and animations, each with its source. No Scopus records, exports or screenshots are published.
