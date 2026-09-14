## 🚀 Une première expérience personnelle

Après la réalisation du projet en groupe de trois, j'ai souhaité poursuivre son développement en utilisant le dépôt GitHub comme support pour découvrir différentes pratiques liées au **CI/CD, à l'automatisation et à la sécurité logicielle**.

Cette partie est une **première expérience personnelle dans la mise en place d'une chaîne CI/CD**.

Je ne connaissais pas encore réellement l'ensemble de ces outils ni la manière de les intégrer dans un projet concret. Je me suis donc appuyé sur ma formation, la documentation GitHub ainsi que sur l'IA comme outil d'apprentissage et d'accompagnement.

L'objectif était de comprendre progressivement le fonctionnement de ces outils, puis de les mettre en pratique directement sur le projet.

L'arrivée de la version C++ (septembre 2026) a été l'occasion d'étendre cette chaîne à un second langage.

---

## 🔄 Intégration continue avec GitHub Actions

La première étape a été de mettre en place une pipeline d'intégration continue avec **GitHub Actions**.

À chaque `push` sur `main` ou lors d'une **Pull Request**, plusieurs workflows sont lancés :

| Workflow | Fichier | Rôle |
| --- | --- | --- |
| Python tests | `tests.yml` | installe Python et les dépendances, puis lance `pytest` (11 tests) |
| C++ tests | `cpp-tests.yml` | compile et lance les tests C++ sous sanitizers, puis `make demo` |
| Dependency review | `dependency-review.yml` | bloque une Pull Request qui ajoute une dépendance vulnérable |
| CodeQL | configuration par défaut de GitHub | analyse de sécurité du code Python, C++ et des workflows |

```text
      Push / Pull Request
               ↓
         GitHub Actions
     ↙        ↓        ↘
  Pytest   make test   Dependency review
     ↘        ↓        ↙
            CodeQL
               ↓
            ✅ / ❌
```

Cela permet de vérifier automatiquement que les modifications apportées au projet n'ont pas cassé son fonctionnement.

---

## 🤖 Dependabot

J'ai ensuite découvert et configuré **Dependabot** afin d'automatiser la surveillance des dépendances du projet.

Deux catégories sont surveillées :

* les dépendances Python de `python/requirements.txt` et `python/requirements-dev.txt` ;
* les GitHub Actions utilisées dans les workflows.

Les versions des dépendances Python sont **figées** (par exemple `numpy==2.5.3`). C'est ce qui permet à Dependabot de savoir quelle version est utilisée, de proposer les mises à jour et de signaler les versions vulnérables.

La version C++ n'utilise qu'une bibliothèque, **stb**, copiée dans `cpp/third_party/`. Dependabot ne sait pas suivre ce type de fichier : les mises à jour de stb se vérifient à la main, en suivant la procédure décrite dans `cpp/third_party/README.md`.

Dependabot vérifie chaque semaine les nouvelles versions disponibles et peut créer automatiquement des Pull Requests.

### Regroupement des mises à jour

J'ai configuré Dependabot afin de regrouper les mises à jour **patch** et **minor**.

Cela permet d'éviter d'avoir de nombreuses Pull Requests séparées lorsque plusieurs petites mises à jour sont disponibles.

Les mises à jour **major** restent volontairement séparées et nécessitent une vérification manuelle, car elles peuvent introduire des changements incompatibles.

---

## ⚡ Auto-merge

Pour aller plus loin dans l'automatisation, j'ai mis en place un workflow GitHub Actions permettant d'activer automatiquement l'auto-merge pour certaines Pull Requests Dependabot.

Le fonctionnement est :

```text
Dependabot détecte une mise à jour
              ↓
        Pull Request
              ↓
   Workflow dependabot-automerge
        ↙              ↘
 Patch / Minor          Major
       ↓                  ↓
 Auto-merge activé   Commentaire :
       ↓             vérification manuelle
 Tests obligatoires
       ↓
 Merge automatique
```

L'auto-merge ne fusionne pas immédiatement : GitHub attend que les **vérifications obligatoires** de la branche `main` soient passées (voir ci-dessous). Sans ces règles, la Pull Request pourrait être fusionnée avant la fin des tests.

Les mises à jour majeures restent manuelles afin de conserver un contrôle humain lorsqu'une évolution potentiellement importante est proposée : le workflow ajoute un commentaire pour le rappeler.

---

## 🛡️ Protection de la branche `main`

Des règles de protection (**ruleset**) sont configurées pour la branche principale.

L'objectif est d'éviter qu'une modification puisse être intégrée sans passer par les vérifications prévues.

Parmi les règles mises en place :

* utilisation des Pull Requests ;
* vérification obligatoire des tests : `python`, `cpp` et `dependency-review` ;
* obligation pour la branche d'être à jour avant le merge ;
* interdiction de supprimer la branche ou de réécrire son historique.

