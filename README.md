---
  "Analyse Comparative du Ridership – Chicago vs Philadelphia (2019–2025)"


---

# Objectif du projet

L’objectif de ce projet est d’analyser et comparer le **ridership des transports publics** entre **Chicago** et **Philadelphia** sur la période **2019–2025**, selon deux axes :

- Par **mode de transport** (Bus, Rail)  
- Par **route**

Le projet combine :

- **Python** pour l’EDA, le nettoyage et l’agrégation  
- **Power BI** pour la modélisation et la visualisation  
- Une approche BI professionnelle (**schéma en étoile**)

---

# Sources de données

## Philadelphia

- Average Daily Ridership by Mode  
- Average Daily Ridership by Route  

Les données sont déjà **agrégées** et représentent des **moyennes journalières mensuelles**.

## Chicago

- Ridership Daily Boarding Totals (Bus & Rail) – format Excel  
- Ridership Daily by Route – format RDF  

Les données sont **journalières** et nécessitent :

- Filtrage temporel  
- Agrégation mensuelle  
- Harmonisation avec Philadelphia  

---

# EDA & Nettoyage – Philadelphia

## 1. Ridership par mode

Variables principales :

- Average_Daily_Ridership  
- Route  
- Year  
- Month  

### Résultats

- Aucune valeur manquante critique détectée  
- Aucun doublon incohérent (clé : City, Route, Year, Month)  

### Conclusion nettoyage

Les données présentent déjà un haut niveau de qualité :

- Aucune suppression de lignes  
- Aucune correction manuelle  
- Conservation complète des données  

---

## 2. Ridership par route

- Données déjà mensuelles  
- Moyennes journalières par route  
- Pas d’agrégation supplémentaire  

Résultat : Données cohérentes avec le contexte métier.

---

# Traitement des données – Chicago

Contrairement à Philadelphia, les données de Chicago sont **journalières** et proviennent de deux sources différentes.  
Un prétraitement avancé est nécessaire avant intégration dans Power BI.

---

## 3. Ridership par mode (Bus / Rail) – Chicago

**Source :** Ridership Daily Boarding Totals  
**Format :** Excel  
**Granularité :** Journalière  

### Nettoyage

- Filtrage période 2019–2025  
- Suppression implicite hors périmètre  

**Résultat :** `chicago_mode.csv`

---

## 4. Ridership par route – Chicago

**Source :** Ridership Daily by Route  
**Format :** RDF  
**Granularité :** Journalière  

Contient :

- date  
- route  
- ridership  

### Objectif

Convertir les données RDF en CSV exploitable.

### Transformation RDF → CSV (Python)

Script Python utilisé pour :

- Lire les fichiers RDF  
- Extraire les triplets pertinents  
- Convertir en format tabulaire  

### Nettoyage & Préparation

- Filtrage 2019–2025  
- Vérification des doublons  

Clé fonctionnelle :

- route  
- year  
- month  

Résultat : Aucun doublon incohérent après agrégation.

**Fichier final :** `chicago_route.csv`

---

# Modélisation – Power BI

## 1. Rôle de Power BI

Power BI agit comme :

- Couche de modélisation décisionnelle  
- Outil de calcul analytique (DAX)  
- Plateforme de visualisation interactive  

Les données sont préparées en amont via Python (ETL).

---

## 2. Données chargées

| Fichier                     | Description |
|----------------------------|-------------|
| chicago_mode.csv           | Ridership moyen journalier par mode |
| philadelphia_mode.csv      | Ridership moyen journalier par mode |
| chicago_route.csv          | Ridership moyen journalier par route |
| philadelphia_route.csv     | Ridership moyen journalier par route |

Tous les fichiers sont harmonisés en structure et granularité.

---

# Modélisation des données

## 1. Modèle en étoile (Star Schema)

Objectifs :

- Améliorer les performances  
- Simplifier les mesures DAX  
- Garantir une lecture métier claire  

---

## 2. Tables de dimensions

| Dimension  | Rôle |
|------------|------|
| dim_date   | Axe temporel (Year, Month) |
| dim_city   | Chicago / Philadelphia |
| dim_mode   | Bus, Rail |
| dim_route  | Identification des routes |

---

## 3. Tables de faits

| Table | Contenu |
|-------|----------|
| Mode  | Indicateurs agrégés par mode |
| Route | Indicateurs agrégés par route |
| chicago_* | Données Chicago |
| philadelphia_* | Données Philadelphia |

Relations : 1 → * (dimensions vers faits)  
Filtrage unidirectionnel pour éviter ambiguïtés.

---

# Mesures DAX

Les mesures sont centralisées et utilisées dans tous les visuels.

### KPIs principaux

- Total Ridership  
- Average Daily Ridership  
- Ridership Share (%)  
- Max Ridership  
- Min Ridership  

Les mesures sont préférées aux colonnes calculées pour :

- Cohérence analytique  
- Réduction de la taille du modèle  
- Meilleures performances  

---

# Dashboard – Page 1

## Objectif métier

Fournir une vision globale de la performance du réseau, toutes villes et modes confondus.

---

## Visualisations

### KPI Cards

| KPI | Description |
|-----|------------|
| Ridership Share % | Poids relatif |
| Total Ridership | Volume total |
| Average Daily Ridership | Moyenne journalière |
| Max Ridership | Pic observé |
| Min Ridership | Niveau minimal |

---

### Donut Chart – Ridership par Mode

- Comparaison Bus vs Rail  
- Mise en évidence de la dépendance au mode  

---

### Bar Chart – Ridership par Année et Mode

- Analyse temporelle  
- Identification des tendances  

---

## Filtres (Slicers)

- Year  
- Month  
- City  
- Mode  

Tous les visuels sont synchronisés.

---

# Apport décisionnel

Cette page permet :

- Identification rapide des périodes critiques  
- Comparaison haut niveau entre villes  
- Détection de signaux faibles  

---

# Bonnes pratiques BI appliquées

- Modèle en étoile  
- Mesures DAX réutilisables  
- Slicers cohérents  
- Visuels orientés décision  
- Pas de logique métier dans Power Query  

---

# Limites & Évolutions

## Limites

- Pas de données temps réel  
- Analyse basée sur moyennes mensuelles  

## Perspectives

- Intégration API temps réel  
- Ajout de modèles prédictifs  
- Automatisation du refresh  

---

# Conclusion

Le dashboard Power BI transforme des données multi-sources complexes en un outil d’aide à la décision :

- Clair  
- Interactif  
- Scalable  

Il permet une comparaison fiable entre Chicago et Philadelphia et constitue une base solide pour des analyses avancées.
