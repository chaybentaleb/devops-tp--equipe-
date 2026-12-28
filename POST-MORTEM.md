# Compte rendu d'incident (Post-mortem — Phase P8)

- **Version testée :** `v1.0.0` (`65e68d5cf67678c9b902d76904391c4c1ae4babb`)
- **Image GHCR :** `ghcr.io/chaybentaleb/devops-tp--equipe:65e68d5cf67678c9b902d76904391c4c1ae4babb`
- **Date de l'atelier :** 28 décembre 2026

---

## Rôle A — Le Capitaine (`chaybentaleb`)

<!-- À compléter par l'étudiant A (coordination, relance docker compose start app et synthèse) -->

---

## Rôle B — Le Maître des Conteneurs (`MarwanFo`)

Lors de l'atelier P8 sur la release `v1.0.0`, j'ai lancé la stack Docker Compose (`app` + `prometheus`) puis provoqué la panne simulée à `01:10:41` (`00:10:41 UTC`) avec `docker compose stop app`. L'isolation du service applicatif dans un conteneur multi-stage non-root (`appuser`) doté d'un `HEALTHCHECK` et l'étiquetage immuable des images par SHA Git sur GHCR (`ghcr.io/chaybentaleb/devops-tp--equipe:65e68d5cf67678c9b902d76904391c4c1ae4babb`) ont permis un redémarrage rapide ainsi qu'un retour arrière fiable et reproductible sur la version `v1.0.0` (endpoints `/health` et `/about` validés).

---

## Rôle C — Le Gardien du Pipeline (`MarwanFo`)

J'ai supervisé l'incident via la métrique Prometheus `up{job="tp-app", instance="app:5000"}` (scrape toutes les 5 s) et relevé la chronologie complète :

| Heure (locale +01 / UTC) | Événement | État Prometheus (`up`) |
|---|---|---|
| `01:10:27` / `00:10:27` | Démarrage de la stack (`docker compose up --build -d`) | Initialisation |
| `01:10:41` / `00:10:41` | État nominal vérifié (`/health` et `/about` OK), puis déclenchement de la panne (`docker compose stop app`) | `1` |
| `01:10:52` / `00:10:52` | Détection de l'indisponibilité (~11 s après arrêt), puis relance (`docker compose start app`) | `0` |
| `01:11:02` / `00:11:02` | Retour à la normale confirmé après 10 s | `1` |

La supervision Prometheus combinée au pipeline CI/CD (`quality`, `security`, `terraform`, `docker`, `deploy`) assure à la fois la détection rapide des pannes en exécution et le blocage en amont des erreurs de code et vulnérabilités.

---

## Rôle D — L'Architecte du Cloud (`chaybentaleb`)

<!-- À compléter par l'étudiant D (relevé du SHA v1.0.0 et retour arrière Terraform) -->
 
## Section D — Retour arriere Terraform (chaybentaleb) 
- SHA cible : v1.0.0 (65e68d5) dans infra/ (workspaces default/8080 et production/8081). 
- Verification du plan avec l image v1.0.0 / SHA (sans valeur yes). 
 
## Section A — Coordination et relance (chaybentaleb) 
- Relance du service via docker compose start app et verification retour de up a 1 + /health 200. 
- Push sur docs/post-mortem et ouverture de la PR vers develop. 
