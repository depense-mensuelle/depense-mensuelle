# Mon Budget 2027

Application statique en français, utilisable sur GitHub Pages et sans serveur. Les plafonds de référence 2027 sont préchargés automatiquement sur tous les appareils : aucun fichier ni code d'accès n'est nécessaire. Les montants de référence sont publics, avec des libellés génériques.

## Démarrage

1. Ouvrir la page : les plafonds sont affichés immédiatement, même sur un navigateur vierge.
2. Saisir les dépenses, selon le mois et le poste.
3. Modifier les plafonds dans **Budget**, si nécessaire. Pour rétablir le budget de référence sans perdre les opérations, utiliser **Rétablir le budget 2027**.

Vert : moins de 80 % du plafond ; orange : de 80 % à 100 % ; rouge : dépassement. Un plafond nul est dépassé dès le premier euro dépensé.

Le stockage local du navigateur conserve les opérations et ajustements sur le même appareil et la même origine. Une sauvegarde JSON facultative permet de les transférer vers un autre navigateur. Le fichier CSV exporte les opérations du mois. Aucune connexion bancaire, collecte distante ou dépendance externe.

## Prélèvements automatiques

Onze postes fixes sont réservés au début de chaque mois, à hauteur des plafonds du mois. Les réservations réduisent le montant disponible, mais ne sont pas déclarées débitées. Utiliser **Pointer** pour enregistrer le montant et la date réellement constatés : l’enregistrement remplace la réservation, sans double comptage. Un prélèvement déjà enregistré manuellement n’est pas réservé une seconde fois. Une réservation peut être annulée pour un mois et rétablie ensuite. Le CSV distingue les montants réservés des opérations réelles.

## Confidentialité

Le site publie uniquement les plafonds et objectifs de référence, non les relevés ni les opérations. Ne jamais committer les sauvegardes personnelles ou relevés bancaires. Les dépenses saisies et l'historique restent stockés dans le navigateur, sans synchronisation entre appareils.
