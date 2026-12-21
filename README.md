# santix.xyz

Single-file landing/download page for Santix, hosted on GitHub Pages.

- `index.html` — the entire site: inline CSS/JS, fonts and images inlined as data URIs by the build.
- `CNAME` — `santix.xyz`, read by GitHub Pages.

## Source and rebuild

The source lives in the Santix app repo at `web/`:

- `web/src/index.html` — template with `{{font:…}}` / `{{img:…}}` placeholders
- `web/src/img/*.webp` — images
- `web/build.py` — inlines fonts (from `ui/node_modules`) and images into one self-contained HTML file

To redeploy after editing the source:

```sh
cd /path/to/santix/web && python3 build.py   # writes web/santix.html
cp santix.html /path/to/santix-site/index.html
# rewrite the relative download links to the GitHub release assets, then commit + push
```

The template links to `downloads/<file>`; at deploy time those three hrefs are
rewritten to the `v0.1.0` GitHub release assets in this repo
(`releases/download/v0.1.0/…`), which is where the AppImage/.deb/.rpm live.

## DNS (Namecheap)

Unchanged: four A records for `@` → GitHub Pages IPs (`185.199.108.153`–`111.153`)
and `www` CNAME → `indolencery.github.io`. HTTPS enforcement is enabled in
GitHub Settings → Pages once the certificate provisions.

## Backup of the previous site

The previous multi-file design is preserved:

- Git tag `backup-2026-12-21-pre-web-rebuild` in this repo (the commit just before this rebuild)
- Local copy at `/home/tay/santix-site-backup-2026-12-21`
