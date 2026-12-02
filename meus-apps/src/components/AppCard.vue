<script setup>
import { ref, computed, watch, onBeforeUnmount } from 'vue'

const props = defineProps({
  app: { type: Object, required: true },
})

const prints = computed(() => props.app.prints ?? [])

// índice do print aberto na janela ampliada (null = fechada)
const aberto = ref(null)

function abrir(i) {
  aberto.value = i
}
function fechar() {
  aberto.value = null
}
function anterior() {
  aberto.value = (aberto.value - 1 + prints.value.length) % prints.value.length
}
function proximo() {
  aberto.value = (aberto.value + 1) % prints.value.length
}

function teclado(e) {
  if (e.key === 'Escape') fechar()
  else if (e.key === 'ArrowLeft') anterior()
  else if (e.key === 'ArrowRight') proximo()
}

// gesto de arrastar no celular
let toqueX = null
function inicioToque(e) {
  toqueX = e.touches[0].clientX
}
function fimToque(e) {
  if (toqueX === null) return
  const dx = e.changedTouches[0].clientX - toqueX
  if (Math.abs(dx) > 50) (dx > 0 ? anterior : proximo)()
  toqueX = null
}

watch(aberto, (valor) => {
  if (valor === null) {
    window.removeEventListener('keydown', teclado)
    document.body.style.overflow = ''
  } else {
    window.addEventListener('keydown', teclado)
    document.body.style.overflow = 'hidden'
  }
})

onBeforeUnmount(fechar)
</script>

<template>
  <article class="card">
    <div class="icone">{{ app.icone }}</div>

    <div class="info">
      <h3>{{ app.nome }}</h3>
      <span class="tag">{{ app.categoria }}</span>
      <p>{{ app.descricao }}</p>
      <small>v{{ app.versao }} • {{ app.tamanho }}</small>
    </div>

    <div v-if="prints.length" class="prints">
      <button
        v-for="(src, i) in prints"
        :key="src"
        type="button"
        class="print-mini"
        :aria-label="`Ampliar tela ${i + 1} de ${app.nome}`"
        @click="abrir(i)"
      >
        <img :src="src" :alt="`Tela ${i + 1} de ${app.nome}`" loading="lazy" />
      </button>
    </div>

    <a v-if="app.android" :href="app.android" class="btn" download>⬇ Baixar para Android</a>
    <a
      v-if="app.ios"
      :href="app.ios"
      class="btn btn-outline"
      target="_blank"
      rel="noopener"
    >
      Ver no iOS
    </a>

    <Teleport to="body">
      <div
        v-if="aberto !== null"
        class="lightbox"
        role="dialog"
        aria-modal="true"
        :aria-label="`Telas de ${app.nome}`"
        @click.self="fechar"
        @touchstart.passive="inicioToque"
        @touchend="fimToque"
      >
        <button type="button" class="lb-fechar" aria-label="Fechar" @click="fechar">✕</button>

        <button
          v-if="prints.length > 1"
          type="button"
          class="lb-seta lb-anterior"
          aria-label="Tela anterior"
          @click="anterior"
        >
          ‹
        </button>

        <figure>
          <img :src="prints[aberto]" :alt="`Tela ${aberto + 1} de ${app.nome}`" />
          <figcaption>{{ app.nome }} • {{ aberto + 1 }} / {{ prints.length }}</figcaption>
        </figure>

        <button
          v-if="prints.length > 1"
          type="button"
          class="lb-seta lb-proximo"
          aria-label="Próxima tela"
          @click="proximo"
        >
          ›
        </button>
      </div>
    </Teleport>
  </article>
</template>
