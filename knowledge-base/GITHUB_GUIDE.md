# Guide GitHub — comment utiliser ce repo en pratique

## Étape 1 — Initialiser le repo

```bash
# Sur ton ordinateur, dans le dossier où tu veux ta KB
git init kb-fairness-llm
cd kb-fairness-llm

# Copier le contenu de cette structure dedans
# (ou décompresser l'archive)

git add .
git commit -m "init: structure de la knowledge base"
```

## Étape 2 — Créer le repo sur GitHub

1. Aller sur https://github.com/new
2. Nom : `kb-fairness-llm` (ou ce que tu veux)
3. **Privé** (au moins au début, le temps que ce soit présentable)
4. Ne pas initialiser avec README (tu as déjà le tien)

Puis :

```bash
git remote add origin git@github.com:<ton-username>/kb-fairness-llm.git
git branch -M main
git push -u origin main
```

## Étape 3 — Workflow quotidien

### Pour ajouter une nouvelle source
1. Créer le fichier dans `sources/papers/` (ou autre)
2. Copier le template `_templates/source.md`
3. Remplir au minimum : titre, auteur, résumé en 3 phrases
4. Commit : `git commit -m "add source: <titre>"`

### Pour ajouter un concept
1. Créer le fichier dans `concepts/<sous-dossier>/`
2. Copier le template `_templates/concept.md`
3. Remplir : définition courte, technique, importance, liens
4. Commit : `git commit -m "add concept: <nom>"`

### Pour mettre à jour un concept existant
1. Éditer le fichier
2. Mettre à jour `last-updated` en tête
3. Commit : `git commit -m "update <concept>: <ce-qui-a-changé>"`

## Étape 4 — Organiser les liens

Dans GitHub, les liens markdown vers d'autres fichiers du repo fonctionnent automatiquement. Format à utiliser :

```markdown
[Texte du lien](../concepts/foundations/drift.md)
```

Toujours en chemin **relatif**, pour que ça marche aussi en local.

## Étape 5 — Recherche

Sur GitHub, la barre de recherche en haut du repo permet la recherche full-text dans tous les fichiers. C'est ton moteur de recherche personnel.

En local, n'importe quel éditeur (VS Code, Sublime, etc.) propose une recherche dans tous les fichiers (Ctrl+Shift+F).

## Étape 6 — Bonnes pratiques

### Convention de nommage
- Fichiers en `kebab-case-anglais.md`
- Dossiers en `kebab-case`
- Tags YAML en kebab-case aussi

### Convention de commit
- `add: <type> <nom>` pour création (ex : `add: concept toctou`)
- `update: <nom> — <changement>` pour mise à jour
- `link: <a> ↔ <b>` pour ajout de liens entre notes
- `restructure: <zone>` pour réorganisation
- `note: <observation>` pour ajout dans une note existante

### Fréquence de commit
- Un commit par session de travail au minimum
- Ne pas attendre d'avoir 10 changements pour commit
- Le but : pouvoir revoir ton historique d'apprentissage plus tard

### Branches
Pour des notes personnelles, pas besoin de branches. Travaille sur main.
Si tu veux explorer une réorganisation lourde sans casser, fais une branche `restructure-experiment` puis merge ou jette.

## Étape 7 — Hygiène mensuelle

Une fois par mois, prends 30 minutes pour :
1. Relire la liste des concepts : tous bien liés entre eux ?
2. Vérifier les notes en `status: draft` qui traînent : compléter ou supprimer
3. Mettre à jour `project/vision.md` avec l'état actuel
4. Identifier les "trous" : concepts mentionnés mais sans note encore créée

## Si tu veux aller plus loin

- **Obsidian** peut ouvrir un dossier markdown comme ce repo et te donne des liens bidirectionnels visuels. Tu peux utiliser Obsidian en local pour la navigation, et garder GitHub pour la sauvegarde et le versionning.
- **GitHub Pages** peut publier ton repo comme site web statique si un jour tu veux le rendre public.
- **GitHub Actions** peut générer automatiquement un index, vérifier les liens cassés, etc.

Mais commence simple. Toutes ces options viendront naturellement quand tu en auras besoin.
