## 📋 Prérequis

Pour la version Python :

* Python 3.12 ;
* pip ;
* Git.

Pour la version C++ :

* un compilateur `g++` compatible C++20 (GCC 10 ou plus récent) ;
* `make`.

Sous Windows, [MSYS2](https://www.msys2.org/) fournit `g++` et `mingw32-make` (à utiliser à la place de `make`).

## 📥 Récupérer le dépôt

```bash
git clone https://github.com/BnRomain/jpeg-compression.git
cd jpeg-compression
```

## 🐍 Version Python

### Installation des dépendances

Les dépendances sont indiquées, avec des versions figées, dans `python/requirements.txt`.

Il est conseillé de travailler dans un environnement virtuel :

```bash
cd python
python -m venv .venv
```

Puis d'activer l'environnement virtuel.

Windows :

```bash
.venv\Scripts\activate
```

Linux / macOS :

```bash
source .venv/bin/activate
```

Et d'installer les dépendances :

```bash
pip install -r requirements.txt
```

### Lancement

L'application Streamlit se lance avec :

```bash
streamlit run app.py
```

Elle s'ouvre dans le navigateur. Une démo est aussi disponible en ligne : [jpeg-csr-compression.streamlit.app](https://jpeg-csr-compression.streamlit.app/).

### Lancer les tests

```bash
pip install -r requirements-dev.txt
python -m pytest -v
```

## ⚙️ Version C++

### Compilation

```bash
cd cpp
make          # construit le programme ./jpeg_csr
make test     # lance les tests unitaires
make demo     # compresse l'image de test avec plusieurs réglages
```

### Utilisation

```bash
./jpeg_csr compress images/astronaut.png --alpha 5 --out resultats/alpha5
./jpeg_csr decompress resultats/alpha5/astronaut.csr resultats/relue.png
./jpeg_csr help
```

La liste des options et l'architecture du programme sont détaillées dans la page [Version C++](Version-C++).

## 📁 Organisation du projet

```text
jpeg-compression/
│
├── python/
│   ├── app.py
│   ├── jpeg_compression.py
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   ├── tests/
│   │   ├── test_compression.py
│   │   └── test_app.py
│   └── docs/
│       ├── Rapport.pdf
│       └── Presentation.pdf
│
├── cpp/
│   ├── Makefile
│   ├── include/
│   ├── src/
│   ├── tests/
│   ├── scripts/
│   ├── images/
│   ├── third_party/
│   └── docs/
│
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── tests.yml
│       ├── cpp-tests.yml
│       ├── dependency-review.yml
│       └── dependabot-automerge.yml
│
├── .gitignore
├── README.md
└── SECURITY.md
```

Les fichiers principaux sont :

| Fichier | Rôle |
| --- | --- |
| `python/app.py` | Application Streamlit |
| `python/jpeg_compression.py` | Fonctions de compression et décompression en Python |
| `python/tests/` | Tests Pytest |
| `python/requirements.txt` | Dépendances Python (versions figées) |
| `cpp/src/main.cpp` | Point d'entrée du programme C++ `jpeg_csr` |
| `cpp/include/`, `cpp/src/` | Modules de la version C++ |
| `cpp/tests/test_main.cpp` | Tests unitaires C++ |
| `.github/workflows/tests.yml` | Tests Python automatiques |
| `.github/workflows/cpp-tests.yml` | Tests C++ automatiques |
| `.github/workflows/dependency-review.yml` | Contrôle des dépendances ajoutées dans une Pull Request |
| `.github/workflows/dependabot-automerge.yml` | Automatisation des mises à jour Dependabot |

## ℹ️ Remarque

Ce projet ayant été réalisé dans un contexte pédagogique, l'objectif est avant tout de comprendre les différentes étapes de la compression et leur implémentation, d'abord en Python puis en C++.
