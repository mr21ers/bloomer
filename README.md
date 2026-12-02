# Bloomer

An animated bouquet of flowers, rendered in the browser as a responsive ASCII-art animation.

## Website

The static website is in `site/index.html`. Its controls pause or resume the animation, reverse it, or replay the bloom. It respects the visitor's reduced-motion preference.

The GitHub Pages workflow deploys the site on pushes to `main` and the release branch. The deployed page is served from the repository's GitHub Pages site.

## Python version

The original terminal animation is in `src/bouquet.py`. Run it with Python 3:

```sh
python src/bouquet.py
```

In a terminal, press Space to pause, `+`/`-` to change spin speed, `r` to reverse, `n` to skip a message, and `q` to quit.
