# Mon Budget 2027

Application statique en français, utilisable sur GitHub Pages et sans serveur. Le code public ne contient aucun budget personnel, relevé ni transaction. Chaque visiteur peut importer son fichier JSON privé ou définir ses plafonds.

## Démarrage

1. Activer GitHub Pages sur la branche principale, dossier racine.
2. Ouvrir la page.
3. Importer le fichier de budget privé, ou configurer les plafonds dans **Budget**.
4. Saisir les dépenses, selon le mois et le poste.

Vert : moins de 80 % du plafond ; orange : de 80 % à 100 % ; rouge : dépassement. Un plafond nul est dépassé dès le premier euro dépensé.

Le stockage local du navigateur conserve les données sur le même appareil et la même origine. Une sauvegarde JSON permet de les transférer vers un autre navigateur. Le fichier CSV exporte les opérations du mois. Aucune connexion bancaire, collecte distante ou dépendance externe.

## Confidentialité

Ne jamais committer le fichier JSON personnel, les sauvegardes ni les relevés. Le site et son code peuvent être publics, mais les informations de budget restent dans le navigateur.
