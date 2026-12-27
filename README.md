# www.facchini.eti.br

The website of Miguel Facchini's open-source systems: one card per system on the home
page, and a page for each one with its screens and links. Portuguese at the root, English
under `/en/`.

- **Content:** everything is in [`sistemas.yaml`](sistemas.yaml). To add a system, add an
  item there and its screenshots under `estatico/imagens/<id>/`. Screenshots in English or
  Spanish go in `estatico/imagens/<id>/en/` and `.../es/` with the same file name; the page
  in that language uses them, and falls back to the Portuguese one when a file is missing.
- **Build:** `pip install -r requirements.txt && python construir.py` (into `_site/`).
- **Publishing:** the site runs on the VPS, in Dokploy ([`deploy/`](deploy/)). Its builder
  fetches `main` every 2 minutes and rebuilds the site on every new commit and every 10
  minutes, so each system shows its newest GitHub release; nginx serves it behind Dokploy's
  Traefik, and `facchini.eti.br` redirects to `www.facchini.eti.br`. A merge to `main` is live
  within 2 minutes, with nothing else to run. GitHub Actions checks that the site builds,
  lints `construir.py` with ruff (`ruff.toml`: the classic rules, `E4, E7, E9, F`), and holds a
  pull request whose `deploy/compose.yml` brings an image published less than 7 days ago
  (`image-age.yml`) or a Python package that young (`package-age.yml`); the `skip-cooldown` label
  turns either into a warning.
- **Changing the server side** (`deploy/`): a pull request. After the owner merges it, with every
  check green, the VPS runs `deploy/setup.sh` by itself within a few minutes: it creates or updates
  the Compose in Dokploy, deploys it and checks the pages, the redirect and the HTTPS certificates.
  The VPS asks GitHub; GitHub never reaches it. The result goes to the owner's Discord, and
  Actions → **Aplicar** → `tudo` runs it again after a failure (only the owner's runs count). By
  hand: `deploy/apply.sh` from a machine with `ssh vps`.

## Shared workflows of the public repositories

`.github/workflows/reusable-lint.yml`, `reusable-image-age.yml` and `reusable-package-age.yml` are copies, for the owner's
public repositories (Kaladrius, this one), of the shared workflows of facchini-miguel/arauto,
which is private: a public repository cannot call a private one's workflows. The owner decided
it: "coloca o que o ci faz no facchini.eti.br, ele fica para os publicos ... e para o privado,
deixa o arauto". Their source is arauto's: a change is made there and brought here by a pull
request, the same from the `name:` line on, and arauto's CI warns while they differ. How they
work and their inputs: arauto's README, "Shared workflows". A caller pins a commit of this
repository: `uses: facchini-miguel/facchini.eti.br/.github/workflows/reusable-lint.yml@<sha>`.
