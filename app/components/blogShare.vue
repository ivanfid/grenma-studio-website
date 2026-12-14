<script setup>
import { computed, onMounted, ref } from 'vue'

const props = defineProps({
  url: { type: String, required: true },
  title: { type: String, required: true },
  isEN: { type: Boolean, default: false },
  image: { type: String, default: '' }
})

// Telefon: érintőképernyő vagy mobil böngésző-azonosító (iPhone-os Chrome-nál
// a pointer-lekérdezés nem mindig megbízható).
const isMobile = ref(false)
// A rendszer megosztás-menüje — asztali Windowson is létezik, de ott nem kínáljuk.
const nativeShare = ref(false)
const copied = ref(false)
let copiedTimer = null

// A borítóképet előre letöltjük: iOS csak közvetlenül a koppintás után
// engedi a megosztást, egy kattintás utáni letöltés kifuttatná ebből.
let imageFile = null
const canShareImage = ref(false)
const storyHint = ref(false)
const storyGuide = ref(false)

async function preloadImage() {
  try {
    const res = await fetch(props.image)
    if (!res.ok) return
    const blob = await res.blob()
    const file = new File([blob], props.image.split('/').pop(), { type: blob.type || 'image/jpeg' })
    if (navigator.canShare?.({ files: [file] })) {
      imageFile = file
      canShareImage.value = true
    }
  } catch {
    // Ilyenkor az Instagram gomb az útmutatót mutatja.
  }
}

onMounted(() => {
  isMobile.value = window.matchMedia('(pointer: coarse)').matches
    || /iPhone|iPad|iPod|Android/i.test(navigator.userAgent)
  nativeShare.value = isMobile.value && typeof navigator.share === 'function'
  if (nativeShare.value && props.image) preloadImage()
})

const t = computed(() => props.isEN ? {
  label: 'Share:',
  share: 'Share',
  story: 'Instagram story',
  storyHint: 'Link copied – paste it into a Link sticker in your story.',
  guideTitle: 'Share to your Instagram story:',
  guideStep1: 'Open the image, long-press it and save it to Photos.',
  guideStep2: 'Open Instagram and add the image to your story.',
  guideStep3: 'Add a Link sticker – the article link is already copied.',
  openImage: 'Open image',
  openInstagram: 'Open Instagram',
  copy: 'Copy link',
  copied: 'Link copied!'
} : {
  label: 'Oszd meg:',
  share: 'Megosztás',
  story: 'Instagram story',
  storyHint: 'A link a vágólapon van – a story-ban illeszd be egy „Link” matricába.',
  guideTitle: 'Így teheted ki Instagram story-ba:',
  guideStep1: 'Nyisd meg a képet, tartsd lenyomva, és mentsd a Fotókba.',
  guideStep2: 'Nyisd meg az Instagramot, és tedd ki a képet story-ba.',
  guideStep3: 'Adj hozzá „Link” matricát – a cikk linkje már a vágólapon van.',
  openImage: 'Kép megnyitása',
  openInstagram: 'Instagram megnyitása',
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

// Csak kép: az Instagram kép+link együttes megosztásnál gyakran nem jelenik meg
// a menüben. Ahol képet nem lehet megosztani (pl. iPhone-os Chrome), útmutatót mutatunk.
async function shareStory() {
  navigator.clipboard?.writeText(props.url).catch(() => {})
  if (!canShareImage.value) {
    storyGuide.value = !storyGuide.value
    return
  }
  storyHint.value = true
  try {
    await navigator.share({ files: [imageFile] })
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

    <template v-if="isMobile && image">
      <button type="button" :class="pill" @click="shareStory">
        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
          <rect x="3" y="3" width="18" height="18" rx="5" /><circle cx="12" cy="12" r="4" /><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none" />
        </svg>
        {{ t.story }}
      </button>

      <p v-if="storyHint" class="basis-full text-center text-neutral-500 text-sm">{{ t.storyHint }}</p>

      <div v-if="storyGuide" class="basis-full mt-2 p-4 rounded-xl bg-neutral-100 text-sm text-neutral-700 font-body text-left">
        <p class="!font-bold !mb-2">{{ t.guideTitle }}</p>
        <ol class="list-decimal pl-5 space-y-1 !mb-3">
          <li>{{ t.guideStep1 }}</li>
          <li>{{ t.guideStep2 }}</li>
          <li>{{ t.guideStep3 }}</li>
        </ol>
        <div class="flex flex-wrap gap-2">
          <a :href="image" target="_blank" rel="noopener" :class="pill">{{ t.openImage }}</a>
          <a href="instagram://story-camera" :class="pill">{{ t.openInstagram }}</a>
        </div>
      </div>
    </template>

  </div>
</template>
