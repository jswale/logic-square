# Logic-Square

Générateur de grilles de logimage (nonogramme), en HTML/JavaScript, sans dépendance ni compilation.

**Jouer en ligne : https://jswale.github.io/logic-square/**

## Lancer

Servir le dossier avec un serveur web, puis ouvrir `index.html` :

```
python -m http.server 8000
```

Puis aller sur http://localhost:8000.

## Options

| Option | Effet |
|--------|-------|
| Largeur / Hauteur | Dimensions de la grille |
| % de case vide | Proportion approximative de cases vides dans la solution |
| % de case à afficher | Proportion de cases dévoilées dans la grille de jeu |
| Afficher l'aide des cases vides | Marque d'un point les cases vides dévoilées |
| Afficher la solution | Affiche aussi la grille complète |

Les grilles sont tirées au hasard : l'unicité de la solution n'est pas vérifiée.
