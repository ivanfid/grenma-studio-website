
<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const isEN = computed(() => route.path.startsWith('/en'))
// Minden oldal a saját címére mutasson (ezt olvassa a Facebook és a Google is);
// perjellel, mert a szerver arra irányít, és a sitemap is így listáz.
const pageUrl = computed(() => 'https://grenmastudio.hu' + route.path.replace(/\/?$/, '/'))

useSeoMeta({
  ogImage: 'https://grenmastudio.hu/images/og-image.jpg',
  ogUrl: pageUrl,
  ogType: 'website',

  twitterCard: 'summary_large_image',
  twitterImage: 'https://grenmastudio.hu/images/og-image.jpg'
})

useHead({
  htmlAttrs: {
    lang: computed(() => isEN.value ? 'en' : 'hu')
  },
  link: [
    {
      rel: 'canonical',
      href: pageUrl
    },
    {
      rel: 'stylesheet',
      href: 'https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css'
    }
  ]
})

// PhotoSwipe CSS
import 'photoswipe/style.css'
</script>


<template>
  <div class="font-body font-normal">
    <Header />

    <NuxtLayout>
      <NuxtPage keepalive />
    </NuxtLayout>

    <Footer />

    <CookieBanner />
  </div>
</template>

<style>
/* GLOBAL HEADINGS  */
h1 {
  @apply font-prompt font-bold uppercase text-[48px] leading-[52px] tracking-[0.2px] text-[#404040] mb-10;
}
h2 {
  @apply font-prompt font-bold uppercase text-[36px] leading-[40px] tracking-[0.2px] text-[#404040] mb-8;
}
h3 {
  @apply font-prompt font-bold uppercase text-[28px] leading-[32px] tracking-[0.2px] text-[#404040] mb-6;
}
p {
  @apply text-lg leading-relaxed text-[#404040] mb-6 text-left
  md:leading-8 md:text-neutral-600 md:mb-5;
}

/* Two-line H2 structure */
h1 span:first-child,
h3 span:first-child {
  @apply block font-normal;
}

h1 span:last-child,
h3 span:last-child {
  @apply block mt-2 font-bold;
}
</style>