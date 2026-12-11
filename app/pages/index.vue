<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function isValidEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}

// Embedded Fallback Data
const embeddedData = {
  longitude: 72.98000669999999,
  latitude: 33.642218299999996,
  title: "Arwa Dental Surgery",
  category: "Dentist",
  categories: ["Dentist"],
  address: "commercial and residential plaza, Zubair Shah Rd, near Nust university, opposite golden era hostel in JK, H-13, Islamabad, 45000, Pakistan",
  phone: "+92 304 7666558",
  plus_code: "JXRJ+V2 Islamabad, Pakistan",
  review_count: 141,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 1, "5": 140 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLevCJINHdHRZRRMu3mMPlKeis-oueB9ci7r-XfY_V_yY5iSomiMCuCh_H76NM6ajhAShecwSabRV710SzrPZ0ZjF1UPCjg2SZRROmDagc_SuPH_CF3gOgk44omOMLlR97Yox63X=w426-h240-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJx1q1RJeX3zgRWCLtlzI1Pac",
  link: "https://www.google.com/maps/place/Arwa+Dental+Surgery/data=!4m7!3m6!1s0x38df979744b55ac7:0xa73d353297ed2258!8m2!3d33.6422183!4d72.9800067!16s%2Fg%2F11jzwsfn2f!19sChIJx1q1RJeX3zgRWCLtlzI1Pac?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  order_online: [
    {
      link: "https://hcloud.pk/admin/patients",
      source: "hcloud.pk"
    }
  ],
  complete_address: {
    borough: "H-13",
    street: "commercial and residential plaza, Zubair Shah Rd, near Nust university, opposite golden era hostel in JK",
    city: "Islamabad",
    postal_code: "45000",
    state: "",
    country: "PK"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Asad Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVpa2lznIDpULzZE0LwS_ziRrJCyxZ_KePrFWdrDsCoVHKex-kt=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had a great experience at Arwa Dental Surgery! Dr. Wajahat Ullah examined us first, explained every detail of the procedures clearly, and stayed right there assisting throughout. Dr. Sumera did my first scaling and polishing with full time and care, and also performed my wife's RCT smoothly. Very reasonable rates and genuinely helpful team—highly recommended!",
      When: "a week ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21SclRqSnhlbkZ4YVhodU5WTkJRa2wzVW5KSGVYYxAB",
      published_at: "2026-11-29T10:07:40.537292Z"
    },
    {
      Name: "Rana Saqib Saeed",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVdNnRs_PZ-kV-kwrm-L3f-Q_aX8E3UqevsfUs5degg6P5MRHRY=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a great experience at Arwa Dental Clinic. Dr. Sumaira was very professional, and caring throughout my treatment. She explained everything clearly and made me feel comfortable and relaxed during my root canal. I truly appreciate her expertise, friendly attitude, and dedication to providing quality dental care.\n\nThe clinic has a welcoming environment, and the overall experience was excellent. I am very satisfied with my treatment and would highly recommend Dr. Sumaira and Arwa Dental Clinic to anyone looking for professional and reliable dental care.",
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25SUmJISTBOMGRNU1d4aVkwMVlVRVI2YjNKd1lVRRAB",
      published_at: "2026-10-30T07:02:43.428202Z"
    },
    {
      Name: "Umar Taha",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWqKXM28qmHGYaiMD7eZOPmVYQOSni__9qSCPNQwW01b_s7s94=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I recently had a dental treatment from Dr. Sumaira at Arwa Dental Clinic. She is extremely professional and treated me like she was feeling my pain.\nEach and every step was guided and discussed in advance to enable me to know what next gonna happen.\nHighly recommended. Thumbs up to the whole team including Dr. Wajahat, he is a very a nice guy to be honest.\nThank you for the services.",
      When: "2 weeks ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21NeFQxWm5ZbEpZVDA4MlNuQjZOV0ZLY1ZsVlUwRRAB",
      published_at: "2026-11-22T10:12:25.291686Z"
    },
    {
      Name: "binte ahmad",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJKYoNcpyPzOfGJy_O2clce5fv4yzBhVcuM8_8JZMluaU3MGA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had my first-ever dental visit for scaling and polishing and I'm so satisfied! The clinic environment was very clean and hygienic. Special shout-out to Dr.Sumaira.She was really nice and made me feel comfortable throughout the procedure. Overall a great experience. Highly recommended!",
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tOdWRqVkRUbmRLVDBkVGJEVmxOMEpWWlVkUFgzYxAB",
      published_at: "2026-10-28T09:34:34.378162Z"
    },
    {
      Name: "Malak Junaid Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXuDlEaa-B60N0dUmhDoIylU3cqXlIc2mAghhtmhtb9vZzEkbRj=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had my RCT (Root Canal Treatment) and dental crown done at Arwa Dental Surgery, and I'm genuinely satisfied with the entire experience. The team is highly professional, skilled, and made me feel comfortable throughout the treatment. They explained every step clearly, which gave me confidence and trust in their work.\nTheir pricing is fair, and they were willing to negotiate reasonably while maintaining excellent quality of care. The clinic is clean, well organized, and the staff is friendly and respectful.",
      When: "5 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT204eGJqQk1VRnBMVWxwaUxVeEhSbkZvVUMxYVZHYxAB",
      published_at: "2026-06-27T07:56:32.476668Z"
    }
  ],
  open_hours: {
    Friday: ["Closed"],
    Monday: ["11 AM–10 PM"],
    Saturday: ["11 AM–10 PM"],
    Sunday: ["11 AM–10 PM"],
    Thursday: ["11 AM–10 PM"],
    Tuesday: ["11 AM–10 PM"],
    Wednesday: ["11 AM–10 PM"]
  }
}

