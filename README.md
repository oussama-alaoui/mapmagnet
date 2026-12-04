# MapMagnet (website)

A static HTML website deployed with GitHub Pages (see the workflow in `.github/`), with pages such as `index.html` and blog templates at the root, plus a small newsletter helper in `api.js` that POSTs an e-mail address to a local API endpoint (`http://localhost:3003/`).

> ⚠️ Notes for cleanup: `bundle.js` (~1.16 MB of built output) is committed in the source tree, and `api.js` points at a localhost endpoint, so the newsletter form will not work on the live site without a real back-end URL.

## Structure

```
index.html                          # home page
blog-details-right-sidebar.html     # blog template page
api.js                              # newsletter subscribe helper
image/                              # site images
.github/                            # GitHub Pages deployment workflow
```

## License

MIT — see [LICENSE](LICENSE).
