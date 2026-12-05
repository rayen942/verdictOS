# VerdictOS

## Plateforme intelligente d'analyse des incidents et d'aide à la décision

VerdictOS est un projet d'analyse des incidents informatiques conçu pour
transformer un journal d'incidents en informations utiles au suivi
opérationnel et à l'évaluation du risque lié aux SLA.

L'idée est simple : partir des données disponibles, les préparer de
manière cohérente, les centraliser dans une base de données, puis
utiliser un modèle de Machine Learning pour produire des prédictions et
des indicateurs de risque. Ces résultats ont vocation à être présentés
dans des tableaux de bord Power BI afin de faciliter leur lecture et
leur exploitation.

Le projet s'appuie actuellement sur trois composants principaux :
**KNIME** pour le traitement des données et le Machine Learning,
**PostgreSQL** pour le stockage, et **Power BI** pour la future
restitution décisionnelle.

> **État du livrable :** le dépôt décrit le workflow KNIME
> `VerdictOS project.knwf`. La configuration Power BI et une éventuelle
> interface Web ne sont pas incluses dans ce workflow.

------------------------------------------------------------------------

## 1. Pourquoi VerdictOS ?

Le suivi des incidents ne consiste pas seulement à compter les tickets.
Il faut aussi comprendre leur évolution, observer les délais de
traitement et repérer les situations qui peuvent présenter un risque de
non-respect des engagements de service.

VerdictOS vise à apporter cette lecture en réunissant les données et les
traitements dans un même flux de travail.

Les objectifs du projet sont de :

-   centraliser les données issues du journal des incidents ;
-   nettoyer et préparer les informations avant leur analyse ;
-   calculer des indicateurs liés aux incidents et à leurs délais de
    résolution ;
-   stocker les données préparées dans un entrepôt PostgreSQL ;
-   entraîner et évaluer un modèle de classification avec KNIME ;
-   produire des prédictions et un score de risque SLA ;
-   préparer les résultats pour leur future visualisation dans Power BI.

## 2. Comment fonctionne la solution ?

Le traitement suit le parcours général ci-dessous :

``` text
Fichier CSV des incidents
          |
          v
KNIME - Importation et préparation
          |
          +--> Nettoyage et filtrage
          +--> Conversion des dates
          +--> Calcul des durées et indicateurs
          |
          v
PostgreSQL - Base VerdictOS
          |
          +--> dwh.stg_incident
          |
          v
KNIME - Machine Learning
          |
          +--> Partitionnement des données
          +--> Gradient Boosted Trees
          +--> Prédiction
          +--> Évaluation (Scorer / ROC Curve)
          |
          v
Résultats de prédiction et scores de risque
          |
          v
PostgreSQL - dwh.ml_risk_score
          |
          v
Power BI - Visualisation prévue
```

Chaque étape a un rôle précis : KNIME prépare et analyse les données,
PostgreSQL conserve les informations utiles, et Power BI doit permettre
de consulter les résultats sous une forme visuelle et accessible.

## 3. Technologies utilisées

  -----------------------------------------------------------------------
  Technologie                         Rôle dans VerdictOS
  ----------------------------------- -----------------------------------
  KNIME Analytics Platform            Importation, préparation des
                                      données, Machine Learning et
                                      évaluation

  PostgreSQL                          Stockage relationnel et entrepôt de
                                      données

  Power BI                            Visualisation et tableaux de bord
                                      décisionnels prévus

  CSV                                 Source initiale des données
                                      d'incidents
  -----------------------------------------------------------------------

Le workflow utilise notamment les nœuds KNIME suivants : CSV Reader, Row
Filter, String Manipulation, String to Date&Time, Date&Time Difference,
Date&Time Part Extractor, Column Filter, Column Renamer, GroupBy,
Joiner, Rule Engine, Sorter, Table Partitioner, Gradient Boosted Trees
Learner, Gradient Boosted Trees Predictor, Scorer, ROC Curve, PostgreSQL
Connector, DB Query Reader et DB Writer.

## 4. Données utilisées

Le workflow a été configuré à partir du fichier :

``` text
incident_event_log.csv
```

Le chemin enregistré dans le workflow est un chemin local Windows :

``` text
D:\dataSet VerdictOS\incident_event_log.csv
```

Ce chemin doit être remplacé par celui du fichier sur la machine
utilisée.

