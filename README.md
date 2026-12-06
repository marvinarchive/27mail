# 27mail

Landing page for [27mail.cc](https://27mail.cc), private email hosting on your own domain.

A static site (plain HTML and CSS, no build step) served by GitHub Pages.

## Files

- `index.html`: the page
- `styles.css`: styles
- `favicon.svg`: tab icon
- `CNAME`: tells GitHub Pages to serve the site at `27mail.cc`
- `.nojekyll`: serve the files as they are, without Jekyll processing

## Deploying

1. Merge into `main`.
2. In the repo, open **Settings → Pages**, set the source to **Deploy from a branch** and pick `main` / `(root)`.
3. At your registrar, add these DNS records for `27mail.cc`:

   | Type  | Name  | Value                   |
   |-------|-------|-------------------------|
   | A     | @     | 185.199.108.153         |
   | A     | @     | 185.199.109.153         |
   | A     | @     | 185.199.110.153         |
   | A     | @     | 185.199.111.153         |
   | AAAA  | @     | 2606:50c0:8000::153     |
   | AAAA  | @     | 2606:50c0:8001::153     |
   | AAAA  | @     | 2606:50c0:8002::153     |
   | AAAA  | @     | 2606:50c0:8003::153     |
   | CNAME | www   | marvinarchive.github.io |

4. When the DNS check passes in Settings → Pages, turn on **Enforce HTTPS**.

These records only cover the website. MX, SPF, DKIM and DMARC records for the mail service itself are separate and don't conflict with them.

## Local preview

Open `index.html` in a browser.
