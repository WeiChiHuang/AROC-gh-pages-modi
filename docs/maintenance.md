# Website maintenance

## Features

The homepage lives in `index.html`; feature details live in
`pages/<feature>/index.html`. Add a unique, lowercase, hyphenated section ID.
The navbar must link to a real homepage section or existing detail page.
Use paths relative to each page so deployment under `/AROC/` works.
`styles/refresh.css` contains the current layout overrides.

## Numerical figures

Use MATLAB output for plots and animation data. Store figures and their source
data in `data/results/`. Describe the system, axes, and plotted quantities,
and label conceptual diagrams as schematics. Keep execution records with the
underlying data. The public pages present the toolbox and its examples.

## Examples

Source downloads and readable HTML listings live in `data/examples/`.
Use real current-release file names; keep the benchmark description and source
listing consistent. A source listing does not imply that its code was rerun.
Give iframes descriptive titles. Regenerate a source view when its code changes.

## Publications

The visible list is static HTML in `pages/publications/index.html`. Add only
verified references. Store a valid BibTeX file in `data/bib/`; link it together
with an available PDF and publisher/DOI page. Each paper needs one BibTeX entry.
Do not restore the old demonstration entries or Max Mustermann examples.

## Videos

Use the existing `.video` class for responsive 16:9 embeds. Include a unique
iframe title, `loading="lazy"`, and a direct watching link. Do not autoplay
sound or use a fixed 560-by-520 frame. The recorded MPC playback is implemented
in `scripts/mpc-playback.js` with data in `data/results/linear-mpc-playback.json`.

## Current release and archive

`manual/index.html` points to the current PDF, with a readable fallback link.
Historical pages belong in `pages/archive/v20XX/index.html`. Historical manuals
belong in `data/archive/manual/`; existing historical downloads are in `data/`.
Update links in the homepage, navbar, manual redirect, and archive together.
Use release documentation for release summaries. Git commit history is a
development log, not automatically a set of release notes.

## Before publishing

Check local paths and case-sensitive file names, anchor targets, image alt text,
iframe titles, desktop layouts, and the currently offered download links.
Use the same navigation and section hierarchy on the homepage and method pages.

## Recorded animations

The homepage Examples section presents three representative animations with
links to their method pages. Put each full example and its MATLAB script on
the relevant method page. The homepage previews have a play/pause button.
Method page players also provide reset, seek, speed, and loop controls.
Playback pauses outside the viewport or in a hidden tab. Visitors who request
reduced motion can start playback manually. Each player has a static MATLAB
plot as a fallback. Match the plot's state projection and controller variant
to the animation. On a method page with multiple examples, add each example
to the page index in the same order as the sections.

Keep source data in `data/animations/<case-id>.json`. Include actual simulation
timestamps, projection dimensions, axis units, geometry notes, and the source
case ID. Never infer uniform times for nonuniform MPC updates. If set times
are unavailable, show those sets statically and animate only the recorded
trajectory. A result-comparison sequence must not be labelled as convergence
or physical time. Fitting-data playback must retain its validation limitation.

After numerical integration, run `tools/refine_animations.py`, then
`tools/render_animation_assets.py`. The first refreshes player assets and the
inline code from each example's downloadable `.m` file. That helper uses the
Pygments MATLAB lexer to generate syntax colors without changing the text.
The second builds standalone SVG assets. The finalizer
does this automatically when animation data exist. `research/export_website_animations.m`
exports saved results without rerunning algorithms; see the bundle's
`ANIMATIONS.txt`. Recheck the links and run `node tools/test_result_animation.cjs`
after changing the player. A DOM/event unit test does not replace a browser
layout check on desktop. Verify that the animation and MATLAB code headings
align and that long listings still expand and scroll within the code panel.

Keep `styles/cora-theme.css` last in the stylesheet list. Preserve the poster
aspect ratio so lazy loading does not displace the requested anchor. Long
MathJax expressions scroll within their own container. Playback controls
precede the plot on every screen size.

For a local preview, serve the website folder over HTTP, for example:
`python -m http.server 8766 --bind 127.0.0.1 --directory website`.
Opening HTML directly with `file://` may block the JSON fetches. The standalone
animated SVG downloads do not need a server.
