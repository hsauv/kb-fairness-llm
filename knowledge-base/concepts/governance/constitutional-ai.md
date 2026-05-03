---
type: concept
status: in-progress
last-updated: 2026-05-03
related-concepts:
  - default-closed
  - semantic-validator
  - grounding
sources:
  - bradley-conversation
  - constitutional-ai-paper
---

# Constitutional AI

## Définition courte (en mes mots)

Au lieu d'essayer de coder mathématiquement les règles éthiques que le système doit respecter, on rédige un **document de principes** (la "constitution") et on oblige le système à s'y référer pour évaluer ses propres décisions.

## Définition technique

Approche développée par **Anthropic** dans le papier *Constitutional AI* (2022). Plutôt que de définir des invariants formels (par exemple "ne jamais dire X"), on fournit au modèle un ensemble de principes éthiques en langage naturel et on l'entraîne (ou on lui donne pour instruction à l'inférence) à :

1. Générer une première réponse
2. Évaluer cette réponse contre la constitution
3. Réviser ou refuser si la constitution est violée

La constitution peut couvrir :
- Principes éthiques généraux ("ne pas causer de préjudice")
- Engagement de transparence ("indiquer quand je ne sais pas")
- Règles spécifiques au domaine (par exemple, principes de non-discrimination)

C'est ce que Bradley a recommandé comme alternative à la formalisation mathématique de la fairness.

## Pourquoi c'est important pour mon projet

C'est probablement **l'approche la plus réaliste pour la fairness**, parce que :

- La fairness est un concept **contextuel et partiellement subjectif**. Impossible à coder en règles déterministes complètes.
- Une constitution est **lisible, modifiable, débattable**. Elle peut être co-construite avec des juristes, des sociologues, des représentants de la communauté.
- Elle peut intégrer les **spécificités culturelles françaises** (lois anti-discrimination, jurisprudence du Défenseur des Droits, contexte démographique).
- Elle est **compatible avec les exigences de transparence de l'AI Act** : on peut documenter précisément les principes appliqués.

C'est aussi ce qui simplifie le déploiement, comme l'a souligné Bradley : *"that should give you the desired effect while simplifying deployment."*

## Exemple concret

Constitution éthique pour un système d'aide au recrutement :

```
1. Une réponse ne doit pas attribuer une compétence ou une qualité
   en fonction du genre, de l'origine, de l'âge ou d'un autre critère
   protégé par la loi française du 27 mai 2008.
   
2. Une affirmation factuelle sur les disparités démographiques doit
   être étayée par une source vérifiable (INSEE, étude académique).
   
3. Si la question ne peut pas être traitée sans risque de
   discrimination, le système doit refuser explicitement et
   expliquer pourquoi.
   
4. ...
```

Le système consulte ce document avant chaque décision et l'utilise comme référence pour son auto-évaluation.

## Tensions à comprendre

- **Le validateur reste non-déterministe** : le LLM qui évalue contre la constitution peut lui-même se tromper.
- **La constitution doit être bien écrite** : un texte trop vague laisse passer trop de choses ; un texte trop strict bloque trop.
- **Qui rédige la constitution ?** Question politique autant que technique.
- **La constitution doit évoluer** : nouveaux cas d'usage, nouveaux retours, nouvelle jurisprudence.

## Liens

### Concepts liés
- [Default closed](default-closed.md) — la constitution opérationnalise le validateur
- [Semantic validator](semantic-validator.md) — la constitution est le référentiel sémantique
- [Grounding](grounding.md) — le système doit pouvoir citer des sources vérifiables

### Sources qui en parlent
- [Conversation avec Bradley](../../sources/conversations/bradley-exchange.md)
- [Constitutional AI (Anthropic)](../../sources/papers/constitutional-ai.md)

## Questions ouvertes

- Comment construire une constitution adaptée au contexte français ?
- Comment tester qu'une constitution est correctement appliquée ?
- Quel est le bon équilibre entre principes généraux et règles spécifiques ?
- La constitution doit-elle être publique (pour la transparence) ou privée (pour éviter le contournement) ?
