# Stories

My short stories and poems, hosted free on GitHub Pages.

Live at: https://drgropp.github.io/stories/

## Put it online (once)

1. On GitHub, create a new **public** repository named exactly `stories`.
2. Upload everything in this folder to it (drag the files onto the repository page and commit).
3. Go to the repository's **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. Wait a minute or two. The site appears at `https://drgropp.github.io/stories/`.

Puddlefoot's own page is `https://drgropp.github.io/stories/puddlefoot-and-the-squeagulls/`. That's the link to post on X; it shows the cover as a preview card.

## Add a new story

1. Copy the `puddlefoot-and-the-squeagulls` folder and rename it (lowercase, dashes, e.g. `the-lighthouse-cat`).
2. Replace `cover.jpg`, the PDF, and the title and text in its `index.html`. Update the four web addresses in its `og:` and `twitter:` lines to the new folder name.
3. In the main `index.html`, copy the `<a class="book">` block and point it at the new folder.
4. Upload the changes. The site updates in a minute or two.

## A custom domain later

Buy a domain (about $10–15 a year, for example from Porkbun or Cloudflare), then add it under **Settings → Pages → Custom domain** and follow GitHub's steps. Everything else keeps working.
