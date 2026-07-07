<script setup lang="ts">
import { computed, ref } from 'vue'
import { useAsyncState } from '@vueuse/core'

type DemoMode = 'success' | 'error'

interface DemoPayload {
  requestId: number
  mode: DemoMode
  title: string
  summary: string
  latencyMs: number
  fetchedAt: string
  highlights: string[]
}

const requestCount = ref(0)

const initialState: DemoPayload = {
  requestId: 0,
  mode: 'success',
  title: 'Prépare la première requête',
  summary: 'La valeur initiale est affichée immédiatement pendant que la promesse démarre en arrière-plan.',
  latencyMs: 0,
  fetchedAt: 'En attente',
  highlights: ['État synchrone', 'Chargement non bloquant', 'Réexécution manuelle'],
}

const loadPayload = async (mode: DemoMode = 'success'): Promise<DemoPayload> => {
  const requestId = ++requestCount.value
  const latencyMs = 850 + Math.floor(Math.random() * 700)

  await new Promise((resolve) => {
    window.setTimeout(resolve, latencyMs)
  })

  if (mode === 'error') {
    throw new Error(`La requête #${requestId} a échoué volontairement.`)
  }

  const fetchedAt = new Intl.DateTimeFormat('fr-FR', {
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit',
  }).format(new Date())

  return {
    requestId,
    mode,
    title: `Réponse prête en ${latencyMs} ms`,
    summary:
      'useAsyncState garde l’UI réactive pendant le chargement et expose un état lisible quand la promesse se résout.',
    latencyMs,
    fetchedAt,
    highlights: [
      'La carte se met à jour sans bloquer le setup',
      'Le bouton de refresh relance la même promesse',
      'L’erreur volontaire montre le chemin de fallback',
    ],
  }
}

const { state, isLoading, isReady, error, execute } = useAsyncState(loadPayload, initialState, {
  immediate: true,
  resetOnExecute: true,
})

const statusLabel = computed(() => {
  if (isLoading.value) return 'Chargement'
  if (error.value) return 'Erreur'
  if (isReady.value) return 'Prêt'
  return 'Initialisation'
})

const statusTone = computed(() => {
  if (isLoading.value) return 'status--loading'
  if (error.value) return 'status--error'
  if (isReady.value) return 'status--ready'
  return 'status--idle'
})

const errorMessage = computed(() => {
  if (!error.value) return ''
  return error.value instanceof Error ? error.value.message : String(error.value)
})

const runSuccess = () => {
  void execute(0, 'success')
}

const runFailure = () => {
  void execute(0, 'error')
}
</script>

<template>
  <main class="shell">
    <section class="hero">
      <div class="hero__copy">
        <p class="eyebrow">Vue 3 + VueUse</p>
        <h1>Démo de <code>useAsyncState</code></h1>
        <p class="lead">
          Cette page montre un chargement asynchrone lisible, une réexécution manuelle, et un
          chemin d’erreur contrôlé, sans dépendre d’une API externe.
        </p>
      </div>

      <div class="hero__status">
        <span :class="['status', statusTone]">{{ statusLabel }}</span>
        <p class="status-copy">
          La promesse est déclenchée au montage, puis relançable avec les boutons ci-dessous.
        </p>
      </div>
    </section>

    <section class="grid">
      <article class="panel panel--primary">
        <div class="panel__header">
          <div>
            <p class="panel__label">État courant</p>
            <h2>{{ state.title }}</h2>
          </div>
          <span class="badge">Requête #{{ state.requestId }}</span>
        </div>

        <p class="panel__summary">{{ state.summary }}</p>

        <dl class="metrics">
          <div>
            <dt>Mode</dt>
            <dd>{{ state.mode }}</dd>
          </div>
          <div>
            <dt>Latence</dt>
            <dd>{{ state.latencyMs }} ms</dd>
          </div>
          <div>
            <dt>Résolu à</dt>
            <dd>{{ state.fetchedAt }}</dd>
          </div>
        </dl>

        <div class="panel__section">
          <p class="panel__label">Points visibles</p>
          <ul class="bullet-list">
            <li v-for="item in state.highlights" :key="item">
              {{ item }}
            </li>
          </ul>
        </div>
      </article>

      <aside class="panel panel--aside">
        <div class="panel__section">
          <p class="panel__label">Contrôles</p>
          <div class="actions">
            <button type="button" class="button button--primary" @click="runSuccess">
              Relancer avec succès
            </button>
            <button type="button" class="button button--secondary" @click="runFailure">
              Relancer en erreur
            </button>
          </div>
        </div>

        <div class="panel__section">
          <p class="panel__label">Fallback</p>
          <p v-if="errorMessage" class="error-box">
            {{ errorMessage }}
          </p>
          <p v-else class="muted">
            Lance une requête en erreur pour voir le message de fallback et l’état de la promesse.
          </p>
        </div>

        <div class="panel__section">
          <p class="panel__label">Ce que ça démontre</p>
          <ul class="check-list">
            <li>UI disponible dès le rendu initial</li>
            <li>État loading, ready et error séparés</li>
            <li>Relance manuelle avec `execute()`</li>
          </ul>
        </div>
      </aside>
    </section>
  </main>
</template>
