# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`script.module.web-pdb` is the Kodi addon packaging of the
[Web-PDB](https://github.com/romanvm/python-web-pdb) debugger. **All development happens upstream.**
This repository is only synchronized with upstream changes and published to the official Kodi
addon repository. Do not implement features or fix debugger bugs here — do it upstream and then sync.

The upstream project is cloned locally at `~/Projects/python-web-pdb`. Check that it is
up to date (`git -C ~/Projects/python-web-pdb pull`) before syncing.

The Python package code is unified: upstream `web_pdb/` already contains all Kodi-specific logic
(`system_adapter.py` detects the Kodi runtime, `asyncio_server.py` has the Kodi `_asyncio` fix),
so the package is copied verbatim, with no local patches.

## Repository Layout and Upstream Mapping

| This repo                               | Upstream                | Sync                              |
|-----------------------------------------|-------------------------|-----------------------------------|
| `script.module.web-pdb/libs/web_pdb/`   | `web_pdb/`              | Mirror exactly (incl. `static/`, `templates/`) |
| `frontend/`                             | `frontend/`             | Mirror, except `frontend/Readme.rst` (may keep as is) |
| `script.module.web-pdb/addon.xml`       | `VERSION`, `Changelog.rst` | Update manually (see below)    |
| `Readme.rst`                            | `Readme.rst`            | Port relevant user-facing changes manually; text is Kodi-specific |

Addon-only files that must **not** be overwritten from upstream:

- `script.module.web-pdb/addon.xml`, `main.py`, `icon.png`, `LICENSE.txt`, `resources/`
- `Readme.rst`, `kodi_message.png`, `Makefile`, `requirements.txt` (Kodistubs for IDE support)
- `.github/workflows/publish-addon.yml`

Upstream files that must **not** be copied here: `tests/`, `setup.py`, `setup.cfg`, `pyproject.toml`,
`uv.lock`, `tox.ini`, `MANIFEST.in`, `.pylintrc`, `Changelog.rst`, upstream workflows, and
especially `VERSION` — the frontend `prebuild` scripts read `../VERSION` first and fall back to
the version in `addon.xml`, so a stray `VERSION` file would override the addon version.

## Sync Procedure

1. Mirror upstream `web_pdb/` into `script.module.web-pdb/libs/web_pdb/` and `frontend/` into
   `frontend/`. Mirror means files deleted or renamed upstream must be removed here as well
   (e.g. old `.eslintrc.js`/`.eslintignore` replaced by `eslint.config.mjs`). Exclude
   `__pycache__/` and `node_modules/`. Ask before deleting files.
2. Rebuild frontend assets: `make frontend-build` (runs `npm run build` in `frontend/` via NVM;
   run `npm install` first if dependencies changed). Webpack automatically outputs to
   `script.module.web-pdb/libs/web_pdb/static/` when that directory exists. Check the upstream
   `frontend/package.json` `engines` field for the required Node.js version.
3. Bump `version` in `script.module.web-pdb/addon.xml` to match upstream `VERSION` and update
   `<news>` from upstream `Changelog.rst` (keep it short: latest version only).
4. If upstream raised the minimum Python version or dropped stdlib modules, check that it is
   still compatible with the Python bundled with the targeted Kodi version (currently Omega,
   `xbmc.python` 3.0.1).
5. Keep `.github/workflows/publish-addon.yml` in line with the frontend toolchain — its
   Node.js version must satisfy upstream `frontend/package.json` `engines`.
6. Verify with `git status`/`git diff --stat` that only expected files changed and no file mode
   changes were introduced (images and other files must not be executable).

Optionally run Kodi addon checker locally (same as CI):
`kodi-addon-checker --branch omega script.module.web-pdb`

## Publishing

Pushing a git tag (except `*-beta` tags) triggers `.github/workflows/publish-addon.yml`, which
builds the frontend, runs `kodi-addon-checker`, and submits a PR to `xbmc/repo-scripts`
(`omega` branch). Never create or push tags without explicit confirmation.
