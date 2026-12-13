# Fiches de révision : Mathematics for Deep Learning (ESILV DIA A4, S1, Y. Zhang)

Projet de fiches de révision en LaTeX, construites à partir des documents du cours. Le texte est **en français** ;
les **termes techniques restent en anglais**, comme dans le cours et à l'examen (kernel, rank, eigenvalue, Jacobian,
Lagrangian, likelihood, entropy…), avec le terme français entre parenthèses à la première occurrence
(« le kernel (noyau) »).

## Arborescence

```
lectures/        # slides du cours : L1.pdf … L6.pdf ; L7 et L8 en HTML (non versionné) + extraction texte L7.md, L8.md
exercices/       # énoncés des TD en PDF (sources, lecture seule) ; notebooks/ = labs (non versionnés)
examens/         # annales 2024 et 2025, guide de révision de l'enseignant
fiches/
  preambule.tex  # préambule commun à toutes les fiches
  README.md      # index des fiches, conventions, points signalés
  cours/         # Cn_<theme>.tex : une fiche par lecture (C1 … C8)
  td/            # TDn_<theme>.tex : une fiche de rappels par TD ou lab
  corriges/      # TDn_corrige.tex, ExamAAAA_corrige.tex : corrigés rédigés
  methodes/      # fiches méthode transversales (ME : questions types de l'examen)
```

Ne jamais modifier `lectures/`, `exercices/` ni `examens/`. Les PDF compilés sont versionnés à côté des `.tex`.

## L'examen (à garder en tête pour chaque fiche)

1 h 30, calculatrice autorisée, noté sur 20. Il porte **surtout sur les TD**, avec un peu de cours ; il mélange
calculs à la main et QCM courts (`examens/RevisionGuide.pdf`). Les annales 2024 et 2025 reprennent les mêmes
exercices avec d'autres nombres : application linéaire (matrice, rank, kernel, image, SVD), Lagrangian et problème
dual, Jacobian d'une couche de réseau par la chain rule, Gaussienne et transformation affine, Naive Bayes et
entropie. Une fiche doit donc permettre de **refaire le calcul à la main**, étape par étape, et de répondre aux
questions de cours en deux phrases.

## Règles générales

- **Fidélité aux sources.** Tout énoncé vient des slides ou des TD. On cite la source en tête de fiche
  (« Sources : Lecture 2, slides 10–34 ; TD2 »).
- **Hors cours.** Tout résultat standard absent des documents du cours est signalé : environnement `horscours`,
  ou mention « hors cours » / « standard » dans le texte. Ne jamais faire passer un résultat extérieur pour du cours.
- **Sources douteuses.** Si une slide ou un énoncé paraît faux ou incohérent : on le reproduit ou on choisit une
  lecture raisonnable, on l'explique dans un encadré `alerte` (« Attention à l'énoncé ») ou une courte « Remarque sur
  l'énoncé », on laisse un commentaire `% À VÉRIFIER : <raison>` dans le source, et on l'ajoute à la section
  « Points signalés dans les sources » du README. Vérifier sur le PDF avant d'affirmer qu'il y a une erreur.
- **Numérotation.** Un seul compteur par fiche, préfixé par l'identifiant de la fiche : « C2.5 » = énoncé n°5 de la
  fiche C2. Les fiches de TD et les corrigés renvoient aux fiches de cours par ces numéros (« par le spectral
  theorem (C2.7) »). Vérifier chaque renvoi dans le PDF compilé : un renvoi faux est pire que pas de renvoi.
