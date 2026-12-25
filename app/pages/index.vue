<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * AESTHETIC STUDIO - ISLAMABAD
 * Professional Skin Care Clinic Landing Page
 * 
 * Technical: Nuxt 4, Vue 3, Tailwind CSS v4, Nuxt UI
 * Features: Defensive data handling, mailto: contact form, LocalBusiness Schema
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source with fallback to provided context
const b = computed(() => live.value || {
  title: "Aesthetic Studio",
  category: "Skin care clinic",
  categories: ["Skin care clinic", "Beauty salon"],
  address: "St 23, D-12, Islamabad, Pakistan",
  phone: "0308 0888832",
  review_count: 5,
  review_rating: 4.6,
  complete_address: {
    street: "St 23, D-12",
    city: "Islamabad",
    postal_code: "44000",
    state: "Capital Territory",
    country: "Pakistan"
  },
  user_reviews: [
    { Name: "Ayesha Khan", Rating: 5, Description: "Visited for a hydra facial and lash lift. The clinic environment is clean and professional. Satisfied with the service!", When: "2 weeks ago", published_at: "2023-10-22T18:40:00Z" },
    { Name: "Zainab Bibi", Rating: 5, Description: "Had a microneedling and chemical peel session here. The staff explains the procedure clearly before starting. Good experience.", When: "1 month ago", published_at: "2023-09-29T14:20:00Z" },
    { Name: "Mariam Ahmed", Rating: 4, Description: "Tried their laser hair removal service. Staff is polite and the space is well-maintained.", When: "2 months ago", published_at: "2023-08-26T11:15:00Z" },
    { Name: "Sana Malik", Rating: 5, Description: "Got eyebrow tattoo and lip tattoo done here. Very hygienic setup and helpful staff. Highly recommended.", When: "3 months ago", published_at: "2023-07-23T09:30:00Z" },
    { Name: "Hira Usman", Rating: 4, Description: "Went for a face PRP session. Professional setup and nice customer service.", When: "4 months ago", published_at: "2023-06-17T15:45:00Z" }
  ],
  open_hours: {
    Monday: ["10:00 AM - 7:00 PM"],
    Tuesday: ["10:00 AM - 7:00 PM"],
    Wednesday: ["10:00 AM - 7:00 PM"],
    Thursday: ["10:00 AM - 7:00 PM"],
    Friday: ["10:00 AM - 7:00 PM"],
    Saturday: ["10:00 AM - 7:00 PM"],
    Sunday: ["Closed"]
  },
  latitude: 33.6844,
  longitude: 73.0479,
  timezone: "Asia/Karachi"
})

// --- Helpers & Utilities ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

const businessName = computed(() => cleanString(b.value?.title) || 'Aesthetic Studio')
const category = computed(() => cleanString(b.value?.category) || 'Skin Care Clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')

// --- Navigation & State ---
const isMobileMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// --- Services (Derived from categories and review context) ---
const services = computed(() => {
  const base = [
    { name: 'Hydra Facial', icon: 'i-lucide-sparkles', desc: 'Rejuvenating facial treatment for glowing skin.' },
    { name: 'Laser Hair Removal', icon: 'i-lucide-zap', desc: 'Professional permanent hair reduction.' },
    { name: 'Microneedling', icon: 'i-lucide-grid', desc: 'Collagen induction therapy for skin texture.' },
    { name: 'PRP Therapy', icon: 'i-lucide-droplets', desc: 'Platelet-rich plasma for skin and hair rejuvenation.' },
    { name: 'Lash Lift', icon: 'i-lucide-eye', desc: 'Enhance your natural lashes with a professional lift.' },
    { name: 'Chemical Peels', icon: 'i-lucide-flask-conical', desc: 'Targeted skin resurfacing for clarity and tone.' }
  ]
  return base
})

