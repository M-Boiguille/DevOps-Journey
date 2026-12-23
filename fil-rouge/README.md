# Fil rouge — Carnet de candidatures

**CRM de candidatures** pour suivre sa recherche d'emploi de façon structurée : candidatures, statuts, relances, prochaines actions et entretiens.

> Démo publique avec **données fictives uniquement**. Aucun nom réel d'entreprise, de contact ou de salaire.

## Objectifs

- Saisir une candidature en moins de 30 secondes (formulaire d'ajout rapide).
- Retrouver, filtrer et mettre à jour ses candidatures (statut, prochaine action, date).
- Importer ses propres données via un **CSV** (saisie manuelle, aucun scraping).
- Exposer une API HTTP lisible et testée, avec une base SQLite locale.
- Servir de support concret à tout le parcours cloud/DevOps : conteneurisation, CI, déploiement, IaC, Kubernetes, observabilité, fiabilité.

## Hors périmètre

- **Aucun scraping** de sites d'emploi (LinkedIn, Indeed, HelloWork, Welcome to the Jungle, APEC, etc.).
- **Aucune collecte massive** de données personnelles.
- **Aucune dépendance** à l'API France Travail Offres d'emploi (retirée en octobre 2026).
- Pas de données réelles dans ce dépôt public : la démo utilise un jeu de données fictif.

## Modèle de données (v0)

Table `applications` :

| Colonne | Description |
|---|---|
| `id` | Identifiant technique |
| `entreprise` | Nom de l'entreprise (fictif en démo) |
| `poste` | Intitulé du poste |
| `source` | Origine : manuel, rapide, CSV |
| `statut` | À postuler, envoyée, relance, entretien, offre, refus |
| `date_candidature` | Date d'envoi (ISO) |
| `prochaine_action` | Action et date de relance |
| `notes` | Notes libres |

## API v0 prévue

| Méthode | Route | Rôle |
|---|---|---|
| `GET` | `/health` | Vérification de santé |
| `GET` | `/` | Page HTML : formulaire d'ajout rapide + liste |
| `GET` | `/applications` | Liste des candidatures |
| `POST` | `/applications` | Création avec validation minimale (400 si invalide) |

## Stack visée

- **v0** : Python 3 (stdlib HTTP + SQLite), page HTML minimale, tests `unittest`.
- **S1–S2** : Docker multi-étapes non-root, Docker Compose, CI GitHub Actions (lint, tests, build, scan), image GHCR.
- **S3** : déploiement Hetzner/KodeBox avec HTTPS, sauvegardes, rollback testé et runbook.
- **S4–S5** : Azure (Bicep), Terraform, OIDC GitHub → Azure, Key Vault, environnements multiples.
- **S6–S10** : Kubernetes/GitOps, durcissement, observabilité, fiabilité et game day, capstone.

## Feuille de route

Voir [`progression/plan.yaml`](../progression/plan.yaml) et le tableau de bord [`docs/progression.md`](../docs/progression.md).
