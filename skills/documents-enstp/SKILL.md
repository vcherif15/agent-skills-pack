---
name: documents-enstp
description: Rédiger une explication de chapitre, une fiche ou un document de cours au format du support du professeur (ENSTP, béton armé et autres) : même en-tête, logo et fond, sans "AI stuff", formules en vraie notation mathématique composée.
---

# Documents de cours (format support du professeur)

Pour l'ENSTP (Algérie). Utilise quand l'utilisateur demande une explication de chapitre, une fiche de révision ou un document de cours.

## Ce qu'il faut faire

1. **Lire les sources du cours** (Google Drive école, Classroom) : le chapitre PDF original et le formulaire. Le document doit suivre le même vocabulaire et les mêmes notations que le prof.
2. **Reprendre l'habillage exact** : extraire le logo et l'en-tête depuis le PDF du prof (rendre une page en image, recadrer la zone logo), réutiliser la même police si possible, même marge, même fond.
3. **Formules en vraie notation composée** : jamais de texte genre code HTML ou LaTeX brut. Rendre les formules en image mathématique propre (matplotlib mathtext, LaTeX/KaTeX, ou le moteur de l'outil) et les insérer dans le document : fractions, indices, sigma, lambda, gamma, exposants.
4. **Structure** : partie par chapitre, tableau comparatif, démarche par étapes numérotées, points de vigilance, puis une dernière page questions types si utile.
5. **Vérifier** : rendre le PDF en images et lire chaque page avant envoi (débordements, symboles manquants, coupures de tableaux).

## Interdits

- Pas de style « IA générique » : pas de dégradés, pas de bandelettes décoratives, pas d'emojis, pas de titres ronflants.
- Pas de formule en texte brut.
- Pas d'invention : chaque valeur, limite et coefficient vient du support du prof ou du règlement (BAEL/EC02, RPA).

## Livrable

Un PDF prêt à imprimer, nommé clairement, plus le script de génération pour le régénérer.
