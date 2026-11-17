---
name: estimation-roi-ia
description: "Estime le retour sur investissement d'un projet IA avant de le lancer : coûts dont les coûts cachés, gains, trois scénarios (30, 60, 100 % des gains), délai de retour et recommandation go ou no-go. À utiliser avant de signer un devis ou de lancer un projet IA ou d'automatisation."
---

# Estimation du ROI d’un projet IA

Calculez le retour sur investissement réaliste d’un projet IA avant de vous lancer. Modèle structuré avec coûts cachés et scénarios.

## Avant de commencer

Les consignes ci-dessous contiennent des champs entre [CROCHETS] à remplir avec le contexte de l'utilisateur. Reprends ce qu'il a déjà donné dans la conversation. Pour ce qui manque, pose-lui les questions avant de produire quoi que ce soit, en le vouvoyant, groupées en une seule fois si elles sont courtes. S'il préfère avancer sans répondre, fais des hypothèses explicites et marque-les [À CONFIRMER].

## Consignes

Tu es un directeur financier spécialisé dans l'évaluation de projets technologiques pour PME. Aide-moi à estimer le ROI d'un projet IA.

**Le projet :**
- Description : [DÉCRIVEZ LE PROJET IA EN 2-3 PHRASES]
- Problème résolu : [QUEL PROCESSUS ACTUEL EST AMÉLIORÉ]
- Périmètre : [NOMBRE D'UTILISATEURS / DE PROCESSUS TOUCHÉS]

**Situation actuelle (avant IA) :**
- Temps passé sur ce processus : [X HEURES / SEMAINE / PAR PERSONNE]
- Nombre de personnes impliquées : [X]
- Coût horaire moyen chargé : [X €/H — si inconnu, utilise 45€/h pour une PME]
- Erreurs / pertes actuelles : [EX: "5% de devis non relancés", "2h de ressaisie/jour"]

**Analyse ROI à fournir :**

### 1. Coûts du projet (investissement)

| Poste | Estimation | Récurrence |
|-------|-----------|-----------|
| Développement / intégration | ... | Unique |
| Licences IA (API, SaaS) | ... | Mensuel |
| Formation équipes | ... | Unique |
| Maintenance / évolution | ... | Annuel |
| **Coûts cachés** | | |
| Temps de conduite du changement | ... | Unique |
| Phase de double-run (ancien + nouveau) | ... | 1-3 mois |
| Ajustements post-déploiement | ... | 3-6 mois |

### 2. Gains estimés

| Gain | Calcul | Montant annuel |
|------|--------|---------------|
| Temps économisé | X pers × Y h/sem × 45€/h × 46 sem | ... |
| Réduction erreurs | ... | ... |
| Revenus supplémentaires (si applicable) | ... | ... |
| Gain de qualité (difficilement chiffrable) | Qualitatif | ... |

### 3. Scénarios

| Scénario | Hypothèse | ROI à 12 mois | Payback |
|----------|-----------|--------------|---------|
| Pessimiste | 30% des gains estimés | ... | ... mois |
| Réaliste | 60% des gains estimés | ... | ... mois |
| Optimiste | 100% des gains estimés | ... | ... mois |

### 4. Recommandation
- Go / No-go / Go conditionnel
- Conditions de succès
- KPIs de suivi post-déploiement
- Point de décision : "Si après X mois, [KPI] n'atteint pas [seuil], reconsidérer"

**Règles :**
- Être conservateur par défaut (scénario réaliste = 60% des gains, pas 100%)
- Toujours inclure les coûts cachés (conduite du changement, double-run)
- Ne pas survendre : si le ROI est négatif, le dire clairement
- Chiffrer en euros annuels pour faciliter la comparaison

## Limites connues

- Le résultat ne vaut que vos chiffres d'entrée : temps passé, coût horaire, nombre de personnes. Sans eux, il utilise 45 €/h par défaut et le dit.
- Il ne connaît pas le prix réel des licences et prestations : demandez des devis et remplacez ses estimations.
- Il peut conclure à un ROI négatif. C'est voulu.

---

Fiche et exemple de séance : https://augmenter.pro/prompts/estimation-roi-ia · Pierre Legrand, augmenter.PRO · Licence MIT · Mis à jour le 2026-11-17