Cela permet d'avoir une chaîne de validation plus fiable avant l'intégration d'une modification.

---

## 🔐 Code Scanning

J'ai également activé le **Code Scanning** avec **CodeQL** afin d'ajouter une analyse automatique du code.

Cette fonctionnalité permet de rechercher certaines vulnérabilités et mauvaises pratiques directement dans le code source. Elle analyse aujourd'hui trois langages : Python, C/C++ et les workflows GitHub Actions.

### Premières alertes sur le code C++

À l'ajout de la version C++, CodeQL a signalé **13 alertes de sévérité haute** du type *Multiplication result converted to larger type*, toutes dans la bibliothèque stb copiée dans le dépôt.

Le problème : certaines tailles de tampons étaient calculées par un produit d'`int` (par exemple largeur × hauteur × 4) avant d'être converties en `size_t`. Pour une image suffisamment grande, le produit peut dépasser la capacité d'un `int` : la taille allouée devient fausse, ce qui peut mener à un dépassement de mémoire.

Les corrections :

* deux premières alertes corrigées par des Pull Requests proposées par Copilot (#5 et #6) ;
* les onze suivantes corrigées en calculant les tailles en `size_t` avant la multiplication ;
* en plus, défense en profondeur : seuls les décodeurs PNG, JPEG et BMP sont compilés, et les images sont limitées à 16384 pixels par côté, ce qui rend le débordement impossible même dans les calculs non signalés ;
* un test vérifie cette limite, et toutes les modifications de stb sont listées dans `cpp/third_party/README.md`.

Elle complète les autres outils :

```text
Dependabot + Dependency review
    ↓
Sécurité des dépendances

Code Scanning (CodeQL)
    ↓
Sécurité du code

GitHub Actions
    ↓
Automatisation des contrôles

Branch Protection
    ↓
Contrôle de l'intégration
```

L'objectif est ainsi de ne pas uniquement vérifier que le programme fonctionne, mais également d'améliorer progressivement sa qualité et sa sécurité. La politique de signalement des vulnérabilités est décrite dans `SECURITY.md`.

---

## 🧩 Une démarche d'apprentissage

Cette partie du projet est particulièrement importante pour moi car elle représente une **première découverte concrète des pratiques CI/CD et DevOps**.

Je suis parti d'un projet étudiant relativement simple et j'ai progressivement cherché à comprendre comment automatiser certaines tâches qui étaient auparavant réalisées manuellement.

La démarche a été réalisée en m'appuyant sur :

* ma formation ;
* la documentation officielle de GitHub ;
* l'expérimentation directement sur le dépôt ;
* l'IA comme outil d'apprentissage et d'aide à la compréhension.

L'IA m'a notamment permis de découvrir différentes possibilités, de comprendre les fichiers de configuration et de m'accompagner lors de la mise en place des workflows. J'ai ensuite testé et vérifié les différentes configurations directement sur le projet.

Cette expérience m'a permis de découvrir concrètement plusieurs notions que je n'avais encore jamais mises en œuvre :

* l'intégration continue ;
* les workflows GitHub Actions ;
* la gestion automatisée des dépendances ;
* les Pull Requests automatisées ;
* l'auto-merge ;
* la protection d'une branche ;
* l'analyse automatisée du code et la correction d'alertes de sécurité ;
* les premières notions de CI/CD et de DevOps.

---

## 🎓 Lien avec ma formation

Cette démarche a été réalisée dans le cadre de ma formation d'ingénieur et notamment de ma préparation à la **certification GitHub Foundations**.

L'objectif n'était pas simplement d'activer différentes fonctionnalités GitHub, mais surtout de comprendre leur rôle et leur intérêt dans un projet réel.

Le projet initial, réalisé en groupe lors de notre première année de cycle ingénieur, est ainsi devenu pour moi un **terrain d'expérimentation** permettant de découvrir progressivement les pratiques modernes de développement logiciel.

Cette expérience constitue une première étape dans mon apprentissage du CI/CD et de l'automatisation, domaines que je souhaite continuer à approfondir.

---

## 📌 Résultat

Le projet dispose désormais d'une chaîne automatisée permettant de :

```text
Développer
    ↓
Créer une Pull Request
    ↓
Tests automatiques (Python et C++)
    ↓
Analyse du code (CodeQL) et des dépendances
    ↓
Vérifications GitHub
    ↓
Validation
    ↓
Merge
```

Et pour les dépendances :

```text
Dependabot
    ↓
Détection d'une mise à jour
    ↓
Pull Request
    ↓
Tests
    ↓
Patch / Minor → Auto-merge
Major → Validation manuelle
```

Cette évolution permet de transformer progressivement un simple projet étudiant en un dépôt utilisant certaines pratiques modernes de développement, tout en constituant pour moi une première expérience concrète de leur mise en œuvre.