Parmi les champs présents dans la source figurent notamment :

-   l'identifiant de l'incident : `number` ;
-   l'état et le suivi : `incident_state`, `active`,
    `reassignment_count`, `reopen_count` ;
-   l'information SLA : `made_sla` ;
-   les dates : `opened_at`, `sys_created_at`, `sys_updated_at` ;
-   les informations de contact et de localisation : `contact_type`,
    `location` ;
-   la catégorisation : `category`, `subcategory` ;
-   les niveaux de priorité : `impact`, `urgency`, `priority` ;
-   l'affectation : `assignment_group`, `assigned_to`.

La disponibilité et la qualité de ces champs dépendent naturellement du
fichier source fourni.

## 5. Préparation et transformation avec KNIME

Avant l'analyse, les données passent par plusieurs opérations de
préparation :

1.  **Importation :** lecture du fichier CSV contenant les incidents.
2.  **Filtrage :** sélection des enregistrements et des colonnes utiles.
3.  **Préparation des champs :** normalisation et manipulation de
    certaines valeurs textuelles.
4.  **Conversion des dates :** transformation des champs temporels en
    types Date&Time.
5.  **Calcul des durées :**
    -   `resolution_hours` : durée entre `opened_at` et `resolved_at` ;
    -   `closure_hours` : durée entre `opened_at` et `closed_at`.
6.  **Création d'indicateurs :** extraction de composantes temporelles
    et création de variables dérivées, notamment `nb_events`,
    `is_reopened` et `sla_breach` dans les branches concernées.
7.  **Agrégation et jointure :** regroupement et rapprochement des
    informations avec GroupBy et Joiner.
8.  **Stockage :** écriture des données préparées dans PostgreSQL.

Les transformations réellement appliquées dépendent des paramètres
configurés dans chaque nœud et des données présentes en entrée.

## 6. Stockage dans PostgreSQL

La connexion PostgreSQL configurée dans le workflow utilise les
paramètres suivants :

  Paramètre         Valeur configurée
  ----------------- -------------------
  Hôte              `localhost`
  Port              `5432`
  Base de données   `VerdictOS`
  Schéma            `dwh`

Deux tables sont ciblées par les nœuds DB Writer :

-   **`dwh.stg_incident`** : reçoit les données d'incidents préparées ;
-   **`dwh.ml_risk_score`** : reçoit les résultats de scoring du risque.

Le nœud DB Query Reader utilise la requête suivante :

``` sql
SELECT * FROM dwh.stg_incident;
```

Avant l'exécution, il faut vérifier que la base `VerdictOS`, le schéma
`dwh` et les tables attendues existent bien. Les paramètres de connexion
doivent être adaptés à l'environnement local. Les mots de passe et
autres informations sensibles ne doivent pas être publiés dans le dépôt.

### Point de vigilance : éviter les doublons

Les deux nœuds DB Writer sont configurés en mode `APPEND_ROWS`. Cela
signifie qu'une nouvelle exécution ajoute des lignes aux données déjà
présentes.

Pour `dwh.ml_risk_score`, si `incident_number` est défini comme clé
primaire, l'insertion répétée d'un même incident peut provoquer une
erreur de clé dupliquée.

La stratégie doit donc être choisie selon le besoin :

-   remplacer entièrement les résultats avant une nouvelle exécution ;
-   filtrer les identifiants déjà présents ;
-   ou mettre à jour les lignes existantes avec une opération d'upsert,
    par exemple `INSERT ... ON CONFLICT DO UPDATE`.

## 7. Machine Learning et analyse du risque SLA

VerdictOS intègre un modèle de classification **Gradient Boosted Trees**
développé dans KNIME.

La configuration documentée est la suivante :

  Élément           Configuration
  ----------------- ----------------------------------
  Type de tâche     Classification supervisée
  Variable cible    `made_sla`
  Partitionnement   Nœud Table Partitioner
  Modèle            Gradient Boosted Trees
  Prédiction        Gradient Boosted Trees Predictor
  Évaluation        Scorer et ROC Curve

La variable `made_sla` indique, dans les données historiques, si
l'incident a respecté le SLA. Le modèle apprend à partir des exemples
disponibles afin de prédire la classe correspondante pour les données
qui lui sont présentées.

Une branche de scoring prépare également les colonnes suivantes avant
leur écriture dans `dwh.ml_risk_score` :

