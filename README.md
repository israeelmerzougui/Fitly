# Fitly — Le vide-dressing de ton style

Application de seconde main entre particuliers, avec un fil d'articles personnalisé selon le style, les couleurs, la taille et le budget de l'utilisateur.

Projet réalisé par **Marwa Derouich** et **Israe Elmerzougui** — École Supérieure de Technologie, 2026 / 2027.

## Fonctionnalités

- **Onboarding de style** : choix du style, des couleurs, de la taille et du budget en 3 étapes.
- **Fil personnalisé** : articles classés avec un pourcentage de correspondance, recherche et filtres, mode « Pour moi ».
- **Vendre en 1 minute** : publication d'une annonce (titre, photo, prix, état).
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
├── README.md
└── docs/           # documentation et captures
```

## Limites connues

- Les données restent sur l'appareil de l'utilisateur (pas de base partagée).
- Pas de vraies photos téléversées, ni de paiement en ligne.

## Équipe

| Nom | Rôle |
|---|---|
| Derouich | Algorithme, base de données, commande, documentation fonctionnelle, intégration |
| Elmerzougui | Maquettes, onboarding, fil et filtres, publication d'annonces, messagerie, tests |
