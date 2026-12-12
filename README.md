# La Fromagerie

Site de notation de la soirée fromagerie : chacun choisit son prénom et note chaque fromage ou charcuterie de 0 à 10 depuis son téléphone. Le gérant lance les produits, suit les notes en direct et télécharge le récap Excel.

- Site : https://seboulo.github.io/fromagerie/
- Données : Firebase (Firestore). La configuration web dans `index.html` est publique par conception ; la sécurité vient des règles (`firestore.rules`, à coller dans la console Firebase en remplaçant `EMAIL_DU_GERANT_1` et `EMAIL_DU_GERANT_2`). Aucune connexion n'est demandée aux amis.
- `historique.json` : les anciennes séances, importables en un clic depuis l'onglet Gérer.
- Installable sur l'écran d'accueil (`manifest.webmanifest`, icônes) ; pendant la soirée, les notes données hors ligne partent dès que le réseau revient.
