# 🍺 Le Bièromètre

Calculateur convivial qui estime **combien de verres de bière il vous reste avant de quitter la zone agréable**, à partir de votre gabarit, de votre rythme et de votre propre expérience de l'ivresse.

Page web autonome, sans dépendance, sans serveur, sans collecte de données : un seul fichier `index.html` à ouvrir dans n'importe quel navigateur.

> ⚠️ **Ceci n'est pas un alcootest.** L'estimation porte une incertitude de l'ordre de ±30 %. Si vous conduisez, la réponse est zéro verre.

---

## Fonctionnalités

- **Alcoolémie en temps réel** — à partir des verres déjà bus et du rythme
- **Verres restants** avant d'atteindre la cible, au dixième près
- **Courbe d'alcoolémie** avec le moment présent, les zones et les seuils légaux français
- **Étalonnage personnel** — la cible se cale sur votre propre seuil d'ivresse, pas sur une échelle abstraite
- **Module vessie** — délai avant le premier passage aux toilettes, fréquence ensuite, volume total
- **Rythme d'équilibre** — l'intervalle au-delà duquel l'alcoolémie cesse de monter
- Thème clair et sombre automatique

## Le modèle

### Alcoolémie

Formule de **Widmark**, avec le facteur de diffusion de **Seidl** (2000), qui dépend du poids *et* de la taille :

```
r_homme = 0,31608 − 0,004821 × P + 0,004632 × T
r_femme = 0,31223 − 0,006446 × P + 0,004466 × T
```

Corrigé ensuite de deux façons :

| Paramètre | Effet |
|---|---|
| Âge | −0,22 % d'eau corporelle par année au-delà de 25 ans |
| Activité physique | de −4 % (sédentaire) à +7 % (endurance) |

L'alcoolémie suit `BAC(t) = f × A(t) / (r × P) − β × t`, où `A(t)` est la masse d'alcool absorbée à l'instant `t`.

### Absorption et élimination

- **Nourriture** — agit sur le pic (de +22 % à jeun à −22 % avec un vrai repas) et sur la durée d'absorption de chaque verre (15 à 48 min)
- **Élimination hépatique β** — de 0,12 à 0,20 g/L par heure selon la fréquence de consommation, réduite de 10 % au-delà de 65 ans

### Diurèse

D'après **Eggleton** : chaque gramme d'éthanol fait produire environ **10 mL d'urine** en plus du liquide ingéré, l'alcool inhibant l'hormone antidiurétique.

```
débit (mL/h) = 60 + (volume_du_verre + 10 × grammes_alcool) × 0,85 / intervalle
```

Avec une première envie à 300 mL de vessie et environ 320 mL par passage. Ce qui tranche au passage le mythe de « briser le sceau » : il est à moitié vrai. Le premier passage tarde parce que la vessie part de vide, et la suite ne fait que suivre le débit.

### Étalonnage personnel

Vous déclarez combien de verres vous rendent habituellement ivre, et sur quelle durée. L'app remonte Widmark à l'envers pour en déduire **votre** seuil d'ivresse en g/L, puis place la cible à un pourcentage de ce seuil.

Deux garde-fous volontaires :

- la cible est **plafonnée à 0,65 g/L** — au-delà, l'euphorie ne monte plus avec la dose, seule l'altération progresse ;
- une tolérance déclarée au-delà de 1,5 g/L déclenche un avertissement au lieu d'être traitée comme une performance.

Un **mode physiologique** permet de fixer la cible directement en g/L, et le gabarit pilote alors le nombre de verres sans passer par l'étalonnage.

## Utilisation

```bash
git clone https://github.com/<utilisateur>/bieromentre.git
cd bieromentre
open index.html        # macOS   (xdg-open sous Linux, start sous Windows)
```

Aucune installation, aucun build, aucune dépendance externe.

### GitHub Pages

Le site est publié depuis la branche `main` (**Settings → Pages → Source : Deploy from a branch → `main` / `(root)`**) et se met à jour à chaque `push`.

Le fichier vide `.nojekyll` désactive le traitement Jekyll : la page est servie telle quelle, sans transformation.

## Repères de sécurité

- Seuil légal en France : **0,5 g/L**, et **0,2 g/L** en permis probatoire ou pour les conducteurs professionnels
- Repères de santé publique : 2 verres par jour maximum, pas tous les jours, 10 verres par semaine au plus
- Zéro alcool en cas de grossesse, de traitement médicamenteux ou d'antécédents de dépendance
- Pour en parler sans jugement : **Alcool Info Service, 0 980 980 930** (anonyme et gratuit)

## Licence

Tous droits réservés — voir [LICENSE](LICENSE). Aucune réutilisation, copie ou
redistribution n'est autorisée sans accord écrit préalable.
