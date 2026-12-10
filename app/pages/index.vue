<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * TECHNICAL REQUIREMENTS:
 * 1. Single File Component: app/pages/index.vue
 * 2. Nuxt 4 / Vue 3 Setup
 * 3. Light mode only (definePageMeta)
 * 4. Fetch data from /api/info.json
 * 5. Defensive programming with optional chaining
 */

definePageMeta({
  colorMode: 'light'
})

// --- DATA FETCHING & NORMALIZATION ---

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive computed source
const b = computed(() => rawData.value || {})

// Helper: Clean and normalize strings
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

// Helper: Safe numbers
function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Helper: Safe array
function safeArr<T = any>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// Derived facts
const title = computed(() => clean(b.value?.title) || 'Arwa Dental Surgery')
const category = computed(() => clean(b.value?.category) || 'Dentist')
const phone = computed(() => clean(b.value?.phone))
const address = computed(() => clean(b.value?.address))
const city = computed(() => clean(b.value?.complete_address?.city) || 'Islamabad')
const rating = computed(() => safeNum(b.value?.review_rating))
const reviewCount = computed(() => safeNum(b.value?.review_count))

// Booking/CTA Links
const bookingLink = computed(() => {
  const links = safeArr(b.value?.order_online)
  return links.find(l => l?.link)?.link || ''
})

// Hours Formatting
const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const formattedHours = computed(() => {
  const h = b.value?.open_hours || {}
  return days.map(day => ({
    day,
    hours: safeArr(h[day]).join(', ') || 'Closed'
  }))
})

// Current Day Highlight (Client Only)
const todayIdx = ref<number | null>(null)
onMounted(() => {
  // Map JS getDay (0 Sun - 6 Sat) to our days array
  const jsDay = new Date().getDay()
  todayIdx.value = jsDay === 0 ? 6 : jsDay - 1
})

// --- SEO & META ---

