# 🏠 Projet fil rouge — Service de chasse immobilière

> **Titre visé :** Expert en informatique et systèmes d'information — **RNCP40573** (niveau 7)
> **Composition retenue :** les **3 blocs communs** (BC01, BC02, BC03) + le **bloc optionnel BC05** *« Construire et implémenter des modèles de big data et d'IA »*.
> **Bloc au cœur du projet :** **BC05**, appuyé par **BC01** (stratégie SI), **BC02** (piloter des projets) et **BC03** (concevoir & développer).
>
> Le titre RNCP40573 se valide avec **4 blocs : les 3 communs + 1 optionnel à choisir parmi 3** (BC04 cybersécurité, BC05 big data & IA, BC06 DevOps). L'option retenue ici est **BC05** ; BC04 et BC06 ne sont pas couverts par ce projet.

> 📌 **Boussole certificative.** Ce projet n'est pas un simple TP SQL : c'est une **mise en situation professionnelle reconstituée** au sens du RNCP40573. À chaque étape, sachez quelle compétence vous travaillez et quel livrable en fait la preuve. Deux documents vous servent de fil conducteur :
> * [`TRACABILITE-COMPETENCES.md`](./documents%20utiles/TRACABILITE-COMPETENCES.md) — la matrice compétence → étape → livrable ;
> * [`GRILLE-EVALUATION.md`](./documents%20utiles/GRILLE-EVALUATION.md) — le calibrage des livrables et la grille d'auto-évaluation.

> ⚠️ **Avertissement.** Cette entreprise, son organisation, ses données et ses personnages sont **entièrement fictifs**. Toute ressemblance avec une entreprise existante ou ayant existé, ou avec des personnes réelles, serait purement **fortuite**. Les données fournies sont des données de test générées pour l'exercice.

---

## Comment utiliser ce dépôt

Ce dépôt est votre point de départ. Voici comment vous y retrouver :

### Ce que contient le dépôt

```
Projet Fil rouge/
├── Readme.md              ← vous êtes ici : contexte, mission, livrables
├── fixtures/              ← les données de départ (l'existant à auditer)
│   ├── MySQL.sql          ← à jouer sur MariaDB/MySQL
│   ├── PgSQL.sql          ← à jouer sur PostgreSQL
│   └── Readme.md          ← comment importer, ce qui vous attend
├── outils/                ← 🛠️ outil de génération d'annonces (jeu de données factice)
│   ├── generer_annonces.py
│   └── Readme.md          ← utilisation, options, sorties générées
├── user-stories/          ← 🥒 user stories en Gherkin déduites de ce Readme
│   ├── *.feature
│   └── Readme.md          ← index des fichiers .feature
└── documents utiles/      ← 📚 fiches de cours & modèles à remplir
    └── Readme.md          ← l'index de tous les documents
```

### 📚 Les documents utiles

Le dossier **[`documents utiles/`](./documents%20utiles/)** contient tout ce qu'il faut pour produire vos livrables : des **fiches de cours** (MCD/Merise, OLTP & OLAP, RACI, RGPD…) qui expliquent chaque notion, et des **modèles à remplir** (note de cadrage, matrice de décision, plan de tests, journal de décisions…). Commencez par son **[index](./documents%20utiles/Readme.md)**, qui range chaque document par usage, par phase et par bloc de compétences.

### 🛠️ L'outil de génération d'annonces

Le dossier **[`outils/`](./outils/)** contient un script Python (`generer_annonces.py`, sans dépendance externe) qui génère des **critères de recherche** et des **annonces immobilières** factices, avec un flux volontairement hétérogène (champs absents/renommés, formats de date variés…) simulant plusieurs sources. Utile pour disposer d'un jeu de données de test au-delà des fixtures de référence — voir son **[Readme](./outils/Readme.md)** pour l'utilisation et les options.

### 🥒 Les user stories en Gherkin

Le dossier **[`user-stories/`](./user-stories/)** contient des **user stories au format Gherkin**, déduites des parcours utilisateurs décrits dans ce Readme (particulier et chasseur, actuels et futurs avec IA), ainsi que des règles métier transverses (mandat, rémunération). C'est une synthèse de travail — pas un livrable officiel — utile pour clarifier les règles métier avant modélisation et alimenter vos futurs tests fonctionnels. Voir son **[index](./user-stories/Readme.md)** pour le détail fichier par fichier.

Pour une lecture confortable des fichiers `.feature` dans VS Code (coloration syntaxique, autocomplétion des steps), installez l'extension **[Cucumber (Gherkin) Full Support — VSCucumberAutoComplete](https://github.com/alexkrechik/VSCucumberAutoComplete)**. La syntaxe Gherkin elle-même est documentée dans la **[référence officielle Cucumber](https://cucumber.io/docs/gherkin/reference/)**.

### Par où commencer

