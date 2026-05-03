---
type: source
source-type: paper
authors: [Yoonho Lee, Roshen Nair, Qizheng Zhang, Kangwook Lee, Omar Khattab, Chelsea Finn]
date: 2026
url: https://arxiv.org/abs/2603.28052
status: read
last-updated: 2026-05-03
related-concepts:
  - drift
  - constraint-bound-execution
  - replayability
---

# Meta-Harness — End-to-End Optimization of Model Harnesses

## Référence

- **Auteurs** : Yoonho Lee, Roshen Nair, Qizheng Zhang (Stanford), Kangwook Lee (KRAFTON), Omar Khattab (MIT), Chelsea Finn (Stanford)
- **Date** : 2026
- **Type** : papier + framework open source
- **Repo** : https://github.com/stanford-iris-lab/meta-harness
- **Project page** : https://yoonholee.com/meta-harness/

## Résumé en 3 phrases

Meta-Harness est un système qui automatise l'optimisation du **harness** (le scaffolding de code autour d'un LLM : mémoire, retrieval, gestion du contexte). Un agent de coding propose des modifications du harness en lisant les traces complètes des tentatives précédentes (jusqu'à 10 millions de tokens de contexte), pas juste des scores agrégés. Atteint 76,4% sur Terminal-Bench 2.0 avec Claude Opus 4.6 et améliore de 7,7 points sur la classification de texte par rapport à l'état de l'art.

## Pourquoi c'est important pour moi

C'est un cas-école de **système optimisé sur des scores, pas sur des contraintes**. Pour mon projet, ça illustre exactement la frontière que Bradley pointe : *score-bound* vs *constraint-bound*.

Meta-Harness optimise très bien la performance moyenne. Mais il n'offre **aucune garantie** sur :
- Le comportement sur les edge cases
- La fairness
- La robustesse aux entrées adversariales
- La conformité réglementaire (AI Act)

C'est utile pour la recherche et les benchmarks. Pour des systèmes régulés, c'est insuffisant en l'état.

## Points-clés

- Le harness compte autant que le modèle (jusqu'à 6× de variation de performance avec le même modèle)
- Innovation centrale : le proposer a accès au filesystem complet des tentatives précédentes
- 82 fichiers lus en médiane par itération (contre les "summaries ou rewards" des approches précédentes)
- Évalué avec Claude Opus 4.6 sur Terminal-Bench 2.0 et text classification
- Le proposer est lui-même un coding agent (Claude Code avec Opus)
- Boucle minimale : pas de heuristique parent-selection, pas d'archive curée
- Framework reproductible : pointer son agent vers ONBOARDING.md, conversation, domain spec, itération

## Mes critiques

### Critique 1 — Stacking de non-déterminisme
On a un base model non-déterministe, un harness non-déterministe, et un proposer non-déterministe (lui-même un LLM). On compose la variabilité sur trois couches. Les gains de score moyen ne disent rien sur la stabilité du comportement.

### Critique 2 — Pas de constraint specification
Le système optimise contre un score (Terminal-Bench). Sur un benchmark, ça marche. En production, le score ne capte pas la fairness, le grounding, le refusal correct.

### Critique 3 — Drift inter-iteration non détecté
Le proposer lit chaque trace. Mais le drift est dans la **trajectoire** entre les traces, pas dans une trace isolée. Lire 82 fichiers donne plus de détail local, pas plus de conscience longitudinale.

### Critique 4 — Le système optimisé reste non-déterministe à l'inférence
Même après optimisation, le système déployé continue de dériver à l'usage. Meta-Harness donne un meilleur point de départ, pas une garantie d'utilisation.

## Citations utiles

> "harnesses are still designed largely by hand, and existing text optimizers are poorly matched to this setting because they compress feedback too aggressively: they are memoryless, condition only on scalar scores, or restrict feedback to short templates or summaries"

## Concepts qui apparaissent

- [Drift](../../concepts/foundations/drift.md) — non détecté par Meta-Harness
- [Replayability](../../concepts/foundations/replayability.md) *(à créer)*
- [Constraint-bound execution](../../concepts/governance/constraint-bound-execution.md) *(à créer)* — ce qui manque

## Liens vers d'autres sources

- [Conversation avec Bradley](../conversations/bradley-exchange.md) — donne les concepts pour critiquer Meta-Harness
- [Production LinkedIn comment](../../productions/replies/meta-harness-comment.md) — ma réponse publique
