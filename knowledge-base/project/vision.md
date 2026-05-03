---
type: project
status: in-progress
last-updated: 2026-05-03
---

# Vision du projet

## En une phrase

Construire un système qui audite les LLM contre des critères de fairness (avec un focus sur le biais de genre et le contexte français) et empêche les outputs discriminatoires d'atteindre l'utilisateur, dans le cadre de l'EU AI Act.

## Évolution de la vision

### V1 — Avant la conversation avec Bradley
> "Un système qui audite les LLM, leur donne un score de fairness, et corrige automatiquement quand c'est biaisé."

Limites identifiées :
- L'auto-correction itérative est dégradante (cf. DELEGATE-52)
- Le scoring ne donne aucune garantie comportementale
- L'audit après coup laisse passer le mal

### V2 — Après le premier échange avec Bradley
> "Un système default-closed qui valide chaque output contre des critères de fairness avant de le laisser sortir, plutôt que de corriger après."

Apport : architecture default-closed, validateur en amont.
Tension restante : comment formaliser la fairness pour un validateur ?

### V3 — Vision actuelle (après le deuxième échange avec Bradley)
> "Un système default-closed dont le validateur est sémantique, intégré au runtime, et opère en s'appuyant sur (a) une **constitution éthique documentée**, (b) un **grounding factuel** via corpus interne ou accès web restreint. La fairness n'est plus un invariant à formaliser, c'est un principe à interpréter en contexte."

Apports de cette version :
- La fairness n'a pas besoin d'être formalisée mathématiquement
- Le validateur peut s'appuyer sur des références vérifiables
- L'approche est compatible avec les exigences de transparence de l'AI Act
- Elle permet d'intégrer les spécificités culturelles françaises

## Architecture conceptuelle (état actuel)

```
[Input utilisateur]
    ↓
[LLM génère un output candidat]
    ↓
[Validateur sémantique dans le runtime]
    ├── consulte la constitution éthique
    ├── vérifie le grounding (corpus / web restreint)
    └── évalue contre les critères de fairness
    ↓
[Décision]
    ├── PASSE → output envoyé à l'utilisateur
    └── BLOQUE → refus motivé OU régénération
    ↓
[Logs d'exécution complets et replayable]
```

## Questions ouvertes (par ordre de priorité)

### Techniques
1. Comment résoudre TOCTOU dans le validateur sémantique ?
2. Comment intégrer le validateur au runtime (pas en service externe) ?
3. Comment gérer la latence d'un validateur sémantique en production ?
4. Comment tester qu'une constitution est correctement appliquée ?

### Conceptuelles
5. Comment rédiger une constitution éthique culturellement adaptée à la France ?
6. Le validateur étant un LLM, qui valide le validateur ?
7. Quelles métriques utiliser pour mesurer la qualité du validateur ?

### Réglementaires
8. Comment générer la preuve d'audit AI Act sur un système avec composante interprétative ?
9. Quel article de l'AI Act s'applique précisément à ce type de système ?
10. Comment articuler les exigences GDPR avec celles de l'AI Act ?

## Tensions à garder en tête

- Plus le validateur est sophistiqué, plus il est lui-même non-déterministe
- Plus le système bloque, plus le risque d'over-blocking est élevé
- Plus on automatise, plus on construit une dépendance à un système qu'on ne sait pas auditer en profondeur
- La constitution doit être à la fois opérationnelle (utilisable par le système) et lisible (pour les humains qui la débattent)

## Liens

### Concepts clés du projet
- [Default closed](../concepts/governance/default-closed.md)
- [Constitutional AI](../concepts/governance/constitutional-ai.md)
- [Grounding](../concepts/governance/grounding.md)
- [Drift](../concepts/foundations/drift.md)
- [Non-déterminisme](../concepts/foundations/non-determinism.md)

### Sources fondatrices
- [Conversation avec Bradley](../sources/conversations/bradley-exchange.md)
- [DELEGATE-52](../sources/papers/delegate-52.md)

### Plan d'apprentissage
- [Plan principal](../learning-plan/main.md)
