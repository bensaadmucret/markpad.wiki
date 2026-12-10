# Synchronisation

## Le principe : offline-first

Toutes tes notes vivent **d'abord sur ta machine** (base SQLite locale).
L'application est 100 % fonctionnelle sans réseau — écriture, recherche,
organisation.

La synchronisation avec le serveur se fait en arrière-plan, toutes les
30 secondes, dès qu'une connexion est disponible :

```
Tes modifications ──push──► Serveur cloud ──pull──► Autres appareils
```

## Ce qui est synchronisé

Tout : notes (contenu, titre, tags, statut), notebooks, suppressions.

## Garanties de cohérence

- **Sync incrémentale** : seules les modifications depuis la dernière sync
  transitent (delta par horodatage)
- **Conflits** : la version la plus récente gagne (last-write-wins)
- **Pas de perte pendant la sync** : si tu modifies une note pendant que la
  sync tourne, ta modification n'est jamais écrasée — elle repart au cycle
  suivant
- **Suppressions définitives propagées** : une note purgée ne « ressuscite »
  jamais au détour d'une sync (système de tombstones)

## Connexion

Au premier lancement — ou via le bouton en bas de la sidebar — renseigne :

- **Serveur** : l'URL de ton serveur de sync (ex. `http://localhost:4000`
  ou ton serveur hébergé)
- **Email / mot de passe** : crée un compte ou connecte-toi

Les mots de passe sont hashés avec **argon2** côté serveur, l'authentification
utilise des jetons JWT.

## Héberger son propre serveur

Le serveur de sync est open source et inclus dans le dépôt (`server/`).
Il te faut juste un PostgreSQL — par exemple **Neon** (gratuit, serverless) :

1. Crée un projet sur [neon.tech](https://neon.tech) et copie l'URL de connexion
2. Configure le serveur :

```sh
cd server
cp .env.example .env
# DATABASE_URL=<ton URL Neon>
# JWT_SECRET=<une longue chaîne aléatoire>
cargo run --release
```

3. Les tables se créent automatiquement au premier démarrage
4. Dans l'app, pointe vers l'URL publique de ton serveur
