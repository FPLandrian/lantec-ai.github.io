# LanTec AI website

The public website for **LanTec AI LLC** and its product **Crewlytics**, served at **<https://lantec.ai>**.

Plain static HTML, CSS and a little inline script: no build step, no dependencies, no third-party scripts and no tracking. GitHub Pages serves the `main` branch as it is, so **a merge to `main` publishes the site**.

## Pages

| Page | What it is |
| --- | --- |
| `index.html` | The home page: what Crewlytics does, how to start, and the plan |
| `crewlytics-financials-guide.html` | Getting started with Crewlytics Financials |
| `support.html` | Crewlytics support |
| `contact.html` | Contact us |
| `crewlytics-privacy.html` | The Crewlytics app privacy policy |
| `privacy.html` | The LanTec AI privacy policy |
| `crewlytics-terms.html` | The Crewlytics subscription terms |
| `crewlytics-accessibility.html` | The Crewlytics accessibility statement |
| `data-request.html` | Request your Crewlytics data |
| `delete-account.html` | Delete your Crewlytics account |
| `welcome.html` | Welcome to Crewlytics |
| `404.html` | Page not found |

## Other files

- `assets/`: the Crewlytics logo, app icon and favicon.
- `.well-known/microsoft-identity-association.json`: Microsoft's publisher domain verification for the Crewlytics sign-in app. Keep it at this path.
- `CNAME`: the custom domain, `lantec.ai`.
- `.nojekyll`: GitHub Pages serves the files as they are, without Jekyll.
- `sitemap.xml` and `robots.txt`: the pages search engines may index. `welcome.html`, `support.html`, `contact.html` and `404.html` are marked `noindex` and stay out of the sitemap. When an indexed page changes, update its `<lastmod>`.

## Preview locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000    # then open http://localhost:8000
# or:  npx serve .
```

## Copyright years

Every page's footer says "© 2026", the year of first publication. From 2027, a short inline script in each page shows a range by itself ("© 2026–2027", then "© 2026–2028", and so on); without script, the footer still says 2026. `LICENSE` keeps 2026. No yearly edits are needed.

## License

Not open source. Copyright (c) 2026 LanTec AI LLC. All rights reserved; see [LICENSE](LICENSE). The Crewlytics and LanTec AI names and logos, including the brand assets in `assets/`, are trademarks of LanTec AI LLC.
