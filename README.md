# prompts-dirigeant-pme

**Skills et prompts IA pour dirigeants de PME**, en français : prospection,
objections, propositions, réunions, priorités, LinkedIn, SEO, CRM, diagnostic
IA, ROI, cybersécurité, Odoo, audit de code.

Chaque prompt existe en deux formes :

- **un skill** (fichier `SKILL.md`, format ouvert [Agent Skills](https://agentskills.io)) :
  installé dans votre agent, il se déclenche seul quand votre demande
  correspond et vous pose les questions qui manquent au lieu d'inventer ;
- **un prompt à coller** dans ChatGPT, Claude ou Gemini, sans rien installer.

> Principe directeur : l'IA fait ce qu'on lui demande. Mal cadrée, elle vous
> flatte. Bien cadrée, elle vous fait gagner du temps et challenge vos angles
> morts. Ces prompts sont des cadrages, et chaque fiche montre ce qu'ils rendent.

## Installer dans Claude Code

Une commande installe les 15 skills et leurs mises à jour :

```
/plugin install dirigeant-pme --marketplace Pi3r2Dev/prompts-dirigeant-pme
```

Avant Claude Code 2.1.275 :

```
/plugin marketplace add Pi3r2Dev/prompts-dirigeant-pme
/plugin install dirigeant-pme@augmenter-pro
```

Ensuite, demandez simplement (« prépare la proposition pour le syndic à partir
de mes notes ») ou appelez un skill par son nom : `/dirigeant-pme:proposition-commerciale`.

**Un seul skill, ou un autre agent** (Codex CLI, GitHub Copilot, tout agent qui
lit `SKILL.md`) : copiez le dossier `plugins/dirigeant-pme/skills/<skill>/` dans
le dossier de skills de votre agent (`~/.claude/skills/` pour Claude Code).

## Les skills

Chaque fiche montre un **exemple de séance** (une sortie réelle de Claude,
copiée sans retouche, sur une PME inventée pour l'occasion), ce que le skill
touche chez vous et ses **limites connues**.

| Skill | Ce qu'il fait | Fiche |
|-------|---------------|-------|
| `email-prospection` | Email de prospection de 50 à 80 mots, parti de la douleur du prospect | [fiche](https://augmenter.pro/prompts/email-prospection) |
| `objection-commerciale` | Réponse à une objection avec la méthode CRAC | [fiche](https://augmenter.pro/prompts/objection-commerciale) |
| `proposition-commerciale` | Notes de rendez-vous → proposition en 7 sections | [fiche](https://augmenter.pro/prompts/proposition-commerciale) |
| `resume-reunion` | Notes brutes → compte rendu, décisions, plan d'actions | [fiche](https://augmenter.pro/prompts/resume-reunion) |
| `prioritisation-taches` | Matrice d'Eisenhower, ordre de la journée, alerte de charge | [fiche](https://augmenter.pro/prompts/prioritisation-taches) |
| `post-linkedin` | Post de dirigeant sans clichés, en deux registres | [fiche](https://augmenter.pro/prompts/post-linkedin) |
| `brief-seo` | Brief éditorial : mots-clés, angle manquant, plan H2/H3 | [fiche](https://augmenter.pro/prompts/brief-seo) |
| `odoo-configuration` | Agent qui paramètre Odoo 19 dans le navigateur (Claude in Chrome) | [fiche](https://augmenter.pro/prompts/odoo-configuration) |
| `automatisation-crm` | Automatisations CRM par priorité, scoring, relances | [fiche](https://augmenter.pro/prompts/automatisation-crm) |
| `audit-ia-pme` | Auto-diagnostic IA en 5 axes, scorecard, piège à éviter | [fiche](https://augmenter.pro/prompts/audit-ia-pme) |
| `estimation-roi-ia` | ROI d'un projet IA : coûts cachés, 3 scénarios, go ou no-go | [fiche](https://augmenter.pro/prompts/estimation-roi-ia) |
| `claude-code-architecte` | L'agent suit votre `ARCHITECTURE.md` : code et tests ensemble | [fiche](https://augmenter.pro/prompts/claude-code-architecte) |
| `audit-projet-claude-fable` | Audit de dépôt en 4 phases, constats `fichier:ligne`, sans toucher au code | [fiche](https://augmenter.pro/prompts/audit-projet-claude-fable) |
| `checklist-cybersecurite` | 20 points inspirés de NIS2, score, plan à 3 mois | [fiche](https://augmenter.pro/prompts/checklist-cybersecurite) |
| `incident-response` | Plan de réponse aux incidents : fiches réflexes, chaîne d'alerte | [fiche](https://augmenter.pro/prompts/incident-response) |

Bibliothèque complète, recherche et filtres : [augmenter.pro/prompts](https://augmenter.pro/prompts).

## Prompts à copier (dossier `prompts/`)

Des prompts plus anciens, à copier-coller tels quels :

| Dossier | Contenu |
|---------|---------|
| [`prompts/decision/`](prompts/decision/) | Faire challenger une décision par l'IA (5 prompts contradicteurs) |
| [`prompts/audit/`](prompts/audit/) | Auto-diagnostic IA / digital de votre PME |
| [`prompts/automatisation/`](prompts/automatisation/) | Identifier et cadrer les tâches à automatiser |
| [`prompts/commercial/`](prompts/commercial/) | Prospection, relance, qualification |

Mode d'emploi : copiez le bloc, collez-le dans votre IA, remplacez les
`[crochets]` par votre contexte réel. Pour une décision sensible, passez le même
prompt sur deux ou trois modèles et comparez les angles soulevés.

📖 À lire : [L'IA comme contradicteur — 5 prompts pour pressure-tester vos décisions](https://augmenter.pro/blog/ia-contradicteur-prompts-dirigeant-pme)

## D'où viennent les skills

Les fichiers `SKILL.md` et `.claude-plugin/` sont **générés** depuis la source
du site augmenter.pro (`scripts/skills/export.mjs`) : ne les modifiez pas à la
main ici, ils seraient écrasés au prochain export. Pour proposer une
correction, ouvrez une issue.

Issue de l'accompagnement de dirigeants de PME chez
[augmenter.pro](https://augmenter.pro). L'objectif n'est pas de vous rendre
dépendant d'un consultant, mais de vous donner des outils réutilisables.

## Auteur

Pierre Legrand — consultant IA & transformation digitale pour PME.
[augmenter.pro](https://augmenter.pro/auteur/pierre-legrand) · présentiel
Yvelines (78) / Val d'Oise (95), visio partout en France.

## Licence

[MIT](LICENSE) — réutilisez et adaptez librement.
