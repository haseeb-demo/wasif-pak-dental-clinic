<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Schema
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${b.value?.title || 'Dental Clinic'} | Dental clinic in Karachi`,
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental clinic in Karachi`,
  description: 'Professional dental care services in Saddar, Karachi. Offering root canal treatments, general dentistry, and expert oral care.',
  ogTitle: `${b.value?.title || 'Dental Clinic'}`,
  ogDescription: 'Professional dental care services in Saddar, Karachi. Expert root canal treatment and general dentistry.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Helpers
const clean = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const reviews = computed(() => Array.isArray(b.value?.user_reviews) ? b.value.user_reviews.filter((r: any) => r.text_original || r.Description) : [])
const isMobileMenuOpen = ref(false)

// Form
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (status.value === 'sending') return
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@wasifpakdental.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="font-bold text-xl tracking-tight">{{ b?.title || 'Dental Clinic' }}</div>
        
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton :to="`tel:${b?.phone}`" color="cyan" variant="solid" class="hidden md:flex">Call Now</UButton>
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="skip">
      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <UBadge variant="subtle" color="cyan" class="mb-4">Professional Dental Care</UBadge>
          <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight mb-6 text-pretty">{{ b?.title }}</h1>
          <p class="text-lg text-slate-600 mb-8 text-pretty">Providing expert dental treatments in the heart of Karachi. Your oral health is our priority.</p>
          <div class="flex gap-4">
            <UButton :to="`tel:${b?.phone}`" size="xl" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
            <UButton to="#contact" size="xl" variant="outline">Send Enquiry</UButton>
          </div>
        </div>
        <div class="bg-slate-100 rounded-2xl h-80 md:h-96 flex items-center justify-center overflow-hidden">
          <UIcon name="i-lucide-smile" class="size-24 text-slate-300" />
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-(--brand-soft) py-12">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div v-if="b?.review_rating" class="text-center">
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b.review_rating }}</div>
            <div class="text-xs text-slate-500 uppercase tracking-wider">Rating</div>
          </div>
          <div v-if="b?.review_count" class="text-center">
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b.review_count }}</div>
            <div class="text-xs text-slate-500 uppercase tracking-wider">Reviews</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.complete_address?.city || 'Karachi' }}</div>
            <div class="text-xs text-slate-500 uppercase tracking-wider">Location</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand-ink)">Dental</div>
            <div class="text-xs text-slate-500 uppercase tracking-wider">Category</div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-16 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="r in reviews.slice(0, 3)" :key="r.review_id" class="p-6 border border-slate-100 rounded-2xl shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="r.ProfilePicture" :alt="r.Name" />
              <div>
                <div class="font-medium text-sm">{{ r.Name }}</div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= r.Rating ? 'opacity-100' : 'opacity-20'" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-slate-600 text-sm line-clamp-4">{{ r.text_original || r.Description }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-16 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" /><a :href="`tel:${b?.phone}`">{{ b?.phone }}</a></div>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /><span>{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</span></div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
            <div class="space-y-4">
              <input v-model="form.name" required placeholder="Name" class="w-full p-3 border rounded-lg" />
              <input v-model="form.email" type="email" required placeholder="Email" class="w-full p-3 border rounded-lg" />
              <textarea v-model="form.message" required placeholder="Message" class="w-full p-3 border rounded-lg h-32"></textarea>
              <input v-model="form.website" type="text" class="hidden" tabindex="-1" aria-hidden="true" />
              <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-lg font-medium hover:bg-(--brand-dark)">Send via Email App</button>
              <p class="text-xs text-slate-500">This form opens your email app with your message ready to send.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-8 text-center text-sm text-slate-500 border-t">
      &copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.
    </footer>

    <!-- Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center" variant="solid" color="cyan">Call</UButton>
      <UButton to="#contact" class="flex-1 justify-center" variant="outline" color="cyan">Enquire</UButton>
    </div>
  </div>
</template>
