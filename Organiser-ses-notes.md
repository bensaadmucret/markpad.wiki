# Organiser ses notes

## Notebooks

Les notebooks sont des dossiers pour tes notes. Ils peuvent être **imbriqués**
(sous-notebooks) pour une arborescence à plusieurs niveaux :

```
📓 Projets
   ↳ 📓 Markpad
   ↳ 📓 Client X
📓 Personnel
📥 Inbox
```

- **Créer** : bouton **+** à côté de « Notebooks » dans la sidebar
- **Renommer / supprimer** : survole le notebook, les actions apparaissent
- **Déplacer une note** : menu déroulant du notebook dans l'en-tête de l'éditeur

### Que se passe-t-il si je supprime un notebook ?

**Tes notes ne sont jamais perdues.** Elles retournent dans l'Inbox, et les
sous-notebooks deviennent des notebooks de premier niveau. Une confirmation
te demande validation avant.

## L'Inbox (boîte de réception)

L'Inbox contient les notes qui ne sont rangées dans **aucun notebook**.

C'est le principe « capturer vite, trier plus tard » : quand tu crées une note
sans choisir de notebook, elle atterrit ici. Le compteur dans la sidebar indique
combien de notes restent à trier.

## Les statuts

Chaque note peut porter un statut, visible par une pastille colorée :

| Statut | Couleur | Usage typique |
|---|---|---|
| 🔵 Active | bleu | note de travail en cours |
| 🟡 En pause | jaune | mise de côté temporairement |
| 🟢 Terminé | vert | travail fini, gardé pour référence |
| 🔴 Abandonné | rouge | abandonné mais conservé |

Change le statut via le chip dans l'en-tête de l'éditeur. Clique un statut
dans la sidebar pour filtrer toutes les notes concernées.

## Les tags

Les tags sont des étiquettes transversales : une note peut en avoir plusieurs,
indépendamment de son notebook. Ajoute-les avec le champ « + tag » dans
l'éditeur, clique un tag dans la sidebar pour filtrer.

**Notebook vs tag ?** Le notebook répond à « où est rangée cette note ? »
(une seule réponse), le tag à « de quoi ça parle ? » (plusieurs réponses
possibles).

## La corbeille

La suppression se fait **en deux temps**, avec confirmation à chaque étape :

1. **🗑 Mettre à la corbeille** — la note disparaît des listes mais reste
   récupérable dans la vue Corbeille
2. **Supprimer définitivement** — depuis la corbeille, effacement total et
   irréversible (sur l'appareil et propagé au serveur)

Depuis la corbeille, tu peux aussi **restaurer** une note — elle retrouve
son notebook d'origine.
