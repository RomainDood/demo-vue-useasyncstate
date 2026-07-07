# Vue 3 + VueUse `useAsyncState`

Prototype minimal pour montrer comment Vue 3 et VueUse gèrent un état asynchrone non bloquant.

## Objectif

Montrer un chargement asynchrone lisible avec :

- un état initial rendu immédiatement ;
- un chargement en arrière-plan ;
- une réexécution manuelle ;
- un scénario d’erreur contrôlé.

## Versions utilisées

- Vue `3.5.39`
- VueUse `14.3.0`

## Contraintes

- projet Vue 3 avec Vite ;
- un seul exemple centré sur `useAsyncState` ;
- aucune API externe requise ;
- pas de tests ajoutés ;
- TypeScript conservé.

## Lancer le projet

```bash
npm install
npm run dev
npm run build
```

## Ce qu’il faut observer

1. La page affiche un état initial dès le premier rendu.
2. `useAsyncState` remplit la carte principale une fois la promesse résolue.
3. Le bouton de relance déclenche une nouvelle exécution.
4. Le bouton d’erreur affiche le fallback et le message d’exception.

## Documentation

- [Vue 3 guide](https://vuejs.org/guide/introduction.html)
- [VueUse `useAsyncState`](https://vueuse.org/useAsyncState)
