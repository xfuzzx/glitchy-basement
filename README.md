# Glitchy Basement

Garage/Lo-Fi - DIY project for weirdos and misfits

Static artist page, published free with GitHub Pages from the `main` branch (root).
Free address: https://xfuzzx.github.io/glitchy-basement/
Live since 9 December 2026.

Info and graphics only — no audio files are hosted here. Music links out to
YouTube / Spotify once the music is released.

## Updating

Edit `index.html` in this repository and commit to `main`. GitHub Pages
republishes automatically — no manual re-upload of exported files.

## Custom domain later

Hosting stays free; a custom domain name itself may cost money.

1. Buy/own the domain at a registrar.
2. In this repository: Settings → Pages → Custom domain → enter the domain → Save.
   (This creates a `CNAME` file in the repository.)
3. At the registrar's DNS settings, point the domain at GitHub Pages:
   - Apex domain (example.com): A records to 185.199.108.153, 185.199.109.153,
     185.199.110.153, 185.199.111.153.
   - Subdomain (www.example.com): CNAME record to xfuzzx.github.io.
4. Back in Settings → Pages, wait for the DNS check, then enable
   "Enforce HTTPS".
