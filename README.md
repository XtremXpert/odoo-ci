# odoo-ci

Ce dépôt ne garde qu'un rôle : construire et publier l'**image de test** du gate `tests.yml` de [diverse-cite-com/diverse-odoo](https://github.com/diverse-cite-com/diverse-odoo).

- `test-image/Dockerfile` — image de job : base Odoo officielle, Chrome for Testing, outillage de test (manifestoo, checklog-odoo, coverage) et scripts OCA épinglés par commit.
- `.github/workflows/test-image.yml` — la construit et la pousse sous `ghcr.io/xtremxpert/odoo-ci:20.0`.

L'ancienne chaîne GitLab partagée — pipeline DinD, runner, image de job enterprise — a été **retirée le 30 novembre 2026**. Elle n'était plus utilisée depuis la bascule vers GitHub Actions, et les images de production de `diverse-odoo` sont construites depuis `ubuntu:noble` avec le paquet Odoo 20.0 Community.
