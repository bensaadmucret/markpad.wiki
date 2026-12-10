# Guide utilisateur

## L'interface en trois colonnes

```
┌────────────┬──────────────┬─────────────────────┐
│  Sidebar   │  Liste des   │      Éditeur        │
│  notebooks │  notes       │      + aperçu       │
│  statuts   │              │                     │
│  tags      │              │                     │
└────────────┴──────────────┴─────────────────────┘
```

1. **Sidebar** (gauche) : navigation — notebooks, statuts, tags, corbeille
2. **Liste** (centre) : les notes de la vue sélectionnée, avec aperçu du contenu
3. **Éditeur** (droite) : le contenu de la note ouverte

## Créer et écrire

1. Clique **+ Nouvelle note** dans la colonne centrale
2. Le titre se saisit dans le champ en haut de l'éditeur
3. Le contenu s'écrit en Markdown — la sauvegarde est **automatique et instantanée**

### L'édition live-stylée

La syntaxe Markdown se met en forme **pendant la frappe** :

| Tu tapes | Tu vois |
|---|---|
| `# Titre` | « Titre » en grand et coloré, le `#` discret |
| `**gras**` | **gras** en gras, les `**` atténués |
| `*italique*` | *italique* en italique |
| `- [ ] tâche` | une case à cocher |

### Les trois modes d'affichage

En haut à droite de l'éditeur :

- **✏️ Éditer** — l'éditeur seul
- **◫ Côte à côte** — éditeur + aperçu rendu simultanément
- **👁 Aperçu** — le rendu final seul

Le passage de l'un à l'autre conserve ton texte et ta position — aucune perte.

## Markdown pris en charge

Titres, **gras**, *italique*, listes, listes de tâches, tableaux, liens,
citations, code inline, et blocs de code avec coloration syntaxique :

````
```python
print("coloré automatiquement")
```
````

## Le pense-bête Markdown

Pas besoin de connaître la syntaxe par cœur : clique le bouton
**? Aide Markdown** en bas à gauche de la sidebar.

Le panneau liste toute la syntaxe par catégories (titres, emphase, listes,
code, liens, tableaux…). Mieux : **clique un élément pour l'insérer
directement dans ta note** à la position du curseur — le texte d'exemple est
présélectionné, tu tapes immédiatement par-dessus.

Sans note ouverte, le panneau sert de simple référence.

## Raccourcis et astuces

- La recherche en haut de la liste filtre les notes de la vue courante
- Pour chercher dans **tout** le contenu de toutes les notes, utilise la
  recherche globale (plein texte, instantanée grâce à SQLite FTS5)
- Survole un notebook dans la sidebar pour le **renommer** (✏️) ou le
  **supprimer** (✕)
