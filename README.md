# santix.xyz

Static landing/download page for Santix, hosted on GitHub Pages.
This repo contains only the built site — the app source lives in a separate, private project.

- `index.html`, `style.css` — the page
- `assets/` — brand SVGs (from the app's `docs/brand/`)
- `CNAME` — `santix.xyz`, read by GitHub Pages

## Redeploy

Edit the HTML/CSS, then:

```sh
git add -A && git commit -m "Update site" && git push
```

GitHub Pages rebuilds from `main` within a minute or two.

## New release

Build the app (`make build` in the app project), then attach the bundles
to a GitHub release here with the same file names the page links to:

```sh
gh release create v0.1.0 --repo indolencery/santix.xyz --title "Santix 0.1.0" \
  target/release/bundle/appimage/Santix_0.1.0_amd64.AppImage \
  target/release/bundle/deb/Santix_0.1.0_amd64.deb \
  target/release/bundle/rpm/santix-0.1.0-1.x86_64.rpm
```

## DNS (Namecheap)

At Namecheap → Domain List → `santix.xyz` → Advanced DNS, delete the
default Namecheap URL/AAAA records for the hostnames below and add:

| Type | Host | Value | TTL |
| --- | --- | --- | --- |
| A | `@` | `185.199.108.153` | Automatic |
| A | `@` | `185.199.109.153` | Automatic |
| A | `@` | `185.199.110.153` | Automatic |
| A | `@` | `185.199.111.153` | Automatic |
| CNAME | `www` | `indolencery.github.io` | Automatic |

Then in this repo's GitHub Settings → Pages, set the custom domain to
`santix.xyz` (already set via the `CNAME` file) and wait for the
"DNS check successful" / HTTPS certificate to appear. Propagation is
usually minutes, occasionally up to a few hours.
