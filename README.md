# CIM — ENTSO-E Common Information Model data

Static landing page for CIM-related Graphwise GraphDB repositories and tools
hosted at [cim.ontotext.com](https://cim.ontotext.com/).

**Live (once GitHub Pages is enabled):** https://ontotext-ad.github.io/cim/

## What is on the page

| Section | Destination |
| --- | --- |
| CIMON chat | https://cim.ontotext.com/chat |
| cim-validate | https://cim.ontotext.com/validate ([source](https://github.com/Ontotext-AD/cim-validate)) |
| cim-modelops | https://cim.ontotext.com/modelops ([source](https://github.com/Ontotext-AD/cim-modelops)) |
| GraphDB `relicapgrid` | https://cim.ontotext.com/graphdb/?repositoryId=relicapgrid |
| GraphDB `realgrid10` | https://cim.ontotext.com/graphdb/?repositoryId=realgrid10 |
| GraphDB `cim` | https://cim.ontotext.com/graphdb/?repositoryId=cim |
| GraphDB `cim-history` | https://cim.ontotext.com/graphdb/?repositoryId=cim-history |

ReliCapGrid source: https://github.com/entsoe/relicapgrid/

## Local preview

The site is plain HTML, CSS, and a small JS file at the repository root. Serve
the folder with any static server:

```bash
python3 -m http.server 8080 --directory .
```

Then open http://127.0.0.1:8080/

## Create the GitHub repo

Exact CLI commands: [`docs/create-github-repo.md`](docs/create-github-repo.md).

## GitHub Pages (Ontotext-AD/cim)

This repository publishes with GitHub Actions, not the classic “branch / docs
folder” source. Workflow: [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

Enable Pages **once** after the repo exists:

1. Open https://github.com/Ontotext-AD/cim/settings/pages
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push to `main` (or run the **Deploy GitHub Pages** workflow from the Actions tab).
4. Wait for the `github-pages` environment deployment. The site URL is
   `https://ontotext-ad.github.io/cim/`.

Org or enterprise Pages policies may require an admin to allow GitHub Actions
as a Pages source the first time.

`.nojekyll` is present so GitHub does not run Jekyll on the uploaded artifact.

## Screenshots

CIMON, cim-validate, and cim-modelops cards use captures in [`images/`](images/).
GraphDB repository cards are text-only. See [`images/README.md`](images/README.md)
if a capture needs replacing.

## License

MIT. See [LICENSE](LICENSE).
