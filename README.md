# navtorio.com

Static site (no build step): `index.html`, `style.css`, `privacy.html`, `support.html`, `img/`, `favicon.svg`.
English and Swedish on the same page; the button top right switches, the browser language picks the default.
`CNAME` holds the domain for GitHub Pages — change it if the domain is not navtorio.com.

The pages' look is the game's own (style.css). Roboto is self-hosted (Apache 2.0): nothing is loaded from other sites.
When the app is out, put the store links in the hero and in the last panel of `index.html`.

## Hosting (GitHub Pages, free, HTTPS)
1. New **public** GitHub repo, e.g. `navtorio-site`; put the contents of this folder at its root and push.
2. Repo → Settings → Pages → Source: *Deploy from a branch*, `main` / root. Custom domain: `navtorio.com`.
3. Oderland → the domain's DNS:
   - `A` records for `navtorio.com` (@): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www`: `<your-github-user>.github.io`
   - remove any other A/AAAA records for @ and www (e.g. Oderland's parking page).
4. Wait for DNS (minutes to a few hours), then tick *Enforce HTTPS* in Settings → Pages.

Updating the site later = commit + push to that repo.
