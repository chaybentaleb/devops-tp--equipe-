# devops-tp--equipe-

![CI](https://github.com/chaybentaleb/devops-tp--equipe-/actions/workflows/ci.yml/badge.svg)

Projet TP DevOps réalisé en binôme par **Chaymae Bentaleb** (`chaybentaleb`, rôles **A** — Release/Finalisation et **D** — Infrastructure/Terraform) et **Marwane Faridi** (`MarwanFo`, rôles **B** — Docker/Prometheus/GHCR et **C** — Pipeline CI/Sécurité), avec workflow Git (`main` / `develop`), CI/CD GitHub Actions, publication d'image Docker sur GHCR et gestion d'infrastructure via Terraform.

## Équipe & rôles

- **Chaymae Bentaleb** (`chaybentaleb`) :
  - **Rôle A — Le Capitaine** : Dépôt Git, application Flask, tests, releases & documentation
  - **Rôle D — L'Architecte du Cloud** : Infrastructure Terraform (`infra/`), workspaces Docker (`staging` / `production`) & job `deploy`
- **Marwane Faridi** (`MarwanFo`) :
  - **Rôle B — Le Maître des Conteneurs** : `Dockerfile` multi-stage non-root (`appuser`), `docker-compose.yml`, supervision Prometheus & job `docker` (GHCR)
  - **Rôle C — Le Gardien du Pipeline** : Pipeline CI (jobs `quality` & `security`), audit de sécurité, `pre-commit` & `Dependabot`

## Architecture & dépôt

- **Dépôt** : `chaybentaleb/devops-tp--equipe-`
- **Branches** :
  - `main` : branche de release (protégée par PR + approbation), taggée `v1.0.0` après fusion de `develop`.
  - `develop` : branche d'intégration des fonctionnalités et de la documentation.
  - Branches de travail : `feature/application`, `fix/securite`, `feature/ci`, `feature/docker`, `feature/terraform`, `feature/cd`, `feature/about`, `docs/infra`, `docs/docker-pipeline`.
- **Application** : service web Flask exposant `/health`, `/tasks` (`GET`, `POST`, `PUT /tasks/<id>/done`), `/metrics` (Prometheus) et `/about` (`{"team": "chaybentaleb-MarwanFo"}`, port interne `5000`).
- **Infrastructure (`infra/`)** :
  - `main.tf` : réseau Docker (`docker_network.app_net`), image (`docker_image.app`) et conteneur (`docker_container.app`).
  - `variables.tf` : variables d'environnement (`environment`, `external_port`, `image`, etc.).
  - `outputs.tf` : sortie `app_url`.
  - `.terraform.lock.hcl` : verrouillage des providers (`kreuzwerker/docker`, etc.).
  - Workspaces : `default` (staging, port `8080`) et `production` (port `8081`).
- **CI/CD (`.github/workflows/ci.yml`)** : jobs `quality`, `security`, `terraform`, `docker` et `deploy`.

## Commandes Python

```cmd
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
pytest -v
python app.py