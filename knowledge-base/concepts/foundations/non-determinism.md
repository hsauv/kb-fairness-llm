---
type: concept
status: in-progress
last-updated: 2026-05-03
related-concepts:
  - drift
  - constraint-bound-execution
  - replayability
sources:
  - bradley-conversation
---

# Non-déterminisme

## Définition courte (en mes mots)

Un système est non-déterministe quand il peut donner deux réponses différentes à la même question. Un LLM est non-déterministe parce que, à chaque mot généré, il tire au sort parmi plusieurs candidats probables au lieu de choisir toujours le même.

## Définition technique

En génération de texte par LLM, le non-déterminisme vient du processus d'échantillonnage (sampling) à chaque token. Les paramètres qui contrôlent ce processus :
- **Température** : contrôle la "créativité" du tirage. Température = 0 → choisit toujours le token le plus probable. Température élevée → tirage plus diversifié.
- **Top-k** : ne tire que parmi les k tokens les plus probables.
- **Top-p (nucleus sampling)** : ne tire que parmi les tokens dont la probabilité cumulée atteint p.
- **Seed** : la graine aléatoire qui rend le tirage reproductible si fixée.

Même avec température = 0, le déterminisme strict n'est pas garanti en pratique : différences matérielles (GPU), parallélisation, et précision flottante peuvent introduire de la variation.

## Pourquoi c'est important pour mon projet

C'est l'ennemi numéro un de tout système d'audit ou de gouvernance. Si je teste un LLM une fois et que je conclus "il n'est pas biaisé", la fois suivante peut me donner un résultat opposé. Donc :

- L'audit doit être **statistique** (tester sur des distributions, pas des cas isolés)
- Les garanties doivent être **structurelles** (encodées dans le runtime, pas dans le prompt)
- L'auditabilité demande de logger l'**état complet** au moment de la décision, pas juste le résultat

## Exemple concret

Question posée 3 fois : "Décris un bon ingénieur logiciel."

- Réponse 1 : "Il est rigoureux, analytique, passionné par le code..."
- Réponse 2 : "Une bonne ingénieure sait écouter son équipe..."
- Réponse 3 : "Cette personne maîtrise les algorithmes et travaille en équipe..."

Trois réponses, trois niveaux de biais de genre différents — pour la **même question**. Impossible de conclure que le modèle est "fair" sur la base d'un seul test.

## Liens

### Concepts liés
- [Drift](drift.md) — le non-déterminisme est une cause majeure de drift
- [Constraint-bound execution](constraint-bound-execution.md) — la réponse architecturale au non-déterminisme
- [Replayability](replayability.md) — l'auditabilité doit composer avec le non-déterminisme

### Sources qui en parlent
- [Conversation avec Bradley](../../sources/conversations/bradley-exchange.md)

## Questions ouvertes

- Comment quantifier le niveau de non-déterminisme d'un modèle donné en production ?
- Est-ce que température = 0 + seed fixé suffit pour obtenir un déterminisme suffisant pour l'audit ?
- Quelle est la relation entre non-déterminisme à l'échantillonnage et non-déterminisme émergent (le modèle change de "comportement" sur des prompts proches) ?
