## 🚀 Une première expérience personnelle

Après la réalisation du projet en groupe de trois, j'ai souhaité poursuivre son développement en utilisant le dépôt GitHub comme support pour découvrir différentes pratiques liées au **CI/CD, à l'automatisation et à la sécurité logicielle**.

Cette partie est une **première expérience personnelle dans la mise en place d'une chaîne CI/CD**.

Je ne connaissais pas encore réellement l'ensemble de ces outils ni la manière de les intégrer dans un projet concret. Je me suis donc appuyé sur ma formation, la documentation GitHub ainsi que sur l'IA comme outil d'apprentissage et d'accompagnement.

L'objectif était de comprendre progressivement le fonctionnement de ces outils, puis de les mettre en pratique directement sur le projet.

---

## 🔄 Intégration continue avec GitHub Actions

La première étape a été de mettre en place une pipeline d'intégration continue avec **GitHub Actions**.

À chaque `push` sur `main` ou lors d'une **Pull Request**, les tests du projet sont automatiquement exécutés.

La pipeline :

1. récupère le code du dépôt ;
2. installe Python ;
3. installe les dépendances ;
4. installe Pytest ;
5. lance les tests.

```text
Push / Pull Request
        ↓
 GitHub Actions
        ↓
 Installation
        ↓
     Pytest
        ↓
   9 tests
        ↓
   ✅ / ❌
```

Cela permet de vérifier automatiquement que les modifications apportées au projet n'ont pas cassé son fonctionnement.

---

## 🤖 Dependabot

J'ai ensuite découvert et configuré **Dependabot** afin d'automatiser la surveillance des dépendances du projet.

Deux catégories sont surveillées :

* les dépendances Python de `requirements.txt` ;
* les GitHub Actions utilisées dans les workflows.

Dependabot vérifie régulièrement les nouvelles versions disponibles et peut créer automatiquement des Pull Requests.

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
       Tests automatiques
              ↓
          Tests OK
              ↓
       Auto-merge activé
              ↓
       Merge automatique
```

L'auto-merge est limité aux mises à jour **patch et minor**.

Les mises à jour majeures restent manuelles afin de conserver un contrôle humain lorsqu'une évolution potentiellement importante est proposée.

---

## 🛡️ Protection de la branche `main`

Des règles de protection ont également été configurées pour la branche principale.

L'objectif est d'éviter qu'une modification puisse être intégrée sans passer par les vérifications prévues.

Parmi les règles mises en place :

* utilisation des Pull Requests ;
* vérification obligatoire des tests ;
* obligation pour la branche d'être à jour avant le merge ;
* protection contre certaines modifications directes de la branche.

Cela permet d'avoir une chaîne de validation plus fiable avant l'intégration d'une modification.

---

## 🔐 Code Scanning

J'ai également activé le **Code Scanning** afin d'ajouter une analyse automatique du code.

Cette fonctionnalité permet de rechercher certaines vulnérabilités et mauvaises pratiques directement dans le code source.

Elle complète les autres outils :

```text
Dependabot
    ↓
Sécurité des dépendances

Code Scanning
    ↓
Sécurité du code

GitHub Actions
    ↓
Automatisation des contrôles

Branch Protection
    ↓
Contrôle de l'intégration
```

L'objectif est ainsi de ne pas uniquement vérifier que le programme fonctionne, mais également d'améliorer progressivement sa qualité et sa sécurité.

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
* l'analyse automatisée du code ;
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
Tests automatiques
    ↓
Analyse du code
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
