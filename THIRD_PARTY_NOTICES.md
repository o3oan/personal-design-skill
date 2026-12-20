# Third party dependencies and fonts

This package does not bundle Python dependency distributions, font files, LibreOffice, Poppler, fontconfig, or PowerPoint. Install and use them under their own licenses. See `requirements.txt` for Python dependency names and version ranges. In particular, PyMuPDF is offered under AGPLv3 or a commercial license; CairoSVG uses LGPLv3. The optional external fonts named in the README are not included in this package.

This notice does not grant rights to third party software or fonts.

## Bundled illustration assets

- **Humaaans** by Pablo Stanley: 79 SVG files in `assets/third-party/humaaans/`. The official site https://www.humaaans.com/ identifies the collection as CC0. These files are separate illustration assets, not part of this package's MIT authored code.
- **IRA Design** by Creative Tim: 111 SVG files in `assets/third-party/ira-design/`. The upstream repository https://github.com/ira-design/ira-illustrations identifies the collection as MIT. The upstream license text is preserved at `assets/third-party/ira-design/LICENSE.md`.
- **Open Peeps** by Pablo Stanley: 358 SVG files in `assets/third-party/open-peeps/`. The official download page https://pablostanley.gumroad.com/l/openpeeps identifies the collection as CC0. Duplicate user-provided archives were deduplicated before bundling.

- **Open Doodles** by Pablo Stanley: 33 SVG files in `assets/third-party/open-doodles/`, downloaded from the official site https://www.opendoodles.com/ (the files linked from its download buttons). The site states the collection is free for commercial and personal use with no credit required. These files are separate illustration assets, not part of this package's MIT authored code.

The illustration assets are separate from this package's authored code and documentation.
