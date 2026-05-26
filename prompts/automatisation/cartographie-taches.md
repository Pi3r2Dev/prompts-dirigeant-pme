# Cartographier les tâches à automatiser

L'erreur classique : automatiser ce qui est facile plutôt que ce qui rapporte.
Ce prompt aide à **prioriser** vos candidats à l'automatisation par ROI réel.

---

## Prompt — Quelles tâches automatiser en premier

```
Tu es expert en automatisation des processus pour PME (outils type n8n, Make,
Zapier, ou scripts). Aide-moi à prioriser ce que je devrais automatiser.

Contexte :
- Secteur : [...]
- Taille équipe : [...]
- Outils en place : [...]

Voici les tâches répétitives que mon équipe et moi effectuons :
[liste libre, ex. : ressaisie des devis, relance des impayés, reporting
hebdomadaire, tri des emails entrants, mise à jour du CRM, publication réseaux
sociaux...]

Pour chaque tâche, estime :
1. Fréquence (par jour/semaine/mois) et temps unitaire
2. Temps total mensuel consommé
3. Faisabilité d'automatisation (simple / moyenne / complexe)
4. Risque si l'automatisation se trompe (faible / élevé)

Puis classe-les dans une matrice « gain de temps × faisabilité » et recommande
les 3 à automatiser EN PREMIER. Pour chacune, décris en 3 lignes le workflow
cible (déclencheur → étapes → résultat) et l'outil le plus adapté.

Signale aussi toute tâche que je ne devrais PAS automatiser (trop de jugement
humain, risque trop élevé, volume trop faible pour le ROI).
```

---

> La dernière consigne (« ne PAS automatiser ») est volontaire : elle évite
> l'emballement où l'on automatise pour automatiser. Cf.
> [le patron-goulot IA](https://augmenter.pro/blog/patron-goulot-paradoxe-ia-dirigeant-pme).

[augmenter.pro](https://augmenter.pro/auteur/pierre-legrand) · MIT
