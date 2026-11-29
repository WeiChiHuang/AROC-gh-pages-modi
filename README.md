# AROC website

AROC is a MATLAB toolbox for automated reachset-optimal control. The site
introduces its main capabilities, links to installation instructions and
publications, and provides animated examples with their MATLAB scripts.

## Preview and deploy

Run the following command from the website checkout:

    python -m http.server 8766 --bind 127.0.0.1

Open <http://127.0.0.1:8766/>. Playback loads saved example data over HTTP, so use
the preview server when checking animations. The website is static and requires
no build step. Bootstrap, MathJax, and video embeds use external providers.

The preview is published from the root of the `main` branch of
`WeiChiHuang/AROC-gh-pages-modi` using GitHub Pages. Keep paths relative so
the site works under the repository URL prefix.

- [GitHub Pages preview](https://weichihuang.github.io/AROC-gh-pages-modi/)
- [AROC toolbox source](https://github.com/TUMcps/AROC)
- [Website maintenance](docs/maintenance.md)
