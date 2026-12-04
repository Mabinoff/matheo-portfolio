# Portfolio --- Mathéo ROBIN FAYET

Portfolio personnel de **Mathéo ROBIN FAYET**, étudiant en Bachelor
Informatique à l'Institut G4 Lyon.

Ce projet a pour objectif de présenter mon parcours, mes compétences et
mes réalisations à travers un site web moderne, responsive et évolutif.
Il est développé progressivement, avec une attention particulière portée
à la qualité du code, à la réutilisabilité des composants et à
l'apprentissage des technologies utilisées.

> **Statut :** projet en cours de développement. Certaines
> fonctionnalités de la feuille de route ne sont pas encore
> implémentées.

------------------------------------------------------------------------

## Présentation

Le portfolio a vocation à présenter : - mon parcours et ma formation ; -
mes compétences techniques ; - mes projets scolaires et personnels ; -
une page détaillée pour chaque projet ; - un moyen de me contacter ; -
un accès à mon CV.

Une interface d'administration privée est également prévue afin de gérer
les projets sans modifier directement leur contenu dans le code.

## Technologies

### Frontend

  -----------------------------------------------------------------------------------
  Technologie                                     Utilisation
  ----------------------------------------------- -----------------------------------
  [Astro](https://astro.build/)                   Framework principal du site et
                                                  gestion des pages

  [React](https://react.dev/)                     Composants interactifs lorsque
                                                  nécessaire

  [TypeScript](https://www.typescriptlang.org/)   Typage et fiabilité du code

  [Tailwind CSS](https://tailwindcss.com/)        Mise en forme et responsive design

  HTML / CSS                                      Structure et styles du site
  -----------------------------------------------------------------------------------

Le frontend est actuellement développé avec Astro et des composants
Astro réutilisables. React est intégré au projet pour les besoins
interactifs futurs.

### Backend --- prévu

  -----------------------------------------------------------------------
  Technologie                         Utilisation envisagée
  ----------------------------------- -----------------------------------
  [Node.js](https://nodejs.org/)      Environnement d'exécution du
                                      serveur

  [Express](https://expressjs.com/)   API REST

  [Drizzle                            Accès typé à la base de données
  ORM](https://orm.drizzle.team/)     

  SQLite                              Base de données envisagée

  MariaDB / MySQL                     Alternative selon les possibilités
                                      de l'hébergement
  -----------------------------------------------------------------------

Le backend, la base de données et l'API ne sont pas encore implémentés.
Le choix définitif de la base de données dépendra notamment de la
compatibilité avec l'hébergement.

## Fonctionnalités

### Déjà développées

-   [x] Structure initiale du projet Astro
-   [x] Intégration de React
-   [x] Intégration de Tailwind CSS
-   [x] Layout général du site
-   [x] En-tête et navigation
-   [x] Pied de page
-   [x] Page d'accueil
-   [x] Présentation et section des compétences
-   [x] Cartes de projets réutilisables
-   [x] Affichage des catégories, statuts et technologies des projets
-   [x] Images et liens vers les projets
-   [x] Routes dynamiques pour les pages détaillées des projets

### À développer

-   [ ] Centraliser les données des projets dans un module TypeScript
    dédié
-   [ ] Compléter les pages détaillées des projets
-   [ ] Finaliser les pages de projets scolaires et personnels
-   [ ] Finaliser la page de contact
-   [ ] Ajouter et vérifier le téléchargement du CV
-   [ ] Créer une page 404 personnalisée
-   [ ] Développer l'API REST avec Node.js et Express
-   [ ] Mettre en place la base de données
-   [ ] Développer l'interface d'administration privée des projets
-   [ ] Déployer la nouvelle version du portfolio

Cette liste pourra évoluer au fil du développement.

## Projets présentés

  ------------------------------------------------------------------------
  Projet             Catégorie         Statut            Technologies
  ------------------ ----------------- ----------------- -----------------
  **Myst - Le Retour Scolaire          En pause          Unity, C#, Figma
  de l'île**                                             

  **Underclicker**   Scolaire          Terminé           Python, Tkinter,
                                                         PyGame
  ------------------------------------------------------------------------

Les projets sont présentés avec une description, une image, leur
catégorie, leur statut et les technologies utilisées.

## Structure du projet

Le frontend se trouve dans le dossier `frontend/`.

``` text
portfolio-matheo/
└── frontend/
    └── src/
        ├── components/
        │   ├── Header.astro
        │   ├── Footer.astro
        │   ├── ProjectCard.astro
        │   └── home/
        │       ├── Hero.astro
        │       └── Skills.astro
        ├── layouts/
        │   └── Layout.astro
        ├── pages/
        │   ├── index.astro
        │   ├── contact.astro
        │   └── projets/
        │       └── [slug].astro
        └── styles/
            └── global.css
```

Cette arborescence présente les principaux fichiers identifiés pendant
le développement. Elle peut évoluer : consulter le dépôt pour connaître
sa structure exacte.

## Installation et lancement en local

### Prérequis

-   [Node.js](https://nodejs.org/) ;
-   npm ;
-   Git.

### Récupérer le projet

``` bash
git clone <URL_DU_DEPOT>
cd portfolio-matheo
```

### Installer les dépendances

``` bash
cd frontend
npm install
```

### Lancer le serveur de développement

``` bash
npm run dev
```

Le site est alors accessible à l'adresse `http://localhost:4321`.

Pour créer une version de production :

``` bash
npm run build
```

Pour prévisualiser le build localement :

``` bash
npm run preview
```

## Hébergement

Le déploiement est envisagé sur un hébergement mutualisé **Hosterfy avec
cPanel**, qui propose une fonctionnalité de lancement d'applications
Node.js.

L'architecture cible pourrait comprendre : - le frontend Astro ; - une
API Node.js sur un sous-domaine dédié, par exemple `api.matheorf.fr` ; -
une base de données compatible avec l'environnement d'hébergement.

Les modalités de déploiement et la compatibilité des technologies
restent à valider avant la mise en production.

## Objectifs du projet

Au-delà de la création d'un portfolio, ce projet me permet de développer
mes compétences en : - développement frontend ; - conception de
composants réutilisables ; - TypeScript et structuration des données ; -
conception d'API et développement backend ; - gestion de bases de
données ; - utilisation de Git et GitHub ; - déploiement et maintenance
d'une application web.

## Auteur

**Mathéo ROBIN FAYET**\
Étudiant en Bachelor Informatique --- Institut G4 Lyon

-   Portfolio : [matheorf.fr](https://matheorf.fr)

------------------------------------------------------------------------

*Projet personnel en cours de développement.*
