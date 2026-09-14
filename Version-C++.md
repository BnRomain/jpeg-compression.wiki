## 📌 Contexte

La version C++ a été réalisée en septembre 2026 pour le projet de programmation C++ de MAM4, en binôme avec Karim Zrig.

L'objectif : réécrire en **C++20** tout ce que fait la version Python (module de compression et application Streamlit), sans bibliothèque de calcul, en appliquant les notions du cours.

Le résultat est un programme en ligne de commande, `jpeg_csr`, dans le dossier `cpp/` du dépôt.

## ▶️ Utilisation

```bash
cd cpp
make                                                   # construit ./jpeg_csr
./jpeg_csr compress images/astronaut.png --alpha 5     # compression + métriques
./jpeg_csr decompress resultats/astronaut.csr relue.png
```

| Option | Rôle | Défaut |
|---|---|---|
| `--table standard\|uniform\|low\|high` | matrice de quantification | `standard` |
| `--alpha A` | facteur de qualité | `1` |
| `--threshold S` | seuil | `2` |
| `--mask square\|triangle` | troncature carrée ou triangulaire | `square` |
| `--cutoff F` | fréquence de coupure | `6` |
| `--noise P` | bruit poivre et sel ajouté avant compression | `0` |
| `--out DOSSIER` | dossier des résultats | `resultats` |

Les valeurs par défaut sont celles de l'application Python. Le programme écrit un fichier `.csr` (les trois matrices creuses, équivalent du `.npz`) et l'image reconstruite, puis affiche les mêmes indicateurs que Streamlit : taux de conservation, erreur, taille dense, taille CSR, gain et temps de calcul.

## 🧱 Architecture

Chaque module a un en-tête commenté dans `cpp/include/` et son implémentation dans `cpp/src/`.

```text
fichier image ──load_image──▶ Image ──▶ compress ──▶ CompressedImage ──▶ decompress ──▶ Image ──save_png──▶ PNG
                                           ▲    ▲           │
                          QuantizationTable    FrequencyMask   save_compressed / load_compressed
                                                            ▼
                                                      fichier .csr
```

| Module | Rôle |
|---|---|
| `Image` | image RGB, rognage aux multiples de 8 |
| `Matrix8`, `Dct` | bloc 8 × 8, matrice `P` calculée une seule fois |
| `QuantizationTable` | matrice de quantification et facteur α |
| `FrequencyMask` | interface des troncatures `SquareMask` et `TriangleMask` |
| `SparseMatrix` | format CSR écrit à la main |
| `CompressedImage` | trois matrices CSR et la matrice Q, lecture et écriture du fichier `.csr` |
| `image_io` | lecture et écriture des images avec stb |
| `codec` | fonctions `compress` et `decompress` |
| `metrics`, `noise` | erreur L2, PSNR, bruit poivre et sel |

## 🎓 Notions du cours mises en œuvre

| Notion | Où elle apparaît |
|---|---|
| `const T&` et `T&` | `compress(const Image&, ...)` lit, `add_salt_and_pepper(Image&, ...)` modifie |
| Invariant et `private` | chaque classe vérifie son invariant dans son constructeur et lance une exception sinon |
| RAII | `StbPixels` libère le tableau alloué par stb, `std::ofstream` ferme le fichier |
| Copie interdite | `StbPixels(const StbPixels&) = delete` |
| Règle de zéro | `std::vector` et `std::array` partout : aucun destructeur à écrire |
| Déplacement | constructeur de `SparseMatrix` : paramètres par valeur puis `std::move` |
| Surcharge | `Matrix8::operator()`, `operator*`, fonctions `read` et `write` |
| Interface abstraite | `FrequencyMask` avec `virtual`, `override` et destructeur virtuel |
| Compilation séparée | `include/`, `src/`, `Makefile` |

Exemple d'invariant utile : la matrice de quantification exige des diviseurs ≥ 1. Comme les coefficients de la DCT restent inférieurs à 1024 en valeur absolue, cela garantit que chaque coefficient quantifié tient dans un entier 16 bits, le type stocké dans la matrice CSR.

## 📊 Résultats

Image `astronaut.png` (512 × 512), réglages de la version Python :

| Réglage | Coefficients conservés | Erreur L2 | Taille CSR | Gain dense / CSR |
|---|---|---|---|---|
| α = 1 | 5,79 % | 5,43 % | 273 Ko | 22,5 |
| α = 5 | 2,15 % | 11,29 % | 105 Ko | 58,5 |
| α = 20 | 0,64 % | 32,95 % | 35 Ko | 174 |

Avec 5 % de bruit poivre et sel, l'erreur par rapport à l'image sans bruit passe de 24,0 % (image bruitée) à 11,3 % après compression avec une troncature triangulaire : la compression agit comme un filtre passe-bas.

## ⚡ Comparaison avec la version Python

Le script `cpp/scripts/compare_with_python.py` compresse la même image avec les deux versions :

* 786 407 coefficients sur 786 432 sont identiques ;
* les 25 autres diffèrent de 1, à cause d'un arrondi flottant côté Python (l'image passe par /255 puis ×255, et `D/Q` vaut par exemple 23,999999999999996 au lieu de 24) ;
* compression et décompression prennent **50 ms en C++ contre 543 ms en Python**, soit environ 11 fois plus vite.

## 🔐 Sécurité

* Seuls les décodeurs PNG, JPEG et BMP de stb sont compilés.
* Les images sont limitées à 16384 pixels par côté, ce qui empêche tout débordement dans les calculs de taille de stb.
* Les copies de stb ont été corrigées suite aux alertes CodeQL (voir [CI/CD & Automatisation](CI-CD-&-Automatisation)).
* Un fichier `.csr` est entièrement revérifié avant d'être décompressé.

## 📄 Documents

* [Rapport de synthèse (2 pages)](https://github.com/BnRomain/jpeg-compression/blob/main/cpp/docs/rapport.pdf)
* [Présentation](https://github.com/BnRomain/jpeg-compression/blob/main/cpp/docs/presentation.pdf)
* [README de la version C++](https://github.com/BnRomain/jpeg-compression/blob/main/cpp/README.md)
