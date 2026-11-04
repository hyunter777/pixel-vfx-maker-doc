# Pixel VFX Maker

English manual, runtime API guide and public support resources for **Pixel VFX Maker**, a pixel effect authoring tool for Unity.

- Documentation: https://hyunter777.github.io/pixel-vfx-maker-doc/
- Quick start: https://hyunter777.github.io/pixel-vfx-maker-doc/quick-start/
- Runtime and export API: https://hyunter777.github.io/pixel-vfx-maker-doc/runtime/
- Q&A: https://github.com/hyunter777/pixel-vfx-maker-doc/discussions/categories/q-a
- Bug reports: https://github.com/hyunter777/pixel-vfx-maker-doc/issues
- Publisher website: https://www.flycat.co.kr

This repository contains documentation, support templates and documentation screenshots. The Unity project, product implementation, packages, paid assets and font files are excluded. The API guide is maintained prose with usage examples; building it does not require Unity or product source.

## Build and preview

Use Python 3.12 and a local virtual environment. Run from the directory containing this README and `mkdocs.yml` (the public repository root, or `docs/site` in the source repository):

```powershell
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements.txt
.venv/Scripts/python.exe scripts/build.py
.venv/Scripts/python.exe -m mkdocs serve
```

On Linux/macOS use `.venv/bin/python`. The build runs `mkdocs build --strict` and checks the public file allowlist, local links and anchors. Output `site/`, `.venv/`, `.build/` and Python caches are ignored. No global packages are changed. `--output` selects a directory outside the documentation source.

## Support

See [SUPPORT.md](SUPPORT.md). Use Q&A for usage questions and Issues for reproducible bugs. Do not post the purchased package or private information.

## Publication

**Prepared locally; publication awaits publisher approval.** The links above are intended destinations; a local build does not prove that they are online. Creation and publication of `hyunter777/pixel-vfx-maker-doc`, Pages, Homepage and Discussions changes require that approval. The private source repository remains `hyunter777/pixel-vfx-maker`; its name and origin are unchanged. The source repository's publishing script contains the sequence and uses a separate documentation-only repository; never deploy the Unity repository.

The intended Pages source is **`gh-pages` at `/`**, with Homepage set to the documentation URL. `deployment/pages-workflow.yml` is a dormant manual workflow template kept outside `.github/workflows`. Do not activate it before approval. `deployment/welcome.md` is the prepared Discussions announcement. The public repository does not contain the private repository administration script.

Copyright (c) 2026 FlyCat. See [LICENSE](LICENSE) and the manual's [support and licenses](docs/en/support-license.md). The site uses system fonts with `font: false` and ships no font files.
