# inside-oneills

A one-page website that shows a single PDF: a long mock-up of the O'Neill's
ordering app with Red Bull drinks and offers in its menu ("RB Inside 2026").
There is no build step and nothing to install.

## Files

- `document.pdf`: the mock-up (22 MB, so slow to load on a phone)
- `index.html`: shows the PDF. Wide screens get it in a frame; screens up to
  768px wide have it drawn with pdf.js, loaded from cdnjs
- `_redirects`: Netlify rule pointing `/` at the PDF

## Preview

From this folder (the page asks for `/document.pdf`):

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

## Updating the PDF

Replace `document.pdf`, keeping that exact name. To undo, restore the previous
version from git.

## Deploying

Live at https://inside-oneills.activation.fyi, on the Netlify site `inside-oneills`.

The Netlify site is not connected to this repo (checked December 2026), so
pushing here does not change the live page. Deploy by hand in Netlify, then push
the same files here so the two match. To undo a deploy, publish the previous one
from the site's Deploys page.
