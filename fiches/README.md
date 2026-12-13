# Fiches de révision : Mathematics for Deep Learning (ESILV DIA A4, S1, Y. Zhang)

Fiches en LaTeX, rédigées en français, avec les termes techniques en anglais comme dans le cours et à l'examen
(le terme français est donné entre parenthèses à la première occurrence).

- `preambule.tex` : préambule commun (environnements `definition`, `theoreme`, `proposition`, `lemme`,
  `remarque`, `horscours`, encadrés `piege`, `liens`, `methode`, `alerte`, macros de notation).
- `cours/` : 8 fiches de cours, une par lecture, chacune avec une section « Questions de révision ».
- `td/` : fiches de rappels, une par TD ou lab, à lire **avant** de chercher les exercices.
- `corriges/` : corrigés rédigés des TD, du lab GMM et des annales 2024 et 2025, à lire **après** avoir cherché.
- `methodes/` : fiche méthode transversale ME (les questions types de l'examen).

## L'examen

1 h 30, calculatrice autorisée, 20 points. D'après le guide de l'enseignant (`../examens/RevisionGuide.pdf`), il
porte surtout sur les TD et mélange calculs à la main et QCM courts. Les annales 2024 et 2025 reprennent les mêmes
exercices avec d'autres nombres :

| Question type | 2024 | 2025 | Fiches |
|---|---|---|---|
| Application linéaire : transformation matrix, rank, kernel, image, SVD | ex. 1 (8 pts) | ex. 1 (5 pts) | C1, C2, ME |
| Projection orthogonale sur un plan | ex. 2 (3 pts) | — | C1, ME |
| Lagrangian, dual function, problème dual | ex. 3 (3 pts) | ex. 2 (4 pts) | C4, ME |
| Jacobian d'une couche par la chain rule | ex. 4 (3 pts) | ex. 3 (4 pts) | C3, ME |
| Gaussienne et transformation affine avec bruit | — | ex. 4 (4 pts) | C5, ME |
| Naive Bayes (et entropie des classes en 2025) | ex. 5 (3 pts) | ex. 5 (3 pts) | C5, C7, ME |

Les lectures 6, 7 et 8 sont au programme 2026, avec les TD 5 et 6.

## Compilation

```sh
cd fiches/cours    && latexmk -pdf *.tex
cd ../td           && latexmk -pdf *.tex
cd ../corriges     && latexmk -pdf *.tex
cd ../methodes     && latexmk -pdf *.tex
latexmk -c         # nettoie les fichiers auxiliaires (garde les PDF)
```

## Conventions

- **Numérotation** : un seul compteur par fiche, préfixé par la fiche. « C2.11 » désigne l'énoncé n°11 de la
  fiche C2 (le théorème de la SVD). Les fiches de TD et les corrigés renvoient aux fiches de cours par ces numéros.
  Les encadrés « Méthode » ne sont pas numérotés : ils sont cités par leur titre ou leur lettre (M2, Méthode A…).
- **Hors cours** : tout résultat standard absent des documents du cours est signalé « Hors cours » ou « standard ».
- **% À VÉRIFIER** : commentaire LaTeX laissé dans le source là où le cours ou l'énoncé paraît incohérent
  (détail dans les encadrés « Attention à l'énoncé »).
- **Fiches de TD** : outils du cours, méthode et indication, sans corrigé rédigé. La « Réponse » est donnée seulement
  pour les calculs (valeur numérique ou formule finale), pour vérifier son résultat.
- **Décimales** : virgule dans toutes les fiches, sauf C6, TD5 et son corrigé, qui gardent le point des slides pour
  ne pas le confondre avec les virgules des vecteurs.

## Liste des fiches

| Fiche | Fichier | Pages | Contenu | Source |
|---|---|---|---|---|
| C1 | `cours/C1_vecteurs_matrices_geometrie.tex` | 5 | Produit matriciel, linear mapping et transformation matrix, systèmes linéaires, rank, kernel, image, rank–nullity, normes, angle, projections, tensors | Lecture 1 |
| C2 | `cours/C2_decompositions_matrices.tex` | 5 | Determinant, trace, eigenvalues, eigendecomposition, spectral theorem, SVD à la main, compact et truncated SVD, lien avec PCA | Lecture 2 |
| C3 | `cours/C3_calcul_vectoriel_backprop.tex` | 5 | Gradient, Jacobian, chain rule, gradients de matrices, Hessian, Taylor, réseaux de neurones, activations, back-propagation | Lecture 3 |
| C4 | `cours/C4_optimisation_svm.tex` | 6 | Gradient descent, SGD, momentum, Adam, régularisation, convexité, Lagrangian et dualité, KKT, QP, SVM, hinge loss, kernel | Lecture 4 |
| C5 | `cours/C5_modeles_probabilistes.tex` | 6 | Sum et product rule, Bayes' rule, maximum likelihood, Naive Bayes, Gaussienne, GMM et algorithme EM | Lecture 5 |
| C6 | `cours/C6_processus_stochastiques.tex` | 6 | Processus stochastiques, Markov property, Markov chains, stationary distribution, PageRank, bigram, HMM, filtering, Viterbi | Lecture 6 |
| C7 | `cours/C7_theorie_information.tex` | 5 | Self-information, entropy, conditional entropy, mutual information, information gain, cross-entropy, perplexity, KL divergence | Lecture 7 |
| C8 | `cours/C8_encodeur_decodeur_vae.tex` | 6 | Encoder–decoder, latent variable, PCA, autoencoders, VAE, reparameterization trick, loss du VAE, ELBO, t-SNE | Lecture 8 |
| TD1 | `td/TD1_vecteurs_matrices.tex` | 3 | Géométrie des vecteurs, sous-espaces, transformations, composition, projection | C1 |
| TD2 | `td/TD2_decompositions.tex` | 4 | Warm-up, SVD d'une matrice 2×3, rang 1, lab d'approximation d'image | C2 |
| TD3 | `td/TD3_calcul_matriciel.tex` | 3 | Jacobians de xᵀy et xxᵀ, chain rule, petit réseau à la main | C3 |
| TD4 | `td/TD4_optimisation_svm.tex` | 5 | Dual d'un problème quadratique, LP et QP, 7 calculs à la main du lab SVM | C4 |
| GMM | `td/LabGMM_melanges_gaussiens_em.tex` | 4 | Ce que le lab calcule, une E-step et une M-step à la main, un Naive Bayes | C5 |
| TD5 | `td/TD5_markov_pagerank_hmm.tex` | 4 | Transition matrix, propagation, PageRank, une étape de filtering | C6 |
| TD6 | `td/TD6_theorie_information.tex` | 3 | Entropy, conditional entropy, mutual information, arbre ID3, cross-entropy, KL | C7 |
| QCM8 | `td/QCM8_encodeur_decodeur.tex` | 4 | 20 questions d'entraînement sur la lecture 8 (QCM, questions courtes, calculs), **rédigées pour la fiche** | C8 |

Les lectures 3 et 4 n'ont pas de review questions : celles de C3 et C4 ont été rédigées pour la fiche, d'après le
guide de révision. Les lectures 7 et 8 n'ont pas de corrigé de leurs Review Questions : les réponses de C7 et C8 sont
rédigées d'après les slides.

## Fiche méthode

| Fiche | Fichier | Pages | Contenu |
|---|---|---|---|
| ME | `methodes/ME_examen.tex` | 5 | Onze méthodes pas à pas pour les questions types de l'examen, chacune avec un exemple chiffré différent des annales : application linéaire, SVD 2×2, projection, Jacobian par chain rule, primal → dual, Naive Bayes, Gaussienne affine, entropie / cross-entropy / KL, Markov chain, filtering d'un HMM, EM. Tableau « type de question → méthode » en fin de fiche. |

## Corrigés

Chaque réponse écrit la formule avant les nombres, déroule le calcul une étape par ligne, conclut par une phrase et
encadre le résultat. Les outils absents du cours sont signalés « hors cours ».

| Corrigé | Pages | Points d'énoncé signalés |
|---|---|---|
| `corriges/TD1_corrige.tex` | 7 | ex. 3 d : « which one preserves area » au singulier, alors que B et C conservent les aires ; ex. 6 : aucun tenseur malgré le titre |
| `corriges/TD2_corrige.tex` | 5 | aucun |
| `corriges/TD3_corrige.tex` | 5 | aucun ; le notebook écrit le gradient en colonne, les slides en ligne |
| `corriges/TD4_corrige.tex` | 7 | ex. 2 : le LP annoncé « slide 40 » n'est pas dans les slides ; slide 40 : la figure ne correspond pas à la formule |
| `corriges/LabGMM_corrige.tex` | 6 | lab sans énoncé PDF : l'exercice à la main est rédigé pour la fiche |
| `corriges/TD5_corrige.tex` | 6 | q. 8 : la matrice du TD n'est pas primitive, le théorème de convergence s'applique à la chaîne restreinte à {A, B, C} |
| `corriges/TD6_corrige.tex` | 8 | partie 1 (a) : deux classes à égalité pour « the most surprising » |
| `corriges/Exam2024_corrige.tex` | 5 | ex. 3 : la dual function est notée g, comme la contrainte |
| `corriges/Exam2025_corrige.tex` | 5 | ex. 4 : indépendance de X et du bruit supposée ; ex. 2 : le signe de b décide du cas |

### Ce qui a été vérifié

Chaque résultat numérique (réponses des fiches de TD, résultats encadrés des corrigés, exemples des fiches de cours et
de la fiche ME) a été recalculé par un script Python/NumPy indépendant, hors du dépôt : formules de Jacobian comparées
à des différences finies, SVD comparées à `numpy.linalg.svd`, problèmes contraints vérifiés par recherche sur grille,
PageRank par résolution directe et par power iteration, EM avec contrôle que la log-likelihood ne décroît pas. Le code
CVXOPT du corrigé du TD4 n'a pas été exécuté (CVXOPT non installé) : seules ses matrices sont vérifiées. Les slides
n'ont pas toutes été relues à l'image : les formules viennent en partie de l'extraction texte des PDF.

## Ordre de révision conseillé

Par rendement à l'examen plutôt que par ordre des lectures :

1. **C1 → C2 → TD1 → TD2** : application linéaire, projection, SVD (11 points en 2024, 5 en 2025).
2. **C3 → TD3** : Jacobian d'une couche par la chain rule.
3. **C4 → TD4** : Lagrangian et dual ; les questions de révision de C4 pour les QCM.
4. **C5 → lab GMM** : Naive Bayes, Gaussienne affine, une étape d'EM.
5. **C7 → TD6**, puis **C6 → TD5** : les deux lectures nouvelles qui ont un TD.
6. **C8 → QCM8** : concepts de la lecture 8.
7. **Annale 2024** au fil des étapes 1 à 4, **annale 2025** en 1 h 30 à la fin, puis leurs corrigés.

Avant l'examen : relire **ME**, les encadrés **« Pièges classiques »** et les sections **« Questions de révision »**.

## Points signalés dans les sources

- Lecture 1, slide 40 : la formule B(BᵀB)⁻¹Bᵀx est donnée sans l'hypothèse « colonnes de B linéairement
  indépendantes » ; ajoutée dans C1.28. Slide 25 : « the number of linearly independent columns » se lit « nombre
  maximal ».
- TD1, ex. 3 d : « Which one preserves area? » est au singulier, alors que le shear B et la reflection C conservent
  toutes deux les aires. Ex. 6 : le titre annonce des tenseurs, l'exercice n'en contient pas.
- Lecture 2, slide 28 : les vecteurs affichés v₁ ≈ (−0,96 ; 0,29) et v₂ ≈ (−0,29 ; −0,96) sont les lignes de V, pas
  ses colonnes ; ce ne sont pas des eigenvectors de AᵀA. Les vecteurs cohérents avec la slide 29 sont
  v₁ ≈ (−0,96 ; −0,29) et v₂ ≈ (0,29 ; −0,96) (C2.15).
- Notebook TP-SVD : la formule de l'« information retained » ne divise pas par la somme des singular values ; la
  fiche TD2 retient cumsum(S) / S.sum().
- Lecture 3, slide 20 : « df/dA (also denoted as ∇ₓf) » se lit ∇_A f (C3.10). Le notebook du TD3 écrit le gradient en
  colonne et range les échantillons en lignes, à l'inverse des slides.
- TD4, ex. 2 : il renvoie aux « problèmes LP et QP de la slide 40 », mais la slide 40 ne contient que le QP et aucun LP
  ne figure dans la lecture 4. La fiche et le corrigé prennent le LP de l'exemple 7.5 du livre *Mathematics for
  Machine Learning*, dont viennent l'exercice 1 (« Ex. 7.8 ») et le QP de la slide 40 ; **rien dans le cours ne
  confirme que c'est le LP voulu**.
- Lecture 4, slide 40 : la figure ne correspond pas à la formule. Avec +[5 3]ᵀx, l'optimum est (−1, −½) ; la figure
  montre le problème avec −[5 3]ᵀx, d'optimum (1, ½). La fiche suit la formule.
- Lab SVM : le notebook nommé « corrected » est la version à compléter (fonctions en TODO, aucune sortie). Il utilise
  la hinge loss moyenne (C/N)·Σ, les slides 45–47 la somme C·Σ : l'échelle de C diffère.
- Lecture 5 : la loi de Y = AX + b + ε, demandée à l'annale 2025 (ex. 4), n'apparaît dans aucune slide ; elle est en
  « hors cours » dans C5.17.
- Lab GMM : `predict_proba` est décrit sans dénominateur (c'est la jointe, pas la posterior) ; la covariance initiale
  est multipliée par π_k, facteur absent du cours ; les renvois « Slide 11 Lecture 6 » et « P11 in Lecture 8 » sont
  périmés (slide 38 de la lecture 5) ; « Comparison with KNN » désigne K-means.
- TD5, question 8 : la matrice P n'est pas primitive (la colonne de D est nulle), donc le théorème de convergence des
  slides 18 et 41 ne s'applique pas tel quel ; le corrigé l'applique à la chaîne restreinte à {A, B, C}.
- Lecture 6, slide 31 : les constantes de normalisation du filtering ne sont « exactly these likelihoods » qu'à
  t = 1 ; à l'étape t la constante vaut P(o_t | o_{1:t−1}), et c'est leur produit qui donne P(o_{1:t}) (C6.18).
  Slides 29 et 47 : les produits affichés sont calculés avec les valeurs non arrondies.
- Lecture 7, slide 30 : « 0.971 + 0.971 − 1.685 = 0.256 » donne 0,257 avec ces arrondis (valeur exacte 0,2564).
- TD6, partie 1 (a) : « Which class is the most surprising? » est au singulier ; Promo et Personal sont à égalité.
- Lecture 8, slide 14 : l'encoder PCA est écrit sans la moyenne, la slide 16 centre ; la fiche garde la forme centrée.
  La covariance des slides est en 1/N, d'où λᵢ = σᵢ²/N.
- Annale 2024, ex. 3 : le minimum sans contrainte est admissible, donc λ* = 0 ; la dérivée nulle de la dual function
  donnerait λ = −1.
