# Bear Creek AVL Website

Static one-page landing site for https://www.bearcreekavl.com (Bear Creek Legacy LLC): three over/under duplexes with six 3-bed / 2-bath rental apartments (two per duplex, one per floor) near Asheville, NC. Hosted on GitHub Pages (`CNAME`).

- `index.html` holds all markup, CSS, SVG art and JS inline. No build step, no dependencies.
- Interest-list form opens a prefilled `mailto:` to `LEASING_EMAIL` (constant at the bottom of `index.html`).
- `favicon.svg`, `robots.txt`, `sitemap.xml`, `404.html`.

To edit: change `index.html`, commit, push to `main`. GitHub Pages republishes automatically.
Keep facts (unit count, move-in date, features) in sync between visible text and the JSON-LD block in `<head>`.

Fair Housing: market by features (office bedroom, WFH, dog friendly), never by household makeup. Familial status is a protected class; keep the Equal Housing Opportunity mark in the footer.
