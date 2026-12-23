# Sécurité et données

- **Aucun secret** (clé API, token, mot de passe, certificat privé) ne doit être committé. Utiliser les variables d'environnement et les fichiers `.env` locaux ignorés par Git.
- Les données personnelles de recherche d'emploi (entreprises, contacts, candidatures, salaires, ressentis) ne sont **jamais** publiées dans ce dépôt.
- La démo du fil rouge utilise uniquement des **données fictives**.
- Aucun scraping de sites d'emploi ; saisie manuelle ou import CSV de ses propres données.
- En cas de secret exposé : le révoquer et le rotationner immédiatement, puis nettoyer l'historique avant toute nouvelle publication.

Pour signaler un problème de sécurité, ouvrir une *private security advisory* GitHub plutôt qu'une issue publique.
