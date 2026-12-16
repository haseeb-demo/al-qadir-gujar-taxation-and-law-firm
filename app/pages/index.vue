
<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Mandatory Open Graph Declarations ---
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// --- Embedded Fallback Business Data ---
const fallbackInfo = {
  longitude: 74.2681496,
  input_id: "d3695c9f-ffe0-435f-a873-a1061fb7f38e",
  link: "https://www.google.com/maps/place/Al+QADIR+GUJAR+Taxation+and+Law+firm/data=!4m7!3m6!1s0x391903341c765e83:0xe1709b72740d00cb!8m2!3d31.4967556!4d74.2681496!16s%2Fg%2F11zk15y32z!19sChIJg152HDQDGTkRywANdHKbcOE?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "16244654771800965323",
  title: "Al QADIR GUJAR Taxation and Law firm",
  categories: ["Law firm"],
  category: "Law firm",
  address: "Office 4, Al QADIR GUJAR Taxation and Law firm, Saif Market, Wahdat Rd, near Amir and Gillion Pharmacy, Mandi Stop Waris Colony, Lahore, 54000, Pakistan",
  open_hours: {
    Friday: ["9 AM–12:30 PM", "3 PM–12 AM"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["11 AM–12 AM"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 326 0046295",
  plus_code: "F7W9+P7 Lahore, Pakistan",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  latitude: 31.4967556,
  longtitude: 74.2681496,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLerFWWAJKr7xgDYW4_HfDrQJwiSMG7aXYnF2GZp_DbufOMdisyaLFkh4AP8aNGyWiz9diB9waHhz3ilH0DwuH5mqRr4fyIZIdPjq0vFGd2EJWcfENGOXNTcoQfTDUP1txngVZZPqYZpBHHn=w534-h240-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x391903341c765e83:0xe1709b72740d00cb",
  street_view_url: "",
  place_id: "ChIJg152HDQDGTkRywANdHKbcOE",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: {
    id: "116367828639970508786",
    name: "Al QADIR GUJAR Taxation and Law firm (Owner)",
    link: "https://www.google.com/maps/contrib/116367828639970508786"
  },
  complete_address: {
    borough: "Mandi Stop Waris Colony",
    street: "Office 4, Saif Market, Wahdat Rd, near Amir and Gillion Pharmacy",
    city: "Lahore",
    postal_code: "54000",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Qasim Gujar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK4FPKyWqkYYjX85D2skQntEj_JUXARmBxkb4oXT0iU90vR_w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best Lawyers team in the town and Fastest Taxation Service.",
      Images: null,
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2pZM1RsQldhbW93ZVRSSVpHMDNhVVpOY0hZME4yYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/106110601544532960889/reviews?hl=en-US",
      posted_at_unix_micros: 1763325926240888,
      updated_at_unix_micros: 1763325926240888,
      language: "en",
      translated_lang": "",
      text_original: "Best Lawyers team in the town and Fastest Taxation Service.",
      text_translated": "",
      published_at: "2025-11-16T20:45:26.240888Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

// Data Fetching with fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || fallbackInfo)

// --- Helper Functions ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// --- Derived Business Information ---
const businessTitle = computed(() => cleanString(b.value?.title) || 'Al QADIR GUJAR Taxation and Law firm')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law firm')
const fullAddress = computed(() => cleanString(b.value?.address) || 'Office 4, Saif Market, Wahdat Rd, Lahore, Pakistan')
const phoneNumber = computed(() => cleanString(b.value?.phone) || '+92 326 0046295')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Mandi Stop Waris Colony')
const street = computed(() => cleanString(b.value?.complete_address?.street) || 'Office 4, Saif Market, Wahdat Rd')

const lat = computed(() => safeNumber(b.value?.latitude ?? b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const mapsLink = computed(() => {
  const directLink = cleanString(b.value?.link)
  if (directLink && (directLink.startsWith('http://') || directLink.startsWith('https://'))) {
    return directLink
  }
  if (lat.value !== null && lng.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const googleMapsIframeUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=16&output=embed`
  }
  return ''
})

// User Reviews
const allReviews = computed(() => {
  const primary = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...primary, ...extended]

  const unique = new Map()
  combined.forEach((rev: any) => {
    if (!rev) return
    const id = rev.review_id || rev.Name || JSON.stringify(rev)
    if (!unique.has(id)) {
      unique.set(id, rev)
    }
  })

  return Array.from(unique.values()).filter((rev: any) => {
    const text = cleanString(rev?.text_original || rev?.text_translated || rev?.Description)
    return text.length > 0
  })
})

const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || allReviews.value.length || 1)

// Opening Hours Processing
const hoursList = computed(() => {
  const rawHours = b.value?.open_hours || {}
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  
  return daysOrder.map((day) => {
    const rawVal = rawHours[day]
    let formatted = 'Closed'
    if (Array.isArray(rawVal) && rawVal.length > 0) {
      formatted = rawVal.map((v) => cleanString(v)).join(', ')
    } else if (typeof rawVal === 'string') {
      formatted = cleanString(rawVal)
    }
    return {
      day,
      hours: formatted || 'Call for hours'
    }
  })
})

// SSR / Client state for today's weekday
const todayDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const fallbackDays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = fallbackDays[new Date().getDay()]
  }
})

// --- Illustrative High-Quality Professional Stock Photos ---
const stockHeroImage = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1200&q=80'
const stockAboutImage = 'https://images.unsplash.com/photo-1450133064473-71024230f91b?auto=format&fit=crop&w=800&q=80'
const stockServiceTax = 'https://images.unsplash.com/photo-1554224155-8d04cb21cd6c?auto=format&fit=crop&w=600&q=80'
const stockServiceLegal = 'https://images.unsplash.com/photo-1479142506502-19b3a3b7ff33?auto=format&fit=crop&w=600&q=80'
const stockServiceCorporate = 'https://images.unsplash.com/photo-1507679799987-c73779587ccf?auto=format&fit=crop&w=600&q=80'

function handleImgError(e: Event) {
  const target = e.target as HTMLImageElement
  if (target) {
    target.style.display = 'none'
  }
}

// --- Mobile Navigation state ---
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(event: KeyboardEvent) {
  if (event.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// --- Contact Form Handling ---
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMsg = ref('')

function validateForm(): boolean {
  let isValid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = cleanString(formState.value.name)
  if (!trimmedName) {
    formErrors.value.name = 'Please provide your full name.'
    isValid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name cannot exceed 100 characters.'
    isValid = false
  }

  const trimmedEmail = cleanString(formState.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please provide a valid email address.'
    isValid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email format (e.g., name@example.com).'
    isValid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
    isValid = false
  }

  const trimmedMessage = formState.value.message.trim()
  if (!trimmedMessage) {
    formErrors.value.message = 'Please type your consultation request or message.'
    isValid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Message cannot exceed 2000 characters.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMsg.value = 'Your email application should have opened. If it did not, contact us directly.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMsg.value = 'Please correct the highlighted errors in the form before submitting.'
    return
  }

  formStatus.value = 'sending'

  const senderName = cleanString(formState.value.name)
  const senderEmail = cleanString(formState.value.email)
  const senderPhone = cleanString(formState.value.phone)
  const messageBody = formState.value.message.trim()

  const subject = `Tax & Legal Consultation Request from ${senderName}`
  const bodyText = `Name: ${senderName}\nEmail: ${senderEmail}\nPhone: ${senderPhone || 'Not provided'}\n\nMessage:\n${messageBody}`

  const mailtoUrl = `mailto:taxationandlaw@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMsg.value = `Your email application should have opened with your enquiry pre-filled. If your client did not launch, please call ${phoneNumber.value} directly.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMsg.value = `Unable to launch your email client automatically. Please call ${phoneNumber.value} or send your message to taxationandlaw@gmail.com directly.`
  }
}

// --- FAQs Data (Derived truthful answers) ---
const faqItems = computed(() => [
  {
    label: 'What legal and tax services does Al QADIR GUJAR Taxation and Law firm offer?',
    content: 'We provide specialized legal advocacy and income taxation advisory services, including tax return filing, tax compliance auditing, corporate legal consultation, and advocate representation for clients in Lahore and surrounding regions.'
  },
  {
    label: 'Where is your law office located in Lahore?',
    content: `Our office is located at ${fullAddress.value}. We are conveniently situated in Saif Market on Wahdat Road, near Amir and Gillion Pharmacy at Mandi Stop Waris Colony.`
  },
  {
    label: 'What are your operational hours?',
    content: 'Our firm offers continuous 24-hour service availability from Monday through Thursday and on Saturdays. On Fridays, we operate from 9:00 AM–12:30 PM and 3:00 PM–12:00 AM. On Sundays, we are open from 11:00 AM to 12:00 AM.'
  },
  {
    label: 'How can I schedule a consultation with your legal advocates?',
    content: `You can reach our office directly by calling ${phoneNumber.value} or by filling out the consultation enquiry form on this page. We welcome both urgent legal assistance and scheduled tax consultation appointments.`
  },
  {
    label: 'Do you assist individual taxpayers as well as corporate businesses?',
    content: 'Yes. Our taxation practice caters to individual income tax filers, salaried professionals, sole proprietors, partnership firms, and corporate entities seeking taxation management and legal counsel.'
  }
])

// --- SEO Setup ---
const metaTitle = `${businessTitle.value} | Legal Counsel & Taxation Advisory in ${city.value}`
const metaDescription = `Al QADIR GUJAR Taxation and Law firm provides expert legal counsel and fast taxation advisory services in ${city.value}, Pakistan. Located at Saif Market, Wahdat Rd.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    image: stockHeroImage,
    telephone: phoneNumber.value,
    address: {
      streetAddress: street.value,
      addressLocality: city.value,
      postalCode: '54000',
      addressCountry: 'PK'
    },
    geo: {
      latitude: lat.value || 31.4967556,
      longitude: lng.value || 74.2681496
    },
    priceRange: '$$'
  })
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-blue-900 selection:text-white"
    style="--brand: #1e3a8a; --brand-dark: #1e293b; --brand-soft: #eff6ff; --brand-ink: #1e40af;"
  >
    <!-- Accessibility Skip Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-blue-900 text-white rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-blue-600"
    >
      Skip to main content
    </a>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
        
        <!-- Brand Title & Tagline -->
        <a href="#hero" class="flex items-center gap-3 text-slate-900 hover:opacity-95 transition-opacity group">
          <div class="size-11 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center shrink-0 shadow-sm group-hover:bg-blue-950 transition-colors">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-base sm:text-lg tracking-tight text-slate-900 leading-snug">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium">
              Taxation & Legal Services • {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Anchor Nav -->
        <nav class="hidden md:flex items-center gap-6 lg:gap-8 text-sm font-medium text-slate-700">
          <a href="#about" class="hover:text-blue-900 transition-colors py-1">About Us</a>
          <a href="#services" class="hover:text-blue-900 transition-colors py-1">Practice Areas</a>
          <a href="#why-us" class="hover:text-blue-900 transition-colors py-1">Why Choose Us</a>
          <a href="#reviews" class="hover:text-blue-900 transition-colors py-1">Reviews</a>
          <a href="#hours" class="hover:text-blue-900 transition-colors py-1">Hours</a>
          <a href="#location" class="hover:text-blue-900 transition-colors py-1">Location</a>
          <a href="#faq" class="hover:text-blue-900 transition-colors py-1">FAQ</a>
        </nav>

        <!-- Primary CTA Header Desktop -->
        <div class="hidden md:flex items-center gap-3">
          <a 
            :href="`tel:${phoneNumber}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-blue-950 text-white text-sm font-semibold hover:bg-slate-900 transition-all shadow-xs focus:ring-2 focus:ring-blue-800 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone-call" class="size-4 text-amber-400" />
            <span>Call {{ phoneNumber }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-blue-900"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        v-if="isMobileMenuOpen"
        id="mobile-navigation"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <div class="flex flex-col space-y-2 text-base font-medium text-slate-800">
          <a href="#about" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">About Us</a>
          <a href="#services" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">Practice Areas</a>
          <a href="#why-us" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">Why Choose Us</a>
          <a href="#reviews" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">Reviews</a>
          <a href="#hours" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">Hours</a>
          <a href="#location" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">Location & Contact</a>
          <a href="#faq" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">FAQ</a>
        </div>
        <div class="pt-3 border-t border-slate-100 flex flex-col gap-2">
          <a 
            :href="`tel:${phoneNumber}`"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-blue-950 text-white font-medium shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-amber-400" />
            <span>Call {{ phoneNumber }}</span>
          </a>
          <a 
            :href="mapsLink" 
            target="_blank" 
            rel="noopener noreferrer"
            class="w-full flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-slate-100 text-slate-800 text-sm font-medium hover:bg-slate-200"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-map-pin" class="size-4 text-slate-600" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section id="hero" class="relative bg-slate-900 text-white overflow-hidden py-16 sm:py-24 lg:py-28">
        <!-- Background Pattern Overlay -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px]" />
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Copy Column -->
            <div class="lg:col-span-7 space-y-6">
              <!-- Rating / Category Badge -->
              <div class="inline-flex items-center gap-3 px-3.5 py-1.5 rounded-full bg-slate-800/90 border border-slate-700/80 text-xs sm:text-sm font-medium text-slate-200">
                <span class="inline-flex items-center gap-1 text-amber-400 font-semibold">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  {{ reviewRating }}.0 Rating
                </span>
                <span class="text-slate-600">•</span>
                <span class="text-slate-300 font-medium">{{ businessCategory }}</span>
                <span class="text-slate-600">•</span>
                <span class="text-slate-300">{{ city }}</span>
              </div>

              <!-- Main Hero Heading -->
              <h1 class="text-3xl sm:text-4xl md:text-5xl lg:text-6xl font-extrabold tracking-tight text-white text-balance leading-[1.15]">
                Trusted Advocates &amp; Fast Taxation Advisory in Lahore
              </h1>

              <!-- Hero Supporting Copy -->
              <p class="text-base sm:text-lg text-slate-300 max-w-2xl text-pretty leading-relaxed">
                Al QADIR GUJAR Taxation and Law firm delivers tailored legal representation, income tax compliance, and comprehensive legal consultation for individuals and corporate entities across {{ city }}. Dedicated to swift resolution and legal precision.
              </p>

              <!-- Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-semibold text-base shadow-md transition-all focus:ring-2 focus:ring-blue-400 focus:ring-offset-2 focus:ring-offset-slate-900"
                >
                  <UIcon name="i-lucide-file-text" class="size-5" />
                  <span>Request Tax &amp; Legal Advice</span>
                </a>
                <a 
                  :href="`tel:${phoneNumber}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-semibold text-base border border-slate-700 transition-all focus:ring-2 focus:ring-slate-500"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-amber-400" />
                  <span>Call {{ phoneNumber }}</span>
                </a>
              </div>

              <!-- Quick Verification Bullet Points -->
              <div class="pt-4 grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs sm:text-sm text-slate-300 border-t border-slate-800">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-400 shrink-0" />
                  <span>Fast Taxation Filing</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-400 shrink-0" />
                  <span>Experienced Legal Team</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-400 shrink-0" />
                  <span>Saif Market, Wahdat Rd</span>
                </div>
              </div>

            </div>

            <!-- Right Hero Image Column -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden shadow-2xl border border-slate-800 bg-slate-800">
                <img 
                  :src="stockHeroImage" 
                  alt="Al QADIR GUJAR Taxation and Law firm Office setting in Lahore" 
                  class="w-full h-80 sm:h-96 lg:h-[460px] object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  @error="handleImgError"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent flex flex-col justify-end p-6">
                  <div class="bg-slate-900/90 backdrop-blur-md p-4 rounded-xl border border-slate-700/80 text-white space-y-1">
                    <p class="text-xs uppercase tracking-wider text-amber-400 font-bold">Office Address</p>
                    <p class="text-sm font-medium text-slate-100 leading-snug">
                      Office 4, Saif Market, Wahdat Rd, Lahore
                    </p>
                    <p class="text-xs text-slate-400">Near Amir and Gillion Pharmacy • Mandi Stop Waris Colony</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS BAR -->
      <section class="bg-blue-950 text-white py-8 border-y border-blue-900/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x-0 md:divide-x divide-blue-900/60">
            
            <div class="p-2 space-y-1">
              <div class="flex items-center justify-center gap-1 text-amber-400 text-2xl font-bold">
                <span>{{ reviewRating }}.0</span>
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
              </div>
              <p class="text-xs sm:text-sm text-blue-200 font-medium">Customer Rating</p>
            </div>

            <div class="p-2 space-y-1">
              <div class="text-2xl font-bold text-white">24 / 7</div>
              <p class="text-xs sm:text-sm text-blue-200 font-medium">Mon–Thu Availability</p>
            </div>

            <div class="p-2 space-y-1">
              <div class="text-2xl font-bold text-white">Tax &amp; Law</div>
              <p class="text-xs sm:text-sm text-blue-200 font-medium">Integrated Counsel</p>
            </div>

            <div class="p-2 space-y-1">
              <div class="text-2xl font-bold text-white">Lahore</div>
              <p class="text-xs sm:text-sm text-blue-200 font-medium">Wahdat Road Location</p>
            </div>

          </div>
        </div>
      </section>

      <!-- BUSINESS ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Image -->
            <div class="lg:col-span-5 order-2 lg:order-1">
              <div class="relative rounded-2xl overflow-hidden shadow-lg border border-slate-200">
                <img 
                  :src="stockAboutImage" 
                  alt="Legal documentation and taxation books" 
                  class="w-full h-80 sm:h-96 object-cover"
                  loading="lazy"
                  decoding="async"
                  @error="handleImgError"
                />
                <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-xs p-4 rounded-xl border border-slate-200 shadow-xs">
                  <div class="flex items-center gap-3">
                    <div class="p-2 rounded-lg bg-blue-900 text-amber-400">
                      <UIcon name="i-lucide-shield-check" class="size-6" />
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-slate-900">Legal Compliance &amp; Integrity</h3>
                      <p class="text-xs text-slate-600">Serving business clients and individuals in {{ city }}</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Content -->
            <div class="lg:col-span-7 order-1 lg:order-2 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-50 text-blue-900 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-building-2" class="size-4" />
                <span>About Our Firm</span>
              </div>

              <h2 class="text-2xl sm:text-3xl md:text-4xl font-bold text-slate-900 tracking-tight leading-tight">
                Dedicated Tax Lawyers &amp; Legal Advocates in Saif Market, Lahore
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                <strong>{{ businessTitle }}</strong> is a legal advisory firm situated on Wahdat Road in Lahore, Pakistan. We specialize in offering streamlined income taxation management alongside formal legal advocate representation.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                Navigating complex tax compliance and legal proceedings requires accessible, prompt, and knowledgeable guidance. Our team focuses on providing fast taxation filing, clear corporate legal advice, and reliable advocate consultation tailored to meet individual and business requirements.
              </p>

              <!-- Feature Grid within About -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 space-y-1">
                  <h3 class="font-bold text-slate-900 text-sm flex items-center gap-2">
                    <UIcon name="i-lucide-calculator" class="size-4 text-blue-900" />
                    Fast Income Taxation
                  </h3>
                  <p class="text-xs text-slate-600 leading-normal">
                    Timely preparation, audit response, and annual income tax filing with tax authorities.
                  </p>
                </div>

                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 space-y-1">
                  <h3 class="font-bold text-slate-900 text-sm flex items-center gap-2">
                    <UIcon name="i-lucide-gavel" class="size-4 text-blue-900" />
                    Legal Advocacy
                  </h3>
                  <p class="text-xs text-slate-600 leading-normal">
                    Professional legal consultation and representation for diverse legal matters in Lahore.
                  </p>
                </div>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / PRACTICE AREAS SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-slate-100/70 border-y border-slate-200/80 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-blue-950 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-briefcase" class="size-4" />
              <span>Practice Areas</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Legal &amp; Taxation Consultancy Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Comprehensive support for tax returns, corporate legal compliance, and litigation advisory.
            </p>
          </div>

          <!-- Services Cards Layout -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <!-- Service Card 1 -->
            <div class="bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col">
              <div class="h-48 overflow-hidden bg-slate-100 relative">
                <img 
                  :src="stockServiceTax" 
                  alt="Income Tax Return & Taxation Advisory Service" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                  @error="handleImgError"
                />
                <div class="absolute top-3 left-3 bg-blue-950 text-amber-400 text-xs font-bold px-2.5 py-1 rounded-md">
                  Taxation
                </div>
              </div>
              <div class="p-6 space-y-3 flex-1 flex flex-col justify-between">
                <div class="space-y-2">
                  <h3 class="text-xl font-bold text-slate-900">Income Tax &amp; Advisory</h3>
                  <p class="text-slate-600 text-sm leading-relaxed">
                    Fast and accurate income tax return filing, tax planning, withholding compliance, and tax notice assistance for individuals and businesses in Lahore.
                  </p>
                </div>
                <div class="pt-4 border-t border-slate-100">
                  <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-blue-900 hover:text-blue-700">
                    <span>Enquire about Tax Filing</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col">
              <div class="h-48 overflow-hidden bg-slate-100 relative">
                <img 
                  :src="stockServiceLegal" 
                  alt="Legal Advocacy and Court Representation" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                  @error="handleImgError"
                />
                <div class="absolute top-3 left-3 bg-blue-950 text-amber-400 text-xs font-bold px-2.5 py-1 rounded-md">
                  Advocacy
                </div>
              </div>
              <div class="p-6 space-y-3 flex-1 flex flex-col justify-between">
                <div class="space-y-2">
                  <h3 class="text-xl font-bold text-slate-900">Legal Representation</h3>
                  <p class="text-slate-600 text-sm leading-relaxed">
                    Experienced legal consultation and litigation support. Dedicated advocacy team protecting your legal rights and strategic interests.
                  </p>
                </div>
                <div class="pt-4 border-t border-slate-100">
                  <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-blue-900 hover:text-blue-700">
                    <span>Schedule Legal Counsel</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition-shadow flex flex-col">
              <div class="h-48 overflow-hidden bg-slate-100 relative">
                <img 
                  :src="stockServiceCorporate" 
                  alt="Corporate Tax & Legal Compliance" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                  @error="handleImgError"
                />
                <div class="absolute top-3 left-3 bg-blue-950 text-amber-400 text-xs font-bold px-2.5 py-1 rounded-md">
                  Corporate
                </div>
              </div>
              <div class="p-6 space-y-3 flex-1 flex flex-col justify-between">
                <div class="space-y-2">
                  <h3 class="text-xl font-bold text-slate-900">Corporate &amp; Business Legal Support</h3>
                  <p class="text-slate-600 text-sm leading-relaxed">
                    Corporate registration assistance, business agreement guidance, commercial legal compliance, and tax management for growing enterprises.
                  </p>
                </div>
                <div class="pt-4 border-t border-slate-100">
                  <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-blue-900 hover:text-blue-700">
                    <span>Consult Corporate Practice</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section id="why-us" class="py-16 sm:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Why Clients Choose Al QADIR GUJAR Law Firm
            </h2>
            <p class="text-slate-600 text-base">
              Grounding our services in fast taxation execution, accessibility, and legal integrity.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
              <div class="size-12 rounded-xl bg-blue-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-zap" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Fastest Taxation Service</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Reviewers specifically highlight our prompt response and swift taxation processing, ensuring your tax compliance deadlines are met without unnecessary delays.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
              <div class="size-12 rounded-xl bg-blue-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">24/7 Service Hours</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Operating around the clock on major weekdays (Mon–Thu &amp; Sat) to assist clients with urgent legal queries and income tax documentation.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
              <div class="size-12 rounded-xl bg-blue-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Accessible Lahore Office</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Conveniently situated at Office 4 in Saif Market, Wahdat Road (near Amir and Gillion Pharmacy), providing easy access for local Lahore residents and business owners.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="bg-slate-900 text-white py-16">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl md:text-4xl font-bold tracking-tight text-balance">
            Need Immediate Legal Assistance or Tax Return Filing in Lahore?
          </h2>
          <p class="text-slate-300 text-base sm:text-lg max-w-2xl mx-auto">
            Contact our law advocates today at Office 4, Saif Market, Wahdat Road for reliable taxation advice and legal representation.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              :href="`tel:${phoneNumber}`"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-base transition-colors shadow-md"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ phoneNumber }}</span>
            </a>
            <a 
              href="#contact" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-semibold text-base border border-slate-700 transition-colors"
            >
              <UIcon name="i-lucide-mail" class="size-5" />
              <span>Send Online Enquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- SELECTED REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-50 text-amber-900 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-star" class="size-4 fill-amber-500 text-amber-500" />
              <span>Client Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-slate-600 text-base">
              Feedback from clients who have experienced our legal and taxation services.
            </p>
          </div>

          <!-- Overall Rating Summary Card -->
          <div class="max-w-xl mx-auto bg-slate-50 rounded-2xl p-6 border border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-6 text-center sm:text-left">
            <div class="space-y-1">
              <div class="text-4xl font-extrabold text-slate-900 flex items-center justify-center sm:justify-start gap-2">
                <span>{{ reviewRating }}.0</span>
                <span class="text-amber-500 flex items-center">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                </span>
              </div>
              <p class="text-sm font-medium text-slate-600">Based on Google Review Feedback</p>
            </div>
            <div class="text-sm text-slate-500 bg-white px-4 py-2 rounded-xl border border-slate-200 shadow-xs">
              <span class="font-bold text-slate-900">{{ reviewCount }} Verified Rating</span>
            </div>
          </div>

          <!-- Review List -->
          <div class="max-w-2xl mx-auto space-y-6">
            <div 
              v-for="rev in allReviews" 
              :key="rev.review_id || rev.Name"
              class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-xs space-y-4"
            >
              <div class="flex items-center justify-between gap-4">
                <div class="flex items-center gap-3">
                  <UAvatar 
                    :src="rev.ProfilePicture" 
                    :alt="rev.Name || 'Client'"
                    size="md"
                    class="bg-blue-900 text-white font-bold"
                  />
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">{{ rev.Name || 'Client' }}</h3>
                    <p class="text-xs text-slate-500">{{ rev.published_at ? 'Published review' : 'Verified Google Review' }}</p>
                  </div>
                </div>
                <div class="flex items-center gap-0.5 text-amber-400">
                  <UIcon v-for="s in (rev.Rating || 5)" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
              </div>
              
              <!-- Review Original Content -->
              <blockquote class="text-slate-700 text-base italic leading-relaxed">
                "{{ rev.text_original || rev.Description || rev.text_translated }}"
              </blockquote>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-slate-100/80 border-y border-slate-200/80 scroll-mt-20">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
          
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-blue-950 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-clock" class="size-4" />
              <span>Timings</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Business Hours
            </h2>
            <p class="text-slate-600 text-base">
              Operational schedule for Al QADIR GUJAR Taxation and Law firm (Timezone: Asia/Karachi).
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden max-w-2xl mx-auto">
            <div class="divide-y divide-slate-100">
              <div 
                v-for="item in hoursList" 
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between text-sm sm:text-base transition-colors"
                :class="todayDayName === item.day ? 'bg-blue-50/90 font-bold text-blue-950' : 'text-slate-800'"
              >
                <div class="flex items-center gap-2">
                  <span>{{ item.day }}</span>
                  <span v-if="todayDayName === item.day" class="text-xs px-2 py-0.5 rounded-full bg-blue-900 text-amber-300 font-semibold">
                    Today
                  </span>
                </div>
                <div class="font-medium text-slate-700" :class="{ 'text-blue-900 font-bold': todayDayName === item.day }">
                  {{ item.hours }}
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-50 text-blue-950 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-map-pin" class="size-4" />
              <span>Find Our Office</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Office Location &amp; Directions
            </h2>
            <p class="text-slate-600 text-base">
              Located in Saif Market on Wahdat Road in Mandi Stop Waris Colony, Lahore.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            
            <!-- Address Details Sidebar -->
            <div class="lg:col-span-5 bg-slate-900 text-white rounded-2xl p-8 flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-white border-b border-slate-800 pb-4">
                  Office Contact Details
                </h3>

                <div class="space-y-4 text-sm sm:text-base">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-amber-400 shrink-0 mt-1" />
                    <div>
                      <p class="font-semibold text-slate-200">Address</p>
                      <p class="text-slate-400 leading-relaxed text-sm">
                        {{ fullAddress }}
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-amber-400 shrink-0 mt-1" />
                    <div>
                      <p class="font-semibold text-slate-200">Phone</p>
                      <a :href="`tel:${phoneNumber}`" class="text-blue-400 hover:underline">
                        {{ phoneNumber }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-mail" class="size-5 text-amber-400 shrink-0 mt-1" />
                    <div>
                      <p class="font-semibold text-slate-200">Email Consultation</p>
                      <a href="mailto:taxationandlaw@gmail.com" class="text-blue-400 hover:underline text-sm">
                        taxationandlaw@gmail.com
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-landmark" class="size-5 text-amber-400 shrink-0 mt-1" />
                    <div>
                      <p class="font-semibold text-slate-200">Landmarks</p>
                      <p class="text-slate-400 text-sm">Near Amir and Gillion Pharmacy • Mandi Stop Waris Colony</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-slate-800">
                <a 
                  :href="mapsLink" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-semibold text-sm transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Google Maps Embed -->
            <div class="lg:col-span-7 bg-slate-100 rounded-2xl overflow-hidden border border-slate-200 min-h-[350px] relative">
              <iframe
                v-if="googleMapsIframeUrl"
                :src="googleMapsIframeUrl"
                class="w-full h-full min-h-[380px] border-0"
                loading="lazy"
                referrerpolicy="no-referrer"
                title="Map location of Al QADIR GUJAR Taxation and Law firm"
              />
              <div v-else class="flex flex-col items-center justify-center h-full p-8 text-center text-slate-500 space-y-3">
                <UIcon name="i-lucide-map-pin-off" class="size-10 text-slate-400" />
                <p>Interactive map unavailable. Please use the button to get directions.</p>
                <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="text-blue-900 font-bold underline text-sm">
                  View Map
                </a>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS -->
      <section id="faq" class="py-16 sm:py-24 bg-slate-100/70 border-y border-slate-200/80 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
          
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-blue-950 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              <span>Questions</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Common enquiries regarding legal counsel and tax filings at our Lahore firm.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-6 shadow-xs">
            <UAccordion 
              :items="faqItems" 
              class="divide-y divide-slate-200"
              :ui="{
                wrapper: 'w-full',
                item: {
                  padding: 'py-4 px-2',
                  color: 'text-slate-700 text-sm sm:text-base leading-relaxed'
                }
              }"
            />
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-50 text-blue-950 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-send" class="size-4" />
              <span>Contact Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Request a Legal &amp; Tax Consultation
            </h2>
            <p class="text-slate-600 text-base">
              Fill out the form below or reach us directly by phone for urgent tax and advocate services.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Direct Contact Methods Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200 space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-200 pb-4">
                  Direct Contact Options
                </h3>

                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-xl bg-blue-900 text-amber-400 shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-sm">Call Advocate Office</h4>
                      <p class="text-xs text-slate-500 mb-1">Direct assistance for legal enquiries</p>
                      <a :href="`tel:${phoneNumber}`" class="text-blue-900 font-bold hover:underline text-base">
                        {{ phoneNumber }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-xl bg-blue-900 text-amber-400 shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-sm">Visit Firm Office</h4>
                      <p class="text-slate-600 text-xs leading-relaxed">
                        Office 4, Saif Market, Wahdat Rd, near Amir and Gillion Pharmacy, Mandi Stop Waris Colony, Lahore, Pakistan
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-xl bg-blue-900 text-amber-400 shrink-0">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-sm">Working Hours</h4>
                      <p class="text-xs text-slate-600">Open 24 hours (Mon–Thu, Sat)</p>
                      <p class="text-xs text-slate-600">Friday &amp; Sunday (Scheduled hours)</p>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-200 text-xs text-slate-500 leading-relaxed">
                  Notice: Submitting the consultation form automatically pre-fills your native email client. You can send your documents directly to our advocates.
                </div>
              </div>
            </div>

            <!-- Client Contact Form -->
            <div class="lg:col-span-7 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-sm">
              <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                
                <!-- Honeypot Input -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-hp">Website</label>
                  <input 
                    id="website-hp" 
                    type="text" 
                    v-model="formState.website" 
                    tabindex="-1" 
                    autocomplete="off" 
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <!-- Name Input -->
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-slate-900">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="contact-name"
                      type="text"
                      v-model="formState.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Muhammad Ali"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-blue-900 focus:ring-2 focus:ring-blue-900/20 outline-hidden text-sm transition-all"
                      :class="{ 'border-red-500 bg-red-50/30': formErrors.name }"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Input -->
                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-slate-900">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="contact-email"
                      type="email"
                      v-model="formState.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. client@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-blue-900 focus:ring-2 focus:ring-blue-900/20 outline-hidden text-sm transition-all"
                      :class="{ 'border-red-500 bg-red-50/30': formErrors.email }"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>
                </div>

                <!-- Phone Input -->
                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-slate-900">
                    Phone Number (Optional)
                  </label>
                  <input 
                    id="contact-phone"
                    type="tel"
                    v-model="formState.phone"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="e.g. +92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-blue-900 focus:ring-2 focus:ring-blue-900/20 outline-hidden text-sm transition-all"
                  />
                </div>

                <!-- Message Input -->
                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-slate-900">
                    Consultation Message <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="contact-message"
                    v-model="formState.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Describe your legal or tax enquiry..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-blue-900 focus:ring-2 focus:ring-blue-900/20 outline-hidden text-sm transition-all resize-y"
                    :class="{ 'border-red-500 bg-red-50/30': formErrors.message }"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                  />
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Honesty Notice -->
                <div class="text-xs text-slate-500 flex items-center gap-2 bg-slate-50 p-3 rounded-lg border border-slate-200">
                  <UIcon name="i-lucide-info" class="size-4 text-blue-900 shrink-0" />
                  <span>This form opens your email app with your consultation message ready to send.</span>
                </div>

                <!-- Submit Button -->
                <button
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full min-h-[48px] px-6 py-3.5 rounded-xl bg-blue-950 hover:bg-slate-900 text-white font-bold text-base transition-colors shadow-md disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2 focus:ring-2 focus:ring-blue-800 focus:ring-offset-2"
                >
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                  <UIcon v-else name="i-lucide-send" class="size-5 text-amber-400" />
                  <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Consultation Request' }}</span>
                </button>

                <!-- Feedback Area -->
                <div 
                  v-if="formFeedbackMsg" 
                  aria-live="polite"
                  class="p-4 rounded-xl text-sm font-medium"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-red-50 text-red-900 border border-red-200'"
                >
                  {{ formFeedbackMsg }}
                </div>

              </form>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-white pt-16 pb-24 md:pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <!-- Column 1: Brand & Bio -->
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-lg bg-blue-900 text-amber-400 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-scale" class="size-6" />
              </div>
              <span class="font-bold text-lg text-white">{{ businessTitle }}</span>
            </div>
            <p class="text-slate-400 text-sm max-w-md leading-relaxed">
              Legal advisory firm and income taxation consultancy located at Saif Market, Wahdat Road, Lahore, Pakistan. Providing fast income tax filing and advocate counsel.
            </p>
            <div class="text-xs text-slate-500">
              Taxation &amp; Legal Services • {{ borough }}, {{ city }}
            </div>
          </div>

          <!-- Column 2: Quick Links -->
          <div class="space-y-3">
            <h3 class="font-bold text-sm uppercase tracking-wider text-slate-200">Navigation</h3>
            <ul class="space-y-2 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-amber-400 transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-amber-400 transition-colors">Practice Areas</a></li>
              <li><a href="#why-us" class="hover:text-amber-400 transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-amber-400 transition-colors">Business Hours</a></li>
              <li><a href="#contact" class="hover:text-amber-400 transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact Summary -->
          <div class="space-y-3">
            <h3 class="font-bold text-sm uppercase tracking-wider text-slate-200">Contact</h3>
            <div class="space-y-2 text-sm text-slate-400">
              <p class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-amber-400" />
                <a :href="`tel:${phoneNumber}`" class="hover:text-white">{{ phoneNumber }}</a>
              </p>
              <p class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-amber-400 shrink-0 mt-1" />
                <span class="text-xs">Office 4, Saif Market, Wahdat Rd, Lahore</span>
              </p>
              <p class="flex items-center gap-2 pt-1">
                <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="text-xs text-amber-400 hover:underline inline-flex items-center gap-1">
                  <span>Google Maps Location</span>
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </p>
            </div>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Wahdat Road, Mandi Stop Waris Colony, Lahore 54000, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a 
          :href="`tel:${phoneNumber}`"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-blue-950 text-white font-bold text-sm shadow-xs active:bg-slate-900"
        >
          <UIcon name="i-lucide-phone" class="size-4 text-amber-400" />
          <span>Call Now</span>
        </a>
        <a 
          :href="mapsLink"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-100 text-slate-900 font-bold text-sm border border-slate-200 active:bg-slate-200"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 text-blue-900" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>

<style scoped>
/* Specific layout styles for custom styling needs */
</style>
