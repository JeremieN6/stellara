<template>
  <button type="button" :class="buttonClass" @click="open = true">
    <slot />
  </button>

  <Teleport to="body">
    <div
      v-if="open"
      class="fixed inset-0 z-[100] flex items-center justify-center bg-black/70 px-4"
      @click.self="open = false"
    >
      <div class="glass-panel max-w-md space-y-5 p-6 text-sm text-slate-300 sm:p-8">
        <h3 class="font-display text-lg text-white">Avant de continuer</h3>

        <label class="flex items-start gap-3 cursor-pointer">
          <input
            v-model="accepted"
            type="checkbox"
            class="mt-1 h-4 w-4 shrink-0 rounded border-white/30 bg-transparent accent-amber-400"
          >
          <span class="leading-6">
            J'accepte les
            <NuxtLink to="/cgv" target="_blank" class="text-amber-400 underline hover:text-amber-300">CGV</NuxtLink>,
            je demande l'exécution immédiate de ce contenu numérique et je renonce expressément à mon droit
            de rétractation de 14 jours pour cet achat, conformément à l'article L221-28 du Code de la
            consommation.
          </span>
        </label>

        <div class="flex gap-3">
          <button
            type="button"
            class="flex-1 rounded-full border border-white/15 bg-white/5 py-2.5 text-xs font-bold uppercase tracking-[0.16em] text-white transition hover:bg-white/10"
            @click="open = false"
          >
            Annuler
          </button>
          <button
            type="button"
            :disabled="!accepted"
            class="flex-1 rounded-full bg-amber-400 py-2.5 text-xs font-bold uppercase tracking-[0.16em] text-slate-950 transition hover:bg-amber-300 disabled:cursor-not-allowed disabled:opacity-40"
            @click="confirm"
          >
            Continuer vers le paiement
          </button>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<script setup lang="ts">
const props = defineProps<{
  href: string
  newTab?: boolean
  buttonClass?: string
}>()

const open = ref(false)
const accepted = ref(false)

function confirm() {
  if (!accepted.value) return
  if (props.newTab) {
    window.open(props.href, '_blank', 'noopener')
  } else {
    window.location.href = props.href
  }
  open.value = false
  accepted.value = false
}
</script>
