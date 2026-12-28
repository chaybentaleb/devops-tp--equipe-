# devops-tp--equipe-

![CI](https://github.com/chaybentaleb/devops-tp--equipe-/actions/workflows/ci.yml/badge.svg)

Projet TP DevOps réalisé en binôme par **Chaymae Bentaleb** (`chaybentaleb`, rôles **A** — Release/Finalisation et **D** — Infrastructure/Terraform) et **MarwanFo** (rôles **B** — Docker/Prometheus/GHCR et **C** — Pipeline CI/Sécurité), avec workflow Git (`main` / `develop`), CI/CD GitHub Actions, publication d'image Docker sur GHCR et gestion d'infrastructure via Terraform.

## Équipe & rôles

- **Chaymae Bentaleb** (`chaybentaleb`) :
  - **Rôle A — Le Capitaine** : Dépôt Git, application Flask, tests, releases & documentation
  - **Rôle D — L'Architecte du Cloud** : Infrastructure Terraform (`infra/`), workspaces Docker (`staging` / `production`) & job `deploy`
- **MarwanFo** :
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
```

## Commandes Docker & Supervision (Rôle B)

### Build local et vérification non-root

```bash
docker build -t tp-devops:local .
docker run --rm tp-devops:local whoami   # attendu : appuser
docker images tp-devops:local
```

### Lancer la stack complète avec Prometheus (Docker Compose)

```bash
docker compose up --build -d
curl http://localhost:5000/health        # attendu : {"status":"ok"}
curl http://localhost:5000/about         # attendu : {"team":"chaybentaleb-MarwanFo"}
docker compose ps                        # attendu : healthy
# Ouvrir Prometheus sur http://localhost:9090 et exécuter la requête : up (attendu : 1)
docker compose down
```

### Exécuter l'image publique publiée sur GHCR

```bash
docker pull ghcr.io/chaybentaleb/devops-tp--equipe:latest
docker run --rm -p 5000:5000 ghcr.io/chaybentaleb/devops-tp--equipe:latest
```

*(Sur Mac Apple Silicon, ajouter `--platform linux/amd64`.)*

## Pipeline CI/CD & Qualité (Rôle C)

### Schéma du pipeline

```mermaid
flowchart LR
    T["Push / Pull Request<br/>(develop, main)"] --> Q["quality<br/>ruff · pytest · bandit · pip-audit"]
    T --> S["security<br/>gitleaks · trivy (fs)"]
    T --> TF["terraform<br/>fmt · init · validate · trivy (config)"]
    Q --> D["docker<br/>build · trivy (image)<br/>push GHCR (main)"]
    S --> D
    D --> DEP["deploy (main uniquement)<br/>terraform apply · curl /health · destroy"]
    TF --> DEP
```

### Rôle de chaque job

| Job | Déclenchement | Outils & contrôles |
|---|---|---|
| **`quality`** | PR (`develop`, `main`) & push (`main`) | `ruff` (lint), `pytest --cov=app --cov-fail-under=70` (tests + couverture), `bandit` (SAST Python), `pip-audit` (CVE dépendances Python) |
| **`security`** | PR (`develop`, `main`) & push (`main`) | `gitleaks` (détection de secrets dans l'historique Git), `trivy` (`fs`, `HIGH`/`CRITICAL`) |
| **`terraform`** | PR (`develop`, `main`) & push (`main`) | `terraform fmt -check -recursive`, `terraform init -backend=false`, `terraform validate`, `trivy` (`config` IaC) |
| **`docker`** | Après `quality` et `security` | Build multi-stage, scan `trivy` sur l'image (`HIGH`/`CRITICAL`, `ignore-unfixed`), puis publication sur GHCR (`:latest` et `:<sha>`) sur push vers `main` |
| **`deploy`** | Push sur `main`, après `docker` et `terraform` | Déploiement éphémère de l'image `:<sha>` via `terraform apply`, vérification `curl --fail http://localhost:8080/health`, puis nettoyage `terraform destroy` |

### Contrôles locaux (`pre-commit`) et mises à jour (`Dependabot`)

- **`pre-commit`** (`.pre-commit-config.yaml`) : exécute `ruff` et `gitleaks` avant chaque commit :
  ```bash
  pip install pre-commit
  pre-commit install
  pre-commit run --all-files
  ```
- **`Dependabot`** (`.github/dependabot.yml`) : ouvre chaque semaine des Pull Requests vers `develop` pour maintenir à jour les dépendances `pip` et les `github-actions`.
