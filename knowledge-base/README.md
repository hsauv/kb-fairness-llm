# Knowledge Base — Fairness, gouvernance et audit des LLM

> Base de connaissances personnelle pour comprendre, apprendre et construire un système d'audit de fairness pour LLM dans le cadre de l'EU AI Act.

## Comment cette base est organisée

Cette knowledge base suit le principe des **trois couches** : sources brutes, notes de compréhension, productions. Mélanger ces trois couches est la première erreur à éviter.

### Les six dossiers

| Dossier | Contenu | Quand y aller |
|---------|---------|---------------|
| `sources/` | Papiers, articles, conversations, textes légaux | Pour archiver une nouvelle source |
| `concepts/` | Une note par concept (définition, contexte, liens) | Quand je rencontre un terme nouveau |
| `themes/` | Notes synthétiques regroupant plusieurs concepts | Pour structurer une vision d'ensemble |
| `project/` | Vision, décisions, questions ouvertes du projet | Pour suivre l'évolution du projet |
| `productions/` | Posts LinkedIn, réponses, articles | Pour produire du contenu réutilisable |
| `learning-plan/` | Plan d'apprentissage et son suivi | Pour planifier ce que j'apprends ensuite |

## Les règles de fonctionnement

### Règle 1 — Une idée par note

Si une note contient deux concepts distincts, je la coupe en deux. Le critère : si je devais chercher cette information dans 6 mois, est-ce que je chercherais le premier titre, ou le deuxième ?

### Règle 2 — Toujours lier

Chaque note pointe vers au moins :
- Les concepts liés
- Les sources qui en parlent
- Les productions où je l'ai utilisée

C'est ce qui transforme une pile de notes en réseau.

### Règle 3 — Écrire avec mes mots

Je ne copie-colle jamais une définition académique sans la reformuler. Si je ne peux pas reformuler, c'est que je n'ai pas compris. Et si je n'ai pas compris, ce n'est pas la peine de stocker.

### Règle 4 — Capturer immédiatement

Quand je rencontre un concept nouveau, je crée la note tout de suite, même si elle est incomplète. Une note vide avec juste le titre, c'est mieux que pas de note du tout. Je l'enrichirai au fil du temps.

### Règle 5 — Réviser régulièrement

Une fois par semaine : je relis les nouvelles notes de la semaine, je vérifie qu'elles sont liées, je complète les manques.

## Démarrage

Pour démarrer cette base depuis zéro :

1. Lire `_templates/` pour comprendre la structure d'une note
2. Lire `learning-plan/main.md` pour avoir la vision globale du sujet
3. Lire `project/vision.md` pour voir où en est le projet
4. Parcourir `concepts/foundations/` pour les bases techniques

## Conventions

- Tous les fichiers en markdown (`.md`)
- Noms de fichiers en `kebab-case-anglais.md` pour cohérence avec le code
- Tags YAML en tête de chaque note (voir templates)
- Liens internes en markdown relatif : `[texte](../concepts/foundations/non-determinism.md)`
- Pas de fichiers binaires dans le repo (sauf si vraiment nécessaire)

## Workflow git

- Branche `main` = état stable de mes connaissances
- Commits réguliers, messages courts qui décrivent ce que j'ai appris : `add: TOCTOU concept`, `update: drift definition after Bradley exchange`
- Pas besoin de PR pour mes notes personnelles, mais possible si je veux relire avant merge
