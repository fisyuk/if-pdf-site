# ifpdf.app

The family site of ifPDF: the home page at [ifpdf.app](https://ifpdf.app/) that shows every
ifPDF product and leads to each product's own site.

## Who owns what

| Address | What it is | Source | Owner |
|---|---|---|---|
| `ifpdf.app` (and `www.ifpdf.app`, which GitHub Pages redirects to it) | the family page: one card per product, the header with the product switcher, the footer | this repository, `docs/` | this repository |
| `engine.ifpdf.app` | the site of ifPDF Engine | [fisyuk/if-pdf-engine](https://github.com/fisyuk/if-pdf-engine), branch `gh-pages` | ifPDF Engine |
| `view.ifpdf.app` | the site of ifPDF View, once View is out | the repository of View's site | ifPDF View |
| other `*.ifpdf.app` | a product's site, only when its owner publishes it | that product's repository | that product |

This repository owns the root and the shared look. Each product owns its subdomain: its
pages, its texts, its build and its publishing. This repository never carries a product's
pages, and a product's site never carries the family page.

What the family page says about a product is the product's own public text. It carries no
code, prices or customer names of any product.

## The shared look

[`docs/shared/family.css`](docs/shared/family.css) holds the shared look: the brand colors
for light and dark, DIN for headings and the system face for text, the header with the
product switcher, the cards and the footer. A product site follows it in one of two ways:
it links the file from `https://ifpdf.app/shared/family.css`, or it keeps its own styles
with the same colors and faces.

Every product site has a way home in its header: a link to `https://ifpdf.app/`, for
example "All ifPDF products". The product switcher of a product site names only the
products that are out.

The logo files in [`docs/brand/`](docs/brand/) are copies of the ifPDF logo masters, kept
unchanged; `brand/social/social-preview.png` stays at the address the old site gave it, so
old link previews still show. `brand/social/family-preview.svg` and `.png` are the social
preview of the family page: the lockup without a product name.

## Old links

Until December 2026 `ifpdf.app` was the one page of ifPDF Engine. A link to one of its
sections, such as `ifpdf.app/#download`, now goes on to the same section of
`engine.ifpdf.app`: GitHub Pages has no server-side redirects, so a few lines of script at
the top of [`docs/index.html`](docs/index.html) do it. The list of those sections is in that
script; the family page uses none of their names for its own sections. Any other unknown
address gets [`docs/404.html`](docs/404.html), which points to both sites.

## Publishing

GitHub Pages publishes `docs/` of the branch `main` as it is; `docs/.nojekyll` turns off
Jekyll. The custom domain is set in the repository's Pages settings (Settings → Pages), and
GitHub keeps it in `docs/CNAME`.

DNS for `ifpdf.app` is at Cloudflare. Every record that points to GitHub Pages is
"DNS only" (grey cloud), so that GitHub can check it and issue the certificate:

| Type | Name | Content |
|---|---|---|
| `A` | `ifpdf.app` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| `AAAA` | `ifpdf.app` | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
| `CNAME` | `www` | `fisyuk.github.io` |
| `CNAME` | `engine` | `fisyuk.github.io` |
| `CNAME` | `view` | `fisyuk.github.io` |

[`dns/cloudflare-import.txt`](dns/cloudflare-import.txt) holds the subdomain records as a
file for Cloudflare's import (DNS → Records → Import), DNS only.

A new product subdomain is one more `CNAME` to `fisyuk.github.io` (never to the repository's
name), together with the custom domain in that repository's Pages settings. No wildcard
records: GitHub warns that they invite domain takeovers. `ifpdf.app` is verified for the
account `fisyuk`, which covers its immediate subdomains, so a subdomain record may wait for
its site: until then GitHub answers it with its own 404 page, and no other account can
claim it.

One domain belongs to one Pages site at a time. To move a domain from one repository to
another, remove it in the first repository's Pages settings, then set it in the second;
the site is away for a few minutes and GitHub issues a new certificate. `.app` is served
only over HTTPS.

## Look at it locally

```sh
python3 -m http.server -d docs 8000
```

and open http://localhost:8000/.

## License

The texts and styles of this site are © 2026 Ilya Fisyuk. The logo files in `docs/brand/`
are © 2026 Fisyuk Ilya, all rights reserved, and may be used unchanged to refer to ifPDF.
