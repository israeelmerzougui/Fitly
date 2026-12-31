# Fitly — Le vide-dressing de ton style

Application de seconde main entre particuliers, avec un fil d'articles personnalisé selon le style, les couleurs, la taille et le budget de l'utilisateur.

Projet réalisé par **Marwa Derouich** et **Israe Elmerzougui** — École Supérieure de Technologie, 2026 / 2027.

## Fonctionnalités

- **Onboarding de style** : choix du style, des couleurs, de la taille et du budget en 3 étapes.
- **Fil personnalisé** : articles classés avec un pourcentage de correspondance, recherche et filtres, mode « Pour moi ».
- **Tri par prix** : croissant ou décroissant.
- **Vendre en 1 minute** : publication d'une annonce (titre, photo, prix, état).
- **Photos des annonces** : image redimensionnée avant l'enregistrement, affichée sur la carte et la fiche article.
- **Acheter et discuter** : favoris, messagerie acheteur-vendeur, commande avec paiement à la livraison.
- **Profil** et historique des commandes.

## Algorithme de recommandation

Score de 0 à 100 pour chaque article :

| Critère | Points |
|---|---|
| Style de l'article parmi les styles choisis | 40 |
| Couleur parmi les couleurs choisies | 30 |
| Taille correspondante (ou taille unique) | 15 |
| Prix inférieur ou égal au budget | 15 |

Le mode « Pour moi » garde les articles ayant un score supérieur ou égal à 40.

## Technologies

- HTML, CSS, JavaScript (sans bibliothèque externe)
- Stockage local du navigateur (`localStorage`)
- Git / GitHub pour le versionnement
- Déploiement : **GitHub Pages**

## Lancer le projet

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/israeelmerzougui/Fitly
   cd Fitly
   ```
2. Ouvrir `index.html` dans un navigateur (aucune installation requise).

Application déployée : https://israeelmerzougui.github.io/Fitly/

## Structure du projet

```
.
├── index.html      # application (HTML, CSS, JS)
└── README.md
```

## Limites connues

- Les données restent sur l'appareil de l'utilisateur (pas de base partagée).
- Les photos sont stockées dans le navigateur, avec un espace limité.
- Pas de paiement en ligne.

## Équipe

| Nom | Contribution |
|---|---|
| Marwa Derouich | Photos des annonces, tri par prix, correction du formulaire, documentation fonctionnelle, README |
| Israe Elmerzougui | Mise en ligne du prototype, déploiement GitHub Pages, README |
