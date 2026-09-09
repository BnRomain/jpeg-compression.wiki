<html>
<body>
<h2>🎯 Pourquoi tester le projet ?</h2><p>La compression d'image repose sur plusieurs opérations mathématiques et matricielles.</p><p>Une erreur dans l'une de ces opérations peut avoir des conséquences sur l'ensemble du processus.</p><p>Nous avons donc mis en place des tests automatisés afin de vérifier différentes parties du programme.</p><p>Les tests permettent notamment de vérifier que les fonctions produisent des résultats cohérents et que les différentes étapes de compression et de décompression fonctionnent ensemble.</p><h2>🧪 Pytest</h2><p>Le projet utilise <strong>Pytest</strong> pour automatiser les tests.</p><p>Ils sont regroupés dans :</p><pre><code class="language-text">tests/test_compression.py
</code></pre><h2>✅ Tests réalisés</h2><p>Le projet contient actuellement 9 tests :</p>
Test | Vérification
-- | --
test_dct_matrix_shape | Vérifie les dimensions de la matrice DCT
test_dct_matrix_is_orthogonal | Vérifie l'orthogonalité de la matrice DCT
test_init_crops_image_to_multiple_of_8 | Vérifie l'adaptation des dimensions de l'image
test_d_matrix | Vérifie la construction de la matrice D
test_compression | Vérifie le fonctionnement de la compression
test_compression_removes_high_frequencies | Vérifie la réduction des hautes fréquences
test_decompression | Vérifie la décompression
test_compression_decompression_pipeline | Vérifie le fonctionnement de la chaîne complète
test_csr_conversion | Vérifie la conversion CSR

<h2>▶️ Exécution locale</h2><p>Les tests peuvent être exécutés avec :</p><pre><code class="language-bash">pytest
</code></pre><p>Pour obtenir davantage d'informations :</p><pre><code class="language-bash">python -m pytest -v
</code></pre><p>Un résultat attendu ressemble à :</p><pre><code class="language-text">9 passed
</code></pre><h2>🔄 Tests automatiques avec GitHub Actions</h2><p>Les tests ne sont pas uniquement exécutés sur nos machines.</p><p>Une pipeline <strong>GitHub Actions</strong> a été mise en place afin de lancer automatiquement les tests lors des modifications du dépôt.</p><p>Cela permet notamment de vérifier qu'une modification n'introduit pas de régression.</p><p>Le principe est :</p><pre><code class="language-text">Modification du code
        ↓
       Push
        ↓
 GitHub Actions
        ↓
 Installation
        ↓
    Pytest
        ↓
   Tests OK ?
    ↙      ↘
   Oui      Non
    ↓        ↓
  Validé    Erreur
</code></pre><p>Cette automatisation a ensuite été complétée par d'autres outils de qualité, de sécurité et de gestion des dépendances.</p><p>Ces éléments sont détaillés dans la page <strong>CI/CD &amp; Automatisation</strong>.</p></body></html><!--EndFragment-->
</body>
</html>