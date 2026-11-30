# Étude : mocks générés par le backend

Statut : étude, rien n'est implémenté. Document de travail à supprimer ou à transformer en spec.

## Idée

Un backend (HeryJs d'abord, n'importe lequel ensuite) écrit un fichier JSON au format `routes` de shamock. Le front le rejoue avec `installMock`. shamock reste un consommateur de JSON : il ne connaît aucun backend et n'en importe aucun.

Côté HeryJs, voir `heryjs/STUDY-shamock-export.md`.

## Ce que shamock sait déjà faire

- `routes` : clé `METHOD /path`, `?query` canonique, ` #<hash>` par corps de requête, valeur JSON ou `{ $status, $body }`.
- `bodyKey(body)` exporté par `shamock/core` (FNV-1a 32 bits du JSON aux clés triées) : un backend peut calculer les mêmes clés.
- `record: true` et `mock.recorded()` produisent déjà ce format depuis le front.
- `scenarios` pour regrouper des variantes (`empty`, `loggedOut`).
- `unhandled: 'error'` pour signaler une route oubliée par l'export (501).

Conclusion : aucun code n'est nécessaire côté shamock pour démarrer. Un fichier produit par HeryJs se rejoue tel quel.

## Ce qu'il faudrait faire côté shamock

1. **Figer le format comme contrat public.** Une page de doc « Format du fichier de routes », avec règles de clé, canonisation de la query, algorithme de `bodyKey` décrit en clair, valeurs `$status` et `$body`. C'est ce que lira un backend qui veut produire le fichier sans dépendre de shamock.
2. **Un JSON Schema du fichier** (`shamock/routes.schema.json`), pour que le backend valide sa sortie et que l'éditeur complète les clés. Optionnel.
3. **Versionner le format** : si une règle de clé change, c'est une rupture pour tous les producteurs. À noter dans le changelog.
4. **Ne rien ajouter de spécifique à HeryJs.** Pas de moteur `shamock/hery` : les routes statiques et le `#hash` suffisent pour les `POST search/create/update/delete`.

## Points à vérifier

- Le format `scenarios` peut-il venir du même fichier (`{ routes, scenarios }`) ? À trancher pour qu'un export puisse livrer plusieurs variantes d'un coup.
- Le fallback de la clé avec hash vers la clé sans hash couvre les corps non prévus. Le documenter comme « réponse par défaut ».
- Les tailles de fichier : un export complet peut être gros. Garder le chargement simple (`JSON.parse` côté appli), shamock ne lit pas de fichier lui-même.

## Pourquoi c'est mieux que des mocks écrits à la main

- Les réponses suivent le vrai contrat (enveloppe, pagination, erreurs).
- Le fichier se régénère quand l'API change, et le diff montre la rupture.
- `unhandled: 'error'` révèle immédiatement une route absente.