1. **Lisez ce Readme en entier** : contexte, parcours utilisateurs, mission en 4 phases, exigences transverses.
2. **Importez les fixtures** en suivant le [`Readme des fixtures`](./fixtures/Readme.md), et explorez l'existant.
3. **Ouvrez l'[index des documents utiles](./documents%20utiles/Readme.md)** et sa section « Comment démarrer ».
4. **Attaquez la Phase 1** (audit), puis avancez phase par phase.
5. **Tracez vos décisions** au fil de l'eau (voir le journal de décisions) : chaque choix devra être défendu à l'oral.

### Règles du jeu

* Les fichiers de **`fixtures/`** représentent l'existant : **ne les modifiez pas**, migrez à partir d'eux.
* Les **modèles** de `documents utiles/` se **dupliquent** dans vos propres fichiers ; ne remplissez pas les originaux.
* **Gardez des traces** de tout : c'est la matière de votre Dossier Professionnel et de la soutenance.
---

## Le contexte

Vous reprenez le SI d'une société de chasse immobilière : des particuliers font appel à cette entreprise pour leur trouver un bien immobilier à acquérir.

Une fois la demande déposée via le site web de l'entreprise, un chasseur est affecté au prospect qui signe alors avec le chasseur un mandat de recherche. Ce document légal a une validité de 6 mois renouvelable et peut être :

