# 🤫 Silences — le timing

Appli dans le navigateur pour apprendre à **placer les silences au bon moment** au piano : demi-soupir, soupir, pauses, silences pointés. Elle se joue avec un piano numérique branché en USB (MIDI), ou avec la barre d'espace.

https://shiikei.github.io/silences-timing/

Tout tient dans un seul fichier, `index.html`, qui fonctionne **sans internet** : la partition et le son de piano sont inclus.

## Lancer l'appli

1. Brancher le piano numérique en USB.
2. Ouvrir `index.html` dans **Chrome** ou **Edge** (Firefox et Safari ne gèrent pas le MIDI), ou la page GitHub Pages si elle est activée.
3. Cliquer sur **Connecter le MIDI**, puis sur **▶ Jouer** (ou appuyer sur Espace).

Sans piano, la barre d'espace remplace la touche. Seul le rythme est alors vérifié.

> Notation des octaves internationale : **Do4 = do du milieu** (MIDI 60), comme dans Synthesia.

## Deux modes

### 🎲 Rythmes aléatoires
- **Silences à cocher**, un seul ou plusieurs mélangés : pause, demi-pause, demi-pause pointée, soupir, soupir pointé, demi-soupir, demi-soupir pointé, quart de soupir.
- Quantité de silences (peu, moyen, beaucoup) et longueur (2, 4 ou 8 mesures).
- **Clé** : sol, fa, ou les 2 (grande portée, une note à la fois qui passe d'une portée à l'autre).
- **Notes**, sur les touches blanches :

| | Clé de sol | Clé de fa |
|---|---|---|
| Do fixe (par défaut) | Do4 | Do3 |
| Aléatoire facile | Do4 → Si4 | Do3 → Si3 |
| Aléatoire avancé | Do4 → Fa5 | Mi2 → Do4 |

### ✏️ Mon passage
Pour recopier un passage d'un morceau et retravailler ce timing précis.
- Choisir la **hauteur** sur un clavier de 2 octaves à l'écran (◀ ▶ pour changer d'octave), ou sur le piano MIDI.
- Cliquer les **figures** (notes et silences) dans l'ordre de la partition.
- **Corriger** : cliquer une note sur la partition pour la sélectionner. Une figure la remplace, une touche change sa hauteur, Suppr l'efface.
- Plusieurs **passages nommés**, enregistrés dans le navigateur.
- **À jouer** : un passage seul, ou plusieurs passages enchaînés sans pause. La review donne alors le détail par passage.
- Répétitions sans pause : 1, 2 ou 4 fois. **Masquer l'éditeur** une fois le passage écrit.

Limites : pas de liaisons de prolongation, pas de triolets, pas d'armure (les ♯ sont écrits note par note).

## 🎹 Notes tombantes
Bouton **Partition / Notes tombantes** à côté de « Écouter l'exemple » (dans les deux modes).
- Pendant le jeu, les notes descendent vers un clavier : joue quand une barre touche la ligne orange, relâche quand elle se termine.
- Violet = main droite (clé de sol), bleu = main gauche (clé de fa). Lignes horizontales = temps, plus marquées = mesures (numérotées).
- La touche jouée s'allume : vert juste, bleu en avance, orange en retard, rouge fausse note ou note en trop, avec l'écart en ms au-dessus.
- **Débutant** : chaque silence est une bande grisée avec son nom, et le nom des notes est écrit dans les barres. **Avancé** : juste le trou, comme dans Synthesia.
- À la fin, la review revient sur la partition coloriée.

## Métronome
- **Départ « À ma 1re note »** (par défaut) : l'appli attend ta première note. C'est elle qui fixe le temps 0, puis le métronome démarre au tempo choisi, calé sur toi. Les temps clignotent sans bruit pendant l'attente. Cette note ne compte pas dans le rythme. « Après le décompte » garde un décompte d'une mesure.
- Clics activés ou coupés pendant l'exercice.
- Temps par mesure de 1 à 6, accent de chaque temps (fort, moyen, faible ou muet).
- Subdivisions : Auto (selon les silences choisis), aucune, 2, 3 ou 4. Volume réglable.

## Review après chaque essai
- La partition est coloriée note par note : juste, en avance, en retard ou ratée. Sous chaque note, l'écart en ms (`−45` = trop tôt, `+45` = trop tard).
- **Silence « bien vidé »** : la note d'avant est relâchée à temps, et rien n'est joué pendant le silence. Sinon, le silence est « mangé ».
- La reprise après le silence et un **score par type de silence**.
- Le tempo réellement joué, l'écart moyen, l'irrégularité et des tendances (« tu accélères », « après un soupir, tu repars trop tôt »).
- Les **fausses notes** sont comptées à part. Leur rythme est quand même mesuré.
- Une frise « écrit / joué » montre les notes qui débordent sur un silence.

## Réglages utiles
- **Exigence** : souple (80 ms), normal (50 ms) ou strict (30 ms).
- **Calibrer** : si tout paraît en retard alors que tu joues juste (casque Bluetooth par exemple), tape sur les clics et le décalage se règle tout seul.
- Son : celui du piano, ou le son de l'appli (pour un clavier sans haut-parleurs).

Réglages, passages et préférences sont gardés **dans le navigateur** (localStorage) : ils ne suivent pas sur un autre appareil.

## Crédits
- Partition : [OpenSheetMusicDisplay](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay) (PhonicScore), licence BSD-3-Clause, incluse dans `index.html` avec son texte de licence.
- Son de piano : **Acoustic Grand Piano**, banque FluidR3 GM de Frank Wen, licence [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), via [midi-js-soundfonts](https://github.com/gleitz/midi-js-soundfonts).
