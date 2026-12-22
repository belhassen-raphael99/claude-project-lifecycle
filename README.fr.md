<p align="center">
  <img src="assets/banner.svg" alt="project-lifecycle : un skill Claude pour mener de gros projets comme un pro" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Français</b> · <a href="README.he.md">עברית</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-skill_%26_plugin-0f766e" alt="Skill et plugin Claude Code">
  <img src="https://img.shields.io/badge/claude.ai-compatible-0f766e" alt="Compatible claude.ai">
  <img src="https://img.shields.io/badge/licence-MIT-14213d" alt="Licence MIT">
  <img src="https://img.shields.io/badge/docs-EN%20%C2%B7%20FR%20%C2%B7%20HE-14213d" alt="Documentation en anglais, français et hébreu">
</p>

---

**project-lifecycle** transforme Claude en chef de projet rigoureux. Il mène un gros projet logiciel ou IA à travers six phases, du premier échange avec le client jusqu'à l'adoption réelle. Chaque phase produit un livrable écrit, et Claude ne passe pas à la suite sans ton accord.

L'idée de départ est simple : **une erreur coûte un document au début, et un projet entier à la fin.**

## Pourquoi

Les agents de code IA sont rapides. Parfois trop : ils écrivent du code avant que quiconque se soit mis d'accord sur quoi construire, pour qui, et comment mesurer le succès. Sur une petite fonctionnalité, ça passe. Sur un projet client, c'est comme ça que les budgets explosent.

Ce skill reprend le cycle de vie classique des projets informatiques en entreprise, et y ajoute les règles dont les projets IA ont besoin.

## Les six phases

| # | Phase | Ce que fait Claude | Livrable |
|---|---|---|---|
| 1 | **Initiation et spécification** | Recueille le besoin dans les mots du client, chiffre les problèmes et les bénéfices attendus, identifie les parties prenantes, vérifie la faisabilité, fixe des objectifs SMART et des KPI, se demande s'il faut de l'IA, choisit entre produit du commerce et développement, fixe le périmètre, puis spécifie tout : HLD, spec technique et détail (DD) de chaque module | `01-brief.md`, `02-spec.md`, `02-tech-spec.md`, `modules/`, `integrations/` |
| 2 | **Construction** | Plan de travail appuyé sur des hypothèses écrites, avec dépendances, jalons, chemin critique et risques notés. Ne démarre un module que si sa spec est prête. Construit d'abord les données et les droits, puis la logique serveur, puis les écrans, et l'IA en dernier | `03-work-plan.md` + code |
| 3 | **Tests** | Tests de livraison reliés à chaque exigence de la spec, scénarios pas à pas pour l'essentiel, tests d'acceptation (UAT), seuil de mise en ligne, jeu d'évaluation IA, décision Go / No Go | `04-test-plan.md` |
| 4 | **Préparation de la mise en ligne** | Nettoyage et migration des données, formations, plan de bascule, plan de retour arrière, continuité d'activité | `05-go-live.md` |
| 5 | **Mise en ligne** | Déroule la bascule étape par étape et s'arrête au premier critère de retour arrière | `05-go-live.md` coché |
| 6 | **Accompagnement et adoption** | Mesure l'usage réel face aux KPI, corrige les irritants, rédige le bilan | `06-lessons.md` |

Sur toute la durée : une porte de validation à la fin de chaque phase, un journal des changements de périmètre comparés au SOW, et un contrôle prévu/réalisé au quart de la construction.

## Une spec que le développeur peut exécuter

Pendant la construction, personne ne doit avoir à inventer un délai, un message d'erreur ou une règle. La phase 1 descend donc jusqu'au détail :

- **Fonctions** : étapes, états, règles métier avec leurs chiffres, cas limites, critères d'acceptation.
- **Écrans** : champs, contrôles, tous les états (vide, chargement, erreur, partiel, idéal) et les textes exacts.
- **Automatisations et agents** : horaires et fuseau, relances, validation humaine et son expiration, pannes, arrêt d'urgence.
- **Systèmes externes** : accès, données échangées, limites, coût, et ce qui se passe quand ils tombent.
- **Spec technique** : versions exactes, liens entre les pièces, base de données colonne par colonne, emplacement de chaque secret.
- **Textes** : emails, messages et mentions légales, écrits avant le code.

Claude cherche ensuite les trous et transforme chacun en une question courte, avec une recommandation. Un module n'entre en construction que s'il est **prêt** : spec complète, aucune question ouverte, ton accord. S'il manque encore quelque chose pendant la construction, Claude arrête cette partie, demande, corrige la spec, puis code.

