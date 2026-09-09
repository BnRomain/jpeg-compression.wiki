<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation et utilisation</h1><h2>📋 Prérequis</h2><p>Pour utiliser le projet, il est nécessaire d'avoir :</p><ul><li><p>Python 3 ;</p></li><li><p>pip ;</p></li><li><p>Git.</p></li></ul><h2>📥 Installation</h2><p>Commencez par récupérer le dépôt :</p><pre><code class="language-bash">git clone https://github.com/BnRomain/jpeg-compression.git
</code></pre><p>Puis placez-vous dans le dossier :</p><pre><code class="language-bash">cd jpeg-compression
</code></pre><h2>📦 Installation des dépendances</h2><p>Les dépendances Python sont indiquées dans <code inline="">requirements.txt</code>.</p><p>Elles peuvent être installées avec :</p><pre><code class="language-bash">pip install -r requirements.txt
</code></pre><p>Pour travailler dans un environnement virtuel, il est également possible d'utiliser :</p><pre><code class="language-bash">python -m venv .venv
</code></pre><p>Puis d'activer l'environnement virtuel.</p><h3>Windows</h3><pre><code class="language-bash">.venv\Scripts\activate
</code></pre><h3>Linux / macOS</h3><pre><code class="language-bash">source .venv/bin/activate
</code></pre><h2>▶️ Lancement</h2><p>Le programme principal peut être lancé avec :</p><pre><code class="language-bash">python app.py
</code></pre><h2>🧪 Lancer les tests</h2><p>Les tests automatisés sont réalisés avec Pytest.</p><p>Pour lancer l'ensemble des tests :</p><pre><code class="language-bash">pytest
</code></pre><p>Ou avec davantage de détails :</p><pre><code class="language-bash">python -m pytest -v
</code></pre><p>Le projet contient actuellement <strong>9 tests automatisés</strong>.</p><h2>📁 Organisation du projet</h2><pre><code class="language-text">jpeg-compression/
│
├── app.py
├── jpeg_compression.py
├── requirements.txt
│
├── tests/
│   └── test_compression.py
│
├── .github/
│   └── workflows/
│       ├── tests.yml
│       └── dependabot-automerge.yml
│
├── .gitignore
├── README.md
├── Présentation.pdf
└── Rapport.pdf
</code></pre><p>Les fichiers principaux sont :</p>
Fichier | Rôle
-- | --
app.py | Point d'entrée de l'application
jpeg_compression.py | Implémentation des fonctions de compression et décompression
tests/test_compression.py | Tests automatisés
requirements.txt | Dépendances Python
.github/workflows/tests.yml | Pipeline d'intégration continue
.github/workflows/dependabot-automerge.yml | Automatisation des mises à jour Dependabot

<h2>ℹ️ Remarque</h2><p>Ce projet ayant été réalisé dans un contexte pédagogique, l'objectif est avant tout de comprendre les différentes étapes de la compression et de leur implémentation en Python.</p></body></html><!--EndFragment-->
</body>
</html>