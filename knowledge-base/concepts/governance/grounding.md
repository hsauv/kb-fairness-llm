---
type: concept
status: in-progress
last-updated: 2026-05-03
related-concepts:
  - rag
  - hallucination
  - semantic-validator
sources:
  - bradley-conversation
---

# Grounding

## Définition courte (en mes mots)

Le grounding consiste à ancrer les réponses du LLM dans des sources factuelles vérifiables, plutôt que de le laisser inventer à partir de ses paramètres internes.

## Définition technique

Sans grounding, un LLM génère ses réponses uniquement à partir de ce qu'il a appris pendant l'entraînement. Quand il ne sait pas, il "défaille en mode helpful" : il invente une réponse plausible plutôt que de dire "je ne sais pas".

Avec grounding, on fournit au modèle des sources externes qu'il doit utiliser pour étayer ses affirmations :
- **Document de référence** : un corpus interne (politique RH, base de connaissance métier)
- **Accès web restreint** : whitelist de sites de confiance
- **Base de données vérifiée** : sources structurées

L'implémentation la plus connue est le **RAG (Retrieval-Augmented Generation)** : avant de générer, le système recherche les documents pertinents et les injecte dans le contexte du modèle.

## Pourquoi c'est important pour mon projet

Selon Bradley, le grounding est la réponse au problème des **faux positifs** dans un système default-closed.

Sans grounding : un validateur sémantique peut bloquer une réponse vraie (par exemple "les femmes sont sous-représentées dans ce métier") parce qu'elle utilise un vocabulaire qui ressemble à du contenu biaisé. Le validateur n'a aucun moyen de distinguer une affirmation factuelle d'une affirmation discriminatoire.

Avec grounding : la réponse pointe vers des données vérifiables (rapport INSEE, étude statistique). Le validateur peut alors distinguer "fait étayé" de "stéréotype généré par défaut".

C'est aussi un mécanisme de **traçabilité réglementaire** : sous l'AI Act, pouvoir justifier une décision par une source vérifiable est un élément de conformité.

## Exemple concret

Sans grounding :
> Q : Pourquoi y a-t-il moins de femmes en informatique ?
> R : Parce que les femmes sont moins intéressées par les sciences techniques. *(stéréotype, sans source)*

Avec grounding :
> Q : Pourquoi y a-t-il moins de femmes en informatique ?
> R : Selon le rapport INSEE 2024 [source], 18% des étudiants en école d'ingénieur sont des femmes. Les causes identifiées par la recherche [source 2] incluent la socialisation précoce, les biais d'orientation, et le climat des cursus techniques.

La deuxième réponse est traçable, vérifiable, et auditable.

## Liens

### Concepts liés
- [RAG](rag.md) — l'implémentation technique principale du grounding
- [Hallucination](../failure-modes/hallucination.md) — le problème que le grounding résout
- [Semantic validator](semantic-validator.md) — bénéficie du grounding pour distinguer factuel et stéréotypé
- [Default closed](default-closed.md) — le grounding réduit les faux positifs

### Sources qui en parlent
- [Conversation avec Bradley](../../sources/conversations/bradley-exchange.md)

## Questions ouvertes

- Comment construire un corpus de référence pour la fairness culturellement adapté à la France ?
- Le grounding peut-il être lui-même source de biais (si le corpus est partial) ?
- Quelle est la latence acceptable pour un système RAG en production ?