Le niveau de détail suit le risque : ce qui ne s'applique pas est marqué N/A, avec la raison. Au-delà d'environ trois mois de projet, le détail s'écrit version par version, pour ne pas vieillir avant d'être construit.

## Les règles intégrées pour les projets IA

- Vérifier d'abord si le besoin demande une automatisation, un chatbot, un agent ou un humain. Prendre la solution la plus simple qui marche.
- L'IA entre **en dernier**, avec un repli sans IA. Si le modèle tombe, le processus continue.
- Le modèle reçoit le minimum de données nécessaire.
- Les droits sont vérifiés dans le code, jamais dans le prompt. *Un prompt est une demande, pas une protection.*
- L'agent propose et un humain valide, tant qu'il n'a pas fait ses preuves.
- Un jeu d'évaluation est créé avec la première fonction IA et relancé après chaque changement.

## Installation

### Claude Code, en plugin (recommandé)

```text
/plugin marketplace add belhassen-raphael99/claude-project-lifecycle
/plugin install project-lifecycle@project-lifecycle
```

### Claude Code, en skill personnel

```bash
git clone https://github.com/belhassen-raphael99/claude-project-lifecycle.git
```

```bash
cp -r claude-project-lifecycle/skills/project-lifecycle ~/.claude/skills/
```

Pour le partager avec ton équipe sur un projet, copie le dossier dans `.claude/skills/` de ce dépôt et commite-le.

### claude.ai

Télécharge [`dist/project-lifecycle.zip`](dist/project-lifecycle.zip), puis téléverse-le dans **Paramètres → Capacités → Skills**.

## Utilisation

Décris simplement le projet. Le skill se déclenche sur des phrases comme *« nouveau projet »*, *« on cadre ça »*, *« rédige la spec »* ou *« prépare la mise en prod »*. Dans Claude Code, tu peux aussi l'appeler directement :

```text
/project-lifecycle Un bot WhatsApp de suivi de livraison pour une chaîne de 40 magasins sur Dynamics 365
```

Claude crée `docs/project/STATUS.md`, démarre la phase 1 et te pose les questions auxquelles seul le client peut répondre. Il n'écrit pas de code de production tant que tu n'as pas validé la spec.

**Projet déjà en cours ?** Dis-le. Claude lit le code, note la phase réelle, et reconstitue seulement les livrables utiles pour la suite : périmètre, KPI, plan de test, plan de retour arrière.

## Ce qu'il crée dans ton projet

```text
docs/project/
├── STATUS.md          phase en cours, portes de validation, modules prêts
├── 01-brief.md        besoin traduit, problèmes et bénéfices chiffrés, coût complet, faisabilité
├── 02-spec.md         objectifs, KPI, IA ou non, gap analysis, HLD, modules, NFR, SOW
├── 02-tech-spec.md    technologies, composants, données, droits, secrets, menaces
├── decisions.md       questions ouvertes et décisions
├── integrations/      un fichier par système externe
├── modules/<module>/  le DD, module par module
│   ├── features.md    comportement, états, règles, cas limites, critères d'acceptation
│   ├── screens.md     champs, contrôles, états, textes
│   ├── automations.md horaires, validation et expiration, pannes, arrêt d'urgence
│   └── content.md     messages, mentions légales
├── changes.md         changements de périmètre et leur impact
├── 03-work-plan.md    hypothèses de travail, tâches, jalons, chemin critique, sprints, risques
├── evals.md           jeu d'évaluation IA
├── 04-test-plan.md    cadre de test, scénarios pas à pas, UAT, seuil de mise en ligne, Go / No Go
├── 05-go-live.md      migration, formations, bascule, retour arrière, BCP
└── 06-lessons.md      KPI face aux résultats, bilan
```

## FAQ

**C'est seulement pour les projets IA ?** Non. Le cycle de vie marche pour tout gros projet logiciel. Les règles IA s'activent seulement quand le projet a des fonctions IA.

**Ça ralentit ?** Au début, oui : la phase 1 est plus longue, car c'est là que les détails se décident. Sur l'ensemble du projet, ça fait gagner les semaines perdues à reconstruire ce qu'il ne fallait pas.

**Dans quelle langue écrit-il ?** La tienne. Les livrables suivent la langue de la conversation.

**Est-il lié à une technologie ?** Non. Il marche pareil sur Next.js et Supabase, sur Azure et Dynamics 365, ou n'importe quoi d'autre.

## Contribuer

Issues et pull requests bienvenues : nouveaux modèles, meilleures checklists, traductions. Merci de garder `SKILL.md` court et concret.

## Licence

[MIT](LICENSE)
