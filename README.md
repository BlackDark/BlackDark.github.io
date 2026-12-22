# eduard-marbach.de

Personal website: a static landing page at the root and a Hugo blog in `blog/`, deployed together to GitHub Pages on merge to `main`.

## Blog development

The submodules use SSH URLs, so cloning them needs an SSH key registered with GitHub.

```bash
git submodule update --init --recursive   # themes and CVs
cd blog
pnpm install
pnpm dev                                  # http://localhost:1313
```

The landing page is plain `index.html` with `assets/` and `images/`. The deploy workflow copies an explicit list of root files into the site, so add new ones in `.github/workflows/deploy.yaml`.

## Credits

Landing page design: [Dimension by HTML5 UP](https://html5up.net) ([@ajlkn](https://x.com/ajlkn)), [CCA 3.0](LICENSE.txt). Icons: Font Awesome. Libraries: jQuery, Skel, Misc. Sass functions by @HugoGiraudel.
