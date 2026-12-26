<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded raw business data as single source of truth fallback
const rawEmbeddedData = {
  "longitude": -120.1772716,
  "input_id": "1d80cd55-ff7f-4b55-95d1-91ad6cc8e40a",
  "link": "https://www.google.com/maps/place/Mike%27s+Property+%26+Building+Maintenance/data=!4m7!3m6!1s0x80945d1c2469b241:0x30a772148f4e7e76!8m2!3d36.8473796!4d-120.1772716!16s%2Fg%2F11h1_016k1!19sChIJQbJpJBxdlIARdn5OjxRypzA?authuser=0&hl=en&g_ep=EgoyMDI2MTIxNi4wIJJjKgBIAVAD&rclk=1",
  "cid": "3505896267560418934",
  "title": "Mike's Property & Building Maintenance",
  "categories": [
    "Handyman/Handywoman/Handyperson",
    "Carpenter",
    "Concrete contractor",
    "Service establishment",
    "Fire damage restoration service",
    "House cleaning service",
    "Masonry contractor",
    "Painter",
    "Window cleaning service"
  ],
  "category": "Handyman/Handywoman/Handyperson",
  "address": "",
  "open_hours": {},
  "popular_times": {},
  "web_site": "",
  "phone": "(559) 721-9500",
  "plus_code": "",
  "review_count": 2,
  "review_rating": 3,
  "reviews_per_rating": {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  },
  "latitude": 36.8473796,
  "longtitude": -120.1772716,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AL4_8WjCbCOGEIKWGteFLHpJN-v9V-kvxOK2Fz0NmFuQ-sAlqEMLsjCVSF31WVMfEfwsNnYHifVv3Dp81Gte2G6gY8Dsb4789gg774FrICMOioImvfZFzAv8TW4S-MFy0hemkZJQz4WIHw=w408-h634-k-no",
  "timezone": "America/Los_Angeles",
  "price_range": "",
  "data_id": "0x80945d1c2469b241:0x30a772148f4e7e76",
  "street_view_url": "",
  "place_id": "ChIJQbJpJBxdlIARdn5OjxRypzA",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "108425883575870097833",
    "name": "Mike's Property & Building Maintenance (Owner)",
    "link": "https://www.google.com/maps/contrib/108425883575870097833"
  },
  "complete_address": {
    "borough": "",
    "street": "",
    "city": "",
    "postal_code": "",
    "state": "",
    "country": ""
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Sharon Williams",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIDBpVetHqT0AgDyrOngMbPUOwQSs4_oocnA87WOEjiNlfO9g=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Mike & Angela recently worked on our 8' x 22' outside deck (+ steps front and back) on which the previous owner had placed indoor/outdoor carpet with lots of glue.  We wanted to eliminate the carpeting which required LOTS of scraping and sanding work to get the wood ready to prime, seal, paint and install new trim.\n\nWe are very grateful to have found Mike's Property and Building Maintenance.  The deck may be small but the job was a lot of hard work.  These folks are very thorough, steady, do excellent work, have an eye for detail, and go the extra mile to make even the little things right.  Their price was more than fair.  And they keep you informed all along the way.   We'll be using them again in the future for other projects.",
      "Images": null,
      "When": "7 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUM0eFBmUER3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/108447875869911974061/reviews?hl=en-US",
      "posted_at_unix_micros": 1559502356935793,
      "updated_at_unix_micros": 1559502356935793,
      "language": "en",
      "translated_lang": "",
      "text_original": "Mike & Angela recently worked on our 8' x 22' outside deck (+ steps front and back) on which the previous owner had placed indoor/outdoor carpet with lots of glue.  We wanted to eliminate the carpeting which required LOTS of scraping and sanding work to get the wood ready to prime, seal, paint and install new trim.\n\nWe are very grateful to have found Mike's Property and Building Maintenance.  The deck may be small but the job was a lot of hard work.  These folks are very thorough, steady, do excellent work, have an eye for detail, and go the extra mile to make even the little things right.  Their price was more than fair.  And they keep you informed all along the way.   We'll be using them again in the future for other projects.",
      "text_translated": "",
      "reply_text_original": "Thank You Sharon & Mark. Couldnt Have Asked For Better Customers You Too Are Great People. Would Be Glad To Do Anything For You Too. Perfect Customers.",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1560192269000000,
      "reply_updated_at_unix_micros": 1560192269000000,
      "published_at": "2019-06-02T19:05:56.935793Z"
    },
    {
      "Name": "Sabreen Brar",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocK_u22g1TnT732vV6oTrNxN8RR6iky7cXx84fBUJoX6I-66Mg=s120-c-rp-mo-ba12-br100",
      "Rating": 1,
      "Description": "SCAM. I was very disappointed by this company. Mike and I spoke for a few days over email  and he sent me a proposal for granite installation which I signed and he then asked for me to pay material fees. I asked if I could meet him in person first before paying and he agreed, then blew me off completely. I am not 100% sure if this was a SCAM but it's been 1 week since we were supposed to have started and I have heard NOTHING. I emailed, texted and called. Just the fact that he asked for the 500$ fee and then did not show up to meet in person, or even contact me again is what makes me that this was a scam. Warning any others that come into contact. At the very least it was extremely unprofessional.",
      "Images": null,
      "When": "6 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUNjOWEzMG5BRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 1,
      "author_url": "https://www.google.com/maps/contrib/101271704262587184409/reviews?hl=en-US",
      "posted_at_unix_micros": 1584599667608582,
      "updated_at_unix_micros": 1584599667608582,
      "language": "en",
      "translated_lang": "",
      "text_original": "SCAM. I was very disappointed by this company. Mike and I spoke for a few days over email  and he sent me a proposal for granite installation which I signed and he then asked for me to pay material fees. I asked if I could meet him in person first before paying and he agreed, then blew me off completely. I am not 100% sure if this was a SCAM but it's been 1 week since we were supposed to have started and I have heard NOTHING. I emailed, texted and called. Just the fact that he asked for the 500$ fee and then did not show up to meet in person, or even contact me again is what makes me that this was a scam. Warning any others that come into contact. At the very least it was extremely unprofessional.",
      "text_translated": "",
      "published_at": "2020-03-19T06:34:27.608582Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null,
  "site_kind": "none"
}

