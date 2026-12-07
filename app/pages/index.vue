<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Utility Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const businessName = computed(() => cleanString(b.value?.title) || 'Dental Clinic')
const businessAddress = computed(() => cleanString(b.value?.address))

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${businessName.value} | Dental Clinic in Karachi`,
})

useSeoMeta({
  title: `${businessName.value} | Dental Clinic in Karachi`,
  description: `Professional dental care at ${businessName.value}. Providing quality dental services in Karachi with a focus on patient comfort and professional care.`,
  ogTitle: `${businessName.value} | Dental Clinic in Karachi`,
  ogDescription: `Professional dental care at ${businessName.value}. Providing quality dental services in Karachi with a focus on patient comfort and professional care.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value} | Dental Clinic in Karachi`,
  twitterDescription: `Professional dental care at ${businessName.value}. Providing quality dental services in Karachi with a focus on patient comfort and professional care.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

const navOpen = ref(false)
const today = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 [--brand:#0ea5e9] [--brand-dark:#0284c7] [--brand-soft:#f0f9ff] [--brand-ink:#0369a1]">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="mx-auto max-w-7xl px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ businessName }}</a>
        
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand-ink)">About</a>
          <a href="#reviews" class="hover:text-(--brand-ink)">Reviews</a>
          <a href="#location" class="hover:text-(--brand-ink)">Location</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white rounded-lg hover:bg-(--brand-dark) transition">Contact</a>
        </div>

        <button class="md:hidden p-2" @click="navOpen = !navOpen" aria-label="Toggle menu" :aria-expanded="navOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav -->
      <div v-if="navOpen" class="md:hidden absolute w-full bg-white border-b p-4 flex flex-col gap-4 shadow-xl">
        <a href="#about" @click="navOpen = false" class="py-2">About</a>
        <a href="#reviews" @click="navOpen = false" class="py-2">Reviews</a>
        <a href="#location" @click="navOpen = false" class="py-2">Location</a>
        <a href="#contact" @click="navOpen = false" class="py-2 text-(--brand-ink) font-semibold">Contact</a>
      </div>
    </header>

    <main id="top">
      <!-- Hero -->
      <section class="py-20 sm:py-32 px-4 sm:px-6 bg-(--brand-soft)">
        <div class="mx-auto max-w-5xl text-center">
          <h1 class="text-5xl sm:text-7xl font-extrabold tracking-tighter text-slate-900 mb-6">
            Professional Dental Care in <span class="text-(--brand-ink)">Karachi</span>
          </h1>
          <p class="text-xl text-slate-600 mb-10 max-w-2xl mx-auto">
            Experience gentle, professional dental services at {{ businessName }}. Your comfort is our priority.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a href="#contact" class="px-8 py-4 bg-(--brand) text-white rounded-xl text-lg font-semibold hover:bg-(--brand-dark) transition">Book Appointment</a>
            <a :href="`tel:${b?.phone}`" class="px-8 py-4 bg-white text-(--brand-ink) border border-(--brand) rounded-xl text-lg font-semibold hover:bg-slate-50 transition">Call Now</a>
          </div>
          <div v-if="b?.review_rating" class="mt-12 flex items-center justify-center gap-2">
            <UIcon name="i-lucide-star" class="text-amber-400 size-6" />
            <span class="text-lg font-bold">{{ b.review_rating }} rating ({{ b.review_count }} reviews)</span>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section id="about" class="py-20 px-4 sm:px-6">
        <div class="mx-auto max-w-7xl grid md:grid-cols-3 gap-8">
          <div class="p-8 bg-slate-50 rounded-2xl border border-slate-100">
            <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand-ink) mb-4" />
            <h3 class="font-bold text-lg mb-2">Location</h3>
            <p class="text-slate-600 text-sm">{{ businessAddress }}</p>
          </div>
          <div class="p-8 bg-slate-50 rounded-2xl border border-slate-100">
            <UIcon name="i-lucide-clock" class="size-8 text-(--brand-ink) mb-4" />
            <h3 class="font-bold text-lg mb-2">Opening Hours</h3>
            <p class="text-slate-600 text-sm">Open 6 days a week to serve you better.</p>
          </div>
          <div class="p-8 bg-slate-50 rounded-2xl border border-slate-100">
            <UIcon name="i-lucide-phone" class="size-8 text-(--brand-ink) mb-4" />
            <h3 class="font-bold text-lg mb-2">Contact</h3>
            <p class="text-slate-600 text-sm">{{ b?.phone }}</p>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 px-4 sm:px-6 bg-slate-50">
        <div class="mx-auto max-w-7xl">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in (b?.user_reviews || []).slice(0, 4)" :key="review.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-slate-100">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-sm">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <p class="text-slate-600 italic text-sm">"{{ review.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 px-4 sm:px-6">
        <div class="mx-auto max-w-4xl">
          <h2 class="text-3xl font-bold mb-12 text-center">Get In Touch</h2>
          <div class="bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-slate-100">
            <form @submit.prevent class="grid gap-6">
              <div class="grid md:grid-cols-2 gap-6">
                <div>
                  <label class="block text-sm font-medium mb-2">Name</label>
                  <input required type="text" class="w-full p-3 border rounded-lg" placeholder="Your name">
                </div>
                <div>
                  <label class="block text-sm font-medium mb-2">Email</label>
                  <input required type="email" class="w-full p-3 border rounded-lg" placeholder="email@example.com">
                </div>
              </div>
              <div>
                <label class="block text-sm font-medium mb-2">Message</label>
                <textarea required rows="4" class="w-full p-3 border rounded-lg" placeholder="How can we help?"></textarea>
              </div>
              <button type="submit" class="w-full p-4 bg-(--brand) text-white rounded-lg font-bold">Open Email App to Send</button>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-12 bg-slate-900 text-slate-400 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="fixed bottom-0 left-0 w-full md:hidden bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-3 bg-slate-100 font-bold rounded-lg text-sm">Call</a>
      <a :href="b?.link" target="_blank" class="flex-1 text-center py-3 bg-(--brand) text-white font-bold rounded-lg text-sm">Directions</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
