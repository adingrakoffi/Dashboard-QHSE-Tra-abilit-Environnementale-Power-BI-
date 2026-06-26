# Dashboard QHSE & Traçabilité Environnementale (Power BI)

## 📌 Présentation du Projet
Ce dépôt contient le développement d'un tableau de bord décisionnel **Power BI** dédié au pilotage de la performance **QHSE** (Qualité, Hygiène, Sécurité, Environnement) et de la conformité réglementaire (**ISO 9001**, **ISO 14001**, et exigences de traçabilité **EUDR**).

L'objectif de cet outil est de digitaliser les processus QHSE opérationnels en transformant les données terrain (registres de sécurité, SIG, et fiches qualité) en indicateurs actionnables pour réduire les accidents et garantir la conformité légale.

## 📊 Fonctionnalités Clés
* **Pilotage de la Sécurité :** Calcul dynamique et visuel du Taux de Fréquence, Taux de Gravité, et suivi mensuel des accidents / presque-accidents.
* **Suivi de Conformité Qualité (ISO 9001) :** Analyse croisée du taux de conformité du port des EPI et du niveau de conformité de la production.
* **Gestion Environnementale (ISO 14001) :** Suivi de la consommation des ressources (eau, électricité), tonnage des déchets recyclés et tendances des incidents environnementaux.
* **Analyse Géospatiale & Traçabilité (EUDR) :** Module cartographique intégré permettant de suivre spatialement les sites opérationnels (ex: Plantations Aboisso, San Pedro, Abidjan) et d'assurer l'évaluation des risques de non-conformité.

## 🛠️ Outils & Technologies Utilisés
* **Power BI Desktop :** Modélisation des données, création de mesures complexes en **DAX**, et conception du visuel.
* **Power Query (M) :** Processus ETL pour l'extraction, le nettoyage et la transformation des bases de données QHSE.
* **Systèmes Sources :** Données multisources incluant des registres de pointage RH, outils de traçabilité (SIG/QGIS) et ERP.

## 🚀 Comment Utiliser ce Repository
1. Clonez le dépôt : `git clone https://github.com/votre-utilisateur/Dashboard-QHSE-Analyses.git`
2. Ouvrez le fichier `.pbix` situé dans le dossier `/src` avec Power BI Desktop.
3. Utilisez les segments interactifs (**Mois** et **Site / Zone**) pour filtrer dynamiquement l'ensemble des analyses.

## Auteur
Adingra koffi /Informaticien / Assistant Traçabilité/ Analyse de données