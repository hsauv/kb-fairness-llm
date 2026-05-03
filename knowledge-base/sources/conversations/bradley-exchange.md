---
type: source
source-type: conversation
authors: [Bradley]
date: 2026-05
url: 
status: read
last-updated: 2026-05-03
related-concepts:
  - non-determinism
  - drift
  - default-closed
  - constraint-bound-execution
  - grounding
  - constitutional-ai
  - toctou
---

# Conversation avec Bradley — gouvernance d'exécution et fairness

## Référence

- **Auteur** : Bradley (AI Systems Engineer, agentic runtimes, execution governance)
- **Date** : mai 2026
- **Plateforme** : LinkedIn
- **Type** : échange en messages privés

## Résumé en 3 phrases

Bradley travaille sur les runtimes agentiques et la gouvernance d'exécution, avec une approche centrée sur le default-closed et la replayability. Il a réorienté ma vision du projet d'audit fairness : plutôt que d'auditer + scorer + corriger, il faut concevoir un système default-closed avec un validateur sémantique intégré au runtime, ancré sur une constitution éthique et un grounding factuel. Sa formule centrale : *"unmitigated drift was always the root cause"*.

## Pourquoi c'est important pour moi

C'est l'échange qui a structuré toute ma compréhension du sujet. Avant Bradley, je pensais "audit + score + heal". Après Bradley, je vois l'architecture comme "default-deny + validator qui prouve avant que ça sorte". C'est un changement de paradigme.

## Points-clés

### Sur le scoring
- Définir formellement la fairness est probablement impossible : non-déterminisme + edge cases infinis
- Tenter de l'enforcer en runtime introduit "one more edge case" en permanence

### Sur l'auditabilité
- Auditable au niveau exécution = "exactly what failed and why", pas juste des logs
- Toutes les décisions doivent être replayable et inspectable
- Le système doit être **default closed** : tout est interdit sauf si validé

### Sur l'auto-correction
- Possible, mais beaucoup plus simple de **bloquer en amont**
- La seule façon fiable de rejeter une transition au runtime est l'**échec par défaut**

### Sur le drift
- *"unmitigated drift was always the root cause"* — dans tous les cas où il a aidé une équipe
- Le non-déterminisme est la cause structurelle

### Sur la latence (deuxième échange)
- Validation **dans le runtime** + **sémantique** → latence acceptable
- Mais introduction de race conditions et TOCTOU à anticiper

### Sur les faux positifs (deuxième échange)
- Ce n'est pas un défaut du validateur, c'est un défaut de **grounding**
- Solution : document de référence ou accès web restreint

### Sur le scoring formel (deuxième échange)
- Plutôt que définir l'invariant, fournir une **constitution éthique** au système
- L'instruire à s'y référer pour toute décision
- C'est l'approche Constitutional AI d'Anthropic

## Citations marquantes

> "the validator allows access and not the other way around"

> "in my research at least, a default failure is the only way to reject the transition at the runtime level"

> "the system does not have any factual evidence to support the ask, so it defaults to helpful but wrong"

> "rather than define and enforce the invariant that makes this possible, try giving the system documentation on what you believe to be an ethical constitution"

## Concepts qui apparaissent

- [Non-déterminisme](../../concepts/foundations/non-determinism.md)
- [Drift](../../concepts/foundations/drift.md)
- [Default closed](../../concepts/governance/default-closed.md)
- [Grounding](../../concepts/governance/grounding.md)
- [Constitutional AI](../../concepts/governance/constitutional-ai.md)
- [TOCTOU](../../concepts/failure-modes/toctou.md) *(à créer)*
- [Race conditions](../../concepts/failure-modes/race-conditions.md) *(à créer)*

## Mes questions / objections

- Comment résoudre concrètement TOCTOU dans le validateur ?
- Comment écrire une constitution éthique culturellement adaptée à la France ?
- Le validateur étant lui-même un LLM, qui valide le validateur ?
- Comment générer la preuve d'audit AI Act sur un système où la décision finale est interprétative ?

## Liens vers d'autres sources

- [DELEGATE-52](../papers/delegate-52.md) — confirme empiriquement le drift par itération
- [Constitutional AI (Anthropic)](../papers/constitutional-ai.md) — l'approche que Bradley recommande
- [Meta-Harness (Stanford)](../papers/meta-harness.md) — exemple de système optimisé sur scores, sans constraint bound
