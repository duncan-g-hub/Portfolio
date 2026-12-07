# Duncan Gaurat - Portfolio Développeur d'applications
Développeur orienté conception logicielle et outils métiers, spécialisé en Python et C#/.NET, je crée des applications robustes, maintenables, testées et structurées.

---

## À propos

Issu d'un parcours en conception de produits industriels, j'ai développé une forte capacité d'analyse, de modélisation et de structuration des processus techniques.

Au fil de mon expérience, j'ai conçu et automatisé plusieurs outils internes afin d'optimiser des flux métiers :
- création de configurateurs automatisés dans l'écosystème SolidWorks (Swood)
- refonte complète du paramétrage de l'ERP Cegid PMI
- échanges de données entre logiciels au format XML
- développement d'un outil Excel complet utilisé pour la fabrication des produits
- mise en place de passerelles de communication avec les machines

Ensemble, ces améliorations ont permis de **réduire de plus de 60 % le temps de traitement d'une commande**.

Cette appétence pour la logique, la conception et la résolution de problématiques complexes m'a naturellement orienté vers le développement logiciel.

Je développe aujourd'hui des applications en Python et en C#/.NET, avec une attention particulière portée à :
- l'architecture logicielle
- la qualité de code (PEP8, linting)
- les tests automatisés
- la maintenabilité
- la structuration orientée objet
- l'automatisation de processus

Après une formation centrée sur Python, j'ai élargi mes compétences au développement desktop en C#/.NET (WPF, MVVM), avec notamment le projet [STL_3D_MeshCutter](#stl_3d_meshcutter).

Objectif : intégrer un poste de développeur logiciel junior afin de concevoir des applications utiles, robustes et évolutives.

---

## Compétences techniques

### Langages de programmation
- Python (avancé)
- C# / .NET (intermédiaire)
- JavaScript (bases)
- SQL (bases)
- HTML5 / CSS
- VBA (bases)

### Frameworks & bibliothèques
- Django
- Django REST Framework
- Flask
- PySide6
- SQLAlchemy
- TinyDB
- BeautifulSoup4
- Requests
- Pillow
- WPF
- CommunityToolkit.Mvvm
- HelixToolkit.Wpf
- geometry3Sharp

### Bases de données
- SQLite
- MySQL
- Django ORM
- SQLAlchemy ORM

### Outils & DevOps
- Git / GitHub
- GitHub Actions (CI/CD)
- Docker & Docker Compose
- Render
- Sentry
- Gunicorn
- WhiteNoise
- python-dotenv

### Tests & Qualité logicielle
- pytest
- xUnit
- Tests unitaires
- Tests d'intégration
- Tests fonctionnels
- Tests de performance (Locust)
- Coverage
- flake8
- W3C Validator

### Architecture & conception logicielle
- Programmation Orientée Objet (POO)
- Architecture MVC
- Architecture MVT
- Architecture MVVM
- Architecture REST
- Séparation des responsabilités
- Injection de dépendances
- Conception de bases de données
- Développement d'API REST
- Authentification JWT
- Gestion des permissions
- Logging et gestion des erreurs
- Variables d'environnement
- Conteneurisation d'applications
- Déploiement continu (CI/CD)
- Automatisation de processus

### Méthodes
- Analyse fonctionnelle
- Développement Agile
- Documentation technique
- Refactorisation de code
- Débogage d'applications
- Respect des bonnes pratiques Python (PEP8)

---

## Mes projets personnels

