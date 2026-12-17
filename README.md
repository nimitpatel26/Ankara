# AI Compute Commitments

A single-page, mobile-friendly dashboard of the compute and data-center commitments of Anthropic, OpenAI, Microsoft, Meta, Alphabet and Amazon, with a bear-thesis summary and an interactive cash simulator.

All data is built into `index.html`; there is no build step. Figures were checked against company filings on December 17, 2026. Many yearly splits, gigawatt figures and OpenAI contract values are estimates, labeled as such on the page. Not investment advice.

## Publish on GitHub Pages

1. Commit `index.html`, `d3.min.js`, `d3-LICENSE.txt`, `.nojekyll` and this README to the repository.
2. On GitHub: Settings → Pages → Build and deployment → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The site appears at `https://<your-username>.github.io/<repository>/` within a minute or two.

To preview locally, open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

D3 is bundled as `d3.min.js` (ISC license, see `d3-LICENSE.txt`); only the fonts load from Google Fonts, with system fonts as the fallback.