const seoDescription = `Arwa Dental Surgery: A top-rated ${category.value} in ${city.value}. Professional dental care including RCT, scaling, and polishing with ${rating.value}/5 stars from ${reviewCount.value} reviews.`

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: seoDescription,
  ogTitle: `${title.value} | Professional Dentist`,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Standard OG Declarations (Mandatory)
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineWebPage(),
  defineWebSite({ name: title.value }),
  defineLocalBusiness({
    name: title.value,
    address: {
      streetAddress: clean(b.value?.complete_address?.street),
      addressLocality: clean(b.value?.complete_address?.city),
      addressRegion: clean(b.value?.complete_address?.state),
      postalCode: clean(b.value?.complete_address?.postal_code),
      addressCountry: clean(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      latitude: safeNum(b.value?.latitude),
      longitude: safeNum(b.value?.longitude ?? b.value?.longtitude)
    },
    telephone: phone.value,
    openingHours: formattedHours.value.map(h => `${h.day.slice(0, 2)} ${h.hours}`),
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- STATE & UI ---

const isMobileMenuOpen = ref(false)
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitContact = () => {
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  if (!contactForm.name || !contactForm.email || !contactForm.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'N/A'}\n\n` +
    `Message:\n${contactForm.message}`
  )
  
  const mailto = `mailto:arwadental@example.com?subject=${subject}&body=${body}`
  
  window.location.href = mailto
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Review processing
const reviews = computed(() => {
  const raw = safeArr(b.value?.user_reviews)
  const seen = new Set()
  return raw
    .filter(r => {
      const id = r?.review_id || r?.Name
      if (seen.has(id)) return false
      seen.add(id)
      return clean(r?.text_original || r?.Description)
    })
    .slice(0, 6)
})

// Gallery - Thumbnail + Stock fallback if missing
const galleryImages = computed(() => {
  const imgs = safeArr(b.value?.images)
  if (imgs.length > 0) return imgs.slice(0, 9)
  
  // Use thumbnail if available
  const thumb = clean(b.value?.thumbnail)
  if (thumb) return [thumb]
  
  return []
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-sky-100 selection:text-sky-900 [--brand:#0ea5e9] [--brand-dark:#0284c7] [--brand-soft:#f0f9ff] [--brand-ink:#0369a1]">
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-md rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 h-16 md:h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-tooth" class="size-6" />
          </div>
          <span class="font-bold text-lg md:text-xl tracking-tight">{{ title }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            v-if="bookingLink" 
            :to="bookingLink" 
            target="_blank"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Book Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div 
        v-if="isMobileMenuOpen"
        id="mobile-menu"
        class="md:hidden bg-white border-b border-slate-100 absolute w-full top-full left-0 p-4 flex flex-col gap-4 shadow-xl"
      >
        <a href="#about" @click="isMobileMenuOpen = false" class="py-2 font-medium border-b border-slate-50">About</a>
        <a href="#services" @click="isMobileMenuOpen = false" class="py-2 font-medium border-b border-slate-50">Services</a>
        <a href="#reviews" @click="isMobileMenuOpen = false" class="py-2 font-medium border-b border-slate-50">Reviews</a>
        <a href="#contact" @click="isMobileMenuOpen = false" class="py-2 font-medium border-b border-slate-50">Contact</a>
        <UButton 
          v-if="bookingLink" 
          :to="bookingLink" 
          target="_blank"
          block
          class="bg-(--brand) text-white py-3"
        >
          Book Appointment
        </UButton>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-24 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div class="flex flex-col gap-6 text-center md:text-left">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-xs font-bold uppercase tracking-wider self-center md:self-start">
              <UIcon name="i-lucide-sparkles" class="size-3" />
              Trusted Professional Dental Care
            </div>
            
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 text-pretty tracking-tight leading-[1.1]">
              Professional Dental Care for Your <span class="text-(--brand-ink)">Perfect Smile</span>
            </h1>
            
            <p class="text-lg md:text-xl text-slate-600 text-pretty max-w-xl">
              Quality dental treatments in Islamabad. From routine checkups to complex root canals, our professional team ensures a comfortable and pain-free experience.
            </p>

            <div class="flex flex-wrap items-center justify-center md:justify-start gap-4">
              <UButton 
                v-if="bookingLink"
                :to="bookingLink"
                target="_blank"
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full shadow-lg hover:shadow-sky-200 transition-all"
              >
                Book Appointment
              </UButton>
              <UButton 
                v-if="phone"
                :to="`tel:${phone}`"
                size="xl"
                variant="outline"
                class="px-8 rounded-full border-slate-200 text-slate-700 hover:bg-slate-50"
              >
                Call Us Now
              </UButton>
            </div>

            <div v-if="rating" class="flex items-center justify-center md:justify-start gap-4 mt-4">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-amber-400 fill-current" />
              </div>
              <span class="text-sm font-semibold text-slate-700">
                {{ rating }} / 5 stars based on {{ reviewCount }} reviews
              </span>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute inset-0 bg-(--brand) rounded-3xl blur-3xl opacity-10 group-hover:opacity-20 transition-opacity"></div>
            <div class="relative aspect-4/3 md:aspect-square rounded-3xl overflow-hidden shadow-2xl border-4 border-white">
              <img 
                v-if="galleryImages[0]"
                :src="galleryImages[0]"
                :alt="title"
                class="w-full h-full object-cover"
                fetchpriority="high"
                loading="eager"
                referrerpolicy="no-referrer"
              />
              <!-- Stock Fallback Illustration if no image -->
              <div v-else class="w-full h-full bg-slate-50 flex items-center justify-center p-12">
                <UIcon name="i-lucide-tooth" class="size-32 text-(--brand) opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="flex flex-col items-center text-center gap-2">
            <UIcon name="i-lucide-award" class="size-8 text-(--brand-ink)" />
            <span class="text-2xl font-bold text-slate-900">{{ rating }} / 5</span>
            <span class="text-sm text-slate-500 font-medium">Top Rated Clinic</span>
          </div>
          <div class="flex flex-col items-center text-center gap-2">
            <UIcon name="i-lucide-users" class="size-8 text-(--brand-ink)" />
            <span class="text-2xl font-bold text-slate-900">{{ reviewCount }}+</span>
            <span class="text-sm text-slate-500 font-medium">Happy Patients</span>
          </div>
          <div class="flex flex-col items-center text-center gap-2">
            <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand-ink)" />
            <span class="text-2xl font-bold text-slate-900">H-13</span>
            <span class="text-sm text-slate-500 font-medium">Prime Location</span>
          </div>
          <div class="flex flex-col items-center text-center gap-2">
            <UIcon name="i-lucide-accessibility" class="size-8 text-(--brand-ink)" />
            <span class="text-2xl font-bold text-slate-900">Accessible</span>
            <span class="text-sm text-slate-500 font-medium">Full Access Entry</span>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 flex flex-col md:flex-row gap-16">
          <div class="md:w-1/2">
            <h2 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-6">Your Partners in Dental Wellness</h2>
            <div class="prose prose-slate lg:prose-lg text-slate-600">
              <p>
                Located in the heart of Islamabad, Arwa Dental Surgery is dedicated to providing high-quality dental care in a modern, hygienic, and welcoming environment. Our clinic is led by a team of experienced professionals, including <strong>Dr. Sumaira</strong> and <strong>Dr. Wajahat Ullah</strong>, who are frequently praised by patients for their expertise and caring approach.
              </p>
              <p>
                We believe that every patient deserves a comfortable experience. That's why we take the time to explain every procedure in detail, ensuring you feel confident and relaxed during your visit.
              </p>
            </div>
            
            <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="flex items-start gap-3 p-4 bg-white border border-slate-100 rounded-2xl shadow-xs">
                <UIcon name="i-lucide-check-circle" class="size-5 text-green-500 shrink-0 mt-0.5" />
                <span class="text-sm font-semibold text-slate-700">Wheelchair Accessible Entrance</span>
              </div>
              <div class="flex items-start gap-3 p-4 bg-white border border-slate-100 rounded-2xl shadow-xs">
                <UIcon name="i-lucide-check-circle" class="size-5 text-green-500 shrink-0 mt-0.5" />
                <span class="text-sm font-semibold text-slate-700">Hygienic Environment</span>
              </div>
            </div>
          </div>
          
          <div class="md:w-1/2 grid grid-cols-2 gap-4">
            <div class="space-y-4 pt-12">
              <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden shadow-sm">
                <img src="https://images.unsplash.com/photo-1629909613654-2871b7403971?auto=format&fit=crop&q=80&w=600" alt="Clinical Environment" class="w-full h-full object-cover" loading="lazy" />
              </div>
              <div class="aspect-3/4 bg-slate-100 rounded-2xl overflow-hidden shadow-sm">
                <img src="https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&q=80&w=600" alt="Dental Care" class="w-full h-full object-cover" loading="lazy" />
              </div>
            </div>
            <div class="space-y-4">
              <div class="aspect-3/4 bg-slate-100 rounded-2xl overflow-hidden shadow-sm">
                <img src="https://images.unsplash.com/photo-1606811841689-23dfddce3e95?auto=format&fit=crop&q=80&w=600" alt="Patient Comfort" class="w-full h-full object-cover" loading="lazy" />
              </div>
              <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden shadow-sm">
                <img src="https://images.unsplash.com/photo-1598256989800-fe5f95da9787?auto=format&fit=crop&q=80&w=600" alt="Hygiene" class="w-full h-full object-cover" loading="lazy" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-6 tracking-tight">Our Specialized Services</h2>
            <p class="text-lg text-slate-600 text-pretty">
              Comprehensive dental care solutions tailored to your needs. Patients frequently highlight the quality of our specialized procedures.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- RCT -->
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col gap-5">
              <div class="size-14 bg-sky-50 rounded-2xl flex items-center justify-center text-sky-600">
                <UIcon name="i-lucide-activity" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Root Canal Treatment (RCT)</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Save your natural teeth with our painless and professional root canal treatments, handled with precision by our expert doctors.
              </p>
              <div class="mt-auto pt-4 flex items-center gap-2 text-xs font-bold text-sky-600 uppercase tracking-wider">
                <UIcon name="i-lucide-star" class="size-3" />
                Frequently Recommended
              </div>
            </div>

            <!-- Scaling & Polishing -->
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col gap-5">
              <div class="size-14 bg-blue-50 rounded-2xl flex items-center justify-center text-blue-600">
                <UIcon name="i-lucide-sparkle" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Scaling & Polishing</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Restore the natural brilliance of your smile and maintain optimal gum health with our thorough scaling and polishing services.
              </p>
              <div class="mt-auto pt-4 flex items-center gap-2 text-xs font-bold text-blue-600 uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="size-3" />
                Focus on Hygiene
              </div>
            </div>

            <!-- Crowns & Bridges -->
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col gap-5">
              <div class="size-14 bg-cyan-50 rounded-2xl flex items-center justify-center text-cyan-600">
                <UIcon name="i-lucide-gem" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Dental Crowns</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Restore broken or damaged teeth with durable, natural-looking crowns designed to provide strength and confidence.
              </p>
              <div class="mt-auto pt-4 flex items-center gap-2 text-xs font-bold text-cyan-600 uppercase tracking-wider">
                <UIcon name="i-lucide-heart" class="size-3" />
                Patient Preferred
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-6">Patient Success Stories</h2>
              <p class="text-lg text-slate-600">
                Hear directly from our patients about their experiences at Arwa Dental Surgery. We are proud to maintain a 5-star rating based on consistent patient satisfaction.
              </p>
            </div>
            <div class="flex flex-col items-center md:items-end gap-2 shrink-0">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-8 text-amber-400 fill-current" />
              </div>
              <span class="text-xl font-bold text-slate-900">{{ rating }} Out of 5 Stars</span>
              <span class="text-slate-500 font-medium">Based on {{ reviewCount }} Verified Reviews</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="r in reviews" 
              :key="r.review_id"
              class="p-6 bg-white border border-slate-100 rounded-3xl shadow-xs hover:shadow-md transition-all flex flex-col gap-4"
            >
              <div class="flex items-center gap-3">
                <UAvatar 
                  :src="r.ProfilePicture" 
                  :alt="r.Name" 
                  size="md"
                  class="ring-2 ring-slate-50"
                />
                <div class="flex flex-col">
                  <span class="font-bold text-slate-900">{{ r.Name }}</span>
                  <span class="text-xs text-slate-400 font-medium">{{ r.When }}</span>
                </div>
              </div>
              <div class="flex gap-0.5">
                <UIcon v-for="i in (r.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 text-amber-400 fill-current" />
              </div>
              <p class="text-slate-600 text-sm leading-relaxed line-clamp-6 italic">
                "{{ r.text_original || r.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-5xl mx-auto px-4 text-center flex flex-col items-center gap-8">
          <h2 class="text-3xl md:text-5xl font-black text-white text-balance tracking-tight">Ready to Experience Professional Dental Care?</h2>
          <p class="text-xl text-white/90 max-w-2xl">
            Book your consultation today and take the first step towards a healthier smile. Our team is ready to assist you with all your dental needs.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <UButton 
              v-if="bookingLink"
              :to="bookingLink"
              target="_blank"
              size="xl"
              class="bg-white text-(--brand-ink) hover:bg-slate-50 px-10 rounded-full font-bold shadow-xl transition-all"
            >
              Book Now
            </UButton>
            <UButton 
              v-if="phone"
              :to="`tel:${phone}`"
              size="xl"
              variant="outline"
              class="border-white/30 text-white hover:bg-white/10 px-10 rounded-full font-bold"
            >
              Contact Us
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16">
          <!-- Hours -->
          <div>
            <h2 class="text-3xl font-extrabold text-slate-900 mb-8">Opening Hours</h2>
            <div class="bg-white rounded-3xl border border-slate-200 overflow-hidden shadow-sm">
              <div 
                v-for="(h, idx) in formattedHours" 
                :key="h.day"
                class="flex items-center justify-between p-5 border-b border-slate-50 last:border-0 transition-colors"
                :class="{ 'bg-sky-50/50': todayIdx === idx }"
              >
                <div class="flex items-center gap-3">
                  <span class="font-bold text-slate-900">{{ h.day }}</span>
                  <span 
                    v-if="todayIdx === idx" 
                    class="px-2 py-0.5 bg-sky-100 text-sky-700 text-[10px] font-black uppercase tracking-tighter rounded-md"
                  >
                    Today
                  </span>
                </div>
                <span :class="h.hours === 'Closed' ? 'text-rose-500 font-bold' : 'text-slate-600 font-medium'">
                  {{ h.hours }}
                </span>
              </div>
            </div>
          </div>

          <!-- Location -->
          <div class="flex flex-col h-full">
            <h2 class="text-3xl font-extrabold text-slate-900 mb-8">Find Us</h2>
            <div class="flex flex-col gap-6 grow">
              <div class="flex items-start gap-4 p-6 bg-white rounded-3xl border border-slate-200 shadow-sm">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0 mt-1" />
                <div class="flex flex-col gap-2">
                  <span class="font-bold text-slate-900">Clinic Address</span>
                  <p class="text-slate-600 text-sm leading-relaxed">{{ address }}</p>
                  <UButton 
                    v-if="address"
                    :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`"
                    target="_blank"
                    size="sm"
                    variant="link"
                    class="p-0 text-(--brand-ink) font-bold flex justify-start"
                  >
                    Get Directions
                    <UIcon name="i-lucide-arrow-right" class="size-3 ml-1" />
                  </UButton>
                </div>
              </div>

              <!-- Map Iframe Fallback to Link -->
              <div class="grow min-h-64 rounded-3xl overflow-hidden border border-slate-200 bg-slate-100 relative group">
                <iframe
                  v-if="address"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY_OR_USE_STATIC&q=${encodeURIComponent(address)}`"
                  class="w-full h-full grayscale opacity-80 group-hover:grayscale-0 group-hover:opacity-100 transition-all"
                  frameborder="0"
                  style="border:0"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <!-- Actual placeholder if no key/map -->
                <div v-else class="absolute inset-0 flex items-center justify-center text-slate-400 p-8 text-center flex-col gap-2">
                  <UIcon name="i-lucide-map" class="size-12 opacity-20" />
                  <span class="text-sm font-medium">Map currently unavailable</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-20">
            <div>
              <h2 class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-8">Get In Touch</h2>
              <p class="text-lg text-slate-600 mb-10">
                Have questions about our treatments or want to schedule a visit? Fill out the form or use our direct contact methods. We're here to help.
              </p>

              <div class="space-y-6">
                <div v-if="phone" class="flex items-center gap-5 p-6 bg-slate-50 rounded-3xl border border-slate-100">
                  <div class="size-12 bg-white rounded-2xl flex items-center justify-center text-(--brand-ink) shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div class="flex flex-col">
                    <span class="text-xs font-bold text-slate-400 uppercase tracking-widest">Call Us</span>
                    <a :href="`tel:${phone}`" class="text-xl font-extrabold text-slate-900 hover:text-(--brand-ink) transition-colors">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="bookingLink" class="flex items-center gap-5 p-6 bg-slate-50 rounded-3xl border border-slate-100">
                  <div class="size-12 bg-white rounded-2xl flex items-center justify-center text-(--brand-ink) shadow-xs">
                    <UIcon name="i-lucide-calendar" class="size-6" />
                  </div>
                  <div class="flex flex-col">
                    <span class="text-xs font-bold text-slate-400 uppercase tracking-widest">Book Online</span>
                    <a :href="bookingLink" target="_blank" class="text-xl font-extrabold text-slate-900 hover:text-(--brand-ink) transition-colors">Appointment Portal</a>
                  </div>
                </div>

                <div class="flex items-center gap-5 p-6 bg-slate-50 rounded-3xl border border-slate-100">
                  <div class="size-12 bg-white rounded-2xl flex items-center justify-center text-(--brand-ink) shadow-xs">
                    <UIcon name="i-lucide-info" class="size-6" />
                  </div>
                  <div class="flex flex-col">
                    <span class="text-xs font-bold text-slate-400 uppercase tracking-widest">Emergency</span>
                    <span class="text-xl font-extrabold text-slate-900">Immediate Care Available</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 md:p-10 rounded-[2.5rem] shadow-2xl border border-slate-100 relative">
              <div v-if="formStatus === 'success'" class="absolute inset-0 bg-white/95 backdrop-blur-xs rounded-[2.5rem] z-10 flex flex-col items-center justify-center p-8 text-center" aria-live="polite">
                <div class="size-20 bg-green-50 text-green-500 rounded-full flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-black text-slate-900 mb-4">Request Prepared!</h3>
                <p class="text-slate-600 mb-8">Your email application should have opened with your message. Please send it to complete your enquiry.</p>
                <UButton variant="soft" color="slate" @click="formStatus = 'idle'" class="rounded-full px-8">Send another message</UButton>
              </div>

              <form @submit.prevent="submitContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid gap-6">
                  <div class="flex flex-col gap-2">
                    <label for="f-name" class="text-sm font-bold text-slate-900 ml-1">Full Name *</label>
                    <input 
                      id="f-name"
                      v-model="contactForm.name"
                      type="text" 
                      required 
                      maxlength="100"
                      placeholder="Your name"
                      class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                    />
                  </div>
                  <div class="flex flex-col gap-2">
                    <label for="f-email" class="text-sm font-bold text-slate-900 ml-1">Email Address *</label>
                    <input 
                      id="f-email"
                      v-model="contactForm.email"
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="your@email.com"
                      class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                    />
                  </div>
                </div>

                <div class="flex flex-col gap-2">
                  <label for="f-phone" class="text-sm font-bold text-slate-900 ml-1">Phone Number (Optional)</label>
                  <input 
                    id="f-phone"
                    v-model="contactForm.phone"
                    type="tel" 
                    maxlength="30"
                    placeholder="Your phone number"
                    class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                  />
                </div>

                <div class="flex flex-col gap-2">
                  <label for="f-message" class="text-sm font-bold text-slate-900 ml-1">How can we help? *</label>
                  <textarea 
                    id="f-message"
                    v-model="contactForm.message"
                    required 
                    maxlength="2000"
                    rows="4"
                    placeholder="Describe your dental concern..."
                    class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-2xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all resize-none"
                  ></textarea>
                </div>

                <div class="pt-4 flex flex-col gap-4">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-5 bg-(--brand) hover:bg-(--brand-dark) disabled:bg-slate-300 text-white font-black text-lg rounded-2xl shadow-xl shadow-sky-100 hover:shadow-sky-200 transition-all flex items-center justify-center gap-2"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-6 animate-spin" />
                    <span>{{ formStatus === 'sending' ? 'Preparing...' : 'Send Enquiry' }}</span>
                  </button>
                  <p class="text-[10px] text-center text-slate-400 font-medium">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 pb-16 border-b border-white/10">
          <div class="md:col-span-1 flex flex-col gap-6">
            <a href="#" class="flex items-center gap-2">
              <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white">
                <UIcon name="i-lucide-tooth" class="size-6" />
              </div>
              <span class="font-black text-2xl tracking-tight">{{ title }}</span>
            </a>
            <p class="text-slate-400 text-sm leading-relaxed">
              Leading dental clinic in H-13, Islamabad. Providing professional RCT, Scaling, and Polishing services with a focus on hygiene and patient care.
            </p>
          </div>

          <div class="flex flex-col gap-6">
            <h4 class="font-bold text-lg">Quick Links</h4>
            <nav class="flex flex-col gap-3">
              <a href="#about" class="text-slate-400 hover:text-white transition-colors text-sm">About Us</a>
              <a href="#services" class="text-slate-400 hover:text-white transition-colors text-sm">Services</a>
              <a href="#reviews" class="text-slate-400 hover:text-white transition-colors text-sm">Reviews</a>
              <a href="#contact" class="text-slate-400 hover:text-white transition-colors text-sm">Contact</a>
            </nav>
          </div>

          <div class="flex flex-col gap-6">
            <h4 class="font-bold text-lg">Contact Info</h4>
            <div class="flex flex-col gap-4">
              <div v-if="phone" class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                <span class="text-slate-400 text-sm">{{ phone }}</span>
              </div>
              <div class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                <span class="text-slate-400 text-sm leading-relaxed">{{ address }}</span>
              </div>
            </div>
          </div>

          <div class="flex flex-col gap-6">
            <h4 class="font-bold text-lg">Online Care</h4>
            <UButton 
              v-if="bookingLink" 
              :to="bookingLink" 
              target="_blank"
              class="bg-white text-slate-900 hover:bg-slate-100 font-bold rounded-xl"
            >
              Book Online
            </UButton>
            <p class="text-xs text-slate-500 italic">
              "Every procedure was explained clearly, which gave me confidence and trust." — Junaid K.
            </p>
          </div>
        </div>

        <div class="pt-12 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-sm">
            &copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.
          </p>
          <div class="flex items-center gap-4 text-slate-500 text-sm">
            <span>Clinical Excellence</span>
            <span class="size-1 bg-white/20 rounded-full"></span>
            <span>H-13 Islamabad</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white border-t border-slate-100 shadow-[0_-10px_20px_rgba(0,0,0,0.05)] px-4 pt-3 pb-[calc(12px+env(safe-area-inset-bottom))]">
      <div class="flex gap-3">
        <UButton 
          v-if="phone"
          :to="`tel:${phone}`"
          block
          size="xl"
          class="flex-1 bg-slate-900 text-white font-bold rounded-2xl"
        >
          <UIcon name="i-lucide-phone" class="size-5 mr-2" />
          Call Now
        </UButton>
        <UButton 
          v-if="bookingLink"
          :to="bookingLink"
          target="_blank"
          block
          size="xl"
          class="flex-1 bg-(--brand) text-white font-bold rounded-2xl"
        >
          <UIcon name="i-lucide-calendar" class="size-5 mr-2" />
          Book
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom overrides for smooth typography */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
