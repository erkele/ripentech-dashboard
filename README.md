
# RipenTech Dashboard (Single-File)

This folder hosts a single-page dashboard (`index.html`) suitable for GitHub Pages or Netlify.

## Deploy to GitHub Pages
1. Create a new public repository (e.g., `ripentech-dashboard`).
2. Upload `index.html` to the root of the repo.
3. Go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch** → **main** → **/ (root)**.
5. Save. GitHub will publish at `https://<your-username>.github.io/ripentech-dashboard/`.

## Deploy to Netlify (drag-and-drop)
1. Go to https://app.netlify.com/drop
2. Drag the entire folder (or the zip). Netlify will give you a site URL like `https://<random>.netlify.app/`.
3. You can rename the site in the Netlify dashboard.

## Embed in WordPress.com
Add a **Custom HTML** block to your page and paste:
```html
<div style="max-width:1200px;margin:0 auto">
  <h2 style="margin:0 0 12px">Live Sensor Dashboard (Example)</h2>
  <iframe
    src="YOUR_PUBLISHED_URL_HERE"
    width="100%" height="1100"
    style="border:0;border-radius:12px; box-shadow:0 6px 16px rgba(0,0,0,.15)"
    loading="lazy" referrerpolicy="no-referrer">
  </iframe>
</div>
```
Replace `YOUR_PUBLISHED_URL_HERE` with your GitHub Pages or Netlify URL.

## Notes
- The page references Plotly and Leaflet via CDNs and should work as-is.
- If you need to use a subfolder path, ensure the iframe `src` points to that full URL.
