# Plan d'apprentissage : Fairness, gouvernance et audit des LLM

> Document de synthèse construit à partir des échanges avec Bradley et de la recherche associée.
> Objectif : comprendre en profondeur le sujet pour pouvoir construire un système d'audit de fairness pour LLM, dans le cadre de l'EU AI Act.

---

## Partie 1 — Synthèse des concepts déjà rencontrés

Cette partie regroupe tout ce qui a été discuté dans les échanges avec Bradley. Elle te sert de référence quand tu butes sur un terme.

### 1.1 Le problème de fond : non-déterminisme

Un LLM ne donne pas deux fois la même réponse à la même question. Au moment de générer chaque mot, il tire au sort parmi plusieurs candidats probables (température, top-k, top-p sont les paramètres qui contrôlent ce tirage). Conséquence : impossible de garantir un comportement par simple test, parce que le test suivant peut donner un résultat différent.

C'est l'ennemi numéro un de tout système de gouvernance. Tout le reste découle de là.

### 1.2 Drift (la dérive)

Le drift est le glissement progressif entre l'intention initiale et le comportement réel du système. Trois formes :
- Drift entre intention et exécution (le modèle dévie de la consigne au fil du temps)
- Drift dans les chaînes multi-étapes (chaque étape introduit un petit écart, l'écart final est grand)
- Drift silencieux (le système viole une intention sans déclencher d'erreur formelle)

Bradley dit que dans tous les cas où on lui a demandé de l'aide, le drift non-maîtrisé était la cause racine.

### 1.3 Default closed (fermé par défaut)

Principe de sécurité emprunté à la cybersécurité. Deux philosophies opposées :
- Default open : tout est autorisé sauf ce qui est interdit. C'est le modèle de la plupart des outils de fairness actuels (on génère, puis on mesure le biais).
- Default closed : tout est interdit sauf ce qui est explicitement validé. Rien ne sort tant qu'un validateur n'a pas prouvé que c'est OK.

Bradley insiste sur la formulation : "the validator allows access and not the other way around" — ce n'est pas le système qui demande au validateur s'il peut bloquer, c'est le validateur qui dit au système qu'il peut laisser passer.

### 1.4 Constraint-bound execution

Au lieu de demander au LLM de respecter une règle via le prompt (qui est non-fiable parce que non-déterministe), on encode la règle directement dans le runtime. Le système ne *peut pas* la violer techniquement. C'est plus fort que l'alignement par prompt.

### 1.5 Auditabilité et replayability

Quand le système échoue, on doit pouvoir reconstituer exactement ce qui s'est passé : quelle entrée, quelles décisions intermédiaires, quel chemin. Pour un système non-déterministe, cela signifie logguer l'état complet (seed, contexte, étapes, validateurs appelés), pas juste le résultat. Bradley parle de "systems that log everything but prove nothing" pour critiquer les logs qui décrivent sans démontrer.

### 1.6 Auto-correction vs blocage en amont

Bradley dit que l'auto-correction est possible mais difficile, et qu'il est beaucoup plus simple de bloquer en amont. C'est confirmé par DELEGATE-52 : à chaque itération de correction, le LLM dégrade le contenu de 1 à 2,5% — sur 20 itérations, on perd 25% du document même chez les meilleurs modèles.

### 1.7 Les trois pivots de la dernière réponse de Bradley

**Pivot 1 — Validation sémantique dans le runtime.** Si la validation sémantique est intégrée au runtime (pas appelée en externe), la latence devient acceptable. Mais ça introduit des race conditions et le problème TOCTOU (Time-Of-Check / Time-Of-Use : ce qui est validé à T1 peut avoir changé à T2).

**Pivot 2 — Le grounding règle les faux positifs.** Le faux positif factuel ("le système bloque une réponse vraie parce qu'elle utilise certains mots") n'est pas un défaut du validateur, c'est un défaut de grounding du modèle. Solution : donner au système un corpus de référence ou un accès web restreint pour qu'il puisse vérifier ses affirmations.

**Pivot 3 — Constitution éthique au lieu d'invariants formels.** Plutôt que d'essayer de formaliser mathématiquement la fairness, on rédige un document de principes éthiques et on oblige le système à s'y référer. C'est exactement l'approche Constitutional AI développée par Anthropic.

---

## Partie 2 — La carte complète des concepts à maîtriser

Cette partie liste, par bloc thématique, tout ce que tu dois comprendre pour avoir une vision complète du domaine. Pour chaque concept, je donne une question de contrôle : si tu peux y répondre clairement, tu maîtrises.

### Bloc A — Fondations LLM

**A1. Comment un LLM génère du texte (sampling, température, top-k, top-p, seed)**
Question de contrôle : pourquoi un LLM avec température 0 n'est-il quand même pas totalement déterministe en pratique ?

**A2. Architecture transformer (au moins le concept d'attention et de contexte)**
Question de contrôle : pourquoi un LLM "oublie" le début d'une longue conversation ?

**A3. Le concept de fenêtre de contexte et ses limites**
Question de contrôle : que se passe-t-il quand le contexte dépasse la fenêtre ?

**A4. Différence entre fine-tuning, RLHF, DPO, et prompting**
Question de contrôle : si tu veux modifier le comportement d'un LLM, dans quel ordre faut-il essayer ces techniques ?

### Bloc B — Sources et nature des biais

**B1. Biais dans les données d'entraînement (sous-représentation, stéréotypes culturels)**
Question de contrôle : pourquoi un LLM entraîné principalement sur des textes anglophones américains importe-t-il des biais culturels en France ?

**B2. Biais d'amplification (le modèle amplifie les biais des données)**
Question de contrôle : pourquoi le résultat est-il plus biaisé que les données ?

**B3. Biais émergents (apparus pendant le RLHF / l'alignement)**
Question de contrôle : comment l'alignement peut-il créer de nouveaux biais alors qu'il vise à en réduire ?

**B4. Biais d'échantillonnage à l'inférence (lié au non-déterminisme)**
Question de contrôle : si je teste 100 fois la même question, comment évaluer le biais sur la distribution des réponses ?

### Bloc C — Métriques et évaluation de la fairness

**C1. Notions classiques de fairness en ML : demographic parity, equalized odds, equal opportunity**
Question de contrôle : pourquoi ces trois métriques sont-elles mathématiquement incompatibles entre elles ?

**C2. Métriques spécifiques aux LLM : StereoSet, CrowS-Pairs, BBQ, BOLD**
Question de contrôle : qu'est-ce que ces benchmarks mesurent exactement, et que ratent-ils ?

**C3. Le problème de la mesure pour des concepts subjectifs**
Question de contrôle : comment mesurer "fair" quand la définition dépend du contexte culturel ?

**C4. Métriques de calibration et d'incertitude**
Question de contrôle : comment savoir quand un LLM "ne sait pas" plutôt que quand il invente ?

### Bloc D — Architectures de gouvernance

**D1. RAG (Retrieval-Augmented Generation)**
Question de contrôle : comment le RAG réduit-il les hallucinations, et quelles sont ses propres failles ?

**D2. Constitutional AI (Anthropic)**
Question de contrôle : qu'est-ce qu'un principe constitutionnel et comment le système y "obéit" sans qu'il soit codé en dur ?

**D3. Guardrails et systèmes de modération (NeMo Guardrails, Llama Guard, etc.)**
Question de contrôle : quelle est la différence entre un guardrail au niveau prompt, au niveau output, et au niveau exécution ?

**D4. Default-closed runtime (l'approche Bradley)**
Question de contrôle : comment construire un validateur qui autorise par défaut rien ?

**D5. Multi-agent debate, self-consistency, chain of verification**
Question de contrôle : pourquoi faire débattre plusieurs modèles peut-il améliorer la qualité — ou la dégrader ?

### Bloc E — Problèmes systémiques et failure modes

**E1. Race conditions et TOCTOU dans les systèmes agentiques**
Question de contrôle : peux-tu donner un exemple concret de TOCTOU dans un système qui valide la fairness ?

**E2. Document corruption (DELEGATE-52)**
Question de contrôle : pourquoi le drift est-il pire sur le langage naturel que sur le code ?

**E3. Sycophantie (le modèle approuve l'utilisateur même s'il a tort)**
Question de contrôle : comment la sycophantie pose-t-elle problème dans un contexte d'audit ?

**E4. Prompt injection et jailbreaks**
Question de contrôle : comment un attaquant peut-il contourner un validateur sémantique ?

### Bloc F — Réglementation

**F1. EU AI Act — structure générale (interdictions, haut risque, transparence, GPAI)**
Question de contrôle : un système RH utilisant un LLM, est-il forcément haut risque ? Sous quelles conditions ?

**F2. Article 10 (qualité des données) et Article 15 (précision, robustesse, cybersécurité)**
Question de contrôle : que doit prouver le fournisseur d'un système haut risque sur ses données et sa robustesse ?

**F3. Obligations de documentation et d'audit (Annexe IV)**
Question de contrôle : qu'est-ce qu'une "Fundamental Rights Impact Assessment" et qui doit la faire ?

**F4. GDPR et son intersection avec l'AI Act**
Question de contrôle : un LLM qui traite des données personnelles d'embauche, sous quel(s) cadre(s) tombe-t-il ?

**F5. Le rôle de la CNIL en France et de l'AI Office au niveau européen**
Question de contrôle : qui sanctionne quoi, et comment se fait la coordination ?

### Bloc G — Spécificités du contexte français

**G1. Distribution shift démographique entre données d'entraînement et population française**
Question de contrôle : comment quantifier ce décalage ?

**G2. Cadre français spécifique sur la non-discrimination (loi de 2008, défenseur des droits)**
Question de contrôle : qu'est-ce que le testing algorithmique tel que pratiqué par le Défenseur des Droits ?

---

## Partie 3 — Plan d'apprentissage en 6 phases

Tu ne peux pas tout apprendre en parallèle. Voici un ordre qui permet à chaque étape de s'appuyer sur la précédente.

### Phase 1 — Fondations LLM (1 à 2 semaines)

Objectif : ne plus jamais être bloquée par un terme technique sur les LLM eux-mêmes.

À couvrir : Bloc A en entier.

Ressources recommandées :
- *3Blue1Brown* sur YouTube : sa série sur les transformers est la meilleure introduction visuelle
- *The Illustrated Transformer* (Jay Alammar) : article de référence en ligne
- *Hugging Face NLP Course* : gratuit, pratique, en ligne
- Documentation OpenAI sur les paramètres de génération (température, top-p, etc.)

Livrable personnel : écris une page qui explique à un ami non-technique pourquoi un LLM hallucine.

### Phase 2 — Comprendre les biais avant de comprendre la gouvernance (1 à 2 semaines)

Objectif : savoir d'où viennent les biais avant de chercher à les corriger.

À couvrir : Bloc B en entier, et C1 (les métriques classiques de fairness en ML).

Ressources recommandées :
- *Fairness and Machine Learning* (Barocas, Hardt, Narayanan) — livre gratuit en ligne, référence académique
- Le papier original *Stochastic Parrots* (Bender, Gebru et al., 2021)
- Papiers sur les benchmarks BBQ, CrowS-Pairs, StereoSet (résumés sur Papers with Code suffisent au début)

Livrable personnel : prends un cas concret (par exemple : un LLM qui rédige des descriptifs de poste) et liste les sources de biais possibles, étape par étape.

### Phase 3 — Métriques et évaluation (2 semaines)

Objectif : savoir mesurer un biais avant de chercher à le corriger.

À couvrir : Bloc C (en entier, en s'appuyant sur la phase 2).

Ressources recommandées :
- *Holistic Evaluation of Language Models* (HELM, Stanford CRFM)
- Blog posts d'Hugging Face sur l'évaluation de la fairness
- Le tooling : Fairlearn (Microsoft), AIF360 (IBM)

Livrable personnel : prends un LLM open-source, fais-le générer 100 descriptifs de poste, mesure une métrique simple de biais de genre, écris ce que tu observes et ce que la métrique rate.

### Phase 4 — Architectures de gouvernance (3 semaines)

Objectif : connaître l'éventail des approches existantes pour pouvoir les comparer.

À couvrir : Bloc D en entier.

Ressources recommandées :
- *Constitutional AI* (Anthropic, 2022 puis versions ultérieures)
- *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (Lewis et al., 2020) — papier RAG original
- Documentation de NeMo Guardrails (NVIDIA) et Llama Guard (Meta)
- Le papier DELEGATE-52 (Microsoft, 2026) — déjà référencé
- Les papiers Cross-Context Review et Drift No More (déjà sortis dans la recherche que j'ai faite)

Livrable personnel : produis un tableau comparatif des architectures, avec colonnes "force / faiblesse / cas d'usage / coût d'implémentation".

### Phase 5 — Failure modes et sécurité (2 semaines)

Objectif : savoir comment ces systèmes cassent, et donc comment les concevoir robustes.

À couvrir : Bloc E en entier.

Ressources recommandées :
- *OWASP Top 10 for LLM Applications*
- Blog posts de Simon Willison sur prompt injection
- Le concept TOCTOU dans la littérature classique de cybersécurité (livre *Computer Security: Art and Science*)
- Papiers récents sur la sycophantie (Anthropic, 2023)

Livrable personnel : pour le système que tu veux construire, liste 10 manières dont il peut échouer silencieusement.

### Phase 6 — Réglementation (3 à 4 semaines, en parallèle des autres phases si possible)

Objectif : pouvoir traduire une exigence légale en exigence technique.

À couvrir : Bloc F et Bloc G.

Ressources recommandées :
- Texte officiel de l'AI Act (en anglais, version finale) — au moins lire les articles 6, 9, 10, 13, 14, 15
- *EU AI Act Compliance Checker* (futureoflife.org) pour s'orienter
- Publications de la CNIL sur l'IA (très accessibles en français)
- Rapports du Défenseur des Droits sur la discrimination algorithmique

Livrable personnel : pour ton système d'audit fairness, écris un mapping article AI Act → exigence technique → preuve à fournir.

---

## Partie 4 — Le canevas conceptuel de ton projet (état actuel)

À chaque évolution de ton projet, tu pourras revenir ici et mettre à jour. Voici l'état après les échanges avec Bradley.

**Vision (avant Bradley)** : un système qui audite les LLM sur la fairness, leur donne un score, et corrige automatiquement.

**Vision (après Bradley, version 1)** : un système default-closed qui valide chaque output contre des critères de fairness avant de le laisser sortir, plutôt que de corriger après.

**Vision (après Bradley, version 2)** : un système default-closed dont le validateur est sémantique, intégré au runtime, et opère en s'appuyant sur (a) une constitution éthique documentée, (b) un grounding factuel via corpus ou accès web restreint. La fairness n'est plus un invariant à formaliser, c'est un principe à interpréter en contexte.

**Questions encore ouvertes** :
- Comment résoudre concrètement le problème TOCTOU dans le runtime ?
- Comment rédiger une constitution éthique qui soit à la fois opérationnelle et culturellement adaptée à la France ?
- Comment générer la preuve d'audit exigée par l'AI Act sur un système où la décision finale est interprétative ?
- Qui valide le validateur ?

**Tensions à garder en tête** :
- Plus le validateur est sophistiqué, plus il est lui-même non-déterministe.
- Plus le système bloque, plus le risque d'over-blocking est élevé (suppression de contenu factuel légitime).
- Plus on automatise, plus on construit une dépendance à un système qu'on ne sait pas auditer en profondeur.

---

## Partie 5 — Ressources transverses à garder sous la main

**Communautés et veille**
- arXiv cs.CL (LLM, fairness)
- Anthropic Research, OpenAI Research, DeepMind Safety, Microsoft Research blogs
- Blog d'Hugging Face
- AI Snake Oil (Narayanan et Kapoor) pour la critique épistémologique
- Actualités CNIL, AI Office européen

**Outils techniques**
- Fairlearn (Microsoft) pour la fairness ML classique
- Hugging Face evaluate library pour les benchmarks
- LangChain, LlamaIndex pour le RAG
- NeMo Guardrails, Llama Guard pour les guardrails
- DELEGATE-52 sur GitHub (Microsoft) pour reproduire le benchmark

**Lectures fondatrices recommandées (par ordre de priorité)**
1. *Fairness and Machine Learning* — Barocas, Hardt, Narayanan
2. *Constitutional AI* — Anthropic
3. AI Act texte officiel, articles 6, 9, 10, 13, 14, 15
4. *Stochastic Parrots* — Bender et al.
5. *On the Dangers of Stochastic Parrots* — même équipe, complément
6. *DELEGATE-52* — Microsoft Research

---

## Comment utiliser ce document

Imprime-le ou garde-le ouvert. Coche les questions de contrôle au fur et à mesure. Reviens régulièrement sur la Partie 4 (canevas du projet) pour la mettre à jour à chaque conversation avec Bradley ou avec d'autres experts. La Partie 1 est ta référence rapide, la Partie 2 est ta carte du territoire, la Partie 3 est ton itinéraire.

Tu n'as pas besoin de tout maîtriser à fond. L'objectif est d'avoir une compréhension solide des Phases 1 à 4, et une compréhension fonctionnelle des Phases 5 et 6. La maîtrise approfondie viendra avec la pratique sur ton projet.
