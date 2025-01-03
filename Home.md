# Rapport des Fonctionnalités du Programme de Gestion des Stocks

## Introduction

### Code main
https://github.com/maxeouw/Script-perso/blob/7332df8fb0f84b7df968435943b0157cde8bd5f0/main.py#L1C1-L172C11

### Code de test
https://github.com/maxeouw/Script-perso/blob/7332df8fb0f84b7df968435943b0157cde8bd5f0/test.py#L1C1-L267C20

Ce document présente une description détaillée des fonctionnalités offertes par le programme de gestion des stocks. Le programme permet de consolider des fichiers CSV, d'effectuer des recherches dans les données, et de générer des rapports récapitulatifs. Ces fonctionnalités sont conçues en respectant les critères SMART (Spécifique, Mesurable, Atteignable, Pertinent et Temporel).

## Objectifs SMART

* Spécifique : Le programme traite exclusivement les fichiers CSV contenant des informations de stock.

* Mesurable : Il permet une consolidation rapide, des recherches précises, et une génération de rapports en quelques étapes.

* Atteignable : Conçu pour être utilisé en ligne de commande, il s’adapte à tout environnement de travail sans dépendances complexes.

* Pertinent : Répond aux besoins principaux de gestion de stock d'une entreprise locale.

* Temporel : Les tâches, comme la consolidation ou la recherche, sont effectuées en temps réel.

## Fonctionnalités Principales

### 1. Consolidation des Fichiers CSV

#### Description :
Cette fonctionnalité regroupe plusieurs fichiers CSV d'un répertoire dans une seule base de données.

#### Détails :

* Lecture de tous les fichiers CSV présents dans un répertoire donné.

* Fusion des données dans une structure homogène (évite les doublons et gère les erreurs de formatage).

* Retourne un DataFrame Pandas consolidé pour les opérations suivantes.

#### SMART Alignment :

* Spécifique : Fonction uniquement destinée à l’importation et la fusion de fichiers CSV.

* Mesurable : Consolidation réussie si tous les fichiers valides sont inclus.

* Temporel : Temps moyen d’exécution < 1 seconde par fichier.

### 2. Recherche de Produits

#### Description :
Permet de filtrer les produits ou catégories en fonction d'une valeur recherchée.

#### Détails :

* Recherche dans une colonne (ex. produit, catégorie, prix).

* Prend en charge la recherche insensible à la casse.

* Renvoie une vue filtrée des données sous forme de DataFrame.

#### Exemple :

* Rechercher tous les produits dans la catégorie "Électronique".

* Filtrer les articles dont le prix est supérieur à une certaine valeur.

#### SMART Alignment :

* Pertinent : Simplifie les opérations courantes des gestionnaires de stock.

* Atteignable : Interface intuitive et en ligne de commande.

* Mesurable : Temps de réponse immédiat pour des bases de taille moyenne (< 1 seconde).

### 3. Génération de Rapports

#### Description :
Produit un rapport récapitulatif des données consolidées, regroupé par catégorie.

#### Détails :

* Agrégation des quantités totales et calcul du prix moyen par catégorie.

* Export du rapport dans un fichier CSV.

* Préserve la compatibilité avec d'autres outils d'analyse.

#### SMART Alignment :

* Spécifique : Conçu pour fournir des résultats clairs sur les données stockées.

* Mesurable : Rapport généré avec des métriques précises (quantité totale, prix moyen).

* Temporel : Export complété en quelques secondes.

## Exemple de Flux de Travail

### 1. Consolider les fichiers :

* L'utilisateur sélectionne un répertoire contenant les fichiers CSV.

* Le programme fusionne les fichiers et affiche un message de succès.

### 2. Rechercher des produits :

* L'utilisateur spécifie la colonne et la valeur à rechercher.

* Les résultats sont affichés sous forme tabulaire.

### 3. Générer un rapport :

* L'utilisateur indique un nom de fichier ou utilise celui par défaut.

* Le rapport est exporté au format CSV.

## Conclusion

Ce programme offre une solution complète et performante pour la gestion des stocks. En respectant les objectifs SMART, il garantit une utilisation intuitive, une exécution rapide, et une pertinence pour les besoins réels des entreprises locales. Des évolutions futures pourraient inclure une interface graphique ou une intégration avec des bases de données plus robustes.