// Data Fetching Architecture
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || embeddedData)

// Computed Business Values
const businessTitle = computed(() => cleanString(b.value?.title) || 'Arwa Dental Surgery')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 304 7666558')
const phoneTelHref = computed(() => `tel:${businessPhone.value.replace(/[^+\d]/g, '')}`)

const formattedAddress = computed(() => {
  const addr = cleanString(b.value?.address)
  if (addr) return addr
  const ca = b.value?.complete_address
  if (!ca) return 'H-13, Islamabad, Pakistan'
  const parts = [ca.street, ca.borough, ca.city, ca.postal_code, ca.country].map(cleanString).filter(Boolean)
  return parts.join(', ') || 'Islamabad, Pakistan'
})

const cityBorough = computed(() => {
  const borough = cleanString(b.value?.complete_address?.borough)
  const city = cleanString(b.value?.complete_address?.city) || 'Islamabad'
  return borough ? `${borough}, ${city}` : city
})

const appointmentUrl = computed(() => {
  const orderUrl = safeArray<{ link?: string }>(b.value?.order_online)?.[0]?.link
  const cleanOrder = cleanString(orderUrl)
  if (cleanOrder && (cleanOrder.startsWith('http://') || cleanOrder.startsWith('https://'))) {
    return cleanOrder
  }
  return '#contact'
})

