# DevOps-Journey

**Sprint public de 12 semaines vers l'emploi IT à Lyon** — cloud, DevOps, Azure, Kubernetes, SRE, observabilité et fiabilité.

Ce dépôt documente une reconversion structurée depuis une expérience significative en télécom / courants faibles vers les métiers cloud et DevOps : preuves publiques, fil rouge fonctionnel, progression mesurable, certifications et démarche carrière.

- **Début** : 23 décembre 2026
- **Fin cible** : au plus tard le 23 mars 2027 (60 jours travaillés × 8 h = 480 h)
- **Tableau de bord** : [`docs/progression.md`](docs/progression.md)
- **Plan public** : [`progression/plan.yaml`](progression/plan.yaml)

## Fil rouge : « Carnet de candidatures »

Le projet fil rouge est un **CRM de candidatures** simple et transparent : suivre ses candidatures, relances et entretiens, sans scraping de sites d'emploi et sans collecte massive de données personnelles.

- Saisie manuelle, ajout rapide et import CSV de ses propres données.
- Démo publique avec **données fictives uniquement**.
- Données personnelles réelles jamais publiées.
- Aucune dépendance à l'API France Travail Offres d'emploi (retirée en octobre 2026).

Le fil rouge évolue chaque semaine : API + base + UI + tests → Docker et CI → déploiement HTTPS, sauvegardes et rollback → Azure avec Bicep → Terraform et OIDC → Kubernetes et GitOps → durcissement → observabilité → fiabilité et game day → capstone.

Voir [`fil-rouge/README.md`](fil-rouge/README.md).

## Progression publique

Les fichiers de `progression/` sont **générés** depuis un espace de pilotage privé (état du coach, patterns, journal privé). Seuls des agrégats et des contenus nettoyés sont publiés ici :

- [`progression/progress.yaml`](progression/progress.yaml) — avancement, heures, niveaux de compétence ;
- [`progression/evidence.yaml`](progression/evidence.yaml) — preuves publiques ;
- [`progression/journal/`](progression/journal/) — résumés de journée sans donnée sensible ;
- [`progression/plan.yaml`](progression/plan.yaml) — feuille de route des 12 semaines ;
- [`docs/progression.md`](docs/progression.md) — tableau de bord lisible.

**Ne sont jamais publiés** : noms d'entreprises ou de contacts, candidatures nominatives, salaires, notes personnelles, secrets ou fichiers `.env`.

## Structure du dépôt

```text
.
├── README.md
├── docs/
│   └── progression.md        # tableau de bord généré
├── fil-rouge/                # projet « Carnet de candidatures »
│   └── README.md
└── progression/
    ├── plan.yaml             # feuille de route 12 semaines
    ├── progress.yaml         # agrégats générés
    ├── evidence.yaml         # preuves publiques
    └── journal/              # résumés nettoyés
```

## Principes

- **Preuves avant déclarations** : chaque compétence est démontrée par du code, un test, un déploiement, un document ou une démo.
- **Petits lots, intégration fréquente** : branches courtes, commits conventionnels, feedback rapide.
- **Sécurité et coûts maîtrisés** : aucun secret dans Git, moindre privilège, budget plafonné, ressources de lab supprimées après usage.
- **Honnêteté** : profil junior en reconversion, preuves publiques à l'appui ; aucune survente de niveau.
- **Données personnelles** : saisie manuelle uniquement, aucun scraping, démo avec données fictives.