- **Notation du cours.** Vecteurs en gras minuscule, matrices en gras majuscule, vecteurs colonnes, Jacobian au
  format numérateur (`f : R^n → R^m` donne une matrice `m × n`). Garder les lettres des slides (rk, ker, Im, π_U,
  A = UΣVᵀ, 𝔏 pour le Lagrangian, α pour le belief d'un HMM…).

## Préambule (`fiches/preambule.tex`)

Chaque fiche commence par :

```latex
\documentclass[11pt,a4paper]{article}
\input{../preambule.tex}
\begin{document}
\fiche{C2}{Décompositions de matrices}{Matrix decompositions}
```

Environnements disponibles (tous sur le même compteur) : `definition`, `theoreme`, `proposition`, `lemme`,
`corollaire`, `exemple`, `remarque`, `horscours` ; `idee` (idée de preuve, petit texte) ; encadrés `piege`
(« Pièges classiques »), `liens` (« Liens entre notions »), `methode`, `alerte` (« Attention à l'énoncé ») ;
pour les TD : `exo[titre]` et les amorces `\outils`, `\meth`, `\indic`, `\rep`.

Utiliser les macros de notation du préambule (`\vx`, `\mA`, `\rk`, `\Ima`, `\spn`, `\norm{}`, `\pd{}{}`, `\KL{}{}`…)
plutôt que de réécrire `\bm{x}` etc. Ajouter une macro au préambule si elle sert dans plusieurs fiches, en local sinon.

## Fiches de cours (`cours/Cn_*.tex`)

- Une fiche par lecture.
- Ligne de sources en italique, puis sections `\section*{1. ...}` suivant l'ordre du cours.
- Définitions et théorèmes **avec toutes leurs hypothèses**, énoncés de façon autonome. Une `idee` de preuve courte
  quand elle aide à retenir ou sert en exercice.
- Un `exemple` numérique court par technique de calcul (celui des slides quand il existe).
- `remarque` pour les compléments du cours et le lien avec le deep learning ; `horscours` pour les résultats
  extérieurs utiles.
- Avant-dernière section : **« Questions de révision »**. Les questions de fin de lecture (Quick Check en L1–L2,
  Review Questions en L5–L8), chacune avec une réponse de deux ou trois lignes. Pour L3 et L4, qui n'en ont pas,
  rédiger des questions d'après la liste de `examens/RevisionGuide.pdf` et le dire (« questions rédigées pour la
  fiche, absentes du cours »).
- En fin de fiche : encadré `piege` (erreurs fréquentes, hypothèses oubliées) et encadré `liens` (liens avec les
  autres lectures, par numéro de fiche).
- Dense mais lisible : listes, formules en display pour les résultats importants, pas de longs paragraphes.

## Fiches de TD (`td/TDn_*.tex`)

À lire **avant** de chercher le TD : ce sont des rappels, **pas un corrigé**.

- En tête : « À lire avant de chercher le TD. Renvois : « C2.9 » = fiche C2, énoncé n°9. Fiches associées : … ».
- Un `exo[titre]` par exercice de l'énoncé, même numérotation, contenant :
  - `\outils` : les résultats du cours utilisés, avec leurs numéros ;
  - `\meth` : la méthode ou l'astuce, sans dérouler la solution ;
  - `\indic` : si besoin, un coup de pouce sur le point bloquant ;
  - `\rep` : **seulement pour les calculs**, le résultat final (valeur ou formule) pour s'autocorriger.
    Pas de `\rep` pour les questions « montrer que » ou « expliquer ».
- Pour un lab (code) : ce que chaque fonction calcule, et le même calcul **à la main sur un petit exemple**
  (c'est ce que l'examen peut demander, pas le code).
- En fin de fiche : tableau « Synthèse : type de question → méthode » (`tabularx`, `booktabs`).

## Corrigés (`corriges/*_corrige.tex`)

À lire **après** avoir cherché. Rédigés comme une copie d'examen soignée.

Macros locales en tête de fichier :

```latex
\newtcolorbox{resultat}{enhanced,breakable,sharp corners,boxrule=0.5pt,colback=white,colframe=black,left=4pt,right=4pt,top=2pt,bottom=2pt}
\newcommand{\question}[2]{\par\medskip\noindent\textbf{\ifx\relax#1\relax Question.\else Question~#1.\fi}~\textit{#2}\par\smallskip}
```

Fond :
- Même numérotation que l'énoncé ; rappeler brièvement la question avec `\question{n}{...}`.
- Chaque réponse suit ce que le guide de révision demande : **écrire la formule avant les nombres**, dérouler le
  calcul, conclure par une phrase, puis encadrer le résultat dans `resultat`. Ajouter une interprétation d'une
  phrase quand l'énoncé la demande.
- Citer le résultat de cours utilisé par son nom et son numéro de fiche.
- Pas de variantes de solution, pas de méta-commentaires.

Forme (aération) :
- **Une transformation par ligne** dans les calculs (`align*`), avec la justification à droite
  (`&&\text{(chain rule)}`) quand elle n'est pas évidente.
- Paragraphes courts ; aucune formule importante noyée dans une phrase, la mettre en display.
- Arrondis : garder 3 ou 4 chiffres significatifs, et dire quand une valeur est arrondie.

## Workflow

1. Lire les sources concernées (slides, énoncé PDF) **avant** d'écrire. Pour un TD, lire la fiche de cours
   correspondante pour avoir les bons numéros.
2. Rédiger la fiche.
3. Compiler et corriger toutes les erreurs ; regarder aussi les `Overfull \hbox` notables et les renvois `??`.
4. Pour un corrigé ou une `\rep` : refaire chaque calcul indépendamment avec un script Python (NumPy) dans un
   répertoire temporaire, jamais dans le dépôt, et signaler dans le README ce qui a été vérifié.
5. Mettre à jour `fiches/README.md` : tableau des fiches (fichier, contenu, source), tableau des corrigés (pages,
   points d'énoncé signalés), section « Points signalés dans les sources », ordre de révision conseillé.

## Compilation

```sh
cd fiches/cours    && latexmk -pdf *.tex
cd ../td           && latexmk -pdf *.tex
cd ../corriges     && latexmk -pdf *.tex
cd ../methodes     && latexmk -pdf *.tex
latexmk -c         # nettoie les auxiliaires, garde les PDF
```

Ne pas committer les fichiers auxiliaires (`.aux`, `.log`, `.fls`, `.fdb_latexmk`, `.out`, `.synctex.gz`).
