# Kosovo IT Barometer 2025: interactive learning guide

An independent educational companion to STIKK's Kosovo IT Barometer 2025.

- English, Shqip, Türkçe, in that order
- 10 learning topics and 32 charts
- Accessible chart data tables and enlarged chart views
- Glossary, an 8-question quiz and browser-local reading progress
- Responsive, dependency-free HTML, CSS and JavaScript

## Source and attribution

Data source: Kosovo ICT Association (STIKK), [Kosovo IT Barometer 2025](https://stikk.org/wp-content/uploads/2026/10/Kosovo-IT-Barometer-2025.pdf).

This is not an official STIKK publication or a full translation of the report. Chart notes identify sample sizes, multiple-response questions and rounding. Teaching examples are labelled separately from research findings. Chart data and report content remain attributed to their original source.

## Run locally

From this directory:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. No build or package installation is required.

## GitHub Pages

In repository Settings > Pages, deploy from the `main` branch and `/ (root)` folder. The `.nojekyll` file enables plain static hosting.

A language can be selected in the header or with `?lang=en`, `?lang=sq`, or `?lang=tr`. Topic links use URL hashes, for example `?lang=en#jobs`.

Reading progress and language preference are stored only in the visitor's browser. There is no backend or analytics service.