Projet phare : [STL_3D_MeshCutter](#stl_3d_meshcutter)


### STL_3D_MeshCutter

Repository : [STL_3D_MeshCutter](https://github.com/duncan-g-hub/STL_3D_MeshCutter)

Objectif :
Concevoir une application desktop Windows capable de découper un modèle 3D (fichier STL) en plusieurs pièces imprimables, afin de produire des objets plus grands que le volume d'impression d'une imprimante 3D.
Projet né de mon expérience en bureau des méthodes, à la croisée de la conception industrielle et du développement logiciel.

Architecture MVVM répartie en trois projets distincts :
- MeshCutter.Core : logique métier indépendante de l'interface (chargement STL, découpe, fermeture des sections, validations, historique)
- MeshCutter.App : application WPF (ViewModels, services injectés par interface, affichage 3D, mise en forme des messages et du CSV)
- MeshCutter.Tests : plus de 330 tests automatisés sur le Core et les ViewModels

Fonctionnalités principales :
- Import de fichiers STL (ASCII ou binaire) et affichage 3D interactif (rotation, zoom)
- Informations sur la pièce : dimensions, nombre de triangles, volume
- Calcul indicatif du nombre de pièces nécessaires selon le volume d'impression et les marges
- Rotation du modèle pour orienter la pièce avant la coupe
- Découpe par un plan aligné sur un axe, avec prévisualisation en direct du plan dans la vue 3D
- Reconstruction des faces de coupe pour obtenir des pièces fermées, donc imprimables
- Contrôles avant découpe (maillage ouvert, position invalide ou trop proche d'un bord)
- Une fenêtre par pièce, avec possibilité de recouper chaque pièce
- Export STL de chaque pièce et export CSV de l'historique de filiation des pièces
- Génération d'un exécutable Windows autonome (.exe)

Compétences développées :
- Conception d'une application WPF selon le pattern MVVM avec CommunityToolkit.Mvvm
- Séparation stricte entre logique métier et interface
- Manipulation de maillages 3D et géométrie (découpe par plan, fermeture de sections, calcul de volumes)
- Adaptation et correction d'un composant d'une bibliothèque open source (geometry3Sharp)
- Gestion de la culture invariante pour des exports reproductibles
- Injection de dépendances par interfaces pour rendre les ViewModels testables
- Mise en place d'une suite de tests xUnit avec des faux services (fakes)
- Calcul des valeurs attendues des tests à la main, à partir d'échantillons de référence
- Documentation technique et identification des limites connues

Technologies utilisées :
- C# / .NET 10 SDK
- WPF / XAML
- CommunityToolkit.Mvvm
- HelixToolkit.Wpf (affichage 3D)
- geometry3Sharp (géométrie et maillages)
- xUnit

Ce projet fait le lien entre mon expérience industrielle et le développement logiciel : une application métier complète en C#, née d'un besoin du terrain, avec une architecture testable et une attention constante à la fiabilité des résultats.

---


### Calculator_WPF_GUI

Repository : [Calculator_WPF_GUI](https://github.com/duncan-g-hub/CSharp_Calculator_GUI)

Objectif :
Concevoir une application desktop de calculatrice avec interface graphique, en C# et WPF, afin de me familiariser avec l'écosystème .NET desktop et le paradigme XAML / code-behind.

Architecture séparée en deux responsabilités distinctes :
- Interface graphique (XAML) : structure visuelle en Grid, système de styles réutilisables avec héritage, gestion des états visuels (survol, clic) via des Triggers
- Logique métier (C#) : gestion de l'état de la calculatrice dans le code-behind, isolation des opérations arithmétiques dans une classe dédiée

Fonctionnalités principales :
- Opérations de base (addition, soustraction, multiplication, division) et avancées (pourcentage, carré, racine carrée, inverse)
- Enchaînement d'opérations et changement d'opérateur en cours de saisie
- Gestion des erreurs (division par zéro) sans interruption de l'application
- Génération d'un exécutable Windows autonome (.exe)

Compétences développées :
- Développement d'interface graphique avec WPF et XAML
- Conception de styles réutilisables et héritage de styles (BasedOn, ControlTemplate)
- Gestion d'événements UI et d'état applicatif
- Séparation logique métier / interface
- Documentation du code via commentaires XML
- Publication d'une application .NET en exécutable autonome

Technologies utilisées :
- C#
- WPF (Windows Presentation Foundation)
- .NET 10 SDK
- XAML

Ce projet m'a permis de sortir de l'écosystème Python pour aborder un nouveau langage et un nouveau paradigme d'interface graphique, tout en conservant une approche structurée et documentée.

---


### ToDoList_App

Repository : [ToDoList_App](https://github.com/duncan-g-hub/ToDoList_App)

Objectif :
Concevoir une application desktop autonome de gestion de tâches avec persistance locale.
Projet orienté développement logiciel, avec séparation entre interface graphique et logique métier.

Architecture séparée en deux couches principales :
- Interface graphique (PySide6) : gestion des interactions utilisateur
- Logique métier et persistance : gestion des tâches et stockage local

Stockage des données en JSON via TinyDB.

Compétences développées :
- Développement d'interface graphique avec PySide6
- Gestion d'événements UI
- Séparation logique / interface
- Persistance locale de données
- Structuration modulaire de l'application

Technologies utilisées :
- Python 3
- Librairies standards : datetime, pathlib, json, logging
- tinydb
- PySide6

Ce projet reflète clairement mon orientation vers le développement d'applications logicielles complètes en Python.

---


### Website portfolio (à venir)
Développement d'un site vitrine personnel présentant mes projets, compétences et parcours de manière interactive.

---


## Projets de formation (OpenClassrooms)
Ces différents projets ont été réalisés dans le cadre de ma formation "Développeur d'applications Python" dispensée par OpenClassrooms.


### Books_to_scrape

Repository : [Books_to_scrape](https://github.com/duncan-g-hub/P2_Books_to_scrape)

Objectif :
Développer un système automatisé de surveillance des prix capable d'extraire, transformer et structurer les données d'un site e-commerce.
Le projet repose sur la mise en place d'un pipeline complet d'extraction et de traitement de données.

Implémentation d'un pipeline de type ETL simplifié :
- Extract : récupération des pages et des données produits
- Transform : nettoyage et normalisation (stock, notation, noms de fichiers)
- Load : génération automatique de fichiers CSV et téléchargement des images

Les données sont organisées dynamiquement par catégorie dans une arborescence dédiée.

Compétences développées :
- Gestion des requêtes HTTP et gestion d'erreurs réseau
- Parsing HTML avec BeautifulSoup
- Nettoyage et normalisation de données
- Téléchargement et gestion de fichiers images
- Export structuré en CSV
- Gestion des chemins avec Pathlib
- Respect des conventions PEP8

Technologies utilisées :
- Python 3
- Requests
- BeautifulSoup4
- CSV
- Pathlib
- re

Ce projet met en avant ma capacité à concevoir un outil automatisé robuste et structuré.

---


### Chess_Tournament

Repository : [Chess_Tournament](https://github.com/duncan-g-hub/P4_Chess_Tournament)

Objectif :
Développer une application locale permettant la gestion complète d'un tournoi d'échecs sans connexion internet.

Architecture MVC (Model-View-Controller) clairement séparée :
- Models : entités métier (Player, Tournament, Match, Turn) et logique applicative
- Views : interface en ligne de commande
- Controllers : coordination et gestion des flux applicatifs

Persistance locale via fichiers JSON.

Compétences développées :
- Modélisation orientée objet
- Séparation des responsabilités
- Gestion de flux applicatif complexe
- Implémentation d'un système de génération automatique des matchs
- Validation du code avec flake8 et génération de rapports

Technologies utilisées :
- Python 3
- Librairies standards : random, datetime, pathlib, json
- flake8
- flake8-html

Ce projet illustre ma capacité à concevoir une application métier structurée avec une architecture claire.

---


### Front-end_JustStreamIt

Repository : [JustStreamIt](https://github.com/duncan-g-hub/P6_Front-end_JustStreamIt)

Objectif :
Développer une application web affichant de manière dynamique un classement de films à partir d'une API REST locale.

Architecture modulaire avec séparation des responsabilités :
- HTML : structure
- CSS : mise en forme responsive
- JavaScript : appels API, logique métier et manipulation du DOM

Interaction dynamique avec l'API via fetch et gestion asynchrone des données.

Compétences développées :
- Utilisation d'API REST
- Manipulation dynamique du DOM
- Gestion d'événements utilisateur
- Structuration modulaire JavaScript
- Responsive design (mobile-first)

Technologies utilisées :
- API [OC-Movies-API](https://github.com/OpenClassrooms-Student-Center/OCMovies-API-EN-FR)
- HTML5
- CSS3
- JavaScript (ES2021)
- W3C Validator (validation HTML/CSS)

Ce projet démontre ma compréhension des architectures web et des échanges client/serveur.

---


### LITRevu_web_app

Repository : [LITRevu_web_app](https://github.com/duncan-g-hub/P9_LITRevu_web_app)

Objectif :
Développer une application web communautaire permettant la publication et la consultation de critiques de livres et d'articles.

Le projet repose sur une architecture MVT (Model-View-Template) divisée en deux applications Django distinctes :
- `authentication` : gestion de l'inscription, connexion et déconnexion
- `review_app` : logique métier autour des tickets, critiques et abonnements

Fonctionnalités principales :
- Système d'authentification complet (inscription, connexion, déconnexion)
- Publication, modification et suppression de tickets (demandes de critique) et de critiques
- Système de suivi d'utilisateurs avec un fil d'actualité personnalisé
- Accès au site conditionné à l'authentification

Compétences développées :
- Conception d'une application web avec le framework Django
- Modélisation de base de données et utilisation de l'ORM Django
- Gestion de l'authentification et des permissions
- Upload et gestion de fichiers médias avec Pillow
- Gestion des variables d'environnement pour la sécurisation des données sensibles
- Respect des conventions PEP8 avec flake8

Technologies utilisées :
- Python 3
- Django
- Pillow
- CSS3
- flake8

À travers ce projet, j'ai conçu une application web full-stack complète, structurée autour d'une architecture MVT et d'interactions utilisateurs complexes.

---


### SoftDesk_Support

Repository : [SoftDesk_Support](https://github.com/duncan-g-hub/P10_SoftDesk_Support)

Objectif :
Développer une API RESTful sécurisée permettant la remontée et le suivi de problèmes techniques liés à des projets logiciels, dans un contexte B2B.

Le projet repose sur une architecture REST divisée en deux applications Django distinctes :
- `accounts` : gestion des utilisateurs, authentification JWT, consentements RGPD
- `projects` : gestion des projets, contributeurs, issues et commentaires

Fonctionnalités principales :
- Authentification JWT (access/refresh token)
- Contrôle d'accès par rôle (auteur, contributeur)
- Gestion des projets avec suivi des issues (priorité, statut, balise)
- Commentaires identifiés par UUID
- Validation de l'âge minimum (15 ans) à l'inscription
- Suppression des données personnelles conformément au RGPD
- Pagination des résultats

Compétences développées :
- Conception d'une API REST avec Django REST Framework
- Authentification et sécurisation avec Simple JWT
- Gestion de permissions personnalisées par rôle
- Routage imbriqué avec drf-nested-routers
- Modélisation de base de données relationnelle
- Application des principes RGPD (droit à l'oubli)
- Respect des conventions PEP8 avec flake8

Technologies utilisées :
- Python 3
- Django / Django REST Framework
- Simple JWT
- drf-nested-routers
- python-decouple
- flake8

Sécurité, contrôle des accès et respect du RGPD sont au cœur de cette API, pensée dès sa conception pour protéger les données personnelles.

---


### Résolution de bugs Python — Application Güdlft

Repository : [Python_Testing](https://github.com/duncan-g-hub/P11_Python_Testing)

Objectif :
Résoudre des bugs bloquants et ajouter une suite de tests sur une application Flask de gestion de compétitions de force, puis y ajouter une fonctionnalité de consultation des points des clubs.

Bugs corrigés et fonctionnalité ajoutée :
- Correction d'une erreur 500 lors d'une connexion avec un email incorrect
- Correction de la non-déduction des points lors d'une réservation
- Ajout des conditions de validation des réservations (limite de 12 places, points suffisants, places disponibles, valeur positive)
- Ajout d'une route publique de consultation des points des clubs

Mise en place d'une suite de tests complète :
- Tests unitaires : comportement isolé de chaque route
- Tests d'intégration : interactions entre les composants
- Tests fonctionnels : parcours utilisateur de bout en bout
- Tests de performance : validation des temps de réponse avec Locust (6 utilisateurs, < 5 s au chargement, < 2 s pour les mises à jour)

Compétences développées :
- Débogage d'une application web existante
- Conception et structuration d'une suite de tests multicouches
- Tests de performance avec Locust
- Mesure de la couverture de code avec coverage
- Respect des conventions PEP8 avec flake8

Technologies utilisées :
- Python 3 / Flask
- pytest / coverage
- Locust
- flake8

Ce travail m'a appris à intervenir sur une base de code existante : identifier et corriger les bugs, puis fiabiliser l'application grâce à une stratégie de tests structurée et complète.

---


### Epic_Events_CRM

Repository : [Epic_Events_CRM](https://github.com/duncan-g-hub/P12_CRM_Epic_Events)

Objectif :
Développer une application CRM en ligne de commande permettant la gestion complète des collaborateurs, clients, contrats et événements pour la société Epic Events.

Architecture MVC avec une couche CLI dédiée :
- Models : entités métier (Collaborateur, Client, Contrat, Événement) via SQLAlchemy ORM
- Views : affichage console des données
- Controllers : logique métier et gestion des permissions par rôle
- Commands : interface utilisateur via Click

Fonctionnalités principales :
- Authentification JWT (connexion / déconnexion)
- Contrôle d'accès par rôle (commercial, support, gestion)
- Création, modification et affichage des collaborateurs, clients, contrats et événements
- Journalisation des actions clés et surveillance des erreurs via Sentry

Compétences développées :
- Conception d'une application CLI structurée avec Click
- Modélisation de base de données relationnelle avec SQLAlchemy
- Authentification et sécurisation avec JWT et Bcrypt
- Gestion de permissions par rôle via décorateurs
- Journalisation et monitoring avec Sentry
- Respect des conventions PEP8 avec flake8

Technologies utilisées :
- Python 3
- SQLAlchemy (ORM)
- Click (CLI)
- MySQL
- PyJWT
- Bcrypt
- Sentry
- flake8

Ce projet illustre ma capacité à concevoir une application métier complète en ligne de commande, avec une architecture claire, une gestion des permissions robuste et une surveillance des erreurs en production.

---


### Orange_County_Lettings

Repository : [Orange_County_Lettings](https://github.com/duncan-g-hub/P13_Orange_County_Lettings)

Objectif :
Réorganiser une application Django existante en une architecture modulaire afin d'améliorer sa maintenabilité, sa flexibilité et son évolutivité, tout en mettant en place une chaîne de déploiement automatisée et des outils de supervision.

Architecture MVT (Model-View-Template) divisée en trois applications Django distinctes :
- `oc_lettings_site` : configuration globale du projet, page d'accueil et gestion des erreurs
- `lettings` : logique métier liée aux locations immobilières
- `profiles` : gestion des profils utilisateurs

Fonctionnalités principales :
- Consultation de la liste et du détail des locations
- Consultation de la liste et du détail des profils utilisateurs
- Administration complète des données via l'interface Django Admin
- Pages d'erreur personnalisées (404 et 500)
- Supervision des erreurs et des performances avec Sentry
- Pipeline CI/CD automatisé pour les tests, la création de l'image Docker et le déploiement sur Render

Compétences développées :
- Refactorisation et modularisation d'une application Django existante
- Conception d'une architecture MVT maintenable
- Mise en place d'une stratégie de tests avec une couverture supérieure à 80 %
- Conteneurisation d'une application avec Docker
- Automatisation du déploiement avec GitHub Actions et Render
- Supervision des erreurs et journalisation avec Sentry
- Gestion des variables d'environnement et configuration de production

Technologies utilisées :
- Python 3
- Django
- Docker
- GitHub Actions
- Render
- Gunicorn
- WhiteNoise
- Sentry
- pytest
- flake8

Ce projet couvre tout le cycle de vie d'une application : reprise du code existant, amélioration de l'architecture, mise en place d'une chaîne CI/CD complète et déploiement en production selon les bonnes pratiques de développement et d'exploitation.

---


## Ce que mes projets démontrent globalement
- Capacité à concevoir une architecture logicielle claire (MVC, MVT, REST, MVVM)
- Structuration orientée objet et séparation des responsabilités
- Respect des bonnes pratiques Python et adaptation à un nouvel écosystème (C#/.NET)
- Mise en place de stratégies de tests structurées (unitaires, intégration, fonctionnels, performance)
- Création d'outils métiers autonomes, nés de besoins concrets du terrain
- Manipulation de données (web, bases de données, fichiers, géométrie 3D)
- Développement d'interfaces (CLI, GUI desktop, Web, API)
- Mise en production : conteneurisation, CI/CD et supervision des erreurs
- Documentation technique et identification des limites d'une application

---


## Contact

Duncan GAURAT

- 📧 duncan.gaurat@outlook.fr
- 💼 [LinkedIn](https://www.linkedin.com/in/duncan-gaurat-440a98174/)
- 📍 Lyon, France
