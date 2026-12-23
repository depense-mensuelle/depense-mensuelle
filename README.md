# Mon Budget 2027

Application statique en français, utilisable sur GitHub Pages et sans serveur. Le code public ne contient aucun montant personnel en clair, relevé ni transaction. Le profil préconfiguré, chiffré (AES-256-GCM), est accessible via un lien personnel dont la clé est fournie séparément dans le fragment de l’URL. Les autres visiteurs peuvent définir leurs plafonds ou importer leur propre sauvegarde.

## Démarrage

1. Activer GitHub Pages sur la branche principale, dossier racine.
2. Ouvrir la page.
3. Pour le budget préconfiguré, ouvrir le lien personnel : les plafonds se chargent automatiquement, sans installation ni fichier. Sinon, importer une sauvegarde privée ou configurer les plafonds dans **Budget**.
4. Saisir les dépenses, selon le mois et le poste.

Vert : moins de 80 % du plafond ; orange : de 80 % à 100 % ; rouge : dépassement. Un plafond nul est dépassé dès le premier euro dépensé.

Le stockage local du navigateur conserve les données sur le même appareil et la même origine. Une sauvegarde JSON permet de les transférer vers un autre navigateur. Le fichier CSV exporte les opérations du mois. Aucune connexion bancaire, collecte distante ou dépendance externe.

## Confidentialité

Ne jamais committer le fichier JSON personnel, les sauvegardes ni les relevés. Le site et son code peuvent être publics, mais le profil n’est pas publié en clair. Ne partagez jamais le lien personnel ni sa clé. La clé est retirée de l’adresse après initialisation. Les données de suivi restent dans le navigateur. Un budget déjà configuré n’est jamais écrasé par le lien.
