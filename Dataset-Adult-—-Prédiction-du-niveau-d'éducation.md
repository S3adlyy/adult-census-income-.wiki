# Dataset Adult — Prédiction du niveau d'éducation

## 1. Présentation du projet

Ce projet utilise le **Dataset Adult** afin de construire un modèle de **Data Science capable de prédire le niveau d'études (`education`)** à partir des autres caractéristiques disponibles dans le dataset.

Le projet suit plusieurs étapes : définition de l'objectif métier, définition de l'objectif Data Science, préparation et nettoyage des données, visualisation, transformation, normalisation, analyse des corrélations et sélection des caractéristiques.

## 2. Objectif métier

### Objectif principal

L'objectif métier du projet est :

> **Prédire le niveau d'études d'un individu.**

La variable `education` représente la variable cible du projet.

---

## 3. Objectif Data Science

### Type de problème

Le problème est formulé comme un problème de :

**Classification multiclasse**

Cela signifie que le modèle doit choisir une classe parmi plusieurs catégories possibles.

### Variable cible

La variable à prédire est :

```text
education
```

### Variables explicatives

Les variables explicatives correspondent aux autres caractéristiques du dataset, par exemple :

```text
age
workclass
...
```

### Algorithmes utilisés

Deux familles d'algorithmes sont prévues pour la classification :

* **Arbre de décision multiclasse**
* **Random Forest**

---

# 4. Dataset utilisé

Le projet utilise le **Adult Dataset**.

Le fichier `adult.data` ne contient pas de ligne d'en-tête. Les noms des colonnes doivent donc être ajoutés lors du chargement du dataset.

Le paramètre permettant de supprimer les espaces inutiles présents devant certaines valeurs est également utilisé lors de l'importation.

Après l'exploration initiale, le dataset contient :

* **32 561 lignes**
* **15 colonnes**

---

# 5. Préparation des données

La préparation des données constitue une étape importante avant l'entraînement des modèles.

Elle comprend les étapes suivantes :

1. Importation des bibliothèques nécessaires
2. Chargement du dataset
3. Exploration et aperçu des données
4. Nettoyage et gestion des données
5. Gestion des valeurs manquantes
6. Suppression des variables non utilisables
7. Visualisation
8. Transformation et encodage
9. Normalisation
10. Matrice de corrélation
11. Sélection des caractéristiques
12. Création du dataset final

Cette organisation correspond au plan de travail présenté dans le document.

---

## 5.1 Importation des bibliothèques

Les bibliothèques nécessaires au traitement et à l'analyse des données sont importées au début du projet.

Cette étape permet de préparer l'environnement Python utilisé pour les différentes opérations de Data Science.

---

## 5.2 Chargement du dataset

Le fichier `adult.data` est chargé dans l'environnement Python.

Puisque le fichier ne possède pas de noms de colonnes, les noms des variables sont ajoutés manuellement.

Le paramètre `skipinitialspace` est utilisé afin de gérer les espaces placés avant certaines valeurs.

---

## 5.3 Exploration des données

Une première exploration permet d'obtenir un aperçu de la structure du dataset et de vérifier le nombre de lignes et de colonnes.

### Dimensions du dataset

```text
32 561 lignes
15 colonnes
```

---

## 5.4 Nettoyage des données

Une étape de nettoyage est réalisée avant de poursuivre l'analyse.

Dans le cadre de ce projet, l'attention est portée notamment sur les variables :

```text
education
income
```

Le document indique que les autres variables peuvent conduire à considérer certaines lignes comme des doublons dans cette étape de traitement.

---

## 5.5 Gestion des valeurs manquantes

Les valeurs manquantes sont identifiées et traitées avant de continuer les étapes de transformation et de modélisation.

Cette étape permet d'éviter que des valeurs absentes perturbent l'analyse ou l'apprentissage du modèle.

---

## 5.6 Suppression des variables non utilisables

Certaines variables peuvent être supprimées lorsqu'elles ne sont pas adaptées à l'analyse ou lorsqu'elles ne sont pas nécessaires pour construire le modèle.

L'objectif est de conserver un ensemble de variables pertinent pour la prédiction du niveau d'éducation.

---

# 6. Visualisation des données

La visualisation permet d'observer la distribution des données et d'identifier certaines tendances ou relations entre les variables.

Elle constitue une étape exploratoire avant la transformation et la construction du modèle.

---

# 7. Transformation et encodage

Certaines variables du dataset sont catégorielles.

Avant de pouvoir les utiliser dans les algorithmes de Machine Learning, elles doivent être transformées sous une forme numérique.

Cette étape correspond à :

**Transformation et encodage des variables.**

---

# 8. Normalisation

Après la transformation des données, une étape de normalisation est réalisée.

La normalisation permet de mettre les variables numériques sur une échelle comparable lorsque cela est nécessaire pour le traitement des données.

---

# 9. Matrice de corrélation

Une matrice de corrélation est utilisée afin d'étudier les relations entre les variables numériques du dataset.

Cette analyse permet notamment d'identifier les variables qui présentent des relations entre elles et d'aider à la sélection des caractéristiques pertinentes.

---

# 10. Sélection des caractéristiques

La sélection des caractéristiques consiste à identifier les variables les plus pertinentes pour le problème de classification.

L'objectif est de conserver les informations utiles à la prédiction de la variable :

```text
education
```

---

# 11. Dataset final

Après les différentes étapes de préparation :

* nettoyage ;
* gestion des valeurs manquantes ;
* suppression des variables inutilisables ;
* transformation ;
* encodage ;
* normalisation ;
* analyse des corrélations ;
* sélection des caractéristiques ;

un **dataset final** est créé.

Ce dataset constitue la base destinée aux étapes suivantes de Machine Learning.

---

# 12. Modélisation

Le problème étant une **classification multiclasse**, les modèles prévus sont :

### Decision Tree

Un arbre de décision est utilisé pour effectuer une classification multiclasse à partir des caractéristiques sélectionnées.

### Random Forest

Random Forest est également utilisé comme algorithme de classification.

Le document identifie explicitement ces deux approches comme les algorithmes du projet.

---

# 13. Résumé du pipeline

Le workflow général du projet peut être représenté ainsi :

```text
Adult Dataset
      ↓
Chargement des données
      ↓
Exploration
      ↓
Nettoyage
      ↓
Gestion des valeurs manquantes
      ↓
Suppression des variables inutilisables
      ↓
Visualisation
      ↓
Transformation & Encodage
      ↓
Normalisation
      ↓
Matrice de corrélation
      ↓
Sélection des caractéristiques
      ↓
Dataset final
      ↓
Classification multiclasse
      ↓
Decision Tree + Random Forest
      ↓
Prédiction de "education"
```

# 14. Conclusion

Le projet vise à appliquer une démarche complète de **Data Science** sur le Dataset Adult.

L'objectif est de préparer correctement les données afin de pouvoir utiliser des algorithmes de **classification multiclasse**, notamment **Decision Tree** et **Random Forest**, pour prédire la variable `education`.

La préparation des données constitue donc une étape essentielle avant l'entraînement et l'évaluation des modèles.
