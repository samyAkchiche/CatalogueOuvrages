# CatalogueOuvrages
 
Application web de gestion d'un **catalogue de livres avec suivi de disponibilité** : consulter, rechercher, ajouter, modifier, emprunter, rendre et supprimer des ouvrages. Interface rendue côté serveur (EJS), thème papier/encre responsive, sans framework front ni dépendance réseau.

![App Screenshot](screenShot.png)
 
## Objectif du projet
 
Ce projet est un **CRUD en 3 phases** réalisé dans le cadre du cours **SQL-CEN 2026/2027** (Master MSI, Université Paris 8), à partir de la fiche *« Catalogue d'ouvrages »*. Il a pour but de mettre en pratique, de bout en bout, les requêtes SQL de base (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `WHERE`, `LIKE`, `BETWEEN`) à travers une vraie application web connectée à une base MySQL.
 
La table au centre du projet est `ouvrages (id, titre, auteur, annee, disponible)`.
 
Les trois phases de la fiche :
 
| Phase | Objectif | Livrable |
| --- | --- | --- |
| 1. Consulter le catalogue | Rechercher un ouvrage par titre, auteur ou période | Un catalogue consultable avec recherche par mot-clé |
| 2. Alimenter le catalogue | Ajouter de nouveaux ouvrages et afficher leur fiche | Ajout d'un ouvrage et fiche détaillée |
| 3. Modifier et gérer les prêts | Corriger les ouvrages et suivre les emprunts | Un catalogue qui reflète l'état réel des prêts |

## La fiche du projet
 
### Qu'est-ce que la fiche ?
 
