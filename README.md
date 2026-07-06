# test-ppc-quarto-shiny-python

Minimal reproduction: static images in the `images/` folder of a Quarto
Dashboard + Shiny-for-Python app aren't reliably served once deployed (e.g.
to Posit Connect / Posit Connect Cloud), even though the same project works
fine under `quarto preview` locally.

Reference: <https://quarto.org/docs/interactive/shiny/resources.html> —
"Asset Resources" documents `images/`, `css/`, `js/`, `www/` as the special
sub-directories Quarto uses to expose static files to a Shiny document.

## What's here

`index.qmd` is a single-page dashboard with one image, `images/logo.png`,
referenced three different ways:

1. **`format.dashboard.logo`** — the YAML-level dashboard logo field.
2. **Literal markdown image** — `![](images/logo.png)`.
3. **Dynamically-constructed `ui.img` src** — built from an f-string in a
   Python code chunk (`f"images/{filename}"`), rather than a literal string
   Quarto's static analysis can discover at render time.

## Running locally

```bash
uv venv .venv
uv pip install -p .venv -r requirements.txt
source .venv/bin/activate
quarto preview index.qmd
```

## Observed behaviour

- **Locally** (`quarto preview`): images 1 and 2 (literal references) load
  correctly — Quarto's Shiny code generation detects the literal
  `images/logo.png` string and adds it to the generated `app.py`'s
  `_static_assets` allowlist. Image 3 (the dynamically-built src) 404s,
  since Quarto can't statically discover a path built at runtime.

- **Deployed to Posit Connect**: all three images 404, *including* the
  literal dashboard `logo:` reference (image 1) and the literal markdown
  image (image 2) — the exact case the docs describe as supported. Deploy
  log shows Quarto pre-rendering successfully (version 1.9.38 in our case)
  and correctly parsing the YAML, but the images are never served at
  runtime.

## Expected behaviour

Per the linked docs, files in `images/` (however referenced) should be
servable by the Shiny runtime both locally and once deployed.

## Environment notes

- Reproduced against Quarto 1.9.38 on Posit Connect (Connect version
  2026.06.0).
- Locally reproduced against a from-source Quarto CLI dev build; the
  literal-reference case (1 and 2) working locally but not on Connect
  suggests either a version regression/gap, or a difference in how Connect's
  pre-render step packages/serves the `images/` directory compared to
  `quarto preview`.
