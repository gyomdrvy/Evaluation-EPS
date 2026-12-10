# Évaluations EPS

Application statique pour saisir des notes sur 20 et garder plusieurs évaluations.

## GitHub Pages

Placez `index.html` à la racine d’un dépôt GitHub. Dans **Settings → Pages**, choisissez **Deploy from a branch**, puis **main** et **/(root)**. Cliquez sur **Save**. GitHub affiche l’adresse du site dans cette même rubrique après le déploiement.

## Utilisation

1. Créez et nommez une évaluation. Elle reprend une copie du barème de l’évaluation ouverte.
2. Dans **Élèves**, importez un CSV ou collez les colonnes Nom et Prénom depuis Excel. Une liste d’un nom complet par ligne fonctionne aussi. Pour l’import, enregistrez le CSV en UTF-8.
3. Dans **Barèmes**, attribuez les points à chaque niveau, puis définissez les paliers de classement. Le maximum de chaque catégorie doit donner un total de 20 points.
4. Dans **Saisie**, choisissez les niveaux et renseignez le rang de chaque élève. Les élèves ex æquo peuvent recevoir le même rang.

Les listes d’élèves, les barèmes et les notes sont stockés dans le navigateur utilisé. Le bouton **Sauvegarder** crée un fichier JSON que vous pouvez conserver ou transférer. Le bouton **Restaurer** remplace les évaluations enregistrées par celles du fichier choisi après confirmation.
