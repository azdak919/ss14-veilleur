# AGENTS.md — Veilleur SS14

## Règles obligatoires pour les agents

- Faire uniquement ce que demande l’issue, sans remaniement non demandé. Travailler sur une branche et ouvrir une pull request vers `main` ; ne jamais pousser directement sur `main`.
- Chaque commit est signé `Azdak <azdak-qc@proton.me>`, auteur et committer, avec `git commit -s` (ligne `Signed-off-by`). Configurer ces valeurs localement pour le dépôt.
- Ne jamais mentionner le nom légal du propriétaire, son domaine personnel ni ses autres adresses de courriel dans le code, les commits (y compris leur auteur), la configuration ou la documentation. Ce projet est publié uniquement sous le pseudonyme Azdak.
- Ne jamais faire de push forcé ni réécrire un historique déjà poussé. Ajouter explicitement les fichiers voulus (`git add chemin/vers/fichier`) ; jamais `git add -A` ni `git add .`.
- Ne jamais désactiver un workflow ou un test pour faire taire un échec : corriger la cause.
- Ne toucher à aucun secret. Ne jamais versionner de jeton ni de secret.
- Quand un chantier change, mettre à jour `CHANTIERS.md` à la racine du dépôt dans la même pull request (le créer s’il n’existe pas). Chaque chantier ouvert correspond à une seule issue GitHub portant l’étiquette « chantier ».
- Rédiger l’interface et les textes en français, avec les termes de l’OQLF. Utiliser des systèmes de design libres et éprouvés plutôt que du CSS entièrement fait à la main.
