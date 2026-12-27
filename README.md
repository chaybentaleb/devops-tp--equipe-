# devops-tp--equipe-

Projet TP DevOps réalisé en binôme par **Chaymae Bentaleb** (`chaybentaleb`, rôles **A** — Release/Finalisation et **D** — Infrastructure/Terraform) et **MarwanFo** (rôle **B**), avec workflow Git (`main` / `develop`), CI/CD GitHub Actions, publication d'image Docker sur GHCR et gestion d'infrastructure via Terraform.

## Équipe & rôles

- **Chaymae Bentaleb** (`chaybentaleb`) : Rôle A (Release / Finalisation / Documentation) & Rôle D (Infrastructure Terraform / Workspaces Docker)
- **MarwanFo** : Rôle B (Code review, validation des PRs & tests)

## Architecture & dépôt

- **Dépôt** : `chaybentaleb/devops-tp--equipe-`
- **Branches** :
  - `main` : branche de release (protégée par PR + approbation), taggée `v1.0.0` après fusion de `develop`.
  - `develop` : branche d'intégration des fonctionnalités et de la documentation.
  - Branches de travail : `feature/about`, `feature/cd`, `docs/infra`.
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
pip install -r requirements.txt
pytest -v
python app.py