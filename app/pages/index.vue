<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source
const b = computed(() => live.value || {
  title: "Mike's Property & Building Maintenance",
  category: "Handyman/Handywoman/Handyperson",
  phone: "(559) 721-9500",
  latitude: 36.8473796,
  longtitude: -120.1772716,
  timezone: "America/Los_Angeles",
  user_reviews: []
})

// Helper Functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || "Mike's Property & Building Maintenance")
const businessCategory = computed(() => cleanString(b.value?.category) || "Maintenance & Repair")
const phoneDisplay = computed(() => cleanString(b.value?.phone))
const phoneRaw = computed(() => phoneDisplay.value.replace(/\D/g, ''))

const categories = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  return cats.length > 0 ? cats : [businessCategory.value]
})

/**
 * REVIEWS PROCESSING
 */
const reviews = computed(() => {
  const all = safeArray<any>(b.value?.user_reviews)
  // Deduplicate and filter for text
  const unique = Array.from(new Map(all.map(r => [r.review_id, r])).values())
  return unique
    .filter(r => cleanString(r.Description || r.text_original))
    .slice(0, 6)
})

const rating = computed(() => {
  const val = Number(b.value?.review_rating)
  return Number.isFinite(val) ? val : 0
})

/**
 * STATE & INTERACTION
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

/**
 * CONTACT FORM
 */
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:?to=${encodeURIComponent('mikespbm@gmail.com')}&subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

/**
 * SEO & SCHEMA
 */
