# FAQ

## L'Inbox, c'est quoi ?

La « boîte de réception » des notes sans notebook. Quand tu crées une note
sans la ranger, elle attend là que tu la classes. Voir
[[Organiser ses notes|Organiser-ses-notes]].

## Je peux utiliser l'app sans internet ?

Oui, totalement. Tout est local. La sync reprend automatiquement quand
le réseau revient — tes modifications faites hors ligne sont envoyées.

## Je peux utiliser l'app sans serveur du tout ?

Oui : choisis « continuer hors ligne » à la connexion. Tu pourras toujours
connecter un serveur plus tard via le bouton en bas de la sidebar.

## Que risque une suppression ?

Rien avant confirmation explicite : toute action destructive (note, notebook,
purge) ouvre une boîte de dialogue. Et même supprimée, une note passe d'abord
par la corbeille d'où elle peut être restaurée. Seule la « suppression
définitive » est irréversible — elle est clairement annoncée comme telle.

## Comment changer le statut d'une note ?

Ouvre la note, clique le chip de statut dans l'en-tête de l'éditeur
(à côté du notebook) et choisis : Active, En pause, Terminé ou Abandonné.

## Une note modifiée sur deux appareils hors ligne ?

La version la plus récemment modifiée gagne lors de la sync (last-write-wins).
Conseil : laisse la sync se faire sur un appareil avant de reprendre le travail
sur un autre.

## Où sont stockées mes données ?

- **En local** : une base SQLite gérée par l'application (dossier de données
  applicatives de ton système)
- **Sur le serveur** : un PostgreSQL que tu contrôles si tu auto-héberges —
  aucun service tiers ne voit tes notes
