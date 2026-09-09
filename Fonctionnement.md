# Fonctionnement

Cette page présente de manière simplifiée les différentes étapes utilisées par notre implémentation de la compression JPEG.

## 1. Préparation de l'image

Avant de commencer la compression, l'image est préparée afin de pouvoir être traitée par blocs de **8 × 8 pixels**.

Si les dimensions de l'image ne sont pas des multiples de 8, l'image est adaptée afin que tous les blocs puissent être traités correctement.

## 2. Découpage en blocs

L'image est ensuite divisée en plusieurs blocs de taille 8 × 8.

```text
┌────────┬────────┬────────┐
│ 8 × 8  │ 8 × 8  │ 8 × 8  │
├────────┼────────┼────────┤
│ 8 × 8  │ 8 × 8  │ 8 × 8  │
├────────┼────────┼────────┤
│ 8 × 8  │ 8 × 8  │ 8 × 8  │
└────────┴────────┴────────┘
```

Chaque bloc est ensuite traité indépendamment.

## 3. Transformation DCT

La DCT transforme chaque bloc de pixels en une matrice de coefficients.

On passe ainsi d'une représentation spatiale :

```text
Valeurs des pixels
```

à une représentation basée sur les fréquences :

```text
Coefficients fréquentiels
```

Les coefficients situés dans les différentes zones de la matrice représentent différentes fréquences.

Les basses fréquences contiennent généralement une grande partie de l'information visuelle importante.

## 4. Quantification

Les coefficients obtenus après la DCT sont divisés par les valeurs correspondantes d'une matrice de quantification.

Une opération d'arrondi permet ensuite de réduire la précision des coefficients.

Cette étape permet de diminuer la quantité d'information nécessaire pour représenter l'image.

## 5. Réduction des hautes fréquences

Les hautes fréquences représentent principalement les détails fins et les variations rapides.

Une partie de ces coefficients peut être réduite ou supprimée lors de la compression.

Cela permet de diminuer la quantité de données, au prix d'une perte d'information.

Cette perte explique notamment pourquoi une image fortement compressée peut présenter des artefacts ou perdre certains détails.

## 6. Reconstruction

Pour effectuer la décompression, les opérations sont réalisées dans le sens inverse.

Les coefficients quantifiés sont reconstruits puis la transformation inverse est appliquée afin de revenir à une représentation spatiale de l'image.

On obtient alors une image reconstruite qui est généralement différente de l'image originale.

Cette différence est normale puisque la compression est **avec perte**.

## 7. Conversion des données

Le projet utilise également une représentation de type **CSR (Compressed Sparse Row)** pour certaines données.

Cette représentation permet de stocker efficacement des matrices contenant beaucoup de valeurs nulles ou inutilisées.

Elle est particulièrement intéressante après la suppression de certaines composantes fréquentielles.

## 🔄 Vue d'ensemble

Le fonctionnement général peut être résumé ainsi :

```text
              COMPRESSION

Image
  │
  ▼
Blocs 8 × 8
  │
  ▼
DCT
  │
  ▼
Quantification
  │
  ▼
Réduction des coefficients
  │
  ▼
Données compressées


              DÉCOMPRESSION

Données compressées
  │
  ▼
Reconstruction des coefficients
  │
  ▼
Transformation DCT inverse
  │
  ▼
Blocs reconstruits
  │
  ▼
Image reconstruite
```

## ⚠️ Limites

Notre projet est une **implémentation pédagogique simplifiée** du fonctionnement du JPEG.

Il ne cherche pas à reproduire l'ensemble du standard JPEG industriel et ne constitue donc pas un encodeur JPEG complet.

L'objectif principal était de comprendre les principes mathématiques et algorithmiques qui permettent d'obtenir une compression avec perte.
