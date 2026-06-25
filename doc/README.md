# WSL open source documentation

This site is built with [MkDocs](https://www.mkdocs.org/) and the
[Material](https://squidfunk.github.io/mkdocs-material/) theme.

## Prerequisites

```
$ pip install -r doc/requirements.txt
```

## Build and preview

Run from the `doc/` directory:

```
$ mkdocs serve
```

Then open `http://127.0.0.1:8000/`. This previews the **current** docs only
(the version selector stays empty locally). To preview the full multi-version
site, see [Versioning](#versioning) below.

To produce a static single-version build, run `mkdocs build` (output goes to
`doc/site/`, which is git-ignored). On every push to `main`/`master`, CI
(`.github/workflows/documentation.yml`) builds the site and deploys it to
GitHub Pages via the GitHub Actions Pages workflow (no extra branches).

## API reference

The WSLc (WSL container) API reference lives under `doc/api-reference/`,
organized as one page per symbol (C, C++, and C#). These pages are ordinary
markdown files — edit them directly to update the docs. Per-folder `.pages`
files control navigation order (via the awesome-pages plugin), so when you add
a new symbol page, add its filename to the `nav:` list in the sibling `.pages`
file.

The API reference is its **own MkDocs project** (`doc/mkdocs-api.yml`),
separate from the main site (`doc/mkdocs.yml`). This is what lets it be
versioned independently — see [Versioning](#versioning). To preview just the
API reference while editing it:

```
$ mkdocs serve -f doc/mkdocs-api.yml
```

The main site links to it via `doc/docs/api.md`, which redirects to
`/api-reference/latest/`.

## Versioning

Only the **API reference** is versioned. The rest of the documentation is a
single, always-current site. On the published site, the API reference pages show
a **version selector** so readers can switch between every release's API docs
(plus an in-progress `dev` build); the other pages have no selector. It is
designed so that:

- **You never manage a `gh-pages` branch**, and the GitHub Pages source stays on
  the default **GitHub Actions** deployment — nothing to reconfigure.
- **A release's API docs are just the repo at its git tag.** There are no
  per-version copies committed to `main`; history *is* the version store.

### How it works

`build_versioned_docs.py` does two things:

1. Builds the **main site once** from the current branch (single version).
2. Rebuilds the **API reference** for every qualifying release tag plus the
   current branch (as `dev`), and lays them out side by side under
   `api-reference/` with a version selector.

```
public/
├── index.html              # main site home (unversioned)
├── dev-loop/  debugging/  technical-documentation/   ...the main docs
├── api/                    # redirect into api-reference/latest/
└── api-reference/          # the versioned API reference
    ├── versions.json       # the version list the selector reads
    ├── index.html          # redirects to the default (newest release)
    ├── 3.0.0/              # API docs built from tag v3.0.0
    ├── 3.1.0/              # API docs built from tag v3.1.0
    ├── latest/             # alias -> newest release
    └── dev/                # API docs built from the current branch
```

Only tags **at or above a minimum version** are built (default `3.0.0`), so
older tags that predate these docs are skipped automatically. Change the floor
with `--min-version`, e.g. `python doc/build_versioned_docs.py --min-version 4.0.0`.

CI (`.github/workflows/documentation.yml`) runs that script and publishes the
result through the existing GitHub Actions Pages deploy. mike is used only as a
local build tool to generate the API-reference selector layout; it writes to a
temporary local branch that is **never pushed**.

### Cutting a new release

Just tag the release (at or above the minimum version) — CI does the rest:

```
$ git tag v3.1.0
$ git push origin v3.1.0
```

On the next docs deploy, `v3.1.0` appears in the API-reference version selector
and becomes the default (`latest`) version. Pushes to `main`/`master` refresh
the `dev` build (and the unversioned main site).

To fix an already-released version's API docs, edit the files on a branch off
that tag and move the tag (or cut a patch tag like `v3.1.1`); the next build
picks it up automatically. Because every version is rebuilt from its tag on each
run, the site is always reproducible from git alone.

### Previewing the full versioned site locally

```
$ python doc/build_versioned_docs.py --output public
$ python -m http.server -d public 8000   # open http://127.0.0.1:8000/
```

The version selector appears in the header on the API reference pages
(`/api-reference/...`). Requires `mike`, which is included in `requirements.txt`.