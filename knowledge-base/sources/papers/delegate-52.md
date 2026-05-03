---
type: source
source-type: paper
authors: [Philippe Laban, Tobias Schnabel, Jennifer Neville]
date: 2026
url: https://github.com/microsoft/delegate-52
status: read
last-updated: 2026-05-03
related-concepts:
  - drift
  - non-determinism
  - default-closed
---

# DELEGATE-52 — LLMs Corrupt Your Documents When You Delegate

## Référence

- **Auteurs** : Philippe Laban, Tobias Schnabel, Jennifer Neville (Microsoft Research)
- **Date** : 2026
- **Type** : papier de recherche + benchmark public
- **Repo** : https://github.com/microsoft/delegate-52

## Résumé en 3 phrases

L'étude évalue 19 LLM sur des tâches d'édition documentaire itérative et montre qu'à chaque passage, le modèle corrompt silencieusement le contenu. Les meilleurs modèles (Claude 4.6 Opus, Gemini 3.1 Pro, GPT 5.4) perdent 25% du contenu après 20 itérations ; la moyenne tous modèles confondus monte à 50%. La dégradation est plus forte sur le langage naturel que sur le code, et l'usage agentique d'outils n'aide pas.

## Pourquoi c'est important pour moi

C'est la **preuve empirique** de ce que Bradley dit théoriquement sur le drift. Cette étude :

1. Confirme que l'auto-correction itérative est intrinsèquement dégradante
2. Donne des chiffres précis utilisables en argumentation
3. Montre que les contrats, rapports, contenus RH (langage naturel) sont les plus exposés
4. Renforce l'argument default-closed : mieux vaut bloquer en amont que tenter de réparer en aval

## Points-clés

- 19 modèles testés, dont les frontier models (Claude 4.6 Opus, Gemini 3.1 Pro, GPT 5.4)
- 52 domaines professionnels couverts
- 25% de contenu corrompu après 20 itérations sur les meilleurs modèles
- 50% de dégradation moyenne tous modèles confondus
- Erreurs "sparse but severe" : rares, graves, invisibles à la relecture humaine
- Performance meilleure sur les domaines structurés (Python, DBSchema)
- Performance pire sur le langage naturel (recettes, fiction, contrats)
- L'usage agentique d'outils n'améliore pas la performance
- La sévérité est exacerbée par la taille du document et la longueur de l'interaction

## Citations utiles

> "contemporary LLMs — across sizes and architectures — induce substantial cumulative corruption in documents over iterative delegated interactions, undermining the trust necessary for effective delegation"

## Concepts qui apparaissent

- [Drift](../../concepts/foundations/drift.md) — démonstration empirique
- [Non-déterminisme](../../concepts/foundations/non-determinism.md) — cause sous-jacente

## Mes questions / objections

- L'étude couvre-t-elle des cas avec grounding (RAG) ou seulement délégation directe ?
- Quelle métrique précise est utilisée pour mesurer la "corruption" ?
- Le drift mesuré est-il du même type que le drift en fairness, ou un type différent ?

## Liens vers d'autres sources

- [Conversation avec Bradley](../conversations/bradley-exchange.md) — qui prédit le résultat empirique
