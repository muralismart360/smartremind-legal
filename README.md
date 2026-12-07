# SmartRemind legal website (GitHub Pages)

Same structure and look as https://muralismart360.github.io/keetjet-legal/ , in English and Telugu
(use the language buttons in the header; the choice is remembered).

```
index.html                  home page (links to the pages)
.nojekyll                   makes Pages serve the .md files as plain text
docs/style.css              shared dark style
docs/about.html             about
docs/howto.html             how to use
docs/privacy_policy.html    privacy policy (Play Console URL)
docs/terms.html             terms of use
docs/app/*.md               texts shown INSIDE the app (en, te) - the app loads these
```

## Upload
1. On GitHub (account `muralismart360`) create a **public** repository `smartremind-legal`.
2. Upload everything in this folder (keep the `docs` folders; include the hidden `.nojekyll`) to
   the root of branch `main`.
3. Settings > Pages > Deploy from a branch > main / (root).

## Links after publishing
- Home: https://muralismart360.github.io/smartremind-legal/index.html
- Privacy policy (Play Console): https://muralismart360.github.io/smartremind-legal/docs/privacy_policy.html
- Terms: https://muralismart360.github.io/smartremind-legal/docs/terms.html
- About: https://muralismart360.github.io/smartremind-legal/docs/about.html
- How to use: https://muralismart360.github.io/smartremind-legal/docs/howto.html
- App texts: https://muralismart360.github.io/smartremind-legal/docs/app/about_en.md (and howto/privacy/terms, _te)

## Editing
Change the `.md` files in `docs/app/`, then run `dart run tool/build_legal_site.dart` in the app
project to rebuild the HTML pages. The app reads the same `.md` files, so fix a text once and
both the website and the app are updated after you upload.
