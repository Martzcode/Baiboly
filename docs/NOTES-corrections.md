# Baiboly malagasy (baiboly-mg) — points à rectifier

Référence : version française Louis Segond 1910 (`ls1910`, projet Vivum).
Source du texte malagasy : `baiboly-mg/` (copié depuis `Vivum/public/bibles/mg1865`, téléchargé via getbible.net).
Comparaison automatique livre / chapitre / numéro de verset. 66 livres, 1189 chapitres côté français, 1190 côté malagasy.

## Résumé

- Aucun **livre** ni **chapitre** manquant (les 66 livres sont présents), sauf **Joël** : 4 chapitres en malagasy contre 3 en français.
- **14 versets vides** (numéro présent, texte vide) : section 1.
- **7 passages où un verset français n'a pas de verset correspondant** (versets fusionnés ou omis) : section 2.
- Nombreux **décalages de numérotation** (numérotation hébraïque ≠ Louis Segond) : sections 3 et 4. Le texte y est en général présent mais sous un autre numéro ; à traiter si l'app doit aligner les références sur le français.

## 1. Versets vides (texte absent)

Le champ `text` ne contient qu'un caractère invisible (espace de largeur nulle). Ce sont des versets que le texte critique omet ou met en note ; le français les contient.

| Livre | Chapitre | Verset |
|---|---|---|
| Matthieu (Matio) | 17 | 21 |
| Marc (Marka) | 7 | 16 |
| Marc (Marka) | 9 | 44 |
| Marc (Marka) | 9 | 46 |
| Marc (Marka) | 11 | 26 |
| Marc (Marka) | 15 | 28 |
| Luc (Lioka) | 17 | 36 |
| Luc (Lioka) | 23 | 17 |
| Jean (Jaona) | 5 | 4 |
| Actes (Asan'ny Apostoly) | 8 | 37 |
| Actes (Asan'ny Apostoly) | 15 | 34 |
| Actes (Asan'ny Apostoly) | 24 | 7 |
| Actes (Asan'ny Apostoly) | 28 | 29 |
| Romains (Romana) | 16 | 24 |

## 2. Versets français sans équivalent (probablement fusionnés dans le verset précédent, à vérifier)

| Livre | Chapitre | Versets français | Versets mg | Verset(s) à rectifier |
|---|---|---|---|---|
| Deutéronome | 5 | 33 | 30 | 31, 32, 33 (le contenu des vv. 6-30 est regroupé : mg 5:21 correspond à fr 5:24) |
| Josué | 17 | 18 | 17 | 18 (fusionné dans mg 17:17) |
| 1 Chroniques | 27 | 34 | 33 | 34 (fusionné dans mg 27:33) |
| Ésaïe | 64 | 12 | 11 | 12 (décalage hébreu 63:19 / 64:1, un verset en moins au total) |
| Actes | 19 | 41 | 40 | 41 (fusionné dans mg 19:40) |
| 2 Corinthiens | 13 | 14 | 13 | 14 (fusionné dans mg 13:13) |
| 3 Jean | 1 | 14 | 15 | verset en trop : mg a 15 versets (fr 14) ; mg 1:14-15 = fr 1:14 |

## 3. Joël : 4 chapitres au lieu de 3

- Français : 3 chapitres (2 : 32 versets, 3 : 21 versets).
- Malagasy : 4 chapitres (numérotation hébraïque : 2 : 27 versets, 3 : 5 versets, 4 : 21 versets).
- Correspondance : fr Joël 2:28-32 = mg Joël 3:1-5 ; fr Joël 3:1-21 = mg Joël 4:1-21.

## 4. Décalages de numérotation (hébreu vs Louis Segond)

Les nombres de versets diffèrent d'un chapitre à l'autre, mais le total du livre reste identique ou presque : le texte est présent mais décalé.

Cas particulier des **Psaumes** : le titre du psaume est le verset 1 en malagasy (donc la numérotation commence à 2 dans les chapitres concernés, ex. Ps 3-9, 12-13, 19-22, 30-31, 34, 36, 38-42, 44-49, 51-65, 67-70, 75-77, 80-81, 83-85, 88-89, 92, 102, 108, 140, 142) et n'est pas numéroté en français. Ps 13 : le titre est absent en malagasy (premier verset = 2).

| Livre | Chapitre | Versets fr | Versets mg | Écart |
|---|---|---|---|---|
| Genèse | 31 | 55 | 54 | -1 |
| Genèse | 32 | 32 | 33 | +1 |
| Exode | 7 | 25 | 29 | +4 |
| Exode | 8 | 32 | 28 | -4 |
| Exode | 21 | 36 | 37 | +1 |
| Exode | 22 | 31 | 30 | -1 |
| Lévitique | 5 | 19 | 26 | +7 |
| Lévitique | 6 | 30 | 23 | -7 |
| Nombres | 16 | 50 | 35 | -15 |
| Nombres | 17 | 13 | 28 | +15 |
| Nombres | 29 | 40 | 39 | -1 |
| Nombres | 30 | 16 | 17 | +1 |
| Deutéronome | 12 | 32 | 31 | -1 |
| Deutéronome | 13 | 18 | 19 | +1 |
| Deutéronome | 22 | 30 | 29 | -1 |
| Deutéronome | 23 | 25 | 26 | +1 |
| Deutéronome | 28 | 68 | 69 | +1 |
| Deutéronome | 29 | 29 | 28 | -1 |
| 1 Samuel | 21 | 15 | 16 | +1 |
| 1 Samuel | 23 | 29 | 28 | -1 |
| 1 Samuel | 24 | 22 | 23 | +1 |
| 2 Samuel | 18 | 33 | 32 | -1 |
| 2 Samuel | 19 | 43 | 44 | +1 |
| 1 Rois | 4 | 34 | 20 | -14 |
| 1 Rois | 5 | 18 | 32 | +14 |
| 1 Rois | 22 | 53 | 54 | +1 |
| 2 Rois | 11 | 21 | 20 | -1 |
| 2 Rois | 12 | 21 | 22 | +1 |
| 1 Chroniques | 5 | 26 | 41 | +15 |
| 1 Chroniques | 6 | 81 | 66 | -15 |
| 2 Chroniques | 1 | 17 | 18 | +1 |
| 2 Chroniques | 2 | 18 | 17 | -1 |
| 2 Chroniques | 13 | 22 | 23 | +1 |
| 2 Chroniques | 14 | 15 | 14 | -1 |
| Néhémie | 3 | 32 | 38 | +6 |
| Néhémie | 4 | 23 | 17 | -6 |
| Néhémie | 9 | 38 | 37 | -1 |
| Néhémie | 10 | 39 | 40 | +1 |
| Job | 40 | 24 | 32 | +8 |
| Job | 41 | 34 | 26 | -8 |
| Psaumes | 13 | 6 | 5 | -1 |
| Psaumes | 18 | 50 | 51 | +1 |
| Psaumes | 51 | 19 | 21 | +2 |
| Psaumes | 52 | 9 | 11 | +2 |
| Psaumes | 54 | 7 | 9 | +2 |
| Psaumes | 60 | 12 | 14 | +2 |
| Ecclésiaste | 4 | 16 | 17 | +1 |
| Ecclésiaste | 5 | 20 | 19 | -1 |
| Cantique des Cantiques | 6 | 13 | 12 | -1 |
| Cantique des Cantiques | 7 | 13 | 14 | +1 |
| Ésaïe | 8 | 22 | 23 | +1 |
| Ésaïe | 9 | 21 | 20 | -1 |
| Jérémie | 8 | 22 | 23 | +1 |
| Jérémie | 9 | 26 | 25 | -1 |
| Ézéchiel | 20 | 49 | 44 | -5 |
| Ézéchiel | 21 | 32 | 37 | +5 |
| Daniel | 3 | 30 | 33 | +3 |
| Daniel | 4 | 37 | 34 | -3 |
| Daniel | 5 | 31 | 30 | -1 |
| Daniel | 6 | 28 | 29 | +1 |
| Osée | 1 | 11 | 9 | -2 |
| Osée | 2 | 23 | 25 | +2 |
| Osée | 11 | 12 | 11 | -1 |
| Osée | 12 | 14 | 15 | +1 |
| Osée | 13 | 16 | 15 | -1 |
| Osée | 14 | 9 | 10 | +1 |
| Joël | 2 | 32 | 27 | -5 |
| Joël | 3 | 21 | 5 | -16 |
| Jonas | 1 | 17 | 16 | -1 |
| Jonas | 2 | 10 | 11 | +1 |
| Michée | 4 | 13 | 14 | +1 |
| Michée | 5 | 15 | 14 | -1 |
| Nahum | 1 | 15 | 14 | -1 |
| Nahum | 2 | 13 | 14 | +1 |
| Zacharie | 1 | 21 | 17 | -4 |
| Zacharie | 2 | 13 | 17 | +4 |

## À décider

- Corriger les 14 versets vides en ajoutant le texte malagasy (autre édition du Baiboly) ou les marquer explicitement comme « omis ».
- Pour les sections 2 à 4 : soit remapper les références mg → fr (table de correspondance), soit garder la numérotation hébraïque et la documenter.