-   `incident_number` ;
-   `risk_sla_score` ;
-   `risk_level`.

L'objectif est de rendre les résultats plus faciles à exploiter :
retrouver l'incident concerné, consulter son score et disposer d'un
niveau de risque synthétique.

Il reste important de garder une lecture responsable de ces résultats :
**une prédiction est une estimation issue des données et du modèle, pas
une certitude**. Les seuils utilisés pour attribuer `risk_level` doivent
être documentés et validés avec les personnes responsables du suivi des
SLA. Les performances doivent également être mesurées sur un jeu de test
indépendant.

## 8. Installation et mise en route

### Prérequis

Avant de lancer le projet, vérifier la disponibilité de :

-   KNIME Analytics Platform et des extensions nécessaires aux nœuds
    utilisés, notamment Database, PostgreSQL et ensemble learning ;
-   PostgreSQL ;
-   le fichier source `incident_event_log.csv` ;
-   un accès à la base PostgreSQL `VerdictOS`.

### Étapes de configuration

1.  Installer et ouvrir KNIME Analytics Platform.
2.  Importer le workflow `VerdictOS project.knwf` dans l'espace de
    travail KNIME.
3.  Placer `incident_event_log.csv` dans un dossier accessible.
4.  Ouvrir le nœud **CSV Reader** et remplacer le chemin Windows
    enregistré par le chemin réel du fichier.
5.  Créer la base PostgreSQL `VerdictOS`, ou vérifier qu'elle existe
    déjà.
6.  Ouvrir le nœud **PostgreSQL Connector** et vérifier l'hôte, le port,
    la base, l'utilisateur et le mot de passe.
7.  Vérifier l'existence du schéma `dwh` et des tables attendues.
8.  Exécuter les branches du workflow dans l'ordre prévu, en contrôlant
    les sorties des nœuds.
9.  Vérifier que les données préparées et les résultats de scoring ont
    bien été écrits dans PostgreSQL.

### Contrôler les données dans PostgreSQL

Les requêtes suivantes permettent de vérifier le contenu des deux tables
:

``` sql
SELECT COUNT(*) FROM dwh.stg_incident;

SELECT *
FROM dwh.stg_incident
LIMIT 10;

SELECT COUNT(*) FROM dwh.ml_risk_score;

SELECT *
FROM dwh.ml_risk_score
LIMIT 10;
```

## 9. Structure du livrable

La structure documentée du livrable fourni est la suivante :

``` text
VerdictOS/
├── README.md
└── VerdictOS project.knwf
```

Le fichier `.knwf` est une archive de workflow KNIME qui peut être
importée dans KNIME Analytics Platform. Les chemins des fichiers et les
paramètres de connexion doivent être adaptés à chaque environnement.

## 10. Points à finaliser

Le projet dispose d'un workflow de traitement et de Machine Learning.
Pour rendre la solution plus robuste et plus facile à exploiter,
plusieurs éléments restent à compléter :

-   rendre le chemin du fichier CSV indépendant de l'ordinateur utilisé
    ;
-   externaliser et sécuriser les paramètres de connexion PostgreSQL ;
-   définir une stratégie fiable de mise à jour des résultats pour
    éviter les doublons ;
-   documenter les seuils exacts qui déterminent `risk_level` ;
-   mesurer les performances du modèle sur un jeu de test indépendant et
    présenter les résultats ;
-   finaliser les relations et les mesures nécessaires aux tableaux de
    bord Power BI ;
-   préciser la fréquence de mise à jour des données et les
    responsabilités de validation métier.

## 11. Résultat attendu

À l'issue du workflow, VerdictOS doit fournir :

-   des données d'incidents nettoyées et centralisées dans PostgreSQL ;
-   des indicateurs permettant de mieux comprendre le traitement des
    incidents ;
-   des prédictions produites par le modèle de classification ;
-   un score et un niveau de risque SLA pour les incidents traités par
    la branche de scoring.

Ces résultats pourront ensuite alimenter des tableaux de bord Power BI.
L'objectif final est de rendre les informations plus lisibles, de
faciliter le suivi des incidents et d'aider les équipes à porter leur
attention sur les situations qui méritent une analyse plus approfondie.

------------------------------------------------------------------------

**VerdictOS --- Intelligent Business Risk & Decision Analytics
Platform**\
*KNIME · PostgreSQL · Power BI*
