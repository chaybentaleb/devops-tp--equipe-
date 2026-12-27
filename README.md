# devops-tp--equipe-

Projet TP DevOps réalisé en binôme par **Chaymae Bentaleb** (`chaybentaleb`, rôles **A** — Release/Finalisation et **D** — Infrastructure/Terraform) et **MarwanFo** (rôle **B**), avec workflow Git (`main` / `develop`), CI/CD GitHub Actions, publication d'image Docker sur GHCR et gestion d'infrastructure via Terraform.

## Architecture & dépôt

- **Dépôt** : `chaybentaleb/devops-tp--equipe-`
- **Branches** :
  - `main` : branche de release (protégée par PR + approbation), taggée `v1.0.0` après fusion de `develop`.
  - `develop` : branche d'intégration des fonctionnalités et de la documentation.
- **Application** : service web (Flask/Gunicorn) exposant l'endpoint `/health` (port interne `5000`).
- **Infrastructure (`infra/`)** :
  - `main.tf` : réseau Docker (`docker_network.app_net`), image (`docker_image.app`) et conteneur (`docker_container.app`).
  - `variables.tf` : variables d'environnement (`environment`, `external_port`, `image`, etc.).
  - `outputs.tf` : sortie `app_url`.
  - `.terraform.lock.hcl` : verrouillage des providers (`kreuzwerker/docker`, etc.).
- **CI/CD (`.github/workflows/ci.yml`)** : jobs `quality`, `security`, `terraform`, `docker` et `deploy`.

## Workflow Git & release

1. Travail sur des branches dédiées créées depuis `develop` (ex. `feature/cd`, `docs/infra`).
2. Pull Request vers `develop` avec revue/approbation du binôme (`MarwanFo`) et checks verts.
3. Release `v1.0.0` : PR `develop` -> `main`, validation du pipeline complet (incluant `deploy`), passage de la visibilité du package GHCR en **Public**, puis tag :

```cmd
git switch main
git pull
git tag v1.0.0
git push origin v1.0.0