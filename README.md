# Rest Inn Static Site

This is a plain static website ready for GitHub and Render hosting.

## Structure

```text
template-webpage/
  index.html
  assets/
    css/
      styles.css
    js/
      main.js
  render.yaml
```

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.

## Deploy to Render

1. Push this folder to your GitHub repo.
2. In Render, create a `Static Site`.
3. Connect the repo and use:
   - `Branch`: `main`
   - `Build Command`: leave empty
   - `Publish Directory`: `.`
4. Add environment variable:
   - `SKIP_INSTALL_DEPS=true`

## Notes

- The original inline CSS and JavaScript were moved into separate files.
- The Cloudflare-only email protection snippet was removed and replaced with a normal email link so it works on any host.
