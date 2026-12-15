# David Verde Álvarez · Engineering portfolio

[View the public portfolio](https://portfolio-david-verde.netlify.app/) · [GitHub profile](https://github.com/David-Verde)

An English and Spanish React portfolio for exploring full-stack projects, API integrations and AI automation work. Visitors can switch languages, browse professional experience, follow project links and download a résumé.

## Project structure

| File | Responsibility |
| --- | --- |
| [src/App.js](src/App.js) | Page layout, language selection, navigation, links and PDF import |
| [src/content.js](src/content.js) | Localized copy, employment history, projects, education and skills |
| [src/style.css](src/style.css) | Layout, typography and responsive breakpoints |
| [public/index.html](public/index.html) | Page title, search and social metadata |
| [public/_redirects](public/_redirects) | Netlify routing fallback |

## Run locally

The project uses React 18, react-scripts and the npm lockfile. Use Node.js and npm. No external API credentials are needed. The legacy peer dependency flag accommodates older PDF dependencies in the public checkout.

```sh
npm ci --legacy-peer-deps
npm start
```

Open http://localhost:3000. To update the résumé, keep the import in App.js and both download links aligned. Check the PDF before any release.

## Verification

```sh
CI=true npm test -- --watchAll=false
npm run build
```

Review [the current test file](src/App.test.js) before interpreting results. A starter assertion for “learn react” does not validate this portfolio. Verify both languages, navigation anchors, mobile widths and both downloads against the intended PDF. The production build writes static files to build/. Building locally does not deploy the site.
