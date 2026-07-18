# 📊 Rapport d'Analyse Technique & Métriques DAX — Dashboard BI QHSE

## 🛠️ Introduction Opérationnelle
Ce document détaille l'ingénierie des données et l'architecture des calculs analytiques (DAX) mis en œuvre pour concevoir le **Dashboard QHSE (Qualité, Hygiène, Sécurité, Environnement)**. Ce projet met en évidence la synergie entre la maîtrise de l'informatique décisionnelle (Business Intelligence) et le suivi rigoureux des exigences réglementaires et normatives (**ISO 9001**, **ISO 14001**, **ISO 45001**).

Le tableau de bord permet de centraliser, modéliser et visualiser en temps réel les indicateurs clés de performance (KPI) pour piloter la conformité industrielle et minimiser les risques sur l'ensemble des sites d'exploitation (Abidjan, San Pedro, etc.).

---

## 📐 Architecture des Formules DAX Implémentées

### 1. Indicateurs Sécurité (SST — ISO 45001)

#### 🔹 Taux de Fréquence (TF)
Le taux de fréquence mesure le nombre d'accidents avec arrêt survenus par million d'heures travaillées. C'est l'indicateur standard de suivi de la sinistralité.
```dax
Taux_Frequence = 
DIVIDE(
    SUM('Base de Données QHSE'[Nb Accidents]) * 1000000, 
    SUM('Base de Données QHSE'[Heures Travaillées]), 
    0
)
```
*   **Objectif ciblé :** $\le 20$ (Actuel : **22,30** — *Seuil d'alerte dépassé*).
*   **Analyse technique :** L'utilisation de `DIVIDE` sécurise le calcul contre toute division par zéro au cas où un site n'aurait pas encore saisi d'heures travaillées sur une période donnée.

#### 🔹 Taux de Gravité Révisé (Analyse des Presque Accidents)
Habituellement calculé sur les journées perdues, cet indicateur a été adapté pour évaluer le taux de signalement des situations dangereuses et presque accidents par tranche de 1 000 heures de travail.
```dax
Taux_Gravite = 
DIVIDE(
    SUM('Base de Données QHSE'[Presque Accidents]) * 1000, 
    SUM('Base de Données QHSE'[Heures Travaillées]), 
    0
)
```
*   **Objectif ciblé :** $\le 15\%$ (Actuel : **18,01\%**).

---

### 2. Management de la Qualité (SMQ — ISO 9001)

#### 🔹 Total des Non-Conformités
Calcul du volume brut d'anomalies ou de dérives détectées par rapport aux exigences de la norme ISO 9001.
```dax
Total_Non_Conformites_ISO9001 = SUM('Base de Données QHSE'[Non-Conformités (ISO 9001)])
```

#### 🔹 Analyse Temporelle (Time Intelligence) : Non-Conformités du Mois Précédent
Pour évaluer la dynamique d'amélioration continue, cette mesure utilise la transition de contexte pour basculer sur la période du mois précédent.
```dax
Non_Conformites_Mois_Precedent = 
CALCULATE(
    [Total_Non_Conformites_ISO9001],
    DATEADD('Base de Données QHSE'[Date], -1, MONTH)
)
```

#### 🔹 Écart Mensuel ISO 9001
Mesure l'évolution absolue des non-conformités d'un mois sur l'autre.
```dax
Ecart_Mensuel_ISO9001 = [Total_Non_Conformites_ISO9001] - [Non_Conformites_Mois_Precedent]
```
*   **Interprétation visuelle :** Le passage de 176 à 189 non-conformités génère une augmentation de **+8,0%**, signalant une dérive nécessitant un audit de processus.

---

### 3. Indicateurs de Conformité Opérationnelle & Environnement (ISO 14001)

#### 🔹 Taux Moyen de Conformité de la Production
```dax
Moyenne_Conformite_Prod = AVERAGE('Base de Données QHSE'[Conformité Prod (%)])
```
*   **Performance actuelle :** **98,60%** (Excellente stabilité des lignes de production).

#### 🔹 Taux Moyen de Conformité au Port des EPI
```dax
Moyenne_Conformite_EPI = AVERAGE('Base de Données QHSE'[Conformité EPI (%)])
```
*   **Performance actuelle :** **94,38%** (Indicateur comportemental en progression, témoignant de l'efficacité des quarts d'heure sécurité).

---

## 📈 Analyse du Visuel du Tableau de Bord

Le rapport Power BI:
1.  **Cartographie des Incidents Environnementaux (ISO 14001) :** Intégration d'un module SIG (Système d'Information Géographique) permettant d'identifier les zones à impact élevé, modéré ou faible (notamment sur l'axe Atlantique/Afrique).
2.  **Productivité & Sûreté :** Le compteur central affiche **583K heures travaillées**, soit **97,2%** de l'objectif global de 600K heures.
3.  **Disparités Géographiques :** L'analyse par site révèle que la zone *Carrières de Tregastelés - Abidjan* (78,63%) et les *Laboratoires Centr. - Abidjan* (61,66%) concentrent la majorité des points critiques de taux de gravité.

#PowerBI #DataAnalyst #QHSE #ISO9001 #ISO45001 #BusinessIntelligence #DAX #Prevencion #DataAnalytics