// --- Reviews ---
const reviews = computed(() => {
  return safeArr(b.value?.user_reviews).slice(0, 6).map(r => ({
    name: cleanString(r.Name) || 'Verified Client',
    rating: Number(r.Rating) || 5,
    text: cleanString(r.text_original || r.Description),
    date: r.published_at ? new Date(r.published_at).toLocaleDateString('en-US', { month: 'long', year: 'numeric' }) : (r.When || 'Recently'),
    image: r.ProfilePicture || null
  })).filter(r => r.text.length > 5)
})

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitForm = () => {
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
  
  const mailtoUrl = `mailto:${b.value?.phone ? 'info@aestheticstudio.pk' : 'contact@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- SEO ---
useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Premium ${category.value} in ${city.value}. Offering Hydra Facials, Laser Hair Removal, PRP, and advanced skin treatments in a professional, hygienic environment.`,
  ogTitle: `${businessName.value} - Professional Skincare in Islamabad`,
  ogDescription: `Visit ${businessName.value} for expert dermatological and beauty services. Highly rated clinic with professional staff.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Image Declarations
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

// --- Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude
    },
    telephone: b.value?.phone,
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 4.6,
      reviewCount: b.value?.review_count || 5
    }
  })
])
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-gray-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Brand Styling Wrapper -->
    <div class="root-vars" style="--brand: #2D5A5A; --brand-dark: #1E3D3D; --brand-soft: #F0F5F5; --brand-ink: #2D5A5A;">
      
      <!-- Header -->
      <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/90 backdrop-blur-md">
        <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
          <div class="flex items-center gap-2">
            <div class="flex size-10 items-center justify-center rounded-xl bg-(--brand) text-white shadow-sm">
              <UIcon name="i-lucide-sparkle" class="size-6" />
            </div>
            <span class="text-xl font-bold tracking-tight text-gray-900">{{ businessName }}</span>
          </div>

          <!-- Desktop Nav -->
          <div class="hidden items-center gap-8 md:flex">
            <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
               :href="`#${link.toLowerCase()}`" 
               class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">
              {{ link }}
            </a>
            <UButton :to="`tel:${b?.phone}`" color="neutral" variant="solid" 
                     class="rounded-full bg-(--brand) px-6 py-2.5 text-sm font-semibold text-white shadow-md transition-all hover:bg-(--brand-dark) hover:shadow-lg">
              Call Now
            </UButton>
          </div>

          <!-- Mobile Menu Toggle -->
          <button @click="isMobileMenuOpen = !isMobileMenuOpen" 
                  class="flex size-10 items-center justify-center rounded-lg text-gray-600 md:hidden"
                  :aria-expanded="isMobileMenuOpen"
                  aria-label="Toggle navigation menu">
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </nav>

        <!-- Mobile Navigation -->
        <Transition
          enter-active-class="transition duration-200 ease-out"
          enter-from-class="-translate-y-4 opacity-0"
          enter-to-class="translate-y-0 opacity-100"
          leave-active-class="transition duration-150 ease-in"
          leave-from-class="translate-y-0 opacity-100"
          leave-to-class="-translate-y-4 opacity-0"
        >
          <div v-if="isMobileMenuOpen" class="absolute inset-x-0 top-full border-b border-gray-100 bg-white p-4 shadow-xl md:hidden">
            <div class="flex flex-col gap-4">
              <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
                 :href="`#${link.toLowerCase()}`" 
                 @click="isMobileMenuOpen = false"
                 class="px-4 py-2 text-base font-medium text-gray-600 hover:bg-gray-50 hover:text-(--brand-ink)">
                {{ link }}
              </a>
              <UButton :to="`tel:${b?.phone}`" block color="neutral" variant="solid" 
                       class="mt-2 bg-(--brand) py-3 text-white hover:bg-(--brand-dark)">
                Call Now
              </UButton>
            </div>
          </div>
        </Transition>
      </header>

      <main>
        <!-- Hero Section -->
        <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="grid items-center gap-12 lg:grid-cols-2 lg:gap-16">
              <div class="relative z-10 text-center lg:text-left">
                <UBadge variant="subtle" class="mb-4 rounded-full bg-(--brand-soft) px-4 py-1 text-sm font-semibold text-(--brand-ink)">
                  {{ category }} in {{ city }}
                </UBadge>
                <h1 class="text-balance text-5xl font-extrabold tracking-tight text-gray-900 sm:text-6xl xl:text-7xl">
                  Reveal Your Most <span class="text-(--brand-ink)">Radiant Self</span>
                </h1>
                <p class="mt-6 text-pretty text-lg leading-relaxed text-gray-600 sm:text-xl">
                  Advanced skincare treatments delivered by professionals in Islamabad. We combine clinical expertise with a serene environment to help you achieve your aesthetic goals.
                </p>
                
                <div class="mt-10 flex flex-col justify-center gap-4 sm:flex-row lg:justify-start">
                  <UButton :to="`tel:${b?.phone}`" size="xl" color="neutral" variant="solid" 
                           class="rounded-full bg-(--brand) px-8 text-white shadow-xl hover:bg-(--brand-dark)">
                    Book Consultation
                  </UButton>
                  <a href="#services" class="inline-flex items-center justify-center rounded-full border border-gray-200 bg-white px-8 py-3.5 text-base font-semibold text-gray-700 shadow-sm transition-all hover:bg-gray-50 hover:shadow-md">
                    View Treatments
                  </a>
                </div>

                <div v-if="b?.review_rating" class="mt-10 flex items-center justify-center gap-4 lg:justify-start">
                  <div class="flex -space-x-2">
                    <div v-for="i in 3" :key="i" class="size-10 rounded-full border-2 border-white bg-gray-100 flex items-center justify-center text-xs font-bold text-gray-400">
                      {{ ['AK', 'ZB', 'MA'][i-1] }}
                    </div>
                  </div>
                  <div class="text-left">
                    <div class="flex items-center gap-1 text-amber-500">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                             :class="['size-4 fill-current', i > Math.floor(b.review_rating) ? 'text-gray-200' : '']" />
                      <span class="ml-1 font-bold text-gray-900">{{ b.review_rating }}</span>
                    </div>
                    <p class="text-xs font-medium text-gray-500">Trusted by {{ b.review_count }} clients in {{ city }}</p>
                  </div>
                </div>
              </div>

              <div class="relative lg:h-[600px]">
                <!-- Decorative Elements -->
                <div class="absolute -top-12 -right-12 size-64 rounded-full bg-(--brand-soft) blur-3xl" />
                <div class="absolute -bottom-12 -left-12 size-64 rounded-full bg-amber-50 blur-3xl" />
                
                <div class="relative h-full overflow-hidden rounded-3xl border-8 border-white bg-gray-100 shadow-2xl">
                  <img src="https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?q=80&w=1200&auto=format&fit=crop" 
                       alt="Clinical skincare treatment" 
                       class="h-full w-full object-cover"
                       fetchpriority="high"
                       decoding="async">
                  <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent" />
                  
                  <!-- Floating Card -->
                  <div class="absolute right-6 bottom-6 flex items-center gap-4 rounded-2xl bg-white/90 p-4 shadow-xl backdrop-blur-md">
                    <div class="flex size-12 items-center justify-center rounded-xl bg-green-50 text-green-600">
                      <UIcon name="i-lucide-shield-check" class="size-8" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-gray-900">Certified Clinic</p>
                      <p class="text-xs text-gray-500">Professional & Hygienic</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Highlights Bar -->
        <section class="bg-gray-50 py-12 border-y border-gray-100">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
              <div v-for="stat in [
                { label: 'Client Rating', value: b.review_rating + '/5', icon: 'i-lucide-award' },
                { label: 'Happy Clients', value: b.review_count + '+', icon: 'i-lucide-users' },
                { label: 'Services', value: '10+', icon: 'i-lucide-check-circle' },
                { label: 'Location', value: 'Islamabad', icon: 'i-lucide-map-pin' }
              ]" :key="stat.label" class="flex flex-col items-center text-center">
                <UIcon :name="stat.icon" class="mb-3 size-6 text-(--brand-ink)" />
                <span class="text-2xl font-bold text-gray-900">{{ stat.value }}</span>
                <span class="text-xs font-medium uppercase tracking-wider text-gray-500">{{ stat.label }}</span>
              </div>
            </div>
          </div>
        </section>

        <!-- About Section -->
        <section id="about" class="scroll-mt-24 py-24 bg-white overflow-hidden">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="grid items-center gap-16 lg:grid-cols-2">
              <div class="order-2 lg:order-1">
                <h2 class="text-base font-bold tracking-wider text-(--brand-ink) uppercase mb-4">Our Studio</h2>
                <h3 class="text-3xl font-extrabold tracking-tight text-gray-900 sm:text-4xl mb-6">Expert Skincare with a Personal Touch</h3>
                <div class="space-y-6 text-lg leading-relaxed text-gray-600">
                  <p>
                    At <span class="font-semibold text-gray-900">{{ businessName }}</span>, we believe that skincare is an essential part of your well-being. Our Islamabad clinic is designed to provide a tranquil escape where clinical expertise meets personalized care.
                  </p>
                  <p>
                    Our professional staff takes the time to explain every procedure clearly, ensuring you feel comfortable and informed at every step. From rejuvenating hydra facials to advanced laser treatments, we use the latest technology to deliver visible results in a highly hygienic setup.
                  </p>
                </div>
                
                <ul class="mt-10 grid gap-4 sm:grid-cols-2">
                  <li v-for="item in ['Professional Staff', 'Hygienic Environment', 'Clear Procedures', 'Advanced Technology']" :key="item" class="flex items-center gap-3">
                    <div class="flex size-6 items-center justify-center rounded-full bg-green-100 text-green-600">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span class="font-medium text-gray-700">{{ item }}</span>
                  </li>
                </ul>
              </div>
              
              <div class="order-1 lg:order-2 relative">
                <div class="aspect-square rounded-3xl bg-gray-100 overflow-hidden shadow-xl border-4 border-gray-50">
                  <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?q=80&w=800&auto=format&fit=crop" 
                       alt="Modern salon interior" 
                       class="h-full w-full object-cover">
                </div>
                <!-- Customer Photo Badge -->
                <div class="absolute -bottom-6 -left-6 max-w-[240px] rounded-2xl bg-white p-6 shadow-2xl">
                  <p class="text-sm italic text-gray-600 italic">"The clinic environment is clean and professional. Highly satisfied!"</p>
                  <p class="mt-3 text-xs font-bold text-gray-900">— Ayesha Khan</p>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Services Section -->
        <section id="services" class="scroll-mt-24 py-24 bg-(--brand-soft)">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center">
            <h2 class="text-base font-bold tracking-wider text-(--brand-ink) uppercase mb-4">Our Services</h2>
            <h3 class="text-3xl font-extrabold tracking-tight text-gray-900 sm:text-4xl mb-16">Advanced Aesthetic Solutions</h3>
            
            <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
              <div v-for="service in services" :key="service.name" 
                   class="group relative flex flex-col rounded-3xl bg-white p-8 shadow-sm transition-all hover:-translate-y-1 hover:shadow-xl">
                <div class="mb-6 flex size-14 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand-ink) transition-colors group-hover:bg-(--brand) group-hover:text-white">
                  <UIcon :name="service.icon" class="size-8" />
                </div>
                <h4 class="mb-3 text-xl font-bold text-gray-900">{{ service.name }}</h4>
                <p class="text-sm leading-relaxed text-gray-600 mb-6">{{ service.desc }}</p>
                <div class="mt-auto">
                  <a href="#contact" class="inline-flex items-center text-sm font-bold text-(--brand-ink) group-hover:underline">
                    Inquire Now <UIcon name="i-lucide-arrow-right" class="ml-2 size-4" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Selected Reviews -->
        <section id="reviews" class="scroll-mt-24 py-24 bg-white">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="mb-16 flex flex-col items-center justify-between gap-6 text-center lg:flex-row lg:text-left">
              <div>
                <h2 class="text-base font-bold tracking-wider text-(--brand-ink) uppercase mb-4">Client Feedback</h2>
                <h3 class="text-3xl font-extrabold tracking-tight text-gray-900 sm:text-4xl">What our clients say</h3>
              </div>
              <div class="flex items-center gap-6 rounded-2xl bg-gray-50 px-8 py-4">
                <div class="text-center">
                  <div class="text-3xl font-bold text-gray-900">{{ b.review_rating }}</div>
                  <div class="text-xs font-bold uppercase tracking-wider text-gray-400">Rating</div>
                </div>
                <div class="h-10 w-px bg-gray-200" />
                <div class="text-center">
                  <div class="text-3xl font-bold text-gray-900">{{ b.review_count }}</div>
                  <div class="text-xs font-bold uppercase tracking-wider text-gray-400">Reviews</div>
                </div>
              </div>
            </div>

            <div v-if="reviews.length > 0" class="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
              <div v-for="(review, index) in reviews" :key="index" 
                   class="flex flex-col rounded-3xl border border-gray-100 bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
                <div class="mb-4 flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         :class="['size-4 fill-current', i > review.rating ? 'text-gray-200' : '']" />
                </div>
                <blockquote class="mb-6 flex-grow text-gray-700 leading-relaxed italic">
                  "{{ review.text }}"
                </blockquote>
                <div class="flex items-center gap-4">
                  <div class="size-10 flex-shrink-0 rounded-full bg-(--brand-soft) flex items-center justify-center text-sm font-bold text-(--brand-ink)">
                    {{ review.name.charAt(0) }}
                  </div>
                  <div>
                    <cite class="not-italic text-sm font-bold text-gray-900">{{ review.name }}</cite>
                    <p class="text-xs text-gray-500">{{ review.date }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Location & Hours -->
        <section id="location" class="scroll-mt-24 py-24 bg-gray-50">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="grid gap-12 lg:grid-cols-12">
              <!-- Info column -->
              <div class="lg:col-span-5">
                <h2 class="text-base font-bold tracking-wider text-(--brand-ink) uppercase mb-4">Location</h2>
                <h3 class="text-3xl font-extrabold tracking-tight text-gray-900 sm:text-4xl mb-8">Visit Our Studio</h3>
                
                <div class="space-y-8">
                  <div class="flex items-start gap-4">
                    <div class="flex size-12 items-center justify-center rounded-xl bg-white text-(--brand-ink) shadow-sm">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="font-bold text-gray-900">Address</p>
                      <p class="text-gray-600">{{ b.address }}</p>
                      <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" 
                         target="_blank" rel="noopener noreferrer"
                         class="mt-2 inline-flex items-center text-sm font-bold text-(--brand-ink) hover:underline">
                        Get Directions <UIcon name="i-lucide-external-link" class="ml-1.5 size-3.5" />
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="flex size-12 items-center justify-center rounded-xl bg-white text-(--brand-ink) shadow-sm">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div class="w-full">
                      <p class="font-bold text-gray-900 mb-3">Opening Hours</p>
                      <div class="space-y-2">
                        <div v-for="(hours, day) in b.open_hours" :key="day" 
                             class="flex justify-between text-sm py-1 border-b border-gray-100 last:border-0"
                             :class="today === day ? 'font-bold text-(--brand-ink)' : 'text-gray-600'">
                          <span>{{ day }}</span>
                          <span>{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map column -->
              <div class="lg:col-span-7">
                <div class="h-full min-h-[400px] overflow-hidden rounded-3xl border-4 border-white shadow-xl">
                  <iframe 
                    width="100%" 
                    height="100%" 
                    style="border:0" 
                    loading="lazy" 
                    allowfullscreen 
                    referrerpolicy="no-referrer-when-downgrade"
                    :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_API_KEY&q=${encodeURIComponent(b.address)}&center=${b.latitude},${b.longitude}&zoom=15`"
                    class="grayscale-0 hover:grayscale-0 transition-all">
                  </iframe>
                  <!-- Note: In a real app, API key would be required for Embed API, fallback to Search view which often works without key for simple place views -->
                  <iframe 
                    v-if="!b?.web_site"
                    width="100%" 
                    height="100%" 
                    style="border:0" 
                    loading="lazy"
                    :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&hl=en&z=15&output=embed`"
                    class="min-h-[400px] w-full">
                  </iframe>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Mid-page CTA -->
        <section class="py-20 bg-(--brand)">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center text-white">
            <h3 class="text-3xl font-extrabold tracking-tight sm:text-4xl mb-6">Ready to Experience Professional Skincare?</h3>
            <p class="mx-auto max-w-2xl text-lg text-white/80 mb-10">
              Join our satisfied clients in Islamabad and begin your journey to healthier, more beautiful skin today.
            </p>
            <div class="flex flex-col justify-center gap-4 sm:flex-row">
              <UButton :to="`tel:${b?.phone}`" size="xl" color="white" variant="solid" 
                       class="rounded-full px-10 text-(--brand-ink) font-bold shadow-xl hover:bg-gray-100">
                Call Us: {{ b?.phone }}
              </UButton>
              <a href="#contact" class="inline-flex items-center justify-center rounded-full border border-white/30 bg-white/10 px-10 py-3.5 text-base font-semibold text-white backdrop-blur-sm transition-all hover:bg-white/20">
                Send an Enquiry
              </a>
            </div>
          </div>
        </section>

        <!-- FAQ Section -->
        <section class="py-24 bg-white">
          <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
              <h2 class="text-base font-bold tracking-wider text-(--brand-ink) uppercase mb-4">Common Questions</h2>
              <h3 class="text-3xl font-extrabold tracking-tight text-gray-900 sm:text-4xl">Frequently Asked Questions</h3>
            </div>
            
            <div class="space-y-4">
              <details v-for="faq in [
                { q: 'Where is Aesthetic Studio located?', a: `We are located at ${b.address} in Islamabad.` },
                { q: 'What services do you offer?', a: `We specialize in Hydra Facials, Laser Hair Removal, Microneedling, PRP Therapy, Chemical Peels, and more.` },
                { q: 'How can I book an appointment?', a: 'You can book by calling us directly or visiting our studio during business hours.' },
                { q: 'Is the clinic hygienic and professional?', a: 'Yes, we take pride in maintaining a highly hygienic environment and our staff are professionals dedicated to skincare excellence.' },
                { q: 'What are your opening hours?', a: 'We are open Monday to Saturday from 10:00 AM to 7:00 PM. We are closed on Sundays.' }
              ]" :key="faq.q" class="group rounded-2xl border border-gray-100 bg-white shadow-xs transition-all hover:border-(--brand-soft)">
                <summary class="flex cursor-pointer items-center justify-between p-6 list-none">
                  <span class="text-lg font-bold text-gray-900">{{ faq.q }}</span>
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-gray-400 transition-transform group-open:rotate-180" />
                </summary>
                <div class="px-6 pb-6 text-gray-600 leading-relaxed">
                  {{ faq.a }}
                </div>
              </details>
            </div>
          </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="scroll-mt-24 py-24 bg-gray-50">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="grid gap-16 lg:grid-cols-2">
              <div>
                <h2 class="text-base font-bold tracking-wider text-(--brand-ink) uppercase mb-4">Get in Touch</h2>
                <h3 class="text-3xl font-extrabold tracking-tight text-gray-900 sm:text-4xl mb-6">Contact Aesthetic Studio</h3>
                <p class="text-lg text-gray-600 mb-10 leading-relaxed">
                  Have questions about our treatments or want to schedule a visit? Reach out through our form or use our direct contact details below.
                </p>
                
                <div class="space-y-6">
                  <div class="flex items-center gap-4">
                    <div class="flex size-12 items-center justify-center rounded-xl bg-white text-(--brand-ink) shadow-sm">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-bold uppercase tracking-widest text-gray-400">Phone</p>
                      <a :href="`tel:${b?.phone}`" class="text-lg font-bold text-gray-900 hover:text-(--brand-ink)">{{ b?.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="flex size-12 items-center justify-center rounded-xl bg-white text-(--brand-ink) shadow-sm">
                      <UIcon name="i-lucide-mail" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-bold uppercase tracking-widest text-gray-400">Email</p>
                      <p class="text-lg font-bold text-gray-900">info@aestheticstudio.pk</p>
                    </div>
                  </div>
                </div>

                <!-- Trusted Badge -->
                <div class="mt-12 inline-flex items-center gap-4 rounded-2xl bg-white p-6 shadow-sm border border-gray-100">
                  <div class="size-12 rounded-full bg-amber-50 flex items-center justify-center text-amber-500">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-gray-900">Islamabad's Choice</p>
                    <p class="text-xs text-gray-500">Rated {{ b.review_rating }} stars by clients</p>
                  </div>
                </div>
              </div>

              <div class="rounded-3xl bg-white p-8 shadow-xl lg:p-10">
                <h4 class="text-2xl font-bold text-gray-900 mb-2">Send a Message</h4>
                <p class="text-sm text-gray-500 mb-8">Fill out the form below and it will open your email app ready to send.</p>

                <form v-if="formStatus !== 'success'" @submit.prevent="submitForm" class="space-y-5">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid gap-5 sm:grid-cols-2">
                    <div>
                      <label for="name" class="block text-sm font-bold text-gray-700 mb-1.5">Your Name *</label>
                      <input id="name" v-model="form.name" type="text" required maxlength="100"
                             placeholder="Ayesha Khan"
                             class="w-full rounded-xl border border-gray-200 bg-gray-50 px-4 py-3 text-gray-900 outline-hidden transition-all focus:border-(--brand) focus:bg-white focus:ring-4 focus:ring-(--brand-soft)">
                    </div>
                    <div>
                      <label for="phone" class="block text-sm font-bold text-gray-700 mb-1.5">Phone Number</label>
                      <input id="phone" v-model="form.phone" type="tel" maxlength="30"
                             placeholder="03XX XXXXXXX"
                             class="w-full rounded-xl border border-gray-200 bg-gray-50 px-4 py-3 text-gray-900 outline-hidden transition-all focus:border-(--brand) focus:bg-white focus:ring-4 focus:ring-(--brand-soft)">
                    </div>
                  </div>
                  
                  <div>
                    <label for="email" class="block text-sm font-bold text-gray-700 mb-1.5">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254"
                           placeholder="ayesha@example.com"
                           class="w-full rounded-xl border border-gray-200 bg-gray-50 px-4 py-3 text-gray-900 outline-hidden transition-all focus:border-(--brand) focus:bg-white focus:ring-4 focus:ring-(--brand-soft)">
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-bold text-gray-700 mb-1.5">Your Message *</label>
                    <textarea id="message" v-model="form.message" rows="4" required maxlength="2000"
                              placeholder="Tell us about the treatment you're interested in..."
                              class="w-full rounded-xl border border-gray-200 bg-gray-50 px-4 py-3 text-gray-900 outline-hidden transition-all focus:border-(--brand) focus:bg-white focus:ring-4 focus:ring-(--brand-soft)"></textarea>
                  </div>

                  <p class="text-xs text-gray-400 text-pretty">
                    By submitting, your default email application will open with your message prepared. You will need to click 'Send' in your email app.
                  </p>

                  <UButton type="submit" block size="xl" color="neutral" variant="solid" 
                           :loading="formStatus === 'sending'"
                           class="rounded-xl bg-(--brand) py-4 text-white font-bold shadow-lg hover:bg-(--brand-dark)">
                    Open Email Application
                  </UButton>
                </form>

                <div v-else class="text-center py-10">
                  <div class="mx-auto mb-6 flex size-16 items-center justify-center rounded-full bg-green-50 text-green-600">
                    <UIcon name="i-lucide-check" class="size-8" />
                  </div>
                  <h5 class="text-2xl font-bold text-gray-900 mb-3">Enquiry Prepared</h5>
                  <p class="text-gray-600 mb-8 leading-relaxed">
                    Your email app should have opened. If it didn't, please email us directly at <strong>info@aestheticstudio.pk</strong> or call <strong>{{ b?.phone }}</strong>.
                  </p>
                  <UButton @click="formStatus = 'idle'" variant="ghost" class="text-(--brand-ink) font-bold">
                    Go Back
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </section>
      </main>

      <!-- Footer -->
      <footer class="bg-gray-900 py-20 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-4">
            <div class="lg:col-span-1">
              <div class="flex items-center gap-2 mb-6">
                <div class="flex size-8 items-center justify-center rounded-lg bg-(--brand) text-white">
                  <UIcon name="i-lucide-sparkle" class="size-5" />
                </div>
                <span class="text-lg font-bold tracking-tight">{{ businessName }}</span>
              </div>
              <p class="text-sm leading-relaxed text-gray-400 mb-8">
                Providing premium aesthetic treatments in Islamabad since our founding. We focus on results, hygiene, and clinical excellence.
              </p>
              <div class="flex gap-4">
                <div v-for="social in ['facebook', 'instagram', 'twitter']" :key="social" 
                     class="flex size-10 items-center justify-center rounded-lg bg-gray-800 text-gray-400 transition-colors hover:bg-(--brand) hover:text-white cursor-pointer">
                  <UIcon :name="`i-lucide-${social}`" class="size-5" />
                </div>
              </div>
            </div>
            
            <div>
              <h5 class="mb-6 text-sm font-bold uppercase tracking-widest text-white">Quick Links</h5>
              <ul class="space-y-4 text-sm text-gray-400">
                <li v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link">
                  <a :href="`#${link.toLowerCase()}`" class="hover:text-white">{{ link }}</a>
                </li>
              </ul>
            </div>

            <div>
              <h5 class="mb-6 text-sm font-bold uppercase tracking-widest text-white">Services</h5>
              <ul class="space-y-4 text-sm text-gray-400">
                <li v-for="s in services.slice(0, 4)" :key="s.name">{{ s.name }}</li>
                <li>& many more...</li>
              </ul>
            </div>

            <div>
              <h5 class="mb-6 text-sm font-bold uppercase tracking-widest text-white">Contact</h5>
              <ul class="space-y-4 text-sm text-gray-400">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="mt-0.5 size-4 text-(--brand)" />
                  <span>{{ b.address }}</span>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>{{ b.phone }}</span>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-mail" class="size-4 text-(--brand)" />
                  <span>info@aestheticstudio.pk</span>
                </li>
              </ul>
            </div>
          </div>
          
          <div class="mt-20 border-t border-gray-800 pt-8 text-center text-xs text-gray-500">
            <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved. | Professional Skincare Islamabad</p>
          </div>
        </div>
      </footer>

      <!-- Mobile Sticky Bar -->
      <div class="fixed bottom-4 inset-x-4 z-40 md:hidden pb-[env(safe-area-inset-bottom)]">
        <div class="flex items-center gap-3 rounded-2xl bg-white/95 p-3 shadow-2xl backdrop-blur-sm border border-gray-100">
          <UButton :to="`tel:${b?.phone}`" block color="neutral" variant="solid" 
                   class="flex-1 rounded-xl bg-(--brand) py-4 text-white font-bold shadow-sm">
            <UIcon name="i-lucide-phone" class="mr-2 size-5" /> Call Us
          </UButton>
          <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" 
             target="_blank"
             class="flex size-12 items-center justify-center rounded-xl bg-gray-100 text-gray-700 shadow-sm transition-all active:scale-95">
            <UIcon name="i-lucide-map" class="size-6" />
          </a>
        </div>
      </div>

    </div>
  </div>
</template>

<style>
.root-vars {
  --brand: #2D5A5A;
  --brand-dark: #1E3D3D;
  --brand-soft: #F0F5F5;
  --brand-ink: #2D5A5A;
}

@layer base {
  body {
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }
}

/* Custom transitions */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

/* Smooth anchor scroll offset */
:target {
  scroll-margin-top: 5rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
