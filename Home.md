# JPEG Compression

Bienvenue sur le Wiki du projet **JPEG Compression**.

Ce projet a été réalisé en groupe de **trois étudiants**, lors de notre première année du cycle ingénieur à Polytech Nice Sophia Antipolis, correspondant à un niveau **Bac+3**.

L'objectif du projet était d'étudier et d'implémenter les principaux mécanismes utilisés dans la **compression d'images JPEG**, en développant notre propre programme en Python.

En septembre 2026, le projet a été repris en **C++20** dans le cadre du projet de programmation C++ de MAM4, en binôme avec Karim Zrig. Le dépôt contient donc deux versions du même algorithme :

| Version | Dossier | Contexte |
|---|---|---|
| Python (application Streamlit) | `python/` | Projet MAM3, groupe de trois |
| C++20 (ligne de commande) | `cpp/` | Projet C++ MAM4, binôme |

## 🎯 Objectif

Le projet permet de compresser puis de décompresser une image en reproduisant plusieurs étapes fondamentales du fonctionnement du JPEG.

Le programme met notamment en œuvre :

* le découpage de l'image en blocs ;
* la transformation en cosinus discrète (**DCT**) ;
* la quantification ;
* la suppression de certaines hautes fréquences ;
* le stockage des coefficients au format creux **CSR** ;
* la reconstruction de l'image ;
* la décompression.

## 🛠️ Technologies

Version Python :

* **Python**
* **NumPy** et **SciPy** (matrices CSR)
* **OpenCV** et **Streamlit**
* **Pytest**

Version C++ :

* **C++20**, **g++** et **make**
* **stb_image** pour lire et écrire les images

Pour l'ensemble du dépôt :

* **Git / GitHub**
* **GitHub Actions**, **Dependabot** et **CodeQL**

## 📖 Pages du Wiki

* **[Présentation du projet](Présentation-du-projet)** : contexte, objectifs et technologies.
* **[Fonctionnement](Fonctionnement)** : explication des différentes étapes de la compression.
* **[Version C++](Version-C++)** : architecture, notions de C++ utilisées et résultats.
* **[Installation et utilisation](Installation-et-utilisation)** : installation et lancement des deux versions.
* **[Tests](Tests)** : présentation des tests automatisés.
* **[CI/CD & Automatisation](CI-CD-&-Automatisation)** : GitHub Actions, Dependabot, CodeQL et sécurité.

## 👥 Réalisation

Le projet initial a été réalisé en groupe de trois dans le cadre de notre formation.

Après la réalisation du projet, j'ai également poursuivi son développement sur GitHub afin de découvrir et mettre en pratique différentes fonctionnalités liées à l'automatisation, au CI/CD et à la sécurité logicielle.

Cette dernière partie constitue une **première expérience personnelle** dans ce domaine et a été réalisée dans le cadre de ma formation et de ma préparation à la certification **GitHub Foundations**.

La version C++ a ensuite été réalisée en binôme avec Karim Zrig pour le projet de programmation C++ de MAM4.