Le projet part d'une **fiche de travaux pratiques** distribuée par l'enseignant (fiche n°3, *« Catalogue d'ouvrages »*, cours SQL-CEN 2026/2027, Master MSI, Université Paris 8). C'est le cahier des charges du projet : elle décrit une application de type **CRUD** (Create, Read, Update, Delete) à réaliser en **trois phases successives**, autour d'une seule table :
 
```
ouvrages (id, titre, auteur, annee, disponible)
```
 
Pour chaque phase, la fiche donne :
 
- **l'objectif** de la phase ;
- les **tâches** à réaliser ;
- les **requêtes SQL** à mettre en œuvre ;
- le **livrable** attendu ;
- les **critères** de validation, c'est-à-dire ce qu'il faut pouvoir démontrer pour déclarer la phase validée.
La fiche se termine par trois cases à cocher : *Phase 1 validée*, *Phase 2 validée*, *Phase 3 validée*. Les critères doivent être vérifiés **sur le site**, et pas seulement dans phpMyAdmin.
 
### Contenu de la fiche
 
#### Phase 1 : Consulter le catalogue
 
- **Objectif** : rechercher un ouvrage par titre, auteur ou période.
- **Tâches** : créer la table (`disponible` vaut 1 ou 0) ; insérer 10 ouvrages ; réaliser une page liste avec un formulaire de recherche.
- **SQL** :
```sql
SELECT titre, auteur FROM ouvrages;
... WHERE titre LIKE '%données%';
... WHERE auteur = 'Codd' AND annee > 1970;
... WHERE annee BETWEEN 2000 AND 2020;
```
- **Livrable** : un catalogue consultable avec recherche par mot-clé.
- **Critères** : la recherche « données » trouve tous les titres qui contiennent ce mot ; le filtre par années est exact aux bornes.
#### Phase 2 : Alimenter le catalogue
 
- **Objectif** : ajouter de nouveaux ouvrages et afficher leur fiche.
- **Tâches** : formulaire d'ajout ; page fiche détaillée `ouvrage.php?id=3`.
- **SQL** :
```sql
INSERT INTO ouvrages (titre, auteur, annee, disponible)
VALUES ('Bases de données', 'Codd', 1970, 1);
SELECT * FROM ouvrages WHERE id = 3;
```
- **Livrable** : ajout d'un ouvrage et fiche détaillée.
- **Critères** : l'ouvrage ajouté est visible dans la liste et sur sa fiche.
#### Phase 3 : Modifier et gérer les prêts
 
- **Objectif** : corriger les ouvrages et suivre les emprunts.
- **Tâches** : formulaire de modification ; boutons *Emprunter* et *Rendre* ; filtre *Disponibles* ; suppression d'un ouvrage.
- **SQL** :
```sql
UPDATE ouvrages SET titre = 'Nouveau titre' WHERE id = 3;
UPDATE ouvrages SET disponible = 0 WHERE id = 3;
... WHERE disponible = 1;
DELETE FROM ouvrages WHERE id = 3;
```
- **Livrable** : un catalogue qui reflète l'état réel des prêts.
- **Critères** : un ouvrage emprunté n'apparaît plus dans le filtre *Disponibles*.
### Lire la fiche : points d'interprétation
 
- Les lignes qui commencent par `...` ne sont pas du SQL complet : l'enseignant abrège et ne montre que la partie importante (le `WHERE`). Il faut les compléter avec `SELECT ... FROM ouvrages`.
- Chaque ligne SQL est une requête **distincte**, correspondant à un type de recherche ou d'action ; elles ne s'exécutent pas ensemble.
- Les requêtes servent d'abord à être **testées dans phpMyAdmin**, puis utilisées par l'application.
### Écarts assumés par rapport à la fiche
 
| Dans la fiche | Dans ce projet | Raison |
| --- | --- | --- |
| Pages PHP (`ouvrage.php?id=3`) | Node.js + Express + EJS, route `/fiche/:id` | Node.js accepté par l'enseignant |
| `SELECT titre, auteur FROM ouvrages` | `SELECT *`, car la liste affiche aussi l'année et la disponibilité | Cartes plus complètes |
| `auteur = 'Codd'` (égalité exacte) | `auteur LIKE ?` (recherche partielle) | Plus pratique pour l'utilisateur : « cod » trouve « Codd » |
| `annee BETWEEN 2000 AND 2020` | `annee >= ?` et `annee <= ?` | Équivalent (bornes incluses), et permet de ne renseigner qu'une seule borne |
| Valeurs écrites en dur dans les exemples | Requêtes préparées (`?`) | Protection contre l'injection SQL |
| Emprunt : `UPDATE ... SET disponible = 0 WHERE id = 3` | même requête avec `AND disponible = 1` en plus | Empêche d'emprunter deux fois le même ouvrage |
 
## Sommaire
 
- [Objectif du projet](#objectif-du-projet)
- [La fiche du projet](#la-fiche-du-projet)
- [Fonctionnalités](#fonctionnalités)
- [Correspondance avec la fiche](#correspondance-avec-la-fiche)
- [Stack technique](#stack-technique)
- [Installation pas à pas](#installation-pas-à-pas)
- [Base de données](#base-de-données)
- [Lancement](#lancement)
- [Routes](#routes)
- [Structure du projet](#structure-du-projet)
- [Fonctionnement interne et sécurité](#fonctionnement-interne-et-sécurité)
- [Démarche suivie](#démarche-suivie)
- [Validation des critères](#validation-des-critères)
- [Styles et thème](#styles-et-thème)
- [Limites connues](#limites-connues)
- [Auteur](#auteur)
## Fonctionnalités
 
- **Catalogue** : liste des ouvrages sous forme de cartes (initiale du titre, auteur, année, disponibilité).
- **Recherche multi-critères** : titre et auteur (recherche partielle `LIKE %...%`), plage d'années (bornes incluses) et filtre « disponible uniquement ». Les critères se combinent en ET.
- **Fiche ouvrage** : informations complètes, état de disponibilité et actions possibles.
- **Ajout** : formulaire de création avec validation côté serveur.
- **Modification** : formulaire pré-rempli (titre, auteur, année, disponibilité).
- **Emprunt / retour** : bascule du statut `disponible` en un clic, avec contrôle de cohérence (impossible d'emprunter deux fois le même ouvrage).
- **Suppression** : suppression définitive, avec confirmation dans le navigateur.
- **Interface responsive** : grille adaptative, respect de `prefers-reduced-motion`, aucune police ni ressource externe.
## Correspondance avec la fiche
 
Chaque requête SQL de la fiche a son équivalent dans l'application. Les valeurs saisies par l'utilisateur passent toujours par des `?` (requêtes préparées).
 
### Phase 1 : Consulter le catalogue
 
| Requête de la fiche | Dans l'application |
| --- | --- |
| `SELECT titre, auteur FROM ouvrages;` | `GET /liste` sans filtre (`SELECT * FROM ouvrages WHERE 1=1`) |
| `... WHERE titre LIKE '%données%';` | champ « Rechercher un ouvrage » (`titre LIKE ?`, avec `%` dans la valeur) |
| `... WHERE auteur = 'Codd' AND annee > 1970;` | recherche avancée : auteur + année minimum (`auteur LIKE ?` et `annee >= ?`) |
| `... WHERE annee BETWEEN 2000 AND 2020;` | recherche avancée : « De » / « À » (`annee >= ?` et `annee <= ?`, bornes incluses) |
 
### Phase 2 : Alimenter le catalogue
 
| Requête de la fiche | Dans l'application |
| --- | --- |
| `INSERT INTO ouvrages (titre, auteur, annee, disponible) VALUES (...)` | `POST /ajouter`, puis redirection vers la fiche créée |
| `SELECT * FROM ouvrages WHERE id = 3;` | `GET /fiche/:id` (équivalent de `ouvrage.php?id=3`) |
 
### Phase 3 : Modifier et gérer les prêts
 
| Requête de la fiche | Dans l'application |
| --- | --- |
| `UPDATE ouvrages SET titre = 'Nouveau titre' WHERE id = 3;` | `POST /modifier/:id` |
| `UPDATE ouvrages SET disponible = 0 WHERE id = 3;` | `POST /emprunter/:id` (garde : `AND disponible = 1`) |
| retour d'un ouvrage | `POST /rendu/:id` (`disponible = 1`, garde : `AND disponible = 0`) |
| `... WHERE disponible = 1;` | case « Disponible uniquement » de la recherche |
| `DELETE FROM ouvrages WHERE id = 3;` | `POST /supprimer/:id` |
 
## Stack technique
 
| Élément | Version / choix |
| --- | --- |
| Runtime | Node.js (18 ou plus, requis par Express 5) |
| Serveur HTTP | Express `^5.3.0` |
| Moteur de vues | EJS `^7.0.2` |
| Base de données | MySQL / MariaDB via `mysql2` `^3.24.6` (pool de connexions, version promesses) |
| Front | HTML rendu serveur, une feuille de style CSS, un peu de JavaScript natif (`confirm()`) |
| Module system | CommonJS (`"type": "commonjs"`) |
| Licence | ISC |
 
Le choix de Node.js à la place de PHP a été validé par l'enseignant.
 
## Installation pas à pas
 
### 1. Prérequis
 
- Node.js 18 ou supérieur et npm (`node -v` pour vérifier).
- Un serveur MySQL ou MariaDB local, par exemple via **XAMPP** ou **WAMP**, avec **phpMyAdmin**.
### 2. Récupérer le projet
 
```bash
git clone https://github.com/samyAkchiche/CatalogueOuvrages.git
cd CatalogueOuvrages
npm install
```
 
### 3. Démarrer MySQL
 
Lancez le module **MySQL** dans XAMPP/WAMP. Sans lui, l'application affichera l'erreur `ECONNREFUSED`.
 
### 4. Créer la base et la table
 
Ouvrez phpMyAdmin (`http://localhost/phpmyadmin`), onglet **SQL**, puis collez le script de la section [Base de données](#base-de-données) et exécutez-le.
 
Vérifiez dans la colonne de gauche que la base `bibliotheque` existe et que la table `ouvrages` contient bien vos lignes.
 
### 5. Configurer la connexion
 
Ouvrez `db.js` et adaptez `host`, `user`, `password` et `database` si votre installation diffère des réglages XAMPP par défaut (utilisateur `root`, mot de passe vide).
 
### 6. Lancer l'application
 
```bash
node app.js
```
 
Ouvrez ensuite **http://localhost:3000**.
 
## Base de données
 
L'application attend une table `ouvrages` avec les colonnes suivantes :
 
```sql
CREATE DATABASE IF NOT EXISTS bibliotheque
	CHARACTER SET utf8mb4
	COLLATE utf8mb4_unicode_ci;
 
USE bibliotheque;
 
CREATE TABLE IF NOT EXISTS ouvrages (
	id INT AUTO_INCREMENT PRIMARY KEY,
	titre VARCHAR(255) NOT NULL,
	auteur VARCHAR(100) NOT NULL,
	annee INT NOT NULL,
	disponible TINYINT(1) NOT NULL DEFAULT 1
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;
```
 
### Jeu de données de test (10 ouvrages)
 
La fiche demande d'insérer 10 ouvrages. Ce jeu d'exemple est conçu pour tester chaque critère de validation ; remplacez-le par vos propres données si besoin.
 
```sql
INSERT INTO ouvrages (titre, auteur, annee, disponible) VALUES
	('Bases de données', 'Codd', 1970, 1),
	('Compléments sur le modèle relationnel', 'Codd', 1972, 1),
	('Introduction aux bases de données', 'Date', 1975, 1),
	('Le langage SQL', 'Delmal', 1998, 1),
	('Fondements des données ouvertes', 'Martin', 2000, 1),
	('Modélisation des données', 'Dupont', 2005, 0),
	('Les Misérables', 'Victor Hugo', 1862, 1),
	("L'Étranger", 'Albert Camus', 1942, 0),
	('Big data et entrepôts de données', 'Leroy', 2015, 1),
	('Bases NoSQL en pratique', 'Moreau', 2020, 1);
```
 
Ce jeu permet de tester notamment :
 
- le mot-clé « données » (plusieurs titres le contiennent, y compris au milieu du titre) ;
- les bornes de période : un ouvrage de **2000** et un de **2020** ;
- l'auteur « Codd » avant et après 1970 (1970 exclu par `annee > 1970`) ;
- les ouvrages empruntés (`disponible = 0`) pour le filtre « Disponibles ».
### Choix des types de colonnes
 
| Colonne | Type | Justification |
| --- | --- | --- |
| `id` | `INT`, `PRIMARY KEY`, `AUTO_INCREMENT` | identifiant attribué automatiquement par MySQL |
| `titre` | `VARCHAR(255)` | texte court de longueur bornée, indexable (préféré à `TEXT`) |
| `auteur` | `VARCHAR(100)` | idem |
| `annee` | `INT` | pas de limite de dates (`YEAR` s'arrête en 1901) ; comparaisons `>`, `BETWEEN` directes |
| `disponible` | `TINYINT(1)`, défaut `1` | booléen conventionnel MySQL : `1` = disponible, `0` = emprunté |
 
Les accents sont gérés par le jeu de caractères `utf8mb4` (base, connexion `mysql2` et `<meta charset="UTF-8">`), et non par le type de colonne.
 
Paramètres de connexion dans `db.js` :
 
```js
const mysql = require('mysql2/promise');
 
const pool = mysql.createPool({
	host: 'localhost',
	user: 'root',
	password: '',
	database: 'bibliotheque',
	charset: 'utf8mb4',
});
 
module.exports = pool;
```
 
## Lancement
 
```bash
node app.js
```
 
Pendant le développement, `node --watch app.js` relance le serveur à chaque modification.
 
Le serveur écoute sur **http://localhost:3000**. La racine `/` redirige vers `/liste`.
 
Il n'y a pas de script `npm start` : le seul script de `package.json` est `npm test`, volontairement en erreur (`exit 1`) car aucun test automatisé n'est fourni.
 
## Routes
 
| Méthode | Route | Entrées | Comportement |
| --- | --- | --- | --- |
| GET | `/` | — | Redirection vers `/liste`. |
| GET | `/liste` | query `titre`, `auteur`, `anneeMin`, `anneeMax`, `disponible=1` | Liste filtrée. Chaque critère non vide ajoute une condition SQL (`LIKE %valeur%` pour titre et auteur, `>=` / `<=` pour les années, `disponible = 1` pour le filtre). HTTP 500 en cas d'erreur SQL. |
| GET | `/fiche/:id` | `id` entier | Fiche détaillée. 400 si l'identifiant n'est pas un entier, 404 si l'ouvrage n'existe pas. |
| GET | `/ajouter` | — | Formulaire d'ajout vide. |
| POST | `/ajouter` | body `titre`, `auteur`, `annee`, `disponible` (`on` si coché) | Titre, auteur et année obligatoires (400 sinon). Création puis redirection vers `/fiche/:id`. |
| GET | `/modifier/:id` | `id` entier | Formulaire pré-rempli. 400 / 404 selon le cas. |
| POST | `/modifier/:id` | body `titre`, `auteur`, `annee`, `disponible` | Validation identique à l'ajout (400), 404 si aucune ligne n'est mise à jour, sinon redirection vers `/fiche/:id`. |
| POST | `/emprunter/:id` | `id` entier | Passe `disponible` de 1 à 0 (`WHERE id = ? AND disponible = 1`). 409 si déjà emprunté ou introuvable, sinon redirection vers la fiche. |
| POST | `/rendu/:id` | `id` entier | Repasse `disponible` de 0 à 1 (`WHERE id = ? AND disponible = 0`). 409 sinon, redirection vers la fiche. |
| POST | `/supprimer/:id` | `id` entier | Supprime la ligne. 404 si l'ouvrage n'existe pas, puis redirection vers `/liste`. Confirmation côté navigateur (`confirm()` dans la vue `fiche`). |
 
Tous les identifiants passent par `parseEntier()` (`parseInt(valeur, 10)`) : une valeur non convertible est rejetée en 400.
 
## Structure du projet
 
```
CatalogueOuvrages/
├── app.js                 # serveur Express : middlewares, routes, port d'écoute
├── db.js                  # pool de connexions mysql2
├── package.json
├── package-lock.json
├── public/
│   └── css/
│       └── style.css      # tout le design (thème, grille, composants, responsive)
├── views/
│   ├── liste.ejs          # catalogue + formulaire de recherche
│   ├── fiche.ejs          # détail d'un ouvrage + actions
│   ├── ajouter.ejs        # formulaire de création
│   ├── modifier.ejs       # formulaire d'édition
│   └── partials/
│       ├── head.ejs       # <head>, en-tête et navigation (prend titrePage et page)
│       └── footer.ejs     # pied de page, ferme <main>
└── node_modules/
```
 
Chaque vue commence par `include('partials/head', { titrePage, page })` et se termine par `include('partials/footer')`. Le local `page` (`'liste'`, `'ajouter'` ou `''`) sert à surligner l'entrée de navigation correspondante.
 
## Fonctionnement interne et sécurité
 
- `express.urlencoded({ extended: true })` lit les formulaires HTML, `express.static('public')` sert le CSS.
- Moteur de vues EJS via `app.set('view engine', 'ejs')`, vues dans `views/`.
- **Injection SQL** : toutes les requêtes utilisent des requêtes préparées (`db.execute(sql, params)`). Les valeurs venant de l'utilisateur ne sont jamais concaténées. Les conditions fixes (par exemple `disponible = 1`) sont écrites en dur.
- **Requête dynamique** : la recherche part de `WHERE 1=1` et ajoute `AND ...` pour chaque critère renseigné, avec les valeurs poussées dans `params` dans le même ordre.
- **XSS** : `<%= %>` échappe automatiquement l'affichage dans les vues EJS.
- **Validation côté serveur** : `trim()` sur les textes, `parseEntier()` sur les nombres.
- **Garde dans le `WHERE`** : l'emprunt et le retour ne modifient que les ouvrages dans l'état attendu. `affectedRows` indique si une ligne a été modifiée, et le code 409 signale un conflit d'état.
- **`WHERE id = ?` obligatoire** sur chaque `UPDATE` et `DELETE`, sinon toute la table serait touchée.
- **Actions modifiantes en POST** suivies d'une redirection (pattern Post/Redirect/Get) pour éviter le double envoi au rafraîchissement.
- Erreurs journalisées avec `console.error` et renvoyées au client sous forme de message générique (code 500), sans détail sur la base.
- Aucune session, aucun compte, aucune authentification : l'application suppose un usage local ou un réseau de confiance.
## Démarche suivie
 
Le projet a été construit en suivant l'ordre de la fiche, en validant chaque étape avant de passer à la suivante.
 
### Étape 0 : la base de données (phpMyAdmin)
 
1. Création de la base `bibliotheque` et de la table `ouvrages`, avec `id` en `AUTO_INCREMENT`.
2. Choix des types de colonnes (voir le tableau de justification ci-dessus).
3. Insertion de 10 ouvrages choisis pour pouvoir tester les critères.
4. Test de chaque requête de la fiche directement dans l'onglet SQL de phpMyAdmin, pour valider la base avant d'écrire du code.
### Étape 1 : mise en place du serveur Node.js
 
1. `npm init -y`, puis installation d'`express`, `mysql2` et `ejs`.
2. Serveur Express minimal répondant sur `/`.
3. `db.js` avec un pool `mysql2/promise` en `utf8mb4`, testé en affichant `SELECT * FROM ouvrages` dans la console.
4. Première page `liste.ejs` affichant les ouvrages avec une boucle EJS.
### Phase 1 : consulter le catalogue
 
1. Formulaire de recherche en `GET` (les champs arrivent dans `req.query`).
2. Recherche par mot-clé avec `LIKE ?` (le `%` est placé dans la valeur, pas dans le SQL).
3. Ajout de la recherche avancée (`<details>`) : auteur et période.
4. Construction de la requête avec `WHERE 1=1` et des `AND` conditionnels.
5. Robustesse : `trim()`, validation des années, `try/catch`, message « Aucun ouvrage trouvé ».
### Phase 2 : alimenter le catalogue
 
1. `GET /ajouter` affiche le formulaire, `POST /ajouter` enregistre. Ajout de `express.urlencoded` pour lire `req.body`.
2. Vérification d'abord avec un simple `console.log(req.body)`, puis `INSERT` avec des `?`.
3. Conversion de la case à cocher en 1 ou 0 (une case décochée n'est pas envoyée).
4. `GET /fiche/:id` avec l'id lu dans `req.params`, 404 si l'ouvrage n'existe pas.
5. Liens de la liste vers les fiches, et redirection vers la fiche après l'ajout (`insertId`).
### Phase 3 : modifier et gérer les prêts
 
1. `GET /modifier/:id` (formulaire pré-rempli) et `POST /modifier/:id` (`UPDATE ... WHERE id = ?`).
2. Boutons **Emprunter** et **Rendre** : petits formulaires `POST`, un seul bouton affiché selon la disponibilité, avec garde dans le `WHERE`.
3. Filtre **Disponible uniquement** dans la recherche.
4. Suppression avec `DELETE ... WHERE id = ?` et confirmation `confirm()` côté navigateur.
## Validation des critères
 
Les critères de la fiche ont été testés **sur le site**, et pas seulement dans phpMyAdmin.
 
- [x] **Phase 1** : la recherche « données » trouve tous les titres qui contiennent ce mot.
- [x] **Phase 1** : le filtre par années est exact aux bornes (les ouvrages de 2000 et de 2020 sont inclus).
- [x] **Phase 1** : auteur + année combinés se restreignent (ET, pas OU).
- [x] **Phase 2** : l'ouvrage ajouté est visible dans la liste et sur sa fiche.
- [x] **Phase 2** : une apostrophe dans le titre passe sans erreur ; `/fiche/999` et `/fiche/abc` renvoient une réponse propre.
- [x] **Phase 3** : un ouvrage emprunté n'apparaît plus dans le filtre « Disponibles », et réapparaît une fois rendu.
- [x] **Phase 3** : emprunter deux fois le même ouvrage est refusé (409).
- [x] **Phase 3** : la modification et la suppression ne touchent que la ligne ciblée.
## Styles et thème
 
Tout le design est dans `public/css/style.css`, organisé par sections commentées (structure, en-tête, hero, cartes, recherche, boutons, grille, état vide, fiche, formulaires, pied de page, responsive).
 
- **Palette** : papier `#f7f2e9`, surface `#fffdf9`, encre `#191713`, vert accent `#1c4a3f`, laiton `#b4813a`, déclinés en variables CSS (`--paper`, `--ink`, `--accent`, `--gold`, `--line`…).
- **Typographie** : titres en serif système (Iowan Old Style, Palatino, Georgia), texte en sans système (system-ui, Segoe UI…) ; aucune police téléchargée.
- **Composants** : cartes `.card`, boutons `.btn--primary` / `.btn--ghost` / `.btn--danger`, pastilles de disponibilité `.pill--ok` / `.pill--no`, compteur de résultats, état vide, recherche avancée repliable en `<details>`.
- **Responsive** : grille `repeat(auto-fill, minmax(255px, 1fr))`, points de rupture à 720 px (fiche et formulaires en une colonne) et 460 px (une carte par ligne, bouton de recherche pleine largeur, navigation compacte).
- **Accessibilité de base** : `:focus-visible` visible, `aria-hidden` sur les éléments décoratifs, `aria-label` sur la navigation, respect de `prefers-reduced-motion`.

## Auteur
 
AKCHICHE Samy - Projet CEN, cours SQL-CEN 2026/2027, Master CEN, Université Paris 8.
 