// Data fetching with runtime fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
}).catch(() => ({ data: ref(null) }))

// Single source of truth computation
const b = computed(() => liveData.value || rawEmbeddedData)

// Helper functions for data sanitization
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const str = val.trim().replace(/\s+/g, ' ')
  return str.toLowerCase() === 'n/a' ? '' : str
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived business details
const title = computed(() => cleanString(b.value?.title) || "Mike's Property & Building Maintenance")
const primaryCategory = computed(() => cleanString(b.value?.category) || 'Handyman & Property Maintenance')
const phone = computed(() => cleanString(b.value?.phone) || '(559) 721-9500')
const phoneTel = computed(() => phone.value.replace(/[^0-9+]/g, ''))
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`)
const thumbnail = computed(() => cleanString(b.value?.thumbnail))

const lat = computed(() => safeNumber(b.value?.latitude) ?? 36.8473796)
const lng = computed(() => safeNumber(b.value?.longitude ?? (b.value as Record<string, unknown>)?.longtitude) ?? -120.1772716)

const mapEmbedUrl = computed(() => {
  if (lat.value && lng.value) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=13&output=embed`
  }
  return ''
})

const categoriesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  return cats.length ? cats.map(c => cleanString(c)).filter(Boolean) : [
    'Handyman/Handywoman/Handyperson',
    'Carpenter',
    'Concrete contractor',
    'Fire damage restoration service',
    'House cleaning service',
    'Masonry contractor',
    'Painter',
    'Window cleaning service'
  ]
})

// Review statistics & processing
const reviewRating = computed(() => safeNumber(b.value?.review_rating) ?? 3.0)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 2)

const reviewsList = computed(() => {
  const reviews = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  const seen = new Set<string>()
  const result = []

  for (const r of reviews) {
    const id = cleanString(r.review_id) || cleanString(r.Name)
    if (!id || seen.has(id)) continue
    seen.add(id)

    const name = cleanString(r.Name) || 'Customer'
    const rating = safeNumber(r.Rating ?? r.rating_float) ?? 5
    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue

    const publishedAt = cleanString(r.published_at) || cleanString(r.When)
    const profilePic = cleanString(r.ProfilePicture)
    const replyText = cleanString(r.reply_text_original)

    result.push({
      id,
      name,
      rating,
      text,
      publishedAt,
      profilePic,
      replyText
    })
  }
  return result
})

// Curated service details matching business categories
const servicesData = computed(() => [
  {
    title: 'Carpentry & Woodworking',
    icon: 'i-lucide-hammer',
    desc: 'Custom framing, wood deck restoration, trim installation, sanding, sealing, and structural repairs.'
  },
  {
    title: 'Painting & Surface Preparation',
    icon: 'i-lucide-paint-bucket',
    desc: 'Interior and exterior priming, sealing, thorough scraping, sanding, and fine finish coat painting.'
  },
  {
    title: 'Concrete & Masonry Contracting',
    icon: 'i-lucide-brick-wall',
    desc: 'Concrete repair, stone masonry, doorstep upgrades, structural patching, and outdoor walkway maintenance.'
  },
  {
    title: 'Fire Damage Restoration',
    icon: 'i-lucide-flame',
    desc: 'Emergency property cleanup, fire damage remediation, structural restoration, and surface re-conditioning.'
  },
  {
    title: 'House & Window Cleaning',
    icon: 'i-lucide-sparkles',
    desc: 'Deep property cleaning, exterior surface wash, detailed window pane cleaning, and site maintenance.'
  },
  {
    title: 'General Property Maintenance',
    icon: 'i-lucide-wrench',
    desc: 'Comprehensive home repairs, fixture replacements, deck carpet removal, and ongoing building upkeep.'
  }
])

// Illustrative stock photo gallery backup
const galleryImages = [
  {
    url: 'https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&w=800&q=80',
    alt: 'Illustrative woodworking and property maintenance tools'
  },
  {
    url: 'https://images.unsplash.com/photo-1513694203232-719a280e022f?auto=format&fit=crop&w=800&q=80',
    alt: 'Illustrative home exterior deck renovation project'
  },
  {
    url: 'https://images.unsplash.com/photo-1589939705384-5185137a7f0f?auto=format&fit=crop&w=800&q=80',
    alt: 'Illustrative professional painting and surface restoration work'
  },
  {
    url: 'https://images.unsplash.com/photo-1527515637462-cff94eecc1ac?auto=format&fit=crop&w=800&q=80',
    alt: 'Illustrative window cleaning and house maintenance service'
  }
]

