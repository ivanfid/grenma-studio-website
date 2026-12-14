<script setup>
import { computed, onMounted, ref } from 'vue'

const props = defineProps({
  url: { type: String, required: true },
  title: { type: String, required: true },
  isEN: { type: Boolean, default: false }
})

// Telefonon a rendszer megosztás-menüjét kínáljuk (asztali Windowson is létezik,
// de ott nem). A telefont böngésző-azonosítóból is felismerjük, mert iPhone-os
// Chrome-nál a pointer-lekérdezés nem mindig megbízható.
const nativeShare = ref(false)
const copied = ref(false)
let copiedTimer = null

onMounted(() => {
  const isMobile = window.matchMedia('(pointer: coarse)').matches
    || /iPhone|iPad|iPod|Android/i.test(navigator.userAgent)
  nativeShare.value = isMobile && typeof navigator.share === 'function'
})

const t = computed(() => props.isEN ? {
  label: 'Share:',
  share: 'Share',
  copy: 'Copy link',
  copied: 'Link copied!'
} : {
  label: 'Oszd meg:',
  share: 'Megosztás',
  copy: 'Link másolása',
  copied: 'Link másolva!'
})

const facebookUrl = computed(() => `https://www.facebook.com/sharer/sharer.php?u=${encodeURIComponent(props.url)}`)

// Csak link: így a Messenger/WhatsApp/Facebook a cikk kártyáját mutatja.
async function shareNative() {
  try {
    await navigator.share({ title: props.title, url: props.url })
  } catch {
    // A felhasználó bezárta a menüt — nincs teendő.
  }
}

async function copyLink() {
  try {
    await navigator.clipboard.writeText(props.url)
  } catch {
    window.prompt(t.value.copy, props.url)
    return
  }
  copied.value = true
  clearTimeout(copiedTimer)
  copiedTimer = setTimeout(() => { copied.value = false }, 2000)
}

const pill = 'inline-flex items-center gap-2 h-10 px-4 rounded-full bg-brand-dark hover:bg-brand text-white text-sm font-semibold tracking-wide transition'
</script>

<template>
  <div class="flex flex-wrap items-center justify-center gap-3 mt-6 font-prompt">

    <button v-if="nativeShare" type="button" :class="pill" @click="shareNative">
      <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M4 12v8a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-8" /><path d="M16 6l-4-4-4 4" /><path d="M12 2v13" />
      </svg>
      {{ t.share }}
    </button>

    <template v-else>
      <span class="text-neutral-500 text-sm">{{ t.label }}</span>

      <a
          :href="facebookUrl"
          target="_blank"
          rel="noopener"
          aria-label="Facebook"
          class="w-10 h-10 inline-flex items-center justify-center rounded-full bg-brand-dark hover:bg-brand text-white transition"
      >
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
          <path d="M13.5 21v-7.5h2.5l.4-3h-2.9V8.6c0-.9.3-1.5 1.5-1.5h1.5V4.4c-.3 0-1.2-.1-2.2-.1-2.2 0-3.8 1.4-3.8 3.9v2.3H8v3h2.5V21h3z" />
        </svg>
      </a>

      <button type="button" :class="pill" @click="copyLink">
        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M10 13a5 5 0 0 0 7.5.5l3-3a5 5 0 0 0-7-7l-1.7 1.7" /><path d="M14 11a5 5 0 0 0-7.5-.5l-3 3a5 5 0 0 0 7 7l1.7-1.7" />
        </svg>
        {{ copied ? t.copied : t.copy }}
      </button>
    </template>

  </div>
</template>
