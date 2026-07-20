# Portfolio de Sophie Bluel

Projet 5 réalisé dans le cadre de la formation **Intégrateur Web d’OpenClassrooms**.

L’objectif était de rendre dynamique le portfolio de **Sophie Bluel**, architecte d’intérieur, en développant l’interface front-end permettant d’afficher, de filtrer et d’administrer ses projets à partir d’une API.

## Présentation du projet

Le site présente les réalisations de Sophie Bluel dans une galerie alimentée par une API REST.

Une interface d’administration permet également à l’utilisatrice authentifiée de gérer ses projets directement depuis le portfolio, sans recharger la page.

## Mission

Le HTML, le CSS initial et le back-end étaient fournis. Mon travail a principalement consisté à développer la partie JavaScript du front-end :

- récupération et affichage dynamique des projets ;
- création des filtres par catégorie ;
- intégration de la page de connexion ;
- gestion de l’authentification administrateur ;
- création de la modale d’administration ;
- ajout et suppression de projets ;
- synchronisation de l’interface avec l’API.

## Fonctionnalités

### Galerie dynamique

- récupération des projets avec l’API ;
- création des éléments de la galerie avec JavaScript ;
- affichage des images, des titres et des textes alternatifs ;
- récupération dynamique des catégories ;
- filtrage des projets par catégorie ;
- bouton « Tous » permettant de réafficher la galerie complète.

### Authentification

- page de connexion administrateur ;
- envoi des identifiants à l’API ;
- gestion des erreurs de connexion ;
- stockage du jeton JWT dans le `localStorage` ;
- redirection vers la page d’accueil après authentification ;
- affichage du mode édition uniquement lorsque l’utilisatrice est connectée ;
- déconnexion et suppression du jeton.

### Mode administrateur

- affichage d’un bandeau d’édition ;
- remplacement du lien « login » par « logout » ;
- masquage des filtres publics ;
- affichage du bouton permettant d’ouvrir l’interface de modification.

### Modale de gestion des projets

- affichage des projets existants sous forme de miniatures ;
- navigation entre la galerie d’administration et le formulaire d’ajout ;
- fermeture avec le bouton, la touche `Échap` ou un clic sur l’arrière-plan ;
- réinitialisation du formulaire et de la modale à la fermeture.

### Ajout d’un projet

- sélection et prévisualisation d’une image ;
- validation des formats JPEG et PNG ;
- limite de taille fixée à 4 Mo ;
- saisie du titre et sélection d’une catégorie ;
- activation du bouton uniquement lorsque le formulaire est complet ;
- création d’un objet `FormData` ;
- envoi du projet avec le jeton d’authentification ;
- actualisation de la galerie principale et de la modale sans rechargement.

### Suppression d’un projet

- bouton de suppression associé à chaque miniature ;
- demande de confirmation avant suppression ;
- appel authentifié à l’API ;
- mise à jour immédiate des galeries ;
- affichage d’un message confirmant la suppression.

## Technologies utilisées

### Front-end développé

- HTML5
- CSS3
- JavaScript Vanilla
- Modules JavaScript
- Manipulation du DOM
- Fetch API
- API REST
- `localStorage`
- JWT
- `FormData`

### Environnement back-end fourni

- Node.js
- Express
- SQLite
- Sequelize
- Multer
- Swagger

## Communication avec l’API

L’API locale est accessible à l’adresse `http://localhost:5678/api`.

| Méthode | Route | Utilisation | Authentification |
| --- | --- | --- | --- |
| `GET` | `/works` | Récupérer les projets | Non |
| `GET` | `/categories` | Récupérer les catégories | Non |
| `POST` | `/users/login` | Connecter l’administratrice | Non |
| `POST` | `/works` | Ajouter un projet | Jeton JWT |
| `DELETE` | `/works/:id` | Supprimer un projet | Jeton JWT |

La documentation Swagger est disponible à l’adresse `http://localhost:5678/api-docs/` lorsque le serveur est lancé.

## Branche du projet

- **`main`** : contient la version finalisée du portfolio et de son interface d’administration.

## Installation et lancement

### Prérequis

- Node.js
- npm
- un serveur local tel que Live Server

### 1. Cloner le dépôt

```bash
git clone <URL_DU_DEPOT>
cd PROJET-5-Sophie-Buel
```

### 2. Lancer le back-end

Dans un premier terminal :

```bash
cd Backend
npm install
npm start
```

Le serveur démarre sur `http://localhost:5678`.

### 3. Lancer le front-end

Ouvrez le dossier `FrontEnd` dans Visual Studio Code, puis lancez `index.html` avec **Live Server**.

Le back-end doit rester actif pour charger la galerie et utiliser les fonctionnalités d’administration.

## Compte de démonstration

```text
E-mail : sophie.bluel@test.tld
Mot de passe : S0phie
```

Ces identifiants correspondent uniquement au compte de test fourni avec l’API locale du projet.

## Structure du projet

```text
PROJET-5-Sophie-Buel/
├── Backend/
│   ├── config/              # Configuration de la base de données
│   ├── controllers/         # Logique des routes de l’API
│   ├── middlewares/         # Authentification et gestion des images
│   ├── models/              # Modèles Sequelize
│   ├── routes/              # Routes de l’API
│   ├── database.sqlite      # Base de données locale
│   └── swagger.yaml         # Documentation de l’API
├── FrontEnd/
│   ├── assets/
│   │   ├── images/          # Images statiques du portfolio
│   │   ├── js/
│   │   │   ├── api/         # Authentification et appels à l’API
│   │   │   ├── components/  # Galerie, modales et mode édition
│   │   │   └── utils/       # Fonctions utilitaires pour le DOM
│   │   └── style.css        # Styles du site
│   ├── index.html           # Portfolio
│   └── login.html           # Page de connexion
└── README.md                # Documentation du projet
```

## Compétences travaillées

- manipuler le DOM avec JavaScript ;
- créer une interface à partir de données récupérées depuis une API ;
- gérer les événements utilisateur ;
- envoyer des requêtes HTTP avec `fetch()` ;
- mettre en place une authentification côté front-end ;
- utiliser un jeton JWT pour protéger des actions ;
- envoyer une image et des données avec `FormData` ;
- concevoir une modale avec plusieurs vues ;
- mettre à jour l’interface sans recharger la page ;
- organiser le code en modules réutilisables.

## Remarque

Le dossier back-end est inclus afin de faire fonctionner le projet localement. Le développement demandé dans le cadre de cette mission concernait principalement l’intégration et la logique front-end.

## Contexte

Projet pédagogique réalisé dans le cadre de la formation **Intégrateur Web** d’OpenClassrooms.
