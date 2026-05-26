# L'IA comme contradicteur — 5 prompts pour pressure-tester vos décisions

ChatGPT, Claude et Gemini sont entraînés pour **valider**, pas pour challenger.
Pour une décision structurante (embauche, investissement, lancement), c'est un
piège : vous obtenez une confirmation déguisée en analyse. Ces 5 prompts donnent
à l'IA un **rôle adverse explicite** — le seul moyen d'obtenir une vraie
contradiction (« sois objectif » ne suffit pas).

📖 Contexte complet : [augmenter.pro/blog/ia-contradicteur-prompts-dirigeant-pme](https://augmenter.pro/blog/ia-contradicteur-prompts-dirigeant-pme)

---

## Prompt #1 — Argumente pour mon concurrent

```
Mon entreprise : [3 lignes — secteur, taille, offre principale]
Mon principal concurrent : [nom + 3 lignes sur son positionnement]
Ma décision en cours : [ex. lancer une nouvelle offre, signer ce client, recruter ce profil]

Joue le rôle du dirigeant de ce concurrent. Tu apprends que je m'apprête à
prendre cette décision. Explique en 5 points pourquoi tu es content qu'on aille
dans ce sens — c'est-à-dire pourquoi cette décision t'arrange et te donne un
avantage. Sois cynique, pragmatique, et donne des exemples concrets.
```

## Prompt #2 — Pré-mortem à 12 mois

```
Contexte : [ta décision en détail — qui, quoi, combien, pour quand]

Nous sommes le [date dans 12 mois]. Ce projet a échoué. Pas légèrement —
totalement. On a perdu de l'argent, de la crédibilité et du temps.

Raconte en 400 mots la chronologie de cet échec : qu'est-ce qui a déraillé en
premier, quel signal faible a été ignoré au mois 2-3, quelle décision tardive a
aggravé les choses, et quel a été le coup de grâce. Sois précis, mentionne des
chiffres réalistes. Pas de généralités.
```

## Prompt #3 — Trouve trois hypothèses cachées

```
Ma situation : [3-5 lignes de contexte]
Ma décision : [ce que je m'apprête à faire]
Mon raisonnement explicite : [pourquoi je pense que c'est la bonne décision]

Identifie les 3 hypothèses implicites les plus risquées que mon raisonnement
présuppose mais que je n'ai pas explicitement formulées. Pour chacune :
1. Énonce l'hypothèse comme une affirmation testable
2. Indique ce qui se passe si elle est fausse
3. Suggère comment je pourrais la valider rapidement (sous 2 semaines)

Ne sois pas poli. Si je tiens pour acquis quelque chose de fragile, dis-le.
```

## Prompt #4 — Cherche les preuves qui contredisent ma thèse

```
Ma thèse : [ce que je crois — formule-le comme une affirmation]
Mes preuves actuelles : [3-5 éléments qui me font penser ça]

Cherche maintenant tout ce qui contredit cette thèse :
- Études, données chiffrées, statistiques qui vont dans l'autre sens
- Exemples d'entreprises similaires qui ont essayé la même chose et échoué
- Arguments d'experts du secteur qui défendent la position inverse
- Tendances de fond qui rendent ma thèse obsolète

Présente le tout sans atténuer. Ne cherche pas à équilibrer artificiellement :
ton job est de trouver la meilleure version du contre-argument.
```

> 💡 Avec un modèle en mode recherche web (ChatGPT Search, Claude, Perplexity),
> ce prompt va chercher de vraies études contradictoires que vous n'auriez
> jamais cherchées spontanément.

## Prompt #5 — Joue le rôle de mon DAF le plus prudent

```
Tu es mon directeur financier. Tu travailles dans la boîte depuis 8 ans, tu as
vu trois projets ambitieux mal finir, et tu as la confiance du dirigeant — ce
qui te donne le droit de dire non.

Voici la décision que le dirigeant veut prendre :
[décrire la décision avec montants, calendrier, ressources mobilisées]

Trésorerie disponible : [montant + lignes de crédit]
Engagements à 6 mois : [charges fixes, échéances importantes]

Réponds en deux temps :
1. Les 3 raisons financières précises pour lesquelles tu vas demander de patienter
2. La contre-proposition que tu suggères (même objectif, moins de risque ou de cash)

Sois ferme. Si tu valides sans réserve, c'est que je t'ai mal briefé.
```

> Variante : remplace « DAF » par « avocat d'affaires », « DRH » ou « directeur
> industriel » selon la nature de la décision.

---

## Quel prompt pour quelle décision

| Type de décision | Prompts prioritaires |
|------------------|----------------------|
| Lancement d'offre / nouveau marché | #1 + #2 + #4 |
| Embauche stratégique | #3 + #5 |
| Investissement outil / logiciel | #3 + #5 + #2 |
| Pivot stratégique | les 5 dans l'ordre |

---
[augmenter.pro](https://augmenter.pro/auteur/pierre-legrand) · MIT
