# Contributing to the docs

## Where to write

- Put your pages in **your own folder** under `docs/`, for example `docs/analytics/export.md`.
  Do not edit another group's folder.
- Write Markdown (`.md`). A folder needs at least an `index.md`, which becomes its landing page.
- Do **not** edit `mkdocs.yml`. The navigation is built from the folder tree: a new folder or
  file appears in the menu by itself. Prefix file names with numbers (`01-intro.md`) to control order.
- Existing places stay as they are: OpenAPI files in `docs/api/`, decision records in
  `docs/architecture/adr/`, runbooks in `docs/runbooks/`.

## Showing an OpenAPI file

Put the file in `docs/api/` and add this line to a page (the path is relative to the page):

```
<swagger-ui src="../api/my-service.yaml"/>
```

If your file refers to another file with `$ref: './other.yaml'`, both files must be in the same folder.

## Preview on your machine

```bash
pip install -r docs/requirements.txt
mkdocs serve
```

Open <http://127.0.0.1:8000>. Run `mkdocs build --strict` before you push: it is the same check CI runs.

## What CI checks

The workflow `.github/workflows/docs.yml` runs on every pull request that changes `docs/`,
`mkdocs.yml` or `.readthedocs.yaml`. It builds the site with `--strict`, so a broken link, a
page that is not found, or an invalid config fails the check. After a merge, Read the Docs
rebuilds and publishes the site.
