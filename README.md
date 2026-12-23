# Communauté Designs de Noto

Brouillons **Designs** rendus publics depuis l’application Noto.

- `index.json` : liste des brouillons publiés (titre, description, étiquettes, auteur, dates, aperçu).
- `drafts/<id>.json` : le brouillon (pages et calques) ; `drafts/<id>.svg` : son aperçu.

Pour publier, Noto ouvre une *issue* `[publish]` avec le brouillon ; la GitHub Action de ce dépôt
la vérifie, ajoute les fichiers et met l’index à jour. Une issue `[remove] <id>` ouverte par l’auteur retire son brouillon.
Les brouillons publiés sont réutilisables librement par les utilisateurs de Noto.