const googleMapsUrl = computed(() => {
  const mapsLink = cleanString(b.value?.link)
  if (mapsLink && (mapsLink.startsWith('http://') || mapsLink.startsWith('https://'))) {
    return mapsLink
  }
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber((b.value as Record<string, unknown>)?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(formattedAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber((b.value as Record<string, unknown>)?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(formattedAddress.value)}&z=16&output=embed`
})

const ratingVal = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) || 141)

const enabledAttributes = computed(() => {
  const result: string[] = []
  const aboutGroups = safeArray<{ options?: { name?: string; enabled?: boolean }[] }>(b.value?.about)
  for (const group of aboutGroups) {
    const options = safeArray<{ name?: string; enabled?: boolean }>(group?.options)
    for (const opt of options) {
      if (opt?.enabled && opt?.name) {
        const cleanName = cleanString(opt.name)
        if (cleanName) result.push(cleanName)
      }
    }
  }
  return result
})

const reviewsList = computed(() => {
  const raw = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  const valid = raw.filter(r => cleanString(r?.Description || r?.text_original || r?.text_translated))
  return valid.slice(0, 6).map(r => ({
    id: cleanString(r.review_id) || Math.random().toString(),
    name: cleanString(r.Name) || 'Patient',
    avatar: cleanString(r.ProfilePicture),
    rating: safeNumber(r.Rating) || 5,
    text: cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description),
    when: cleanString(r.When) || 'Recently'
  }))
})

// Opening hours calculation
const hoursDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const hoursMap = computed(() => {
  const rawHours = (b.value?.open_hours || {}) as Record<string, string[]>
  const result: { day: string; text: string; isClosed: boolean }[] = []
  for (const day of hoursDays) {
    const times = safeArray<string>(rawHours[day]).map(cleanString).filter(Boolean)
    if (!times.length || times.includes('Closed')) {
      result.push({ day, text: 'Closed', isClosed: true })
    } else {
      result.push({ day, text: times.join(', '), isClosed: false })
    }
  }
  return result
})

// Current Day Mount State
const currentDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const now = new Date()
    const dayIndex = now.getDay()
    const daysInOrder = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = daysInOrder[dayIndex] || null
  } catch {
    currentDayName.value = null
  }
})

// Services offered based on actual patient treatments mentioned
const servicesList = [
  {
    title: 'Scaling & Polishing',
    desc: 'Thorough preventive care that removes stubborn plaque and tartar, restoring natural teeth brightness with full patient comfort.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Root Canal Treatment (RCT)',
    desc: 'Gentle, pain-managed root canal procedures to save infected teeth and eliminate toothache with detailed step-by-step guidance.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Dental Crowns & Restorations',
    desc: 'Custom-fitted, durable dental crowns engineered for natural aesthetics, functionality, and long-lasting structural strength.',
    icon: 'i-lucide-crown'
  },
  {
    title: 'Dental Examination & Consultation',
    desc: 'Comprehensive oral health assessments with detailed explanations of findings and clear, transparent treatment planning.',
    icon: 'i-lucide-stethoscope'
  }
]

// FAQ Items generated strictly from verified JSON facts
const faqList = [
  {
    q: 'Where is Arwa Dental Surgery located in Islamabad?',
    a: 'We are located in H-13, Islamabad (commercial and residential plaza on Zubair Shah Road, near NUST University and opposite Golden Era Hostel).'
  },
  {
    q: 'What are your clinic operating hours?',
    a: 'We are open 6 days a week from 11:00 AM to 10:00 PM (Monday through Thursday, Saturday, and Sunday). We remain closed on Fridays.'
  },
  {
    q: 'How can I book an appointment with a dentist?',
    a: 'You can book an online appointment via our direct portal (hcloud.pk/admin/patients) or call us directly at +92 304 7666558.'
  },
  {
    q: 'Is the dental clinic wheelchair accessible?',
    a: 'Yes, Arwa Dental Surgery features a wheelchair accessible entrance as well as a wheelchair accessible parking area for patient convenience.'
  },
  {
    q: 'What dental procedures are offered at Arwa Dental Surgery?',
    a: 'We provide comprehensive dental care including Root Canal Treatments (RCT), dental crowns, professional scaling and polishing, and thorough diagnostic consultations.'
  }
]

// Mobile Navigation Drawer State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    mobileMenuOpen.value = false
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Contact Form State & Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function resetFormErrors() {
  formErrors.value = {}
}

function handleFormSubmit() {
  resetFormErrors()
  formStatus.value = 'idle'
  formFeedbackMessage.value = ''

  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Thank you for your message. Your email application should open shortly.'
    return
  }

  const nameVal = formState.value.name.trim()
  const emailVal = formState.value.email.trim()
  const phoneVal = formState.value.phone.trim()
  const messageVal = formState.value.message.trim()

  const errors: Record<string, string> = {}

  if (!nameVal) {
    errors.name = 'Please enter your full name.'
  } else if (nameVal.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  if (!emailVal) {
    errors.email = 'Please enter your email address.'
  } else if (!isValidEmail(emailVal)) {
    errors.email = 'Please enter a valid email address.'
  } else if (emailVal.length > 254) {
    errors.email = 'Email must be 254 characters or fewer.'
  }

  if (phoneVal && phoneVal.length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!messageVal) {
    errors.message = 'Please enter your message or enquiry.'
  } else if (messageVal.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  if (Object.keys(errors).length > 0) {
    formErrors.value = errors
    formStatus.value = 'error'
    return
  }

  // Construct mailto URL safely
  formStatus.value = 'sending'
  
  const recipient = 'info@arwadental.pk'
  const subject = `Enquiry from ${nameVal} via Website`
  const bodyText = `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${messageVal}`
  
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application has been launched. If it did not open automatically, please send your enquiry directly to +92 304 7666558 or visit our appointment portal.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Unable to launch mail application. Please call us directly at +92 304 7666558.'
  }
}

// SEO & Metadata Configuration
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const seoTitle = `${businessTitle.value} | ${businessCategory.value} in ${cityBorough.value}`
const seoDescription = `Arwa Dental Surgery is a top-rated 5.0-star dental clinic in H-13, Islamabad near NUST. Offering root canal treatment, crowns, scaling, polishing, and expert patient care.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

// Mandatory Open Graph Declarations (Unconditional Top-Level)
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebSite({
    name: businessTitle.value
  }),
  defineWebPage({
    name: seoTitle
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || formattedAddress.value,
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Islamabad',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '45000',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNumber(b.value?.latitude) || 33.642218,
      longitude: safeNumber(b.value?.longitude) ?? safeNumber((b.value as Record<string, unknown>)?.longtitude) ?? 72.980006
    },
    telephone: businessPhone.value,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    },
    openingHoursSpecification: hoursMap.value.map(h => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: h.day,
      opens: h.isClosed ? undefined : '11:00',
      closes: h.isClosed ? undefined : '22:00'
    }))
  })
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900"
    style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;"
  >
    <!-- Skip to main content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-cyan-700 text-white font-medium rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-cyan-500"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand Title -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden rounded-lg p-1">
          <div class="size-11 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center border border-cyan-200/60 shadow-xs transition-transform group-hover:scale-105">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="block text-xl font-bold text-slate-900 tracking-tight leading-tight group-hover:text-cyan-700 transition-colors">
              {{ businessTitle }}
            </span>
            <span class="block text-xs font-medium text-slate-500">
              Dental Clinic • H-13, Islamabad
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2 text-sm font-medium text-slate-600">
          <a href="#about" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors">About</a>
          <a href="#services" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors">Treatments</a>
          <a href="#reviews" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors">Reviews</a>
          <a href="#hours" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors">Hours</a>
          <a href="#location" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors">Location</a>
          <a href="#faq" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors">FAQ</a>
          <a href="#contact" class="px-3 py-2 rounded-md hover:text-slate-900 hover:bg-slate-100 transition-colors">Contact</a>
        </nav>

        <!-- Primary Header CTA Buttons -->
        <div class="hidden sm:flex items-center gap-3">
          <a 
            :href="phoneTelHref" 
            class="inline-flex items-center gap-2 px-3.5 py-2 rounded-lg border border-slate-300 bg-white text-slate-700 text-sm font-medium hover:bg-slate-50 hover:text-slate-900 shadow-xs transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-cyan-600" />
            <span>Call Clinic</span>
          </a>
          <a 
            :href="appointmentUrl"
            :target="appointmentUrl.startsWith('http') ? '_blank' : undefined"
            :rel="appointmentUrl.startsWith('http') ? 'noopener noreferrer' : undefined"
            class="inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-semibold shadow-xs transition-all hover:shadow-md"
          >
            <UIcon name="i-lucide-calendar" class="size-4" />
            <span>Book Appointment</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-cyan-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        v-if="mobileMenuOpen"
        id="mobile-navigation"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <div class="flex flex-col space-y-1 text-base font-medium text-slate-700">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2.5 rounded-md hover:bg-slate-100">About Clinic</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2.5 rounded-md hover:bg-slate-100">Dental Treatments</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2.5 rounded-md hover:bg-slate-100">Patient Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2.5 rounded-md hover:bg-slate-100">Clinic Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2.5 rounded-md hover:bg-slate-100">Location & Map</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2.5 rounded-md hover:bg-slate-100">Frequently Asked Questions</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2.5 rounded-md hover:bg-slate-100">Contact & Enquiries</a>
        </div>
        <div class="pt-2 border-t border-slate-200 flex flex-col gap-2">
          <a 
            :href="appointmentUrl"
            :target="appointmentUrl.startsWith('http') ? '_blank' : undefined"
            :rel="appointmentUrl.startsWith('http') ? 'noopener noreferrer' : undefined"
            @click="closeMobileMenu"
            class="w-full py-3 rounded-lg bg-(--brand) text-white text-center font-semibold shadow-xs flex items-center justify-center gap-2"
          >
            <UIcon name="i-lucide-calendar" class="size-5" />
            <span>Book Appointment Online</span>
          </a>
          <a 
            :href="phoneTelHref"
            @click="closeMobileMenu"
            class="w-full py-3 rounded-lg border border-slate-300 text-slate-800 text-center font-medium flex items-center justify-center gap-2 bg-slate-50"
          >
            <UIcon name="i-lucide-phone" class="size-5 text-cyan-600" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-linear-to-b from-sky-50/80 via-white to-slate-50 pt-12 pb-16 lg:pt-20 lg:pb-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Content Column -->
            <div class="lg:col-span-7 space-y-6">
              <!-- Category & Verified Rating Badge -->
              <div class="inline-flex flex-wrap items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-white border border-slate-200/80 shadow-xs text-xs font-semibold text-slate-700">
                <span class="inline-flex items-center gap-1 text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  <span class="font-bold text-slate-900">{{ ratingVal }} / 5.0</span>
                </span>
                <span class="text-slate-300">•</span>
                <span class="text-slate-600">{{ reviewCountVal }} Verified Reviews</span>
                <span class="text-slate-300">•</span>
                <span class="text-cyan-700 font-medium">H-13 Islamabad</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.15] text-balance">
                Gentle, Professional Dental Care in Islamabad
              </h1>

              <!-- Supportive Copy -->
              <p class="text-lg sm:text-xl text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Providing pain-managed Root Canal Treatments, scaling & polishing, and restorative dental crowns. Located in H-13 opposite Golden Era Hostel, dedicated to patient comfort and clear guidance.
              </p>

              <!-- Key Features Pill List -->
              <div class="flex flex-wrap gap-y-2 gap-x-6 text-sm font-medium text-slate-700 pt-1">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-cyan-600 shrink-0" />
                  <span>Clear & Transparent Guidance</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-cyan-600 shrink-0" />
                  <span>Pain-Managed Procedures</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-cyan-600 shrink-0" />
                  <span>Wheelchair Accessible</span>
                </div>
              </div>

              <!-- Hero Call to Action Buttons -->
              <div class="flex flex-col sm:flex-row gap-4 pt-4">
                <a 
                  :href="appointmentUrl"
                  :target="appointmentUrl.startsWith('http') ? '_blank' : undefined"
                  :rel="appointmentUrl.startsWith('http') ? 'noopener noreferrer' : undefined"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-md hover:shadow-lg transition-all"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  <span>Book Appointment Online</span>
                </a>
                <a 
                  :href="googleMapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl border border-slate-300 bg-white hover:bg-slate-50 text-slate-800 font-semibold text-base shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 text-cyan-600" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Location Quick Note -->
              <div class="pt-2 flex items-center gap-2 text-xs text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-4 text-slate-400 shrink-0" />
                <span>Near NUST University, Commercial Plaza, Zubair Shah Rd, H-13</span>
              </div>
            </div>

            <!-- Right Hero Card / Thumbnail Display -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl bg-white p-3 border border-slate-200/80 shadow-xl">
                <!-- Thumbnail Image if valid -->
                <div class="relative aspect-4/3 rounded-xl overflow-hidden bg-slate-100">
                  <img 
                    v-if="b?.thumbnail"
                    :src="b.thumbnail" 
                    :alt="`${businessTitle} facility banner`"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-linear-to-br from-cyan-50 to-sky-100 text-cyan-900">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-cyan-600 mb-3" />
                    <span class="text-xl font-bold">{{ businessTitle }}</span>
                    <span class="text-sm text-cyan-700 mt-1">Dental Surgery & Care</span>
                  </div>
                </div>

                <!-- Overlay Info Box -->
                <div class="p-4 space-y-3">
                  <div class="flex items-center justify-between border-b border-slate-100 pb-3">
                    <div>
                      <p class="text-xs font-semibold uppercase tracking-wider text-cyan-700">Patient Rating</p>
                      <p class="text-2xl font-black text-slate-900">5.0 <span class="text-sm font-normal text-slate-500">/ 5.0</span></p>
                    </div>
                    <div class="flex gap-1 text-amber-400">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                    </div>
                  </div>

                  <div class="flex items-center justify-between text-xs text-slate-600 pt-1">
                    <span class="inline-flex items-center gap-1.5 font-medium">
                      <span class="size-2 rounded-full bg-emerald-500"></span>
                      Open Mon-Sun (Excl. Fri)
                    </span>
                    <span class="font-medium text-slate-700">11:00 AM - 10:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK INFO BAR -->
      <section class="bg-white border-y border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-200">
            <div class="pt-2 md:pt-0">
              <p class="text-3xl font-extrabold text-slate-900">5.0 ★</p>
              <p class="text-xs font-medium text-slate-500 mt-1 uppercase tracking-wider">Google Rating</p>
            </div>
            <div class="pt-4 md:pt-0">
              <p class="text-3xl font-extrabold text-slate-900">140+</p>
              <p class="text-xs font-medium text-slate-500 mt-1 uppercase tracking-wider">5-Star Patient Reviews</p>
            </div>
            <div class="pt-4 md:pt-0">
              <p class="text-3xl font-extrabold text-slate-900">H-13</p>
              <p class="text-xs font-medium text-slate-500 mt-1 uppercase tracking-wider">Islamabad Location</p>
            </div>
            <div class="pt-4 md:pt-0">
              <p class="text-3xl font-extrabold text-slate-900">100%</p>
              <p class="text-xs font-medium text-slate-500 mt-1 uppercase tracking-wider">Wheelchair Accessible</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-info" class="size-4" />
                <span>About Our Clinic</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Dedicated to Gentle, High-Quality Dental Surgery
              </h2>
              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                At {{ businessTitle }}, we prioritize patient comfort, precise diagnostics, and hygienic clinical standards. Located conveniently in H-13 Islamabad right opposite Golden Era Hostel and near NUST University, our clinic offers a welcoming and peaceful environment.
              </p>
              <p class="text-slate-600 text-base leading-relaxed">
                Whether you require routine scaling and polishing, a painless root canal procedure, or custom restorative crowns, our experienced team ensures every step is clearly discussed in advance so you remain calm and confident throughout your visit.
              </p>

              <!-- Enabled Attributes Grid -->
              <div v-if="enabledAttributes.length" class="pt-4 border-t border-slate-200 space-y-3">
                <p class="text-xs font-bold uppercase tracking-wider text-slate-500">Clinic Accessibility & Amenities</p>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <div 
                    v-for="(attr, idx) in enabledAttributes" 
                    :key="idx"
                    class="flex items-center gap-3 p-3 rounded-lg bg-white border border-slate-200/80 shadow-2xs"
                  >
                    <UIcon name="i-lucide-accessibility" class="size-5 text-cyan-600 shrink-0" />
                    <span class="text-sm font-medium text-slate-800">{{ attr }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- About Feature Cards Container -->
            <div class="lg:col-span-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="p-6 rounded-2xl bg-white border border-slate-200/80 shadow-xs space-y-3">
                <div class="size-12 rounded-xl bg-cyan-50 text-cyan-700 flex items-center justify-center">
                  <UIcon name="i-lucide-heart-handshake" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Patient-Centered Care</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Every procedure is explained in advance. We take the time required to ensure a smooth, comfortable experience.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-white border border-slate-200/80 shadow-xs space-y-3">
                <div class="size-12 rounded-xl bg-cyan-50 text-cyan-700 flex items-center justify-center">
                  <UIcon name="i-lucide-shield-check" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Hygienic Standards</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Strict sterilisation protocols and a clean clinic atmosphere maintain top sanitary safety for every patient visit.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-white border border-slate-200/80 shadow-xs space-y-3">
                <div class="size-12 rounded-xl bg-cyan-50 text-cyan-700 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Reasonable Rates</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Honest, transparent pricing for root canals, crowns, and cleaning procedures without compromised clinical quality.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-white border border-slate-200/80 shadow-xs space-y-3">
                <div class="size-12 rounded-xl bg-cyan-50 text-cyan-700 flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Convenient Hours</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Open until 10:00 PM six days a week, making it easy for students, professionals, and families to schedule care.
                </p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / TREATMENTS SECTION -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-14">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-stethoscope" class="size-4" />
              <span>Dental Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Comprehensive Dental Treatments & Surgery
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Specialised oral care services tailored to relieve discomfort, restore tooth functionality, and improve your smile health.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="(service, idx) in servicesList" 
              :key="idx"
              class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-cyan-300 hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center border border-cyan-100">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  {{ service.desc }}
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-4">
                <a 
                  :href="appointmentUrl"
                  :target="appointmentUrl.startsWith('http') ? '_blank' : undefined"
                  :rel="appointmentUrl.startsWith('http') ? 'noopener noreferrer' : undefined"
                  class="inline-flex items-center gap-1.5 text-xs font-bold text-cyan-700 hover:text-cyan-900"
                >
                  <span>Inquire / Book</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>

          <!-- Direct Appointment Banner inside Services -->
          <div class="mt-12 p-8 rounded-2xl bg-linear-to-r from-sky-900 to-cyan-950 text-white flex flex-col md:flex-row items-center justify-between gap-6 shadow-lg">
            <div class="space-y-2 text-center md:text-left">
              <h3 class="text-2xl font-bold">Need Urgent Dental Advice or Consultation?</h3>
              <p class="text-sky-200 text-sm max-w-xl">
                Book your session online or reach our reception directly by phone. We are open from 11:00 AM to 10:00 PM.
              </p>
            </div>
            <div class="flex flex-wrap items-center gap-4 shrink-0">
              <a 
                :href="appointmentUrl"
                :target="appointmentUrl.startsWith('http') ? '_blank' : undefined"
                :rel="appointmentUrl.startsWith('http') ? 'noopener noreferrer' : undefined"
                class="px-5 py-3 rounded-xl bg-white text-cyan-950 font-bold text-sm hover:bg-sky-50 shadow-xs transition-colors"
              >
                Book Appointment
              </a>
              <a 
                :href="phoneTelHref"
                class="px-5 py-3 rounded-xl border border-sky-700 text-white font-medium text-sm hover:bg-sky-900 transition-colors"
              >
                Call Clinic
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 lg:py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
            <h2 class="text-3xl font-bold text-slate-900">Why Patients Recommend Us</h2>
            <p class="text-slate-600 text-base">
              Feedback from over 140 patients highlights our clear communication, patient empathy, and reliable dental care.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-amber-50 text-amber-600 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">5.0 Star Rating</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Consistently rated 5 stars across 140+ verified patient reviews on Google for professional and attentive dental treatments.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-cyan-50 text-cyan-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-message-square" class="size-5" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Step-by-Step Guidance</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Patients regularly appreciate that every detail of the procedure is discussed beforehand, reducing anxiety during RCT or scaling.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-emerald-50 text-emerald-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-coins" class="size-5" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Reasonable & Fair Rates</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                High quality dental care offered at reasonable rates, making essential oral treatments accessible for students and local residents.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div class="space-y-3">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-900 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-star" class="size-4 text-amber-600 fill-amber-500" />
                <span>Patient Feedback</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Selected Patient Reviews
              </h2>
              <p class="text-slate-600 text-base max-w-xl">
                Read authentic experiences from patients treated at {{ businessTitle }}.
              </p>
            </div>

            <!-- Overall Rating Summary Card -->
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 shrink-0 flex items-center gap-4">
              <div class="text-center">
                <span class="block text-3xl font-black text-slate-900 leading-none">5.0</span>
                <span class="text-xs text-slate-500 font-medium">Out of 5</span>
              </div>
              <div class="border-l border-slate-200 pl-4 space-y-1">
                <div class="flex text-amber-400 gap-0.5">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <p class="text-xs font-medium text-slate-600">{{ reviewCountVal }} Total Reviews</p>
              </div>
            </div>
          </div>

          <!-- Reviews Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id"
              class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 shadow-2xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-slate-200 text-slate-700 font-bold flex items-center justify-center overflow-hidden shrink-0">
                      <img 
                        v-if="rev.avatar" 
                        :src="rev.avatar" 
                        :alt="rev.name" 
                        decoding="async"
                        loading="lazy"
                        referrerpolicy="no-referrer"
                        class="w-full h-full object-cover"
                      />
                      <span v-else>{{ rev.name.charAt(0).toUpperCase() }}</span>
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-slate-900 leading-tight">{{ rev.name }}</h3>
                      <span class="text-xs text-slate-500">{{ rev.when }}</span>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="s in rev.rating" :key="s" name="i-lucide-star" class="size-3.5 fill-amber-400" />
                  </div>
                </div>

                <p class="text-xs sm:text-sm text-slate-700 leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="pt-3 border-t border-slate-200/60 flex items-center justify-between text-xs text-slate-400">
                <span class="inline-flex items-center gap-1">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-emerald-600" />
                  Verified Patient
                </span>
                <span>Google Review</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 lg:py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-10">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-clock" class="size-4" />
              <span>Timings</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900">Clinic Opening Hours</h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Operating six days a week to accommodate your schedule.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200/80 shadow-xs overflow-hidden">
            <div class="divide-y divide-slate-100">
              <div 
                v-for="item in hoursMap" 
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between transition-colors"
                :class="{
                  'bg-cyan-50/70 font-semibold text-cyan-950': currentDayName === item.day,
                  'hover:bg-slate-50': currentDayName !== item.day
                }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-sm font-medium text-slate-900 w-28">{{ item.day }}</span>
                  <span 
                    v-if="currentDayName === item.day" 
                    class="text-3xs uppercase px-2 py-0.5 rounded-full bg-cyan-200 text-cyan-900 font-bold"
                  >
                    Today
                  </span>
                </div>

                <div>
                  <span 
                    v-if="item.isClosed" 
                    class="inline-flex items-center px-2.5 py-1 rounded-md bg-rose-50 text-rose-700 text-xs font-bold"
                  >
                    Closed
                  </span>
                  <span 
                    v-else 
                    class="text-sm text-slate-700 font-semibold"
                  >
                    {{ item.text }}
                  </span>
                </div>
              </div>
            </div>
            <div class="p-4 bg-slate-50 border-t border-slate-100 text-center text-xs text-slate-500">
              Timezone: {{ b?.timezone || 'Asia/Karachi' }} • Walk-ins & Prior Appointments Welcome
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Left Location Details -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>Visit Us</span>
              </div>
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
                Clinic Location & Directions
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Conveniently located in sector H-13, Islamabad, making it easily accessible for university students, local residents, and surrounding areas.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3.5 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500">Address</h3>
                    <p class="text-sm font-medium text-slate-900 mt-1">{{ formattedAddress }}</p>
                    <p class="text-xs text-slate-500 mt-1">Landmark: Opposite Golden Era Hostel, near NUST University</p>
                  </div>
                </div>

                <div class="flex items-start gap-3.5 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-phone" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500">Phone Contact</h3>
                    <p class="text-sm font-bold text-slate-900 mt-1">{{ businessPhone }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3.5 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-navigation" class="size-5 text-cyan-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500">Plus Code</h3>
                    <p class="text-sm font-medium text-slate-900 mt-1">{{ b?.plus_code || 'JXRJ+V2 Islamabad' }}</p>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a 
                  :href="googleMapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-slate-900 text-white font-semibold text-sm hover:bg-slate-800 transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Right Map Embed -->
            <div class="lg:col-span-7">
              <div class="w-full h-96 lg:h-[450px] rounded-2xl overflow-hidden border border-slate-300 shadow-md bg-slate-100">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic location map"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              <span>Questions & Answers</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Common questions about appointments, treatments, and clinic access.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqList" 
              :key="idx"
              class="group bg-white rounded-2xl border border-slate-200/80 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg focus:outline-hidden">
                <span>{{ faq.q }}</span>
                <span class="ml-4 shrink-0 transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <div class="mt-4 pt-3 border-t border-slate-100 text-sm sm:text-base text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-3xl mx-auto text-center space-y-3 mb-14">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-mail" class="size-4" />
              <span>Get In Touch</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Contact Arwa Dental Surgery
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Have a question about a treatment or want to schedule an examination? Reach out to us directly.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Column 1: Direct Channels -->
            <div class="lg:col-span-5 space-y-6">
              <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Direct Contact Information</h3>
                
                <div class="space-y-4">
                  <a 
                    :href="phoneTelHref"
                    class="flex items-center gap-4 p-4 rounded-xl bg-white border border-slate-200/80 hover:border-cyan-400 transition-colors group"
                  >
                    <div class="size-11 rounded-lg bg-cyan-50 text-cyan-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-bold uppercase text-slate-400">Call Us</span>
                      <span class="text-base font-bold text-slate-900 group-hover:text-cyan-700">{{ businessPhone }}</span>
                    </div>
                  </a>

                  <a 
                    :href="appointmentUrl"
                    :target="appointmentUrl.startsWith('http') ? '_blank' : undefined"
                    :rel="appointmentUrl.startsWith('http') ? 'noopener noreferrer' : undefined"
                    class="flex items-center gap-4 p-4 rounded-xl bg-white border border-slate-200/80 hover:border-cyan-400 transition-colors group"
                  >
                    <div class="size-11 rounded-lg bg-cyan-50 text-cyan-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-calendar" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-bold uppercase text-slate-400">Appointment Portal</span>
                      <span class="text-base font-bold text-slate-900 group-hover:text-cyan-700">Book Patient Slot</span>
                    </div>
                  </a>

                  <a 
                    :href="googleMapsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex items-center gap-4 p-4 rounded-xl bg-white border border-slate-200/80 hover:border-cyan-400 transition-colors group"
                  >
                    <div class="size-11 rounded-lg bg-cyan-50 text-cyan-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-bold uppercase text-slate-400">Clinic Address</span>
                      <span class="text-sm font-semibold text-slate-900 group-hover:text-cyan-700">{{ formattedAddress }}</span>
                    </div>
                  </a>
                </div>

                <div class="pt-2 text-xs text-slate-500 leading-relaxed border-t border-slate-200">
                  <p class="font-semibold text-slate-700 mb-1">Clinic Timings:</p>
                  <p>Mon–Thu, Sat–Sun: 11:00 AM – 10:00 PM</p>
                  <p class="text-rose-600 font-medium">Friday: Closed</p>
                </div>
              </div>
            </div>

            <!-- Column 2: Mailto Contact Form -->
            <div class="lg:col-span-7">
              <div class="p-8 rounded-2xl bg-white border border-slate-200/80 shadow-xs space-y-6">
                <div>
                  <h3 class="text-xl font-bold text-slate-900">Send an Enquiry</h3>
                  <p class="text-xs sm:text-sm text-slate-500 mt-1">
                    Fill out the form below. This form prepares an email directly in your device's mail application.
                  </p>
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  
                  <!-- Honeypot Field -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-hp">Leave this field blank</label>
                    <input 
                      id="website-hp" 
                      type="text" 
                      v-model="formState.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name -->
                  <div>
                    <label for="contact-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Your Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      id="contact-name" 
                      type="text" 
                      v-model="formState.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Asad Khan"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500"
                      :class="{ 'border-rose-500 ring-1 ring-rose-500': formErrors.name }"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                    />
                    <p v-if="formErrors.name" id="err-name" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email & Phone Grid -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                      <label for="contact-email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                        Email Address <span class="text-rose-500">*</span>
                      </label>
                      <input 
                        id="contact-email" 
                        type="email" 
                        v-model="formState.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="e.g. patient@example.com"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500"
                        :class="{ 'border-rose-500 ring-1 ring-rose-500': formErrors.email }"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'err-email' : undefined"
                      />
                      <p v-if="formErrors.email" id="err-email" class="text-xs text-rose-600 mt-1 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="contact-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input 
                        id="contact-phone" 
                        type="tel" 
                        v-model="formState.phone"
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 300 0000000"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500"
                        :class="{ 'border-rose-500 ring-1 ring-rose-500': formErrors.phone }"
                        :aria-invalid="!!formErrors.phone"
                        :aria-describedby="formErrors.phone ? 'err-phone' : undefined"
                      />
                      <p v-if="formErrors.phone" id="err-phone" class="text-xs text-rose-600 mt-1 font-medium">
                        {{ formErrors.phone }}
                      </p>
                    </div>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="contact-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Message / Treatment Query <span class="text-rose-500">*</span>
                    </label>
                    <textarea 
                      id="contact-message" 
                      rows="4" 
                      v-model="formState.message"
                      required
                      maxlength="2000"
                      placeholder="Describe your inquiry or requested treatment..."
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500"
                      :class="{ 'border-rose-500 ring-1 ring-rose-500': formErrors.message }"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-message' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="err-message" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Explanatory note -->
                  <p class="text-xs text-slate-500 italic">
                    Note: Submitting this form opens your email app with your message ready to send.
                  </p>

                  <!-- Submit Button -->
                  <div>
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-sm transition-all flex items-center justify-center gap-2 disabled:opacity-50"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Prepare & Send Email</span>
                    </button>
                  </div>

                  <!-- Accessible Feedback Message -->
                  <div 
                    v-if="formFeedbackMessage" 
                    aria-live="polite"
                    class="p-4 rounded-xl text-xs sm:text-sm font-medium leading-relaxed"
                    :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-rose-50 text-rose-900 border border-rose-200'"
                  >
                    {{ formFeedbackMessage }}
                  </div>

                </form>
              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-300 pt-16 pb-24 md:pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          
          <!-- Col 1: Brand -->
          <div class="space-y-4">
            <div class="flex items-center gap-3 text-white">
              <div class="size-9 rounded-lg bg-cyan-600 text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <span class="text-lg font-bold">{{ businessTitle }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Gentle, high-quality dental surgery in H-13, Islamabad. Specialising in scaling, root canals, crowns, and diagnostic consultations.
            </p>
            <div class="text-xs text-amber-400 font-medium">
              ★ 5.0 Rating (140+ Patient Reviews)
            </div>
          </div>

          <!-- Col 2: In-Page Navigation -->
          <div class="space-y-3">
            <h3 class="text-sm font-bold uppercase tracking-wider text-white">Quick Links</h3>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Treatments</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Clinic Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <!-- Col 3: Hours Summary -->
          <div class="space-y-3">
            <h3 class="text-sm font-bold uppercase tracking-wider text-white">Opening Timings</h3>
            <div class="text-xs text-slate-400 space-y-1.5">
              <p><strong class="text-slate-200">Mon – Thu:</strong> 11:00 AM – 10:00 PM</p>
              <p><strong class="text-slate-200">Sat – Sun:</strong> 11:00 AM – 10:00 PM</p>
              <p class="text-rose-400"><strong class="text-rose-400">Friday:</strong> Closed</p>
            </div>
          </div>

          <!-- Col 4: Address & Phone -->
          <div class="space-y-3">
            <h3 class="text-sm font-bold uppercase tracking-wider text-white">Clinic Address</h3>
            <p class="text-xs text-slate-400 leading-relaxed">
              {{ formattedAddress }}
            </p>
            <p class="text-xs text-slate-300 font-semibold pt-1">
              Phone: {{ businessPhone }}
            </p>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="text-slate-600">Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a 
          :href="phoneTelHref" 
          class="flex items-center justify-center gap-2 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 font-bold text-xs shadow-2xs"
        >
          <UIcon name="i-lucide-phone" class="size-4 text-cyan-600" />
          <span>Call Clinic</span>
        </a>
        <a 
          :href="appointmentUrl"
          :target="appointmentUrl.startsWith('http') ? '_blank' : undefined"
          :rel="appointmentUrl.startsWith('http') ? 'noopener noreferrer' : undefined"
          class="flex items-center justify-center gap-2 py-2.5 rounded-lg bg-(--brand) text-white font-bold text-xs shadow-2xs"
        >
          <UIcon name="i-lucide-calendar" class="size-4" />
          <span>Book Slot</span>
        </a>
      </div>
    </div>
  </div>
</template>
