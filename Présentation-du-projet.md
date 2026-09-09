# Présentation du projet

## 📌 Contexte

Ce projet a été réalisé en première année du cycle ingénieur à Polytech Nice Sophia Antipolis, dans le cadre de notre formation.

Nous avons travaillé en **groupe de trois étudiants** avec pour objectif d'étudier le fonctionnement général de la compression JPEG et d'en réaliser une implémentation en Python.

L'objectif n'était pas de reproduire l'intégralité du standard JPEG, mais de comprendre et de mettre en œuvre plusieurs des étapes mathématiques et algorithmiques essentielles à la compression d'une image.

## 🎯 Objectifs

Le projet nous a permis de travailler sur plusieurs notions :

* manipulation d'images ;
* traitement matriciel avec NumPy ;
* transformation d'une image dans le domaine fréquentiel ;
* compression avec perte ;
* manipulation de matrices ;
* reconstruction d'une image ;
* tests automatisés.

L'idée principale est de montrer comment une image peut être représentée différemment afin de réduire la quantité d'informations nécessaire à son stockage, tout en conservant une qualité visuelle acceptable.

## 🖼️ Principe général

Le processus simplifié utilisé dans notre projet peut être représenté ainsi :

```text
Image originale
      ↓
Découpage en blocs 8 × 8
      ↓
Transformation DCT
      ↓
Quantification
      ↓
Suppression / réduction
des hautes fréquences
      ↓
Données compressées
      ↓
Décompression
      ↓
Image reconstruite
```

## 🔢 Pourquoi utiliser des blocs 8 × 8 ?

Le traitement de l'image est effectué par blocs de **8 × 8 pixels**.

Cette taille permet de travailler sur de petites portions de l'image et de leur appliquer les transformations mathématiques nécessaires à la compression.

Chaque bloc est traité indépendamment avant d'être réassemblé.

## 📐 La DCT

La **Discrete Cosine Transform (DCT)** permet de transformer les valeurs des pixels d'un bloc en coefficients représentant différentes fréquences.

Les basses fréquences représentent principalement les variations générales de l'image tandis que les hautes fréquences correspondent davantage aux détails et variations rapides.

Cette représentation est particulièrement intéressante pour la compression car certaines composantes de haute fréquence peuvent être fortement réduites sans provoquer une dégradation visuelle trop importante.

## 🎚️ La quantification

Après la DCT, les coefficients sont quantifiés à l'aide d'une matrice de quantification.

Cette étape réduit la précision de certains coefficients, en particulier ceux correspondant aux hautes fréquences.

C'est une des étapes responsables du caractère **avec perte** de la compression JPEG.

Plus la quantification est importante, plus la taille des données peut être réduite, mais plus la qualité de l'image reconstruite peut diminuer.

## 📚 Technologies utilisées

### Python

Python constitue le langage principal du projet.

### NumPy

NumPy est utilisé pour les calculs matriciels et les différentes opérations numériques nécessaires à l'implémentation de la DCT et de la compression.

### Pytest

Pytest est utilisé pour vérifier automatiquement le fonctionnement des différentes parties du programme.

### GitHub

GitHub a été utilisé pour le versionnement et le travail collaboratif autour du projet.

Le dépôt a ensuite été enrichi avec des outils d'intégration continue, d'automatisation et de sécurité.
