# Ware Vault

Marketing website for **Ware Vault**, a fulfilment service that stores stock and manages shipping for online businesses.

It's a plain static site (HTML, CSS and a little JavaScript) with no build step.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Before going live

- The contact email is set in `index.html` and `script.js`. The phone number is in the contact section of `index.html`.
- The enquiry form is sent through Netlify Forms (see Forms in the Netlify dashboard). Opened anywhere else, it falls back to opening the visitor's email app.

## Deploy

The site is hosted on Netlify. `netlify.toml` tells Netlify there is no build step and to publish the repository root. With the repo linked to the Netlify project, every merge into the main branch (`claude/ware-vault-website-hwnflw`) publishes automatically.

Any other static host works too: GitHub Pages, Vercel, Cloudflare Pages. For GitHub Pages, enable Pages in the repo settings and serve from the root of the main branch.
