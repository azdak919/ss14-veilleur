# Veilleur SS14

Petit outil de surveillance pour le serveur Space Station 14 « Romano Fafard ». Toutes les 15 minutes, un workflow GitHub Actions vérifie si la machine virtuelle Oracle Cloud du serveur est arrêtée et, le cas échéant, la redémarre automatiquement.

## Fonctionnement

- **Suivi automatique de l’instance active :** tant qu’une instance A1 existe, seule cette instance est surveillée (avant la bascule, la surveillance porte sur l’instance Micro).
- **Accès restreint :** un utilisateur Oracle dédié, limité à la lecture et au démarrage des instances, exécute la vérification.
- **Alertes en cas d’échec :** si le workflow échoue, GitHub envoie un avis par courriel afin de signaler un problème d’accès Oracle ou d’instance.
- **Coût nul :** le dépôt étant public, l’exécution sur les runners GitHub Actions est gratuite.

## Secrets requis

Aucune clé, adresse ni identifiant n’est enregistré dans ce dépôt. Tout est stocké dans les secrets chiffrés du dépôt GitHub :

- `OCI_USER`
- `OCI_TENANCY`
- `OCI_FINGERPRINT`
- `OCI_REGION`
- `OCI_KEY`

## Essai à blanc

Dans l’onglet **Actions** de GitHub, ouvrez le workflow **Veilleur SS14**, cliquez sur **Run workflow** et cochez l’option `dry_run`. Le workflow affiche l’état de la machine virtuelle sans rien redémarrer.

## Structure du dépôt

```
ss14-veilleur/
├── .github/workflows/veilleur.yml   # Workflow planifié toutes les 15 minutes
├── LICENSE                          # Licence MIT
└── README.md                        # Documentation du dépôt
```

## Licence et crédits

- **Auteur :** Azdak (2026) — [azdak-qc@proton.me](mailto:azdak-qc@proton.me)
- **Licence :** [MIT](LICENSE)
