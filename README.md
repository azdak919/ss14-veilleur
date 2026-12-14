# Veilleur SS14

Petit veilleur pour le serveur Space Station 14 « Romano Fafard ». Toutes les 15 minutes, GitHub Actions regarde si la VM Oracle du serveur est arrêtée et, si oui, la redémarre.

- Suit la VM courante : tant qu'une instance A1 existe, seule elle est surveillée. Avant la bascule, c'est la Micro.
- Un utilisateur Oracle dédié, qui peut seulement lire et utiliser les instances, fait le travail.
- Aucune clé, adresse ni identifiant dans ce dépôt : tout est dans les secrets chiffrés du dépôt (OCI_USER, OCI_TENANCY, OCI_FINGERPRINT, OCI_REGION, OCI_KEY).
- Dépôt public : les minutes GitHub Actions sont gratuites.
- Essai à blanc : onglet Actions, « Veilleur SS14 », « Run workflow » avec « dry_run » coché. Il affiche l'état sans rien démarrer.
- Si le workflow échoue, GitHub envoie un courriel : l'accès Oracle ou une instance mérite un coup d'œil.
