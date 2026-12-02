# Rambler support site

The public pages for Rambler, the voice memo app for iPhone and iPad: what it is, how to get help, and the privacy policy. Served by GitHub Pages from the root of this repository.

- `index.html`: what Rambler is, how it works and what it costs
- `support.html`: getting started, common questions, contact
- `privacy-policy.html`: the privacy policy
- `style.css`: the one stylesheet (the app's "Windowsill" colours, light and dark)
- `images/`: screenshots from the app's demo data, light and dark, and the app icon
- `og-image.png`, `favicon-32.png`, `apple-touch-icon.png`
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Plain HTML and CSS: no build step, no JavaScript, and nothing loaded from anywhere else. Links are relative, so the site works under a sub-path such as `https://<user>.github.io/rambler-support/` or at the root of its own domain.

## Preview locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

then visit http://localhost:8000. Switch your system between Light and Dark to see both appearances.

## When Rambler is on the App Store

Search the pages for `APP-STORE-LINK`. Each marks a "Coming to the App Store" label with the line that replaces it; put the real App Store link in that line.

## Link previews

`og:image` is the relative path `og-image.png`, so it works wherever the site is served. Some services only accept an absolute URL there: once the site's address is final, write it out in full in each page's `<head>`.
