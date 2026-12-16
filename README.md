# Per a l’Albert 👑

A Catalan Three Kings gift card. Tap the envelope to reveal the full-screen concert ticket image.

The site uses plain HTML, CSS, and browser JavaScript. Open `public/index.html` directly in a browser to use it locally. Netlify serves `public/` without a build step or dependencies.

The link preview uses a separate Three Kings illustration so it doesn't reveal the gift. To regenerate it after editing `artwork/reis-mags-preview.svg`, use librsvg, ImageMagick, and the DejaVu fonts:

```sh
rsvg-convert artwork/reis-mags-preview.svg | convert png:- -strip -sampling-factor 4:4:4 -quality 87 public/assets/reis-mags-preview.jpg
```
