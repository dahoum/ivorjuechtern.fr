# ivorjuechtern.fr

The website ivorjuechtern.fr: one page in French, in plain HTML and CSS, without scripts and without cookies.

Until December 2026 the page was built in the GoDaddy site builder. This is the same page, rebuilt with its texts, pictures, fonts, colours and spacing, so that it can be hosted on statichost.eu.

## Files

* `public/` – what is published: `index.html`, `style.css`, `images/` and `fonts/`.
* `statichost.yml` – statichost.eu publishes `public/` as it is, without a build.

## Pictures and fonts

* The pictures are the originals the GoDaddy page showed, saved again without their metadata (no camera data, no location).
* The headings use League Spartan Bold, version 1.000 of 2014 by The League of Moveable Type, the version GoDaddy showed. The text of the client's quote uses Cabin. Both are under the SIL Open Font License (`public/fonts/OFL-*.txt`) and are served by the site itself, not by Google.

## Contact

The button "nous écrire" is a mail link to contact@ivorjuechtern.fr. The contact form of GoDaddy needed their server.

## Looking at it on the Mac

```
python3 -m http.server --directory public
```

Then open http://localhost:8000.