* **exclusif** : le chasseur est le seul chasseur à pouvoir agir pour le client ; même si le client trouve seul, le chasseur sera rémunéré
* **non-exclusif** : un autre chasseur (d'une autre agence) peut agir pour le compte du client avec un autre mandat non-exclusif ; si le client trouve seul : le chasseur pourra ne pas être rémunéré

Lors de la signature de l'acte authentique d'achat devant le notaire, l'entreprise collecte un montant fixe + un pourcentage du montant de l'achat. Ce montant, payé à part du montant d'achat par le client acheteur, sert de base de rémunération pour l'entreprise et les chasseurs. Réglé devant le notaire, qui est au courant qu'un mandat de recherche existe, ce montant est sécurisé par le notaire qui le collecte pour le compte de l'entreprise.

Le barème de rémunération du chasseur (sa part de ce que paye le client à l'entreprise) est variable dans le temps, suivant le montant du projet, et différent pour chaque chasseur (en fonction de leur ancienneté et de leur performance).

La performance est calculée suivant les critères suivants :

* délai entre la signature du mandat et l'achat effectif (acte authentique) arrondi à la semaine inférieure
* mandat exclusif ou non
* nombre de ventes réussies
* nombre de mandats signés
* nombre de visites avant achat (au moins il y en a, au plus la rémunération monte)

> **Constat de l'entreprise :** "_Il semblerait que, malgré le grand soin apporté lors de sa création, l'organisation actuelle de la base de données ne permette pas de gérer totalement nos besoins métiers._"

### Le parcours utilisateur actuel

#### Le particulier

1. le particulier formule une demande par le biais d'un formulaire en ligne
2. il reçoit une notification lui présentant quel chasseur va s'occuper de son besoin et l'invite à finaliser la création de son compte utilisateur sur l'espace acquéreur du site web de l'entreprise
3. le particulier effectue un premier point avec le chasseur pour préciser la recherche et signer le mandat de recherche
4. le particulier reçoit des propositions de biens de la part du chasseur et choisit les biens à visiter
5. le particulier reçoit les recommandations et avis du chasseur après que ce dernier ait effectué des visites des biens choisis
6. si aucun bien ne convient : retour au point 4, sinon le particulier est invité à visiter le bien / faire directement une offre d'achat
7. si l'offre n'est pas acceptée, retour au point 4, sinon la signature de l'acte authentique est organisée par le chasseur
8. signature de l'acte authentique et paiement des honoraires
9. le particulier reçoit sa facture et est invité à parler de son expérience + recevra des offres régulières de services.

```mermaid
flowchart TD
    P1["1 · Formule une demande en ligne"] --> P2["2 · Notification du chasseur affecté<br/>+ création du compte acquéreur"]
    P2 --> P3["3 · Point avec le chasseur<br/>+ signature du mandat 6 mois"]
    P3 --> P4["4 · Reçoit des propositions<br/>choisit les biens à visiter"]
    P4 --> P5["5 · Reçoit les avis du chasseur<br/>après visites"]
    P5 --> P6{"6 · Un bien convient ?"}
    P6 -- Non --> P4
    P6 -- Oui --> P7["6-7 · Visite / fait une offre d'achat"]
    P7 --> P8{"7 · Offre acceptée ?"}
    P8 -- Non --> P4
    P8 -- Oui --> P9["8 · Signature de l'acte authentique<br/>+ paiement des honoraires"]
    P9 --> P10["9 · Reçoit sa facture<br/>partage son expérience"]
```

#### Le chasseur

1. il reçoit une demande de recherche
2. il peut ne pas l'accepter ; s'il l'accepte, le système lui affiche le résultat d'une recherche initiale de biens correspondant à la recherche initiale.
3. il prend contact avec le prospect pour fixer un rendez-vous en présentiel ou en ligne
4. lors du rendez-vous, il affine les critères de recherche et présente des exemples de biens afin d'affiner plus encore et fait signer le mandat de recherche
5. chaque jour, voire plusieurs fois par jour dans les zones tendues, le système lui envoie une sélection de biens et il en fait une sélection à proposer à l'utilisateur
6. lorsque l'utilisateur a commenté et priorisé la sélection effectuée au point 5, il reçoit une alerte et peut alors soit engager les discussions ou visiter le bien, soit requalifier la recherche ; si aucun bien ne convient à l'utilisateur, on revient au point 5, sinon on passe au point 7
7. après avoir investigué sur des biens en particulier, le chasseur rédige une note d'avis, peut y joindre des commentaires audio et des vidéos
8. si le client souhaite se porter acquéreur, le système lui présente une offre d'achat à compléter et signer, déjà pré-remplie suivant les conclusions du chasseur effectuées au point 7 (montant de l'offre) ; dans le cas contraire : retour au point 5
9. le chasseur transmet l'offre d'achat au vendeur. Si elle est refusée, on retourne soit au point 8 pour en refaire une autre, soit au point 5. Si elle est acceptée, on prend rendez-vous pour organiser la signature de l'acte authentique chez le notaire.
10. une fois que l'entreprise reçoit les honoraires, le chasseur est prévenu du paiement proche de sa rémunération et de son montant, lui permettant de préparer sa facture.
11. lorsque le chasseur a envoyé sa facture dans le système, et une fois que le système l'affiche comme vérifiée et conforme, le paiement est affiché comme programmé
12. une fois le paiement effectué, la somme est marquée comme payée et les indicateurs de performance du chasseur sont recalculés et affichés
13. si on n'atteint pas le point 10 avant la fin de la validité du mandat de recherche (6 mois) le chasseur est invité à prendre rendez-vous avec l'acquéreur afin de renouveler le mandat. Les indicateurs de performance sont alors recalculés à la baisse et affichés au chasseur.

```mermaid
flowchart TD
    C1["1 · Reçoit une demande de recherche"] --> C2{"2 · Accepte ?"}
    C2 -- Non --> CFIN([Fin])
    C2 -- Oui --> C3["2-3 · Recherche initiale de biens<br/>puis contact + rendez-vous"]
    C3 --> C4["4 · Affine les critères<br/>+ fait signer le mandat 6 mois"]
    C4 --> C5["5 · Sélection quotidienne de biens<br/>proposée au client"]
    C5 --> C6{"6 · Retour du client"}
    C6 -- Aucun ne convient / requalifier --> C5
    C6 -- Bien intéressant --> C7["7 · Investigation + note d'avis<br/>audio / vidéo"]
    C7 --> C8{"8 · Le client se porte acquéreur ?"}
    C8 -- Non --> C5
    C8 -- Oui --> C9["9 · Offre d'achat transmise au vendeur"]
    C9 --> C10{"9 · Offre acceptée ?"}
    C10 -- Non --> C5
    C10 -- Oui --> C11["9 · Signature de l'acte notarié"]
    C11 --> C12["10-12 · Honoraires reçus → facture<br/>→ paiement → indicateurs recalculés"]
    C4 -. "13 · mandat expiré avant l'achat" .-> C13["13 · Rendez-vous de renouvellement<br/>indicateurs revus à la baisse"]
    C13 --> C5
```

### Le futur de l'entreprise

Contre toute attente et malgré un SI et une organisation pour le moins "exotiques", l'entreprise tourne bien et gagne de l'argent. Il est prévu de racheter d'autres entreprises du même type afin d'étendre la couverture de recherche pour finir par couvrir toute la France, les DROMs et même l'Espagne, l'Allemagne, le Royaume-Uni, l'Irlande, le BeNeLux, l'Italie et la Suisse. Les projections les plus réalistes parlent de plusieurs milliers de mandats par semaine et de plusieurs centaines, voire milliers de biens répertoriés par recherche, en fonction des critères.

> **Constat de l'entreprise :** "_Il semblerait que, malgré le grand soin apporté lors de sa création, l'organisation actuelle de la base de données ne permette pas d'absorber les quantités de données prévues._"

### Le futur des besoins

Les projections concernant les futures demandes sont telles que des chasseurs-IA devront :

* épauler les chasseurs humains
* faire le travail dans les zones non couvertes physiquement par des chasseurs

> **Constat de l'entreprise :** "_Il semblerait que, malgré le grand soin apporté lors de sa création, l'organisation actuelle de la base de données ne permette pas d'y adjoindre une IA. Il paraîtrait que nos données ne sont pas organisées de la bonne manière ni avec la bonne technologie._"

#### Le futur du parcours utilisateur

##### Le particulier

1. inchangé + lorsque le formulaire de recherche est en cours de remplissage, le système donne des indicateurs de faisabilité du projet d'achat et incite l'utilisateur à affiner ou corriger sa recherche en fonction de la réalité du marché et des annonces disponibles
2. inchangé + reçoit une description rédigée en fonction du profil du vendeur et du sien, afin de renforcer l'impression d'avoir tapé à la bonne porte et que le chasseur va vraiment aider
3. inchangé
4. inchangé + chaque action du particulier (choisir, ou écarter un bien) va conduire à une proposition de modification de la recherche afin de prendre en compte les goûts du particulier
5. inchangé
6. inchangé
7. inchangé
8. inchangé
9. inchangé + offres et articles sélectionnés et rédigés par le système

#### Le chasseur

1. inchangé
2. inchangé + le système produit un rapport de faisabilité complet de la demande + indique au chasseur comment reformuler la demande afin de maximiser la réussite de la recherche
3. inchangé excepté que la prise de contact et de rendez-vous est automatisable
4. inchangé + l'affinage de la recherche est assisté par le système
5. inchangé + la sélection est dédoublonnée, les annonces sont comparées et pré-filtrées et ordonnées suivant la pertinence et les possibilités de faire une offre en dessous du prix sont pré-calculées
6. inchangé + la requalification pour écarter de la recherche les biens ressemblant aux biens écartés par le particulier est effectuée par le système automatiquement
7. inchangé + les avis sont pré-rédigés et assistés par le système
8. inchangé + le système peut proposer plusieurs offres, suivant les possibilités de jouer sur le prix (offre plus basse, au prix...)
9. inchangé + assistance du système ou automatisation
10. inchangé
11. inchangé + le système est autonome pour vérifier la facture
12. inchangé
13. inchangé + conseils de la part du système pour améliorer la recherche

### Le SI

Le SI est principalement composé de :

* une armoire à dossiers papier
* une base de données alimentée et requêtée par le site web pour les prospects (hors de votre scope) et un logiciel métier géré par un développeur unique (hors de votre scope) via un backend exposant une API (qu'il conviendra de reprendre de zéro, son développeur étant en arrêt maladie longue durée suite à un burn-out sévère) et dont on n'a aucun code source exploitable.

L'organisation du SI a été imaginée entièrement par le patron de l'entreprise, qui n'a aucune compétence technique particulière, et qui souhaite conserver tels quels, modulo quelques adaptations, le site web et l'application métier. Les développeurs de ces derniers devront les adapter suite à la création par vos soins du nouveau backend accompagné de son SI et suivant la documentation du projet que vous allez dresser.

---

## Votre mission

> Chaque phase est **rattachée à un ou plusieurs blocs** du RNCP40573. Reportez-vous à [`TRACABILITE-COMPETENCES.md`](./documents%20utiles/TRACABILITE-COMPETENCES.md) pour le détail compétence par compétence.

### 📅 Le fil rouge dans votre calendrier — promotion 26-D11

Ce projet ne se traite pas d'un bloc : il court sur toute l'année et se découpe en **cinq temps**, chacun adossé à un cours de votre planning. À chaque fois vous produisez un livrable **fini et soutenable** — pas un brouillon à compléter plus tard.

| # | Cours | Dates | Formateur | Ce que vous produisez |
|---|---|---|---|---|
| 1 | Projet : Dossier technique et opérationnel | 30/11 → 03/12/2026 | V. MOMIN | **Dossier technique et opérationnel** (phases 1 et 2) |
| 2 | Projet : Planification d'un projet informatique | 04/12 → 07/12/2026 | J.-F. VIAL | **Dossier de planification** |
| 3 | Projet : Dossier de conception d'une appli | 26/01/2027 | V. MOMIN | **Dossier de conception applicative** (phase 4, volet conception et IA) |
| 4 | Projet : Développement d'une application complète | 29/01/2027 (8 j) | — | **Application** livrée avec ses tests (phase 4, volet réalisation) |
| 5 | Projet : Programmation d'analyse big data & dossier REX | 15/06/2027 (5 j) | — | **Dossier big data + REX** (phase 3) |

> ⚠️ **L'ordre de traitement suit votre calendrier, pas la numérotation des phases.** Vous traitez les phases **1 et 2** en novembre-décembre, la phase **4** en janvier, et la phase **3** en juin. La phase 3 (architecture analytique, PCA/PRA, migration) s'appuie sur le modèle cible et sur l'application que vous aurez construite entre-temps : c'est ce qui rend le dossier big data défendable.

> 📌 **Deux formateurs, un seul projet.** Les cours 1, 3 et 5 sont animés par V. MOMIN, le cours 2 par J.-F. VIAL. Vous emportez le même contexte d'un cours à l'autre : ne repartez jamais de zéro, reprenez vos livrables précédents.

### 📦 Dossier 1 — Dossier technique et opérationnel · cours 1 · **BC01 · BC02 · BC05**

C'est le socle : tout ce que vous produirez ensuite s'appuie dessus. Il ne s'agit pas de « documenter l'existant » mais de **démontrer que vous avez compris le métier mieux que le SI actuel** — et que votre modèle cible le porte.

Les phases 1 et 2 ci-dessous décrivent le contenu ; voici les attendus formels.

#### Les huit pièces attendues

| Pièce | Ce qu'on attend précisément |
|---|---|
| **1. Cartographie du SI hérité** | Le schéma tel qu'il est, **sans le corriger** : les trois tables, leurs relations, et une lecture critique de ce qu'il ne peut pas représenter. Un diagramme lisible plus trois phrases de diagnostic valent mieux qu'une page de paraphrase. |
| **2. Registre des anomalies et des risques** | Chaque annotation `-- [consultant]` est **instruite**, pas recopiée : fondée ou non, qualifiée (structure / donnée / règle métier), priorisée (critique / majeure / mineure) et suivie de **ce que vous décidez d'en faire**. L'incohérence métier réelle se trouve dans les **données**, pas dans les commentaires. |
| **3. MCD / MLD cible** | Le modèle complet du métier décrit dans ce Readme : clients, chasseurs, mandats, demandes structurées, biens, visites, offres, actes, honoraires, barèmes, performance. **Cardinalités explicites**. Refusé : une simple scission de `utilisateurs`. |
| **4. `migration.sql`** | Script exécutable sur le SGBD que vous avez choisi, qui part des fixtures, crée le modèle cible et **reprend les données existantes**. Il doit s'exécuter sans erreur sur une base neuve. |
| **5. CdCF fonctionnel** | Périmètre, acteurs, parcours, règles métier et exigences fonctionnelles **numérotées et testables**. Une exigence qu'on ne peut pas vérifier n'est pas une exigence. |
| **6. CdCF technique** | Contraintes techniques, sécurité, RGPD, accessibilité PSH et exigences non fonctionnelles **mesurables** (performance, disponibilité, sauvegarde). |
| **7. Note de cadrage** | Contexte, objectifs, périmètre **et hors-périmètre assumé**, acteurs, contraintes, risques, macro-planning. Refusé : une note qui paraphrase le Readme. |
| **8. Les quatre notes transverses** | RGPD (registre de traitement), éco-conception, accessibilité PSH, souveraineté & sécurité des données. Elles sont **dans ce dossier** — pas renvoyées à plus tard. |

#### Les quatre invariants vérifiés à la correction

1. **Couverture métier** — chaque élément du parcours décrit plus haut (les neuf étapes du particulier, le parcours du chasseur, le calcul de rémunération) se retrouve dans le modèle ou dans le CDC. Ce qui n'est pas couvert doit être **explicitement déclaré hors périmètre**.
2. **Reprise des données** — votre `migration.sql` doit rendre une base cible contenant les **24 utilisateurs, 18 mandats et 10 secteurs** des fixtures. Une ligne perdue, c'est un client perdu.
3. **Suite donnée aux anomalies** — chaque anomalie du registre a une conclusion : corrigée par le modèle, tranchée dans le CDC, ou documentée comme dette assumée. Un registre sans suite est un inventaire.
4. **Cohérence des identifiants** — mêmes noms de tables et de colonnes dans le MCD, le MLD, le SQL et le CDC. Quatre documents qui se contredisent se corrigent comme un seul.

#### Les pièges qui coûtent des points

- Un **MCD qui redessine les trois tables existantes** : le métier n'y est pas.
- Un `migration.sql` qui **`DROP` et recrée** sans reprendre les données : ce n'est pas une migration, c'est une remise à zéro.
- Des **exigences non numérotées**, donc ni traçables ni vérifiables.
- Une **note de cadrage qui recopie ce Readme** au lieu de trancher un périmètre.
- Des **notes transverses génériques**, reprises du cours et sans lien avec le projet.
- **L'incohérence métier réelle non trouvée** — c'est elle qui distingue un audit d'une relecture.

#### Forme et rendu

Un dossier unique `DOSSIER-TECHNIQUE-OPERATIONNEL-<nom-equipe>.pdf` (ou `.md`), avec page de garde et sommaire, **plus le fichier `migration.sql` livré à part**. Rendu à la fin du cours 1, le **03/12/2026**. La pondération détaillée figure dans la grille d'évaluation remise avec le sujet.

### Phase 1 — Auditer l'existant · **BC01**

Auditer la base de données actuelle à partir d'un état des lieux du modèle de données.

* Dressez la **cartographie du SI** hérité (schéma) — *compétence BC01 « Schématiser une cartographie du SI en utilisant une méthode d'analyse de risques »*.
* Constituez un **registre des anomalies et des risques**. Les fixtures ([`fixtures/MySQL.sql`](./fixtures/MySQL.sql) / [`fixtures/PgSQL.sql`](./fixtures/PgSQL.sql)) sont parsemées d'annotations du consultant passé avant vous (préfixe `-- [consultant]`) : elles pointent des défauts de structure (rôles mélangés, critères en texte libre, 6 mois non matérialisés…) **et** au moins une **incohérence métier réelle** à débusquer dans les données. À vous de les qualifier et de les prioriser.

> 📦 **Livrable :** dossier d'audit (cartographie + registre d'anomalies + analyse).

### Phase 2 — Répondre au besoin actuel · **BC01 · BC02 · BC05**

Envisager les solutions pour que les données répondent au besoin métier existant et n'en soient plus un frein.

* **Élaborez la stratégie d'évolution** et priorisez (BC01/BC02).
* **Concevez le modèle de données cible** (BC05, compétence pivot *« Concevoir une base de données en analysant les exigences des traitements analytiques et d'IA »*) :
  * scinder `utilisateurs` en `clients` et `chasseurs` ;
  * `mandats` détaillé (date + mode de signature, exclusivité, **`date_fin` = signature + 6 mois**) et `demandes` (critères **structurés**) ; la demande **évolue au fil du mandat**, il faut donc **historiser ses versions** (date, auteur, motif de chaque changement) plutôt que de l'écraser ;
  * `biens` + `commentaires` (commentaire sur un bien dans le contexte d'une demande, par un client ou un chasseur) ;
  * `baremes_commission` (par **tranches de montant**, variables dans le temps et par chasseur) + `paiements`.
* Rédigez le **cahier des charges technique** (BC02) **respectant le RGPD** et intégrant l'**accessibilité PSH**.

> 📦 **Livrables :** MCD/MLD cible · `migration.sql` · CDC technique · étude d'opportunité · note de cadrage.

### Phase 3 — Absorber la croissance · **BC01 · BC02 · BC05**

Envisager les évolutions nécessaires à la croissance (volume, sollicitations, international).

* **Dimensionnement big data** (BC05) : quantifiez **volume / vélocité / variété** à partir des projections (milliers de mandats/semaine, international).
* **Comparez les architectures** (BC01) : OLTP vs OLAP, indexation, partitionnement, réplication, sharding — avec **matrice de décision**.
* **Séparez le transactionnel de l'analytique** et décrivez comment les données seraient extraites, transformées puis chargées vers le modèle décisionnel (aucun outil ETL imposé : un script SQL ou du code suffisent).
* Prévoyez **PCA / PRA** et **plan de migration** (BC02).

> 📦 **Livrables :** dossier d'architecture · matrice de décision · schéma analytique (OLAP) + description de l'alimentation des données · note de dimensionnement 3V · PCA/PRA · plan de migration.

### Phase 4 — Réaliser le parcours futur avec l'IA · **BC03 · BC05**

Envisager les briques SI et services, incluant l'IA, permettant de réaliser le parcours utilisateur futur.

* **Backend / API à reprendre de zéro** (BC03) : architecture applicative, **maquettes**, **patterns justifiés**, **tests unitaires + fonctionnels**, suivi qualité.
* **Conception IA** (BC05) : schéma du **programme d'IA** (chasseurs-IA, faisabilité, matching), **jeu de features** que le modèle de matching bien/demande consommerait (on **conçoit la base qui nourrit le modèle**, l'entraînement n'est pas exigé).
* **Ouverture des données à l'IA** : voir l'exigence transverse « souveraineté & sécurité » ci-dessous.

> 📦 **Livrables :** dossier de conception applicative + maquettes · plan de tests · schéma du programme d'IA · conception du modèle de matching + features.

### 🗓️ La planification du projet — cours 2 · **BC02**

Deuxième temps du fil rouge, à cheval sur le dossier technique et opérationnel que vous venez de remettre. Il ne s'agit pas de « faire un Gantt » : il s'agit de **démontrer que votre projet est pilotable** — qu'il est découpé, estimé, ordonnancé, budgété, et que ses risques sont identifiés. Vous partez du périmètre de votre dossier précédent : pas d'un projet imaginaire, pas d'un cas d'école.

#### Les six pièces attendues

| Pièce | Ce qu'on attend précisément |
|---|---|
| **1. WBS** | Découpage en **lots** (6 à 8 au maximum), puis en **tâches affectables**. Trois niveaux au plus. Chaque tâche porte : un identifiant, un libellé à l'infinitif, son **livrable**, sa **charge en jours-homme** et sa **ressource**. Aucune tâche de plus de 5 j/h, aucune tâche fourre-tout. |
| **2. Réseau PERT** | Dépendances entre tâches (fin → début), **chemin critique identifié visuellement**, **marges libres et totales calculées**. Au moins une **parallélisation justifiée** : deux tâches menées de front, avec la raison. |
| **3. Gantt** | Construit **à partir du PERT** : chaque date doit s'expliquer par une dépendance, pas par un placement à la main. Au moins **quatre jalons** (fin d'audit, modèle cible validé, conception figée, mise en service). Ressources affectées visibles. |
| **4. Budget à 3 niveaux** | Niveau 1 par tâche (charge × taux), niveau 2 par lot, niveau 3 par phase et total projet. **Table des taux utilisés**, avec leur justification. **Coûts non humains** listés à part : hébergement, licences, outillage. |
| **5. Plan de charge** | Histogramme charge × ressource × semaine. Vous **identifiez les surcharges** et proposez un **lissage** : décalage, renfort, ou arbitrage de périmètre assumé. Un plan de charge plat, sans commentaire, ne démontre rien. |
| **6. Matrice des risques** | Au moins **huit risques**, chacun avec probabilité, gravité, criticité, mesure de prévention, plan de repli et **un responsable nommé**. Les risques génériques (« retard », « dépassement ») sont refusés : un risque se rattache à une tâche ou à un lot précis. |

#### Les trois invariants vérifiés à la correction

1. **Cohérence chiffrée** — total du budget = somme des lots = somme des tâches. Un écart, même minime, est une erreur de méthode.
2. **Cohérence de graphe** — chaque tâche du WBS apparaît une fois et une seule dans le PERT et dans le Gantt. Ni tâche orpheline, ni tâche fantôme.
3. **Traçabilité des hypothèses** — jours travaillés par mois, taux horaires, durée d'une semaine type. Une hypothèse non écrite est une hypothèse indéfendable en soutenance.

#### Les pièges qui coûtent des points

- Un **Gantt sans PERT** : sans chemin critique, vous ignorez ce qui décide réellement du délai.
- Des **charges au doigt mouillé**, sans hypothèse de taux ni de productivité.
- Un **budget décoratif**, non rattaché aux charges.
- Un **WBS qui recopie les phases de ce Readme** au lieu de découper en tâches réelles.
- Des **risques hors sol**, sans lien avec une tâche et sans responsable.

#### Forme et rendu

Un dossier unique, avec page de garde et sommaire : `DOSSIER-PLANIFICATION-<nom-equipe>.pdf` (ou `.md`). Les diagrammes doivent être **lisibles à l'écran comme à l'impression** — un PERT illisible est un PERT absent. Rendu à la fin du cours 2, le **07/12/2026**. La pondération détaillée figure dans la grille d'évaluation remise avec le sujet.

> 💡 Le référentiel, le cas et les gabarits du cours de planification s'appliquent ici : WBS, PERT, Gantt et budget à trois niveaux ont été vus en séance, réutilisez vos modèles.

---

## Exigences transverses (obligatoires — tous blocs)

> Le référentiel RNCP40573 impose ces exigences dans **plusieurs blocs à la fois**. Elles ne sont **pas optionnelles** ; leur absence est pénalisante en jury. Chacune donne lieu à un **livrable dédié**.

### 🔐 RGPD · *BC02, BC03, BC05*

La base est saturée de données personnelles (identités, emails, téléphones, budgets, transactions immobilières). Produisez un **registre de traitement minimal** : pour chaque traitement, la **finalité**, la **base légale**, la **durée de conservation**, et le repérage des **données sensibles**. Intégrez la protection des données dès la conception (*privacy by design*).

### 🌱 Éco-conception / numérique responsable · *BC01, BC03, BC05*

Le titre fait du numérique responsable un fil rouge. Produisez une **note d'éco-conception**. Cas d'école imposé : les **sauvegardes multi-fréquences** (à la minute / heure / 12 h / 24 h) — **arbitrez** le coût de stockage et la **politique de rétention** au regard de la valeur réelle, sous l'angle empreinte environnementale.

### ♿ Accessibilité (PSH) · *BC02, BC03*

Produisez une **note de préconisations d'accessibilité** pour l'espace acquéreur du site (le parcours particulier décrit une interface web). Visez au minimum les critères de contraste, navigation clavier, tailles de cibles, alternatives textuelles.

### 🛡️ Souveraineté & sécurité des données · *BC05*

L'ouverture de la base à une IA (par exemple via un serveur MCP branché sur un assistant) touche directement à *qui accède à quoi*. Produisez une **note** précisant : le périmètre d'accès (idéalement **lecture seule**), l'**anonymisation / pseudonymisation** des données personnelles avant exposition, et la localisation/souveraineté des traitements. Branchez un LLM sur des données clients réelles **sans garde-fou** est exactement l'erreur que le jury attend de vous voir anticiper.

---

## Livrables (synthèse)

Vos productions se regroupent en **quatre dossiers** — ce sont les livrables officiels attendus pour le RNCP40573 :

| Dossier | Contenu | Remis à la fin de |
|---|---|---|
| **Dossier technique et opérationnel** | Audit et registre d'anomalies, MCD/MLD cible, `migration.sql`, CdCF fonctionnel, CdCF technique (RGPD + accessibilité PSH), note de cadrage | cours 1 — 03/12/2026 |
| **Dossier de planification** | WBS, PERT, Gantt, budget à 3 niveaux, plan de charge, matrice des risques | cours 2 — 07/12/2026 |
| **Dossier de conception d'application** | Architecture applicative, maquettes, patterns justifiés, plan de tests, schéma du programme d'IA et features de matching | cours 3 — 26/01/2027 |
| **Dossier big data & REX** | Schéma analytique (OLAP) et alimentation, dimensionnement 3V, PCA/PRA, plan de migration, retour d'expérience | cours 5 — juin 2027 |

À l'intérieur de ces dossiers, lors de chaque phase, il conviendra de produire, le cas échéant :

* les schémas de modélisation (MCD complets avec cardinalités, relations… entre autres schémas)
* les scripts SQL correspondant au SGBD choisi le cas échéant
* les matrices de décision (RACI, d'impact, de faisabilité…) remplies et explicitées
* les plans de continuité, de reprise d'activité mais aussi de migration de données
* les codes-source éventuels, commentés, documentés, accompagnés de leurs tests unitaires et fonctionnels
* la documentation générale de chaque phase et du projet
* **les 4 notes transverses** : RGPD, éco-conception, accessibilité, souveraineté/sécurité IA

> 📏 **Profondeur attendue par livrable** : ne visez ni le bâclage ni le dossier fleuve. Les **formats cibles** sont donnés dans [`GRILLE-EVALUATION.md`](./documents%20utiles/GRILLE-EVALUATION.md), ainsi qu'une **grille d'auto-évaluation** à remplir avant la soutenance.

### La base de données

Un extrait de la base de données a été fourni (cf. dossier [./fixtures](./fixtures/)) accompagné d'une documentation adaptée pour vous.

L'extrait est annoté par le consultant passé avant vous, qui a dessiné les contours du futur SI avant de disparaître : l'entreprise a validé ses conclusions.

Les données présentes sont un échantillon des données réelles telles qu'existant dans le SI. De même, les schémas de données sont tels qu'en production aujourd'hui.

> 📅 **Date de référence : 25 juillet 2026.** Tout raisonnement sur « aujourd'hui » (mandats expirés, validité des 6 mois) se fait à cette date.

---

## La soutenance (restitution orale)

> Le travail est réalisé **en groupe**, mais la **soutenance est individuelle** : chacun présente et défend **seul** le projet devant un jury composé de **2 professionnels externes** et **1 représentant du certificateur**. Préparez-vous en conséquence.

* **Format :** présentation du projet + défense des choix, suivie de questions du jury.
* **Ce que vous devez savoir défendre :**
  * la **cartographie** de l'existant et les **anomalies** détectées (dont l'incohérence métier) ;
  * vos **choix d'architecture** et les alternatives écartées (matrice de décision à l'appui) ;
  * vos arbitrages **RGPD**, **éco-conception**, **accessibilité**, **souveraineté IA** ;
  * la **traçabilité** de vos décisions (qui a décidé quoi, pourquoi, quand).
* **Conséquence directe :** puisque vous passez seul, vous devez pouvoir expliquer et défendre **l'intégralité** du projet — y compris les livrables produits par d'autres membres du groupe. Se répartir la production ne dispense personne d'en maîtriser l'ensemble.

---

## Recommandations / Consignes indicatives

### Audit - Discussion - Mise à l'écrit

Chaque fois qu'un choix doit être fait :

* listez les choix possibles et dressez une liste de critères, forces, faiblesses… pour chaque choix possible
* discutez-en dans le groupe (faites appel à un "expert extérieur" si nécessaire, qui peut être un collègue de promo ou un formateur)
* mettez par écrit chaque décision :
  * les solutions doivent être écartées en conscience
  * les solutions doivent être choisies en conscience

> Le but de tout cela est de vous faire pratiquer la méthodologie. Laisser des "traces" de votre réflexion est essentiel. Quelqu'un doit pouvoir venir dans l'équipe en cours de route et comprendre pourquoi tel ou tel choix a été fait.

### Soyez pragmatiques, méthodiques et réguliers

Sanctuarisez vos temps de travail, faites en sorte d'être pragmatiques et réguliers. Les IA peuvent facilement vous permettre de gagner du temps, mais peuvent aussi vous induire en erreur. L'effort doit être mis sur la compréhension et la formulation du problème : la solution deviendra évidente, y compris pour une IA.

### L'IA peut faire à votre place, mais vous avez le cerveau

Oui, l'IA peut réaliser à votre place, mais c'est à vous qu'il appartiendra d'expliquer ses actes et ses choix ! Assurez-vous que l'IA ne vous mette pas dans une position délicate ou totalement hors sujet.

### Des traces, des artefacts, des tableaux

Vous faites un atelier ? Quelqu'un doit prendre des notes et formaliser ce qui s'y est dit. Un schéma a été dessiné sur un tableau blanc ? Quelqu'un prend une photo et le retranscrit pour le conserver et pouvoir s'y référer plus tard. Une matrice est utilisée afin de faire un choix ? On formalise ça dans un tableur ou un schéma.

Chaque trace ou artefact pourra illustrer votre travail dans votre Dossier Professionnel et démontrer que vous avez compris.

> ⚠️ Attention toutefois : si vous montrez quelque chose, on pourra vous demander de l'expliquer !

---