// State management
const mobileMenuOpen = ref(false)
const imageErrors = ref<Record<string, boolean>>({})
const expandedReviews = ref<Record<string, boolean>>({})

// Form state
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleImageError(url: string) {
  imageErrors.value[url] = true
}

function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Form validation & submission
function submitContactForm() {
  formErrorMessage.value = ''
  
  // Honeypot check
  if (form.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const userPhone = form.value.phone.trim()
  const message = form.value.message.trim()

  if (!name || name.length > 100) {
    formErrorMessage.value = 'Please enter a valid name (up to 100 characters).'
    formStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formErrorMessage.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }

  if (!message || message.length > 2000) {
    formErrorMessage.value = 'Please enter your message (up to 2000 characters).'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto link
  const subject = `Enquiry from ${name} via Website`
  const body = `Name: ${name}\nEmail: ${email}\nPhone: ${userPhone || 'N/A'}\n\nMessage:\n${message}`
  const mailtoUrl = `mailto:?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
}

// SEO & Schema Setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | Handyman & Property Maintenance in California`,
  description: `Professional property maintenance, carpentry, painting, concrete contracting, and restoration services by ${title.value}. Call ${phone.value} for an estimate.`,
  ogTitle: `${title.value} | Handyman & Building Maintenance`,
  ogDescription: `Specialized building maintenance, carpentry, painting, and property cleanup services. Call ${phone.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | Property Maintenance Services`,
  twitterDescription: `Expert property care, deck restoration, painting & general maintenance. Contact us today.`
})

// Mandatory Open Graph Image declarations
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

// Local Business Schema
useSchemaOrg([
  defineLocalBusiness({
    name: title.value,
    telephone: phone.value,
    url: mapsUrl.value,
    image: thumbnail.value || undefined,
    geo: {
      latitude: lat.value,
      longitude: lng.value
    },
    aggregateRating: {
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Keyboard navigation handlers
function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    mobileMenuOpen.value = false
  }
}

onMounted(() => {
  if (typeof window !== 'undefined') {
    window.addEventListener('keydown', handleKeyDown)
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeyDown)
  }
})
</script>

<template>
  <div 
    class="min-h-screen bg-slate-50 text-slate-800 antialiased font-sans selection:bg-blue-100 selection:text-blue-900"
    style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;"
  >
    <!-- Accessibility Skip Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-blue-900 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- 1. HEADER & NAVIGATION -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Brand Logo / Name -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-blue-600 rounded-lg p-1">
            <div class="size-11 rounded-xl bg-(--brand) text-white flex items-center justify-center shadow-xs group-hover:bg-(--brand-dark) transition-colors">
              <UIcon name="i-lucide-wrench" class="size-6 shrink-0" aria-hidden="true" />
            </div>
            <div>
              <span class="block text-lg font-bold text-slate-900 leading-tight group-hover:text-blue-700 transition-colors">
                {{ title }}
              </span>
              <span class="block text-xs font-medium text-slate-500">
                {{ primaryCategory }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600" aria-label="Main Navigation">
            <a href="#services" class="hover:text-blue-900 transition-colors focus:outline-hidden focus:ring-2 focus:ring-blue-600 rounded-md px-1">Services</a>
            <a href="#about" class="hover:text-blue-900 transition-colors focus:outline-hidden focus:ring-2 focus:ring-blue-600 rounded-md px-1">About Us</a>
            <a href="#highlights" class="hover:text-blue-900 transition-colors focus:outline-hidden focus:ring-2 focus:ring-blue-600 rounded-md px-1">Highlights</a>
            <a href="#reviews" class="hover:text-blue-900 transition-colors focus:outline-hidden focus:ring-2 focus:ring-blue-600 rounded-md px-1">Reviews</a>
            <a href="#location" class="hover:text-blue-900 transition-colors focus:outline-hidden focus:ring-2 focus:ring-blue-600 rounded-md px-1">Location</a>
            <a href="#contact" class="hover:text-blue-900 transition-colors focus:outline-hidden focus:ring-2 focus:ring-blue-600 rounded-md px-1">Contact</a>
          </nav>

          <!-- Action CTA Desktop -->
          <div class="hidden md:flex items-center gap-4">
            <a 
              :href="`tel:${phoneTel}`"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs focus:outline-hidden focus:ring-2 focus:ring-blue-600 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
              <span>Call {{ phone }}</span>
            </a>
          </div>

          <!-- Mobile Menu Toggle Button -->
          <button 
            type="button"
            class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-blue-600"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="mobileMenuOpen = !mobileMenuOpen"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 shrink-0" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#services" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a 
          href="#about" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="mobileMenuOpen = false"
        >
          About Us
        </a>
        <a 
          href="#highlights" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="mobileMenuOpen = false"
        >
          Highlights
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a 
          href="#location" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a 
          href="#contact" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2">
          <a 
            :href="`tel:${phoneTel}`"
            class="flex items-center justify-center gap-2 w-full px-4 py-3 rounded-lg text-base font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
            @click="mobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- MAIN CONTENT -->
    <main id="main-content">
      
      <!-- 2. HERO SECTION -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-16 lg:py-24">
        <!-- Subtle Grid Pattern -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:16px_16px]" aria-hidden="true"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Left Copy -->
            <div class="lg:col-span-7 space-y-6 text-balance">
              
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-950 border border-blue-700/50 text-blue-300 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="size-4 shrink-0 text-blue-400" aria-hidden="true" />
                <span>Professional Property Maintenance</span>
              </div>

              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-white leading-tight">
                {{ title }}
              </h1>

              <p class="text-base sm:text-lg text-slate-300 leading-relaxed max-w-2xl text-pretty">
                Dependable handyman, custom carpentry, deck restoration, painting, masonry, and property care services. Delivering steady, thorough work with strict attention to detail for homes and commercial buildings.
              </p>

              <!-- Quick Badges / Ratings -->
              <div class="flex flex-wrap items-center gap-4 text-sm text-slate-300 pt-2">
                <a href="#reviews" class="flex items-center gap-2 bg-slate-800/80 hover:bg-slate-800 px-3 py-1.5 rounded-lg border border-slate-700/60 transition-colors">
                  <div class="flex text-amber-400" aria-label="Rating: 3 stars out of 5">
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                    <UIcon name="i-lucide-star text-slate-600" class="size-4" aria-hidden="true" />
                    <UIcon name="i-lucide-star text-slate-600" class="size-4" aria-hidden="true" />
                  </div>
                  <span class="font-semibold text-white">{{ reviewRating }} / 5.0</span>
                  <span class="text-slate-400">({{ reviewCount }} Customer Reviews)</span>
                </a>

                <div class="flex items-center gap-1.5 bg-slate-800/80 px-3 py-1.5 rounded-lg border border-slate-700/60">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-blue-400 shrink-0" aria-hidden="true" />
                  <span>Central California</span>
                </div>
              </div>

              <!-- Hero CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a 
                  :href="`tel:${phoneTel}`"
                  class="inline-flex items-center justify-center gap-3 px-6 py-3.5 rounded-xl text-base font-bold bg-blue-600 hover:bg-blue-500 text-white shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-blue-400 focus:ring-offset-2 focus:ring-offset-slate-900"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call {{ phone }}</span>
                </a>

                <a 
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold bg-slate-800 hover:bg-slate-700 text-slate-100 border border-slate-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-400 focus:ring-offset-2 focus:ring-offset-slate-900"
                >
                  <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-slate-400" aria-hidden="true" />
                  <span>Request an Estimate</span>
                </a>
              </div>

            </div>

            <!-- Hero Right Card / Image Showcase -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl bg-slate-800 border border-slate-700/80 p-6 shadow-2xl space-y-6">
                
                <div class="flex items-center justify-between border-b border-slate-700/60 pb-4">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-lg bg-blue-900/60 border border-blue-700/50 flex items-center justify-center text-blue-400">
                      <UIcon name="i-lucide-check-circle" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <h2 class="text-base font-bold text-white">Full-Service Care</h2>
                      <p class="text-xs text-slate-400">Commercial & Residential</p>
                    </div>
                  </div>
                  <UBadge color="neutral" variant="subtle" size="sm">Verified Trade</UBadge>
                </div>

                <!-- Business Thumbnail Image if Available -->
                <div v-if="thumbnail && !imageErrors[thumbnail]" class="relative h-56 rounded-xl overflow-hidden bg-slate-900 border border-slate-700/50">
                  <img 
                    :src="thumbnail" 
                    :alt="`Business image for ${title}`"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    fetchpriority="high"
                    loading="eager"
                    class="w-full h-full object-cover"
                    @error="handleImageError(thumbnail)"
                  />
                  <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent flex items-end p-4">
                    <span class="text-xs font-medium text-slate-200 bg-slate-900/80 px-2.5 py-1 rounded-md border border-slate-700">Property Maintenance Specialist</span>
                  </div>
                </div>

                <!-- Fallback Service List if Thumbnail fails or isn't detailed -->
                <div class="space-y-3">
                  <div class="flex items-start gap-3 text-sm text-slate-300">
                    <UIcon name="i-lucide-check" class="size-4 text-blue-400 shrink-0 mt-1" aria-hidden="true" />
                    <span><strong>Deck & Woodwork:</strong> Scraping, sanding, priming, sealing & custom trim.</span>
                  </div>
                  <div class="flex items-start gap-3 text-sm text-slate-300">
                    <UIcon name="i-lucide-check" class="size-4 text-blue-400 shrink-0 mt-1" aria-hidden="true" />
                    <span><strong>Concrete & Masonry:</strong> Surface repair, step installation & masonry work.</span>
                  </div>
                  <div class="flex items-start gap-3 text-sm text-slate-300">
                    <UIcon name="i-lucide-check" class="size-4 text-blue-400 shrink-0 mt-1" aria-hidden="true" />
                    <span><strong>Restoration & Care:</strong> Fire damage cleanup, painting, window & house cleaning.</span>
                  </div>
                </div>

                <div class="pt-2 border-t border-slate-700/60 flex items-center justify-between text-xs text-slate-400">
                  <span>Direct Contact Available</span>
                  <a :href="`tel:${phoneTel}`" class="text-blue-400 font-semibold hover:underline">Call (559) 721-9500</a>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 3. HIGHLIGHTS & KEY STATS SECTION -->
      <section id="highlights" class="py-12 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-6 text-center">
            
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80">
              <div class="inline-flex p-3 rounded-xl bg-blue-100 text-blue-900 mb-3">
                <UIcon name="i-lucide-star" class="size-6" aria-hidden="true" />
              </div>
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">{{ reviewRating }} / 5.0</div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Customer Review Rating</div>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80">
              <div class="inline-flex p-3 rounded-xl bg-blue-100 text-blue-900 mb-3">
                <UIcon name="i-lucide-briefcase" class="size-6" aria-hidden="true" />
              </div>
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">{{ categoriesList.length }}</div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Trade Specializations</div>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80">
              <div class="inline-flex p-3 rounded-xl bg-blue-100 text-blue-900 mb-3">
                <UIcon name="i-lucide-phone" class="size-6" aria-hidden="true" />
              </div>
              <div class="text-lg sm:text-xl font-bold text-slate-900 truncate">{{ phone }}</div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Direct Phone Contact</div>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80">
              <div class="inline-flex p-3 rounded-xl bg-blue-100 text-blue-900 mb-3">
                <UIcon name="i-lucide-map-pin" class="size-6" aria-hidden="true" />
              </div>
              <div class="text-lg sm:text-xl font-bold text-slate-900">Fresno / Central CA</div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Regional Service Area</div>
            </div>

          </div>
        </div>
      </section>

      <!-- 4. ABOUT SECTION -->
      <section id="about" class="py-16 lg:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-100 text-blue-900 text-xs font-bold uppercase tracking-wider">
                <span>About Our Work</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight leading-tight">
                Thorough, Steady Work & Eye for Detail
              </h2>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
                At <strong>{{ title }}</strong>, we specialize in complete property maintenance, deck restoration, painting, carpentry, and concrete contracting. We take pride in handling challenging work with patience and precision—taking the extra time required to scrape, sand, prime, seal, and finish surfaces correctly.
              </p>

              <p class="text-base text-slate-600 leading-relaxed text-pretty">
                Whether you need specialized carpentry repairs, outside deck carpet removal and refinishing, fire damage cleanup, or general building upkeep, our goal is to deliver steady craftsmanship, fair pricing, and reliable project communication from start to finish.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-8 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-slate-900">Meticulous Surface Prep</h3>
                    <p class="text-sm text-slate-600">Thorough scraping, sanding, priming, and sealing to ensure long-lasting finishes.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-8 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-messages-square" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-slate-900">Clear Communication</h3>
                    <p class="text-sm text-slate-600">Keeping clients informed along every step of the project.</p>
                  </div>
                </div>
              </div>

            </div>

            <!-- Right Column - Categories List Grid -->
            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2 border-b border-slate-100 pb-4">
                  <UIcon name="i-lucide-layers" class="size-5 text-blue-700" aria-hidden="true" />
                  <span>Supported Trade Capabilities</span>
                </h3>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <div 
                    v-for="(cat, idx) in categoriesList" 
                    :key="idx"
                    class="p-3 rounded-lg bg-slate-50 border border-slate-200/70 text-sm font-medium text-slate-800 flex items-center gap-2.5"
                  >
                    <UIcon name="i-lucide-check-square" class="size-4 text-blue-700 shrink-0" aria-hidden="true" />
                    <span>{{ cat }}</span>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-blue-50/70 border border-blue-100 text-xs text-blue-900 flex items-start gap-3">
                  <UIcon name="i-lucide-info" class="size-4 text-blue-700 shrink-0 mt-0.5" aria-hidden="true" />
                  <span>Have a custom property maintenance or building project? Call us directly at <strong>{{ phone }}</strong> to discuss your specific requirements.</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 5. SERVICES SECTION -->
      <section id="services" class="py-16 lg:py-24 bg-white border-t border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <UBadge color="neutral" variant="subtle" size="md">Our Trade Services</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Comprehensive Building & Property Maintenance
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              We offer skilled craftsmanship across essential maintenance, repair, and restoration trades.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(service, index) in servicesData" 
              :key="index"
              class="p-8 rounded-2xl bg-slate-50 border border-slate-200/90 hover:border-blue-300 hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-blue-900 text-white flex items-center justify-center shadow-xs">
                  <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">{{ service.desc }}</p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-semibold text-blue-900 hover:text-blue-700">
                  <span>Enquire about this service</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- 6. GALLERY SECTION -->
      <section id="gallery" class="py-16 lg:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <UBadge color="neutral" variant="subtle" size="md">Visual Overview</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Property & Building Work Overview
            </h2>
            <p class="text-sm sm:text-base text-slate-600">
              Illustrative examples of property maintenance, carpentry prep, deck sealing, and surface restoration.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="group relative h-64 rounded-2xl overflow-hidden bg-slate-200 border border-slate-300/80 shadow-xs"
            >
              <img 
                :src="img.url" 
                :alt="img.alt"
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
              />
              <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent flex items-end p-4">
                <span class="text-xs text-slate-200 font-medium line-clamp-2 bg-slate-900/80 px-2 py-1 rounded-md">
                  {{ img.alt }}
                </span>
              </div>
            </div>
          </div>

          <p class="text-center text-xs text-slate-500 italic">
            * Photography shown above serves as illustrative material representing typical handyman, carpentry, deck, and painting projects.
          </p>

        </div>
      </section>

      <!-- 7. WHY CHOOSE US -->
      <section class="py-16 bg-white border-t border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-12">
            <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">Why Customers Trust {{ title }}</h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
              <div class="size-10 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-hard-hat" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Thorough & Steady</h3>
              <p class="text-sm text-slate-600">We don't cut corners on preparation work. Scraping, sanding, and priming are done right before final coats.</p>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
              <div class="size-10 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-eye" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Eye for Detail</h3>
              <p class="text-sm text-slate-600">From trim fitting to steps and handrails, we go the extra mile to make even the little things right.</p>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
              <div class="size-10 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-badge-dollar-sign" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Fair Pricing & Communication</h3>
              <p class="text-sm text-slate-600">Honest pricing structure with active updates and open communication throughout your project.</p>
            </div>

          </div>
        </div>
      </section>

      <!-- 8. MID-PAGE CTA BAND -->
      <section class="py-16 bg-(--brand) text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6 relative z-10">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">Need Reliable Property Maintenance or Repairs?</h2>
          <p class="text-lg text-blue-100 max-w-2xl mx-auto">
            Contact Mike's Property & Building Maintenance today for an estimate on carpentry, deck repair, painting, or general handyman projects.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              :href="`tel:${phoneTel}`"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-lg font-bold bg-white text-blue-900 hover:bg-slate-100 transition-colors shadow-lg"
            >
              <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              <span>Call {{ phone }}</span>
            </a>
            <a 
              href="#contact"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-lg font-semibold bg-blue-900 hover:bg-blue-950 text-white border border-blue-700 transition-colors"
            >
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- 9. REVIEWS SECTION -->
      <section id="reviews" class="py-16 lg:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <UBadge color="neutral" variant="subtle" size="md">Customer Feedback</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-sm sm:text-base text-slate-600">
              Read authentic feedback submitted by past clients regarding our building maintenance services.
            </p>
          </div>

          <!-- Overall Score & Rating Breakdown -->
          <div class="max-w-2xl mx-auto bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-xs grid grid-cols-1 sm:grid-cols-12 gap-6 items-center">
            
            <div class="sm:col-span-5 text-center sm:border-r sm:border-slate-200 sm:pr-6 space-y-2">
              <div class="text-4xl sm:text-5xl font-black text-slate-900">{{ reviewRating.toFixed(1) }}</div>
              <div class="flex justify-center text-amber-400" aria-label="Rating 3 out of 5 stars">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star text-slate-300" class="size-5" aria-hidden="true" />
                <UIcon name="i-lucide-star text-slate-300" class="size-5" aria-hidden="true" />
              </div>
              <div class="text-xs text-slate-500 font-medium">Based on {{ reviewCount }} Google Reviews</div>
            </div>

            <div class="sm:col-span-7 space-y-2 text-xs font-medium text-slate-600">
              <div class="flex items-center gap-3">
                <span class="w-12">5 Star</span>
                <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
                  <div class="h-full bg-amber-400 rounded-full" style="width: 50%;"></div>
                </div>
                <span class="w-8 text-right">1</span>
              </div>
              <div class="flex items-center gap-3">
                <span class="w-12">4 Star</span>
                <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
                  <div class="h-full bg-amber-400 rounded-full" style="width: 0%;"></div>
                </div>
                <span class="w-8 text-right">0</span>
              </div>
              <div class="flex items-center gap-3">
                <span class="w-12">3 Star</span>
                <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
                  <div class="h-full bg-amber-400 rounded-full" style="width: 0%;"></div>
                </div>
                <span class="w-8 text-right">0</span>
              </div>
              <div class="flex items-center gap-3">
                <span class="w-12">2 Star</span>
                <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
                  <div class="h-full bg-amber-400 rounded-full" style="width: 0%;"></div>
                </div>
                <span class="w-8 text-right">0</span>
              </div>
              <div class="flex items-center gap-3">
                <span class="w-12">1 Star</span>
                <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
                  <div class="h-full bg-amber-400 rounded-full" style="width: 50%;"></div>
                </div>
                <span class="w-8 text-right">1</span>
              </div>
            </div>

          </div>

          <!-- Reviews Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id"
              class="bg-white rounded-2xl p-6 border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                
                <!-- Review Header -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar 
                      v-if="rev.profilePic && !imageErrors[rev.profilePic]"
                      :src="rev.profilePic"
                      :alt="rev.name"
                      size="md"
                      @error="handleImageError(rev.profilePic)"
                    />
                    <div v-else class="size-10 rounded-full bg-blue-100 text-blue-900 font-bold flex items-center justify-center text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="text-base font-bold text-slate-900 leading-tight">{{ rev.name }}</h3>
                      <span class="text-xs text-slate-400">{{ rev.publishedAt }}</span>
                    </div>
                  </div>

                  <!-- Stars -->
                  <div class="flex text-amber-400" :aria-label="`Rating ${rev.rating} out of 5 stars`">
                    <UIcon 
                      v-for="star in 5" 
                      :key="star"
                      name="i-lucide-star"
                      class="size-4"
                      :class="star <= rev.rating ? 'fill-amber-400 text-amber-400' : 'text-slate-200'"
                      aria-hidden="true"
                    />
                  </div>
                </div>

                <!-- Review Content -->
                <div class="text-sm text-slate-700 leading-relaxed space-y-2">
                  <p :class="{ 'line-clamp-4': !expandedReviews[rev.id] && rev.text.length > 250 }">
                    "{{ rev.text }}"
                  </p>
                  
                  <button 
                    v-if="rev.text.length > 250"
                    type="button"
                    class="text-xs font-semibold text-blue-900 hover:underline pt-1 focus:outline-hidden"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show Less' : 'Read Full Review' }}
                  </button>
                </div>

                <!-- Owner Reply if exists -->
                <div v-if="rev.replyText" class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 text-xs text-slate-600 space-y-1 mt-4">
                  <div class="font-bold text-slate-900 flex items-center gap-1.5">
                    <UIcon name="i-lucide-corner-down-right" class="size-3.5 text-blue-700" aria-hidden="true" />
                    <span>Response from Owner</span>
                  </div>
                  <p class="italic">"{{ rev.replyText }}"</p>
                </div>

              </div>

            </div>
          </div>

          <div class="text-center pt-4">
            <a 
              :href="mapsUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 text-sm font-semibold text-blue-900 hover:text-blue-700"
            >
              <span>View Google Business Reviews</span>
              <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
            </a>
          </div>

        </div>
      </section>

      <!-- 10. LOCATION SECTION -->
      <section id="location" class="py-16 lg:py-24 bg-white border-t border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <UBadge color="neutral" variant="subtle" size="md">Service Region</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Location & Contact Details
            </h2>
            <p class="text-sm sm:text-base text-slate-600">
              Serving property owners, homes, and commercial sites across Central California.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            
            <!-- Address & Phone Card -->
            <div class="lg:col-span-5 bg-slate-50 rounded-2xl p-8 border border-slate-200 flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                
                <div>
                  <h3 class="text-xl font-bold text-slate-900 mb-2">Primary Business Details</h3>
                  <p class="text-sm text-slate-600">Get in touch directly for appointments, on-site walkthroughs, and estimates.</p>
                </div>

                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="block text-xs font-semibold text-slate-400 uppercase">Telephone</span>
                      <a :href="`tel:${phoneTel}`" class="text-base font-bold text-slate-900 hover:text-blue-900">
                        {{ phone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="block text-xs font-semibold text-slate-400 uppercase">Service Coverage</span>
                      <span class="text-slate-800 font-medium">Fresno & Surrounding Central CA Counties</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="block text-xs font-semibold text-slate-400 uppercase">Inquiries & Scheduling</span>
                      <span class="text-slate-800 font-medium">Call for service availability</span>
                    </div>
                  </div>
                </div>

              </div>

              <div class="pt-4 border-t border-slate-200">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-2 w-full px-4 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7 bg-slate-200 rounded-2xl overflow-hidden border border-slate-300 min-h-[350px]">
              <iframe 
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl" 
                title="Google Maps Location for Mike's Property & Building Maintenance"
                width="100%" 
                height="100%" 
                style="border:0; min-height: 380px;" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>

          </div>

        </div>
      </section>

      <!-- 12. FAQ SECTION -->
      <section id="faq" class="py-16 lg:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center space-y-3">
            <UBadge color="neutral" variant="subtle" size="md">Common Questions</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            
            <details class="group bg-white rounded-2xl p-6 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-lg text-slate-900 cursor-pointer focus:outline-hidden">
                <span>What types of maintenance and repairs do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" aria-hidden="true" />
              </summary>
              <div class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                We provide a wide range of services including general handyman work, custom carpentry, wood deck sanding and refinishing, concrete repairs, interior and exterior painting, house cleaning, window washing, and fire damage restoration.
              </div>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-lg text-slate-900 cursor-pointer focus:outline-hidden">
                <span>How do I request an estimate for my project?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" aria-hidden="true" />
              </summary>
              <div class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                You can call us directly at <strong>(559) 721-9500</strong> or submit the contact form below with details about your project. We discuss your needs and schedule an on-site evaluation if necessary.
              </div>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-lg text-slate-900 cursor-pointer focus:outline-hidden">
                <span>Do you handle exterior deck refinishing?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" aria-hidden="true" />
              </summary>
              <div class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                Yes. We handle deck restoration work including removing old carpeting/glue, detailed scraping, sanding, priming, sealing, painting, and installing new trim or steps.
              </div>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-lg text-slate-900 cursor-pointer focus:outline-hidden">
                <span>What geographic areas do you cover?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" aria-hidden="true" />
              </summary>
              <div class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                We serve residential and commercial properties throughout Central California and the greater Fresno area.
              </div>
            </details>

          </div>

        </div>
      </section>

      <!-- 13. CONTACT SECTION -->
      <section id="contact" class="py-16 lg:py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <UBadge color="neutral" variant="subtle" size="md">Get In Touch</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Request Service or Information
            </h2>
            <p class="text-sm sm:text-base text-slate-600">
              Send your project requirements below. This form prepares a message ready to send in your default email application.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Direct Info -->
            <div class="lg:col-span-5 bg-slate-900 text-white rounded-2xl p-8 space-y-6 shadow-xl">
              <h3 class="text-2xl font-bold">Contact Details</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                We welcome inquiries regarding residential maintenance, carpentry, painting, cleaning, and custom property repair work.
              </p>

              <div class="space-y-4 text-sm pt-4 border-t border-slate-800">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-blue-900 text-blue-300 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400">Direct Phone</span>
                    <a :href="`tel:${phoneTel}`" class="font-bold text-white hover:text-blue-300 text-base">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-blue-900 text-blue-300 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400">Service Region</span>
                    <span class="font-semibold text-slate-200">Central California</span>
                  </div>
                </div>
              </div>

              <div class="p-4 rounded-xl bg-slate-800 border border-slate-700 text-xs text-slate-300 leading-relaxed">
                <strong>Note:</strong> Submitting the contact form opens your email client with your message pre-filled. You can also call us directly at <strong>{{ phone }}</strong>.
              </div>
            </div>

            <!-- Form -->
            <div class="lg:col-span-7 bg-slate-50 rounded-2xl p-8 border border-slate-200">
              <form @submit.prevent="submitContactForm" class="space-y-6" aria-label="Property Maintenance Contact Form">
                
                <!-- Honeypot -->
                <div class="sr-only" aria-hidden="true">
                  <label for="website-hp">Website</label>
                  <input 
                    id="website-hp"
                    v-model="form.website" 
                    type="text" 
                    tabindex="-1" 
                    autocomplete="off" 
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div>
                    <label for="form-name" class="block text-sm font-semibold text-slate-900 mb-1">
                      Your Name <span class="text-red-600">*</span>
                    </label>
                    <input 
                      id="form-name"
                      v-model="form.name"
                      type="text"
                      required
                      maxlength="100"
                      placeholder="e.g. Jane Doe"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-blue-600"
                    />
                  </div>

                  <div>
                    <label for="form-email" class="block text-sm font-semibold text-slate-900 mb-1">
                      Email Address <span class="text-red-600">*</span>
                    </label>
                    <input 
                      id="form-email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      placeholder="e.g. jane@example.com"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-blue-600"
                    />
                  </div>
                </div>

                <div>
                  <label for="form-phone" class="block text-sm font-semibold text-slate-900 mb-1">
                    Phone Number (Optional)
                  </label>
                  <input 
                    id="form-phone"
                    v-model="form.phone"
                    type="tel"
                    maxlength="30"
                    placeholder="e.g. (559) 000-0000"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-blue-600"
                  />
                </div>

                <div>
                  <label for="form-message" class="block text-sm font-semibold text-slate-900 mb-1">
                    Project Details & Message <span class="text-red-600">*</span>
                  </label>
                  <textarea 
                    id="form-message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Describe the property maintenance, carpentry, or painting work needed..."
                    class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-blue-600"
                  ></textarea>
                </div>

                <!-- Error alert -->
                <div 
                  v-if="formStatus === 'error'" 
                  class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-800 text-sm"
                  aria-live="polite"
                >
                  {{ formErrorMessage }}
                </div>

                <!-- Success feedback -->
                <div 
                  v-if="formStatus === 'success'" 
                  class="p-4 rounded-xl bg-green-50 border border-green-200 text-green-900 text-sm space-y-1"
                  aria-live="polite"
                >
                  <p class="font-bold">Email app initiated!</p>
                  <p>Your default email client should have opened with your message. If it did not, please contact us directly at <strong>{{ phone }}</strong>.</p>
                </div>

                <div class="space-y-3">
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 px-6 rounded-xl font-bold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-md disabled:opacity-50 text-base focus:outline-hidden focus:ring-2 focus:ring-blue-600"
                  >
                    <span>Send Message via Email App</span>
                  </button>

                  <p class="text-xs text-slate-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- 14. FOOTER -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-800 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <div class="space-y-3">
            <h3 class="text-lg font-bold text-white">{{ title }}</h3>
            <p class="text-xs leading-relaxed">
              Handyman, carpentry, deck repair, concrete contracting, painting, and building maintenance in Central California.
            </p>
          </div>

          <div>
            <h4 class="text-sm font-semibold text-white mb-3">Quick Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#services" class="hover:text-white">Services</a></li>
              <li><a href="#about" class="hover:text-white">About Us</a></li>
              <li><a href="#highlights" class="hover:text-white">Highlights</a></li>
              <li><a href="#reviews" class="hover:text-white">Reviews</a></li>
              <li><a href="#location" class="hover:text-white">Location</a></li>
              <li><a href="#contact" class="hover:text-white">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-semibold text-white mb-3">Specializations</h4>
            <ul class="space-y-2 text-xs">
              <li>Carpentry & Deck Refinishing</li>
              <li>Painting & Surface Prep</li>
              <li>Concrete & Masonry Repair</li>
              <li>Fire Damage Restoration</li>
              <li>Window & House Cleaning</li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-semibold text-white mb-3">Contact Information</h4>
            <p class="text-xs space-y-1">
              <span class="block">Phone: <a :href="`tel:${phoneTel}`" class="text-white hover:underline">{{ phone }}</a></span>
              <span class="block">Region: Central California</span>
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 text-xs text-center text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
        </div>

      </div>
    </footer>

    <!-- 15. MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white border-t border-slate-200 p-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="`tel:${phoneTel}`"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-bold bg-(--brand) text-white text-sm"
        >
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
          <span>Call Now</span>
        </a>
        <a 
          :href="mapsUrl" 
          target="_blank" 
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-semibold bg-slate-100 text-slate-900 border border-slate-200 text-sm"
        >
          <UIcon name="i-lucide-navigation" class="size-4 shrink-0" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
