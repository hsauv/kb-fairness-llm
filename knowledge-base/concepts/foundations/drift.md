---
type: concept
status: in-progress
last-updated: 2026-05-03
related-concepts:
  - non-determinism
  - default-closed
  - replayability
sources:
  - bradley-conversation
  - delegate-52
---

# Drift (la dérive)

## Définition courte (en mes mots)

Le drift, c'est quand un système s'éloigne progressivement de l'intention initiale, sans qu'on s'en rende compte sur le moment. Chaque écart pris isolément a l'air acceptable. C'est l'accumulation qui pose problème.

## Définition technique

Le drift désigne l'écart progressif entre :
- l'intention déclarée du système (specification)
- son comportement réel (behavior)

Trois formes principales :

**Drift entre intention et exécution** : le modèle commence en respectant la consigne, puis dérive au fil du temps ou des inputs.

**Drift dans les chaînes multi-étapes** : un agent enchaîne plusieurs étapes. Chaque étape introduit un petit écart. L'écart final est grand, alors que chaque pas semblait correct.

**Drift silencieux** : le système viole une intention sans déclencher d'erreur formelle. Aucun log n'attrape le problème, parce que techniquement aucune règle écrite n'a été cassée.

Bradley : *"unmitigated drift was always the root cause"* dans tous les cas où il a aidé une équipe à diagnostiquer un échec système.

## Pourquoi c'est important pour mon projet

Pour l'audit de fairness, le drift est central parce que :

- Les biais émergent rarement d'**une** décision visible. Ils émergent de **patterns sur de nombreuses décisions** chacune individuellement défendable.
- Lire des traces individuelles ne suffit pas à détecter le drift. Il faut une analyse longitudinale (à travers le temps), pas locale (instant par instant).
- L'auto-correction itérative aggrave le drift au lieu de le corriger (cf. DELEGATE-52).

C'est ce qui justifie l'approche **default-closed** : bloquer en amont plutôt que mesurer en aval.

## Exemple concret

Un système de tri de CV utilise un LLM. Au début, il évalue hommes et femmes à 50/50. Après 10 000 CV, il en a recommandé 70% d'hommes. Aucune ligne de code n'a changé. Aucune erreur n'a été levée. Aucune décision individuelle ne semblait biaisée. C'est du drift.

## Liens

### Concepts liés
- [Non-déterminisme](non-determinism.md) — cause structurelle du drift
- [Default closed](../governance/default-closed.md) — réponse architecturale au drift
- [Replayability](replayability.md) — pour pouvoir reconstituer la trajectoire qui a produit le drift

### Sources qui en parlent
- [Conversation avec Bradley](../../sources/conversations/bradley-exchange.md)
- [DELEGATE-52 (Microsoft Research)](../../sources/papers/delegate-52.md)

## Questions ouvertes

- Comment détecter le drift en production sans connaître à l'avance la "bonne" trajectoire ?
- Quelle est la différence pratique entre drift et hallucination ?
- Le drift est-il observable au niveau d'une seule conversation, ou seulement sur des distributions d'usage ?
