# MacServ website

The website for [MacServ](https://github.com/MacOServe/macserv), published with GitHub Pages (Settings › Pages › Deploy from a branch: `main`, `/ (root)`).

The help pages in `_help/` are copied from the app's help, so edit them in the MacServ repository (`Help/*.md`) and copy them across:

```sh
cd ../macserv && scripts/export-site ../macserv-site
```

To preview locally: `gem install bundler jekyll`, then `jekyll serve` and open http://localhost:4000/macserv-site/.
