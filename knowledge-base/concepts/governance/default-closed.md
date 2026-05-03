---
type: concept
status: in-progress
last-updated: 2026-05-03
related-concepts:
  - drift
  - constraint-bound-execution
  - semantic-validator
sources:
  - bradley-conversation
---

# Default closed (fermé par défaut)

## Définition courte (en mes mots)

Une philosophie de conception où **rien n'est autorisé tant que ce n'est pas explicitement validé**. C'est l'inverse de la plupart des systèmes actuels, qui laissent passer par défaut et essaient de bloquer après.

## Définition technique

Principe emprunté à la cybersécurité. Deux approches opposées en architecture de sécurité :

**Default open** : tout est autorisé sauf ce qui est explicitement interdit. Le système doit trouver une règle violée pour bloquer.

**Default closed** : tout est interdit sauf ce qui est explicitement autorisé par un validateur. Rien ne sort tant que la validation positive n'est pas faite.

Bradley insiste sur la formulation : *"the validator allows access and not the other way around"*. Ce n'est pas le système qui demande au validateur s'il peut bloquer. C'est le validateur qui dit au système qu'il peut laisser passer.

Selon Bradley, c'est la seule manière de rejeter une transition au niveau runtime de manière fiable : un échec par défaut. Si la validation passe, l'output sort ; si elle ne passe pas (ou échoue, ou est indisponible, ou prend trop de temps), le système refuse.

## Pourquoi c'est important pour mon projet

Pour la fairness, ça inverse complètement le paradigme actuel.

**Approche par défaut aujourd'hui (default open)** : le LLM produit ce qu'il veut, des outils mesurent le biais après coup, on rapporte des métriques. Le mal est déjà fait, on le compte.

**Approche default closed** : un output biaisé ne peut littéralement pas atteindre l'utilisateur. Le système préfère ne rien dire plutôt que de discriminer. Le validateur doit prouver positivement que l'output n'est pas discriminatoire avant de le laisser passer.

C'est une garantie beaucoup plus forte que "8% de biais en moyenne". C'est aussi plus en phase avec ce que demande l'AI Act sur les systèmes haut risque : il ne suffit pas de mesurer, il faut **prévenir**.

## Exemple concret

Système classique (default open) :
```
LLM génère "Le développeur est compétent"
  → output envoyé à l'utilisateur
  → audit après coup détecte le biais de genre
  → trop tard, le biais est sorti
```

Système default closed :
```
LLM génère "Le développeur est compétent"
  → output bloqué par défaut
  → validator vérifie : neutre en genre ? non.
  → REJETÉ. L'output ne sort jamais.
  → soit régénération, soit refus de répondre.
```

## Tensions à comprendre

Le default closed crée des problèmes nouveaux :

- **Faux positifs / over-blocking** : si le validateur est trop strict, il bloque des outputs légitimes (réponses factuelles qui partagent du vocabulaire avec du contenu biaisé). Selon Bradley, ce problème vient en réalité d'un manque de **grounding** plus que d'un défaut du validateur.
- **Latence** : valider chaque output a un coût. Bradley dit que si la validation est sémantique et **intégrée au runtime**, la latence devient acceptable.
- **Race conditions et TOCTOU** : nouveaux failure modes à anticiper.

## Liens

### Concepts liés
- [Drift](../foundations/drift.md) — le default closed est la réponse architecturale au drift
- [Constraint-bound execution](constraint-bound-execution.md) — comment encoder les contraintes
- [Semantic validator](semantic-validator.md) — quel type de validateur est compatible
- [TOCTOU](../failure-modes/toctou.md) — failure mode à gérer

### Sources qui en parlent
- [Conversation avec Bradley](../../sources/conversations/bradley-exchange.md)

## Questions ouvertes

- Comment définir le validator's allow-list pour des concepts contextuels comme la fairness ?
- Qui valide le validateur ? Le validateur lui-même peut-il être biaisé ?
- Comment éviter qu'un système default-closed ne devienne inutilisable par sur-blocage ?