const city = "Madera" // Derived from coordinate location
const seoTitle = `${businessTitle.value} | Professional ${businessCategory.value} in ${city}`
const seoDesc = `Professional property maintenance, carpentry, and handyman services by ${businessTitle.value}. Serving ${city} with thorough, detailed craftsmanship.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Images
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
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      addressLocality: city,
      addressRegion: 'CA',
      addressCountry: 'US'
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    }
  })
])
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100" 
       style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="bg-(--brand) p-2 rounded-lg text-white group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-hammer" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight max-w-[200px] sm:max-w-none truncate">
            {{ businessTitle }}
          </span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="px-5 py-2.5 bg-(--brand) text-white text-sm font-semibold rounded-full hover:bg-(--brand-dark) transition-all shadow-sm">
            Contact Us
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600" aria-label="Toggle Menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-20 inset-x-0 bg-white border-b border-slate-100 shadow-xl p-6 flex flex-col gap-4">
          <a href="#services" @click="closeMenu" class="text-lg font-medium p-2">Services</a>
          <a href="#about" @click="closeMenu" class="text-lg font-medium p-2">About</a>
          <a href="#reviews" @click="closeMenu" class="text-lg font-medium p-2">Reviews</a>
          <a href="#contact" @click="closeMenu" class="w-full py-4 bg-(--brand) text-white text-center font-bold rounded-xl">Get in Touch</a>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero -->
      <section class="relative pt-12 pb-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10 space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-bold">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                {{ city }}, CA
              </div>
              <h1 class="text-5xl sm:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.1] text-balance">
                Quality Maintenance for Your Property.
              </h1>
              <p class="text-xl text-slate-600 max-w-xl leading-relaxed text-pretty">
                Dedicated handyman and carpentry services by {{ businessTitle }}. From detailed woodwork to full building maintenance, we deliver thorough and steady results.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 pt-4">
                <a href="#contact" class="inline-flex items-center justify-center px-8 py-4 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-blue-200/50">
                  Request Service
                </a>
                <a v-if="phoneRaw" :href="`tel:${phoneRaw}`" class="inline-flex items-center justify-center px-8 py-4 border-2 border-slate-200 text-slate-700 font-bold rounded-xl hover:bg-slate-50 transition-all">
                  <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                  {{ phoneDisplay }}
                </a>
              </div>
              <div v-if="rating > 0" class="flex items-center gap-4 py-4 border-t border-slate-100">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > rating ? 'text-slate-200' : ''" />
                </div>
                <span class="text-sm font-semibold text-slate-500">Trusted by local homeowners in {{ city }}</span>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl bg-slate-100">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="businessTitle" 
                  class="w-full h-full object-cover"
                  referrerpolicy="no-referrer"
                  fetchpriority="high"
                  decoding="async"
                />
                <!-- Stock Fallback -->
                <img 
                  v-else
                  src="https://images.unsplash.com/photo-1581244276823-86f7a45df1a0?auto=format&fit=crop&q=80&w=1200" 
                  alt="Property maintenance tools" 
                  class="w-full h-full object-cover"
                  referrerpolicy="no-referrer"
                  fetchpriority="high"
                  decoding="async"
                />
              </div>
              <!-- Floating Highlight -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-50 hidden sm:block max-w-[240px]">
                <div class="flex items-center gap-3 mb-2">
                  <div class="size-10 rounded-full bg-green-100 flex items-center justify-center text-green-600">
                    <UIcon name="i-lucide-check-circle-2" class="size-6" />
                  </div>
                  <span class="font-bold text-slate-800">Verified Work</span>
                </div>
                <p class="text-sm text-slate-500">Thorough, steady, and high-quality craftsmanship.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Categories -->
      <section id="services" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold mb-4">Our Expertise</h2>
            <p class="text-slate-600">We offer a wide range of specialized building and property maintenance services tailored to your needs.</p>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
            <div v-for="cat in categories" :key="cat" class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                <UIcon :name="cat.includes('Carpenter') ? 'i-lucide-axe' : cat.includes('Painter') ? 'i-lucide-palette' : cat.includes('Masonry') ? 'i-lucide-layers' : 'i-lucide-wrench'" class="size-6" />
              </div>
              <h3 class="font-bold text-slate-800">{{ cat }}</h3>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Feature -->
      <section id="about" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="space-y-6">
                <h2 class="text-4xl font-bold tracking-tight">Reliable Craftsmanship. <br/><span class="text-(--brand-ink)">Every Single Time.</span></h2>
                <p class="text-lg text-slate-600 leading-relaxed">
                  At {{ businessTitle }}, we believe in doing things the right way. As noted by our clients, we are known for being <strong>thorough, steady, and having an eye for detail</strong>. 
                </p>
                <p class="text-lg text-slate-600 leading-relaxed">
                  Whether it's a small repair or a significant building maintenance project, we go the extra mile to make even the little things right. Our pricing is fair, and we keep you informed every step of the way.
                </p>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-6">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check" class="size-6 text-green-500 shrink-0" />
                    <div>
                      <h4 class="font-bold">Transparent Communication</h4>
                      <p class="text-sm text-slate-500">Updates throughout the project.</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check" class="size-6 text-green-500 shrink-0" />
                    <div>
                      <h4 class="font-bold">Fair Pricing</h4>
                      <p class="text-sm text-slate-500">Honest quotes for quality work.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="aspect-square rounded-2xl overflow-hidden bg-slate-100 shadow-lg">
                   <img src="https://images.unsplash.com/photo-1590333746438-281fd6f96316?auto=format&fit=crop&q=80&w=600" alt="Detail work" class="w-full h-full object-cover" />
                </div>
                <div class="aspect-[3/4] rounded-2xl overflow-hidden bg-slate-100 shadow-lg">
                   <img src="https://images.unsplash.com/photo-1621905252507-b354bcadcabc?auto=format&fit=crop&q=80&w=600" alt="Carpentry tools" class="w-full h-full object-cover" />
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-[3/4] rounded-2xl overflow-hidden bg-slate-100 shadow-lg">
                   <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80&w=600" alt="Maintenance work" class="w-full h-full object-cover" />
                </div>
                <div class="aspect-square rounded-2xl overflow-hidden bg-slate-100 shadow-lg">
                   <img src="https://images.unsplash.com/photo-1589939705384-5185137a7f0f?auto=format&fit=crop&q=80&w=600" alt="Home repair" class="w-full h-full object-cover" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-900 text-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold mb-4">Client Feedback</h2>
            <p class="text-slate-400">What local residents say about our work.</p>
          </div>
          
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in reviews" :key="review.review_id" 
                 class="bg-slate-800/50 backdrop-blur border border-slate-700 p-8 rounded-3xl relative">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" :ui="{ rounded: 'rounded-xl' }" />
                <div>
                  <h4 class="font-bold">{{ review.Name }}</h4>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="i > review.Rating ? 'text-slate-600' : ''" />
                  </div>
                </div>
              </div>
              <p class="text-slate-300 italic leading-relaxed">
                "{{ review.Description || review.text_original }}"
              </p>
              <div class="mt-6 text-xs text-slate-500 font-medium uppercase tracking-widest">
                Published {{ review.When }}
              </div>
            </div>
          </div>
          
          <div v-if="reviews.length === 0" class="text-center py-12">
            <p class="text-slate-500">Review data unavailable. We take pride in every project we complete.</p>
          </div>
        </div>
      </section>

      <!-- Location / Hours -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12">
            <!-- Contact Info -->
            <div class="space-y-12">
              <div>
                <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-(--brand-soft) text-(--brand-ink) rounded-full flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="text-sm font-medium text-slate-500">Call Us</p>
                      <a :href="`tel:${phoneRaw}`" class="text-xl font-bold hover:text-(--brand) transition-colors">{{ phoneDisplay }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-(--brand-soft) text-(--brand-ink) rounded-full flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="text-sm font-medium text-slate-500">Service Area</p>
                      <p class="text-xl font-bold">{{ city }} & Surrounding Areas, CA</p>
                    </div>
                  </div>
                </div>
              </div>
              
              <div v-if="b?.open_hours && Object.keys(b.open_hours).length > 0">
                <h3 class="text-xl font-bold mb-4">Availability</h3>
                <div class="space-y-3 bg-slate-50 p-6 rounded-2xl">
                  <div v-for="(hours, day) in b.open_hours" :key="day" 
                       class="flex justify-between text-sm py-1 border-b border-slate-200 last:border-0"
                       :class="todayDay === day ? 'font-bold text-(--brand-ink)' : 'text-slate-600'">
                    <span>{{ day }}</span>
                    <span>{{ hours || 'Closed' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Iframe Fallback -->
            <div class="rounded-3xl overflow-hidden border border-slate-200 shadow-inner h-[400px] bg-slate-50 flex items-center justify-center relative">
               <iframe
                v-if="b?.latitude && b?.longitude"
                class="absolute inset-0 w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-500"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_VALID_CLIENT_SIDE_OR_NO_KEY_IFRAME&q=${b.latitude},${b.longitude}`"
              ></iframe>
              <div class="text-center p-8 z-10 bg-white/80 backdrop-blur rounded-2xl shadow-sm">
                <UIcon name="i-lucide-map" class="size-10 text-slate-400 mb-4" />
                <p class="font-bold text-slate-800">Operating in {{ city }}, California</p>
                <a :href="b?.link || '#'" target="_blank" class="text-sm text-(--brand-ink) font-semibold hover:underline">View on Google Maps</a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white p-8 sm:p-12 rounded-[2rem] shadow-xl border border-slate-100">
            <div class="text-center mb-10">
              <h2 class="text-3xl font-bold mb-3">Send an Enquiry</h2>
              <p class="text-slate-500">Ready to start your next project? Fill out the form below and it will open your email app.</p>
            </div>

            <form v-if="formStatus !== 'success'" @submit.prevent="handleSubmit" class="space-y-6">
              <!-- Honeypot -->
              <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off" />
              
              <div class="grid sm:grid-cols-2 gap-6">
                <div class="space-y-2">
                  <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                  <input v-model="form.name" type="text" id="name" required maxlength="100" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="John Doe" />
                </div>
                <div class="space-y-2">
                  <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                  <input v-model="form.email" type="email" id="email" required maxlength="254" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="john@example.com" />
                </div>
              </div>

              <div class="space-y-2">
                <label for="phone" class="text-sm font-bold text-slate-700">Phone Number</label>
                <input v-model="form.phone" type="tel" id="phone" maxlength="30" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="(559) 000-0000" />
              </div>

              <div class="space-y-2">
                <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                <textarea v-model="form.message" id="message" required rows="5" maxlength="2000" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none" placeholder="Describe your property maintenance or repair needs..."></textarea>
              </div>

              <div class="pt-4">
                <button type="submit" :disabled="formStatus === 'sending'" 
                        class="w-full py-4 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) disabled:opacity-50 transition-all flex items-center justify-center gap-2">
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                  {{ formStatus === 'sending' ? 'Preparing Email...' : 'Open Email App' }}
                </button>
                <p class="mt-4 text-center text-xs text-slate-400">
                  This form opens your email app with your message ready to send.
                </p>
              </div>
            </form>

            <div v-else class="text-center py-12 space-y-6">
              <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto">
                <UIcon name="i-lucide-mail-check" class="size-10" />
              </div>
              <h3 class="text-2xl font-bold text-slate-900">Email App Opened!</h3>
              <p class="text-slate-600 max-w-sm mx-auto">
                Your default email application should have opened. Please send the message to complete your enquiry.
              </p>
              <button @click="formStatus = 'idle'" class="text-(--brand-ink) font-bold hover:underline">Send another message</button>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 pt-20 pb-28 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2 space-y-6">
            <div class="flex items-center gap-2 text-white">
              <UIcon name="i-lucide-hammer" class="size-6 text-(--brand)" />
              <span class="font-bold text-xl">{{ businessTitle }}</span>
            </div>
            <p class="max-w-md text-pretty">
              Professional and reliable property maintenance services. Thorough work, steady pace, and fair pricing for residents of {{ city }} and surrounding areas.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Contact</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ phoneDisplay }}
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                {{ city }}, California
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-800 text-center text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom)] z-50 flex gap-4">
      <a v-if="phoneRaw" :href="`tel:${phoneRaw}`" class="flex-1 bg-(--brand) text-white h-12 rounded-xl flex items-center justify-center font-bold shadow-lg">
        <UIcon name="i-lucide-phone" class="mr-2 size-5" />
        Call
      </a>
      <a href="#contact" class="flex-1 border-2 border-slate-200 text-slate-800 h-12 rounded-xl flex items-center justify-center font-bold">
        <UIcon name="i-lucide-mail" class="mr-2 size-5" />
        Enquire
      </a>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

@keyframes entrance {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

main > section {
  animation: entrance 0.8s ease-out both;
}

@media (prefers-reduced-motion: reduce) {
  main > section {
    animation: none;
  }
}
</style>
</template>
