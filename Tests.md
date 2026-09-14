## 🎯 Pourquoi tester le projet ?

La compression d'image repose sur plusieurs opérations mathématiques et matricielles.

Une erreur dans l'une de ces opérations peut avoir des conséquences sur l'ensemble du processus.

Nous avons donc mis en place des tests automatisés afin de vérifier différentes parties du programme.

Les tests permettent notamment de vérifier que les fonctions produisent des résultats cohérents et que les différentes étapes de compression et de décompression fonctionnent ensemble.

## 🐍 Tests de la version Python

La version Python utilise **Pytest**. Les tests sont regroupés dans `python/tests/` :

| Test | Vérification |
| --- | --- |
| `test_dct_matrix_shape` | Vérifie les dimensions de la matrice DCT |
| `test_dct_matrix_is_orthogonal` | Vérifie l'orthogonalité de la matrice DCT |
| `test_init_crops_image_to_multiple_of_8` | Vérifie l'adaptation des dimensions de l'image |
| `test_d_matrix` | Vérifie la construction de la matrice D |
| `test_compression` | Vérifie le fonctionnement de la compression |
| `test_compression_removes_high_frequencies` | Vérifie la réduction des hautes fréquences |
| `test_decompression` | Vérifie la décompression |
| `test_compression_decompression_pipeline` | Vérifie le fonctionnement de la chaîne complète |
| `test_csr_conversion` | Vérifie la conversion CSR |
| `test_app_starts_without_error` | Vérifie que l'application Streamlit démarre sans erreur |
| `test_app_default_threshold_matches_compression_module` | Vérifie le seuil par défaut de l'application |

Les deux derniers tests (`test_app.py`) utilisent l'outil de test intégré à Streamlit, qui exécute l'application sans navigateur.

Exécution locale :

```bash
cd python
pip install -r requirements-dev.txt
python -m pytest -v
```

Un résultat attendu ressemble à :

```text
11 passed
```

## ⚙️ Tests de la version C++

La version C++ possède 17 fonctions de test, écrites avec `assert` dans `cpp/tests/test_main.cpp`. Elles reprennent les tests Python et vérifient en plus :

* les invariants de chaque classe (dimensions de l'image, diviseurs de la matrice de quantification, structure des matrices CSR, fréquences de coupure) ;
* la limite de taille des images ;
* l'écriture puis la relecture d'un fichier `.csr` ;
* le bruit poivre et sel et les indicateurs de qualité ;
* la lecture des options de la ligne de commande.

Exécution locale :

```bash
cd cpp
make test
```

Résultat attendu :

```text
Tous les tests passent (17 fonctions de test).
```

Sous Linux et macOS, `make test SANITIZE=1` lance les tests avec **AddressSanitizer** et **UndefinedBehaviorSanitizer**, qui détectent les erreurs mémoire et les comportements indéfinis.

## 🔁 Comparaison des deux versions

Le script `cpp/scripts/compare_with_python.py` compresse la même image avec les deux versions et compare les coefficients obtenus :

```bash
cd cpp
make
python scripts/compare_with_python.py images/astronaut.png
```

Sur une image de 512 × 512 pixels, 786 407 coefficients sur 786 432 sont identiques ; les 25 autres diffèrent de 1 à cause d'un arrondi flottant côté Python.

## 🔄 Tests automatiques avec GitHub Actions

Les tests ne sont pas uniquement exécutés sur nos machines.

Des pipelines **GitHub Actions** lancent automatiquement les tests à chaque Pull Request et à chaque push sur `main` :

* **Python tests** : installation des dépendances puis `pytest` ;
* **C++ tests** : `make test` sous sanitizers puis `make demo`.

Cela permet notamment de vérifier qu'une modification n'introduit pas de régression.

Le principe est :

```text
Modification du code
        ↓
  Pull Request
        ↓
 GitHub Actions
    ↙       ↘
 Pytest    make test
    ↘       ↙
   Tests OK ?
    ↙      ↘
   Oui      Non
    ↓        ↓
  Validé    Erreur
```

Cette automatisation a ensuite été complétée par d'autres outils de qualité, de sécurité et de gestion des dépendances.

Ces éléments sont détaillés dans la page [CI/CD & Automatisation](CI-CD-&-Automatisation).
