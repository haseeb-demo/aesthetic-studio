<script setup lang="ts">
/**
 * Aesthetic Studio - Official Landing Page
 * Created with Nuxt 4, Vue 3, and Tailwind CSS v4.
 */

import { computed, ref, onMounted } from 'vue'

// --- Metadata & Page Config ---
definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
// We fetch the business data from the runtime API endpoint.
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback to the provided embedded data if live fetch fails or for initial SSR context
const b = computed(() => liveData.value || {
  title: "Aesthetic Studio",
  category: "Skin care clinic",
  categories: ["Skin care clinic", "Beauty salon"],
  address: "St 23, D-12, Islamabad, Pakistan",
  phone: "0308 0888832",
  review_rating: 4.6,
  review_count: 5,
  status: "OPERATIONAL",
  complete_address: {
    street: "St 23, D-12",
    city: "Islamabad",
    postal_code: "44000",
    state: "Capital Territory",
    country: "Pakistan"
  },
  latitude: 33.6844,
  longitude: 73.0479,
  timezone: "Asia/Karachi",
  open_hours: {
    Monday: ["10:00 AM - 7:00 PM"],
    Tuesday: ["10:00 AM - 7:00 PM"],
    Wednesday: ["10:00 AM - 7:00 PM"],
    Thursday: ["10:00 AM - 7:00 PM"],
    Friday: ["10:00 AM - 7:00 PM"],
    Saturday: ["10:00 AM - 7:00 PM"],
    Sunday: ["Closed"]
  },
  user_reviews: [
    {
      review_id: "rev_001",
      Name: "Ayesha Khan",
      Rating: 5,
      text_original: "Visited for a hydra facial and lash lift. The clinic environment is clean and professional. Satisfied with the service!",
      published_at: "2023-10-22T18:40:00Z"
    },
    {
      review_id: "rev_002",
      Name: "Zainab Bibi",
      Rating: 5,
      text_original: "Had a microneedling and chemical peel session here. The staff explains the procedure clearly before starting. Good experience.",
      published_at: "2023-09-29T14:20:00Z"
    },
    {
      review_id: "rev_003",
      Name: "Mariam Ahmed",
      Rating: 4,
      text_original: "Tried their laser hair removal service. Staff is polite and the space is well-maintained.",
      published_at: "2023-08-26T11:15:00Z"
    },
    {
      review_id: "rev_004",
      Name: "Sana Malik",
      Rating: 5,
      text_original: "Got eyebrow tattoo and lip tattoo done here. Very hygienic setup and helpful staff. Highly recommended.",
      published_at: "2023-07-23T09:30:00Z"
    },
    {
      review_id: "rev_005",
      Name: "Hira Usman",
      Rating: 4,
      text_original: "Went for a face PRP session. Professional setup and nice customer service.",
      published_at: "2023-06-17T15:45:00Z"
    }
  ]
})

// --- SEO & Schema ---
const businessTitle = computed(() => b.value?.title || 'Aesthetic Studio')
const businessCategory = computed(() => b.value?.category || 'Skin care clinic')
const businessCity = computed(() => b.value?.complete_address?.city || 'Islamabad')

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Experience professional skincare at ${businessTitle.value} in ${businessCity.value}. Specializing in Hydra facials, laser treatments, and advanced beauty services.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  ogDescription: `Professional skin care and beauty clinic in Islamabad. Highly rated services including Hydra facial, laser hair removal, and more.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image declarations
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
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    url: b.value?.web_site || undefined,
    image: 'https://images.unsplash.com/photo-1560750588-73207b1ef5b8?auto=format&fit=crop&q=80&w=1200', // Premium stock fallback
    priceRange: '$$',
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  })
])

// --- Helpers ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function formatDate(isoString?: string): string {
  if (!isoString) return ''
  try {
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(isoString))
  } catch {
    return ''
  }
}

// --- Logic & State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const currentYear = new Date().getFullYear()

onMounted(() => {
  // Safe mounting logic for SSR
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]

  // Close menu on escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const services = [
  { name: 'Hydra Facial', description: 'Deep cleansing and hydration for a radiant glow.' },
  { name: 'Laser Hair Removal', description: 'Effective and long-lasting smooth skin.' },
  { name: 'Chemical Peels', description: 'Advanced skin resurfacing for improved texture.' },
  { name: 'Microneedling', description: 'Collagen induction therapy for rejuvenation.' },
  { name: 'Lash & Lip Enhancements', description: 'Professional lash lifts and aesthetic tattoos.' },
  { name: 'PRP Therapy', description: 'Natural rejuvenation using platelet-rich plasma.' }
]

const galleryImages = [
  { url: 'https://images.unsplash.com/photo-1560750588-73207b1ef5b8?auto=format&fit=crop&q=80&w=800', alt: 'Modern clinic interior' },
  { url: 'https://images.unsplash.com/photo-1570172619380-2126adbc894c?auto=format&fit=crop&q=80&w=800', alt: 'Skincare treatment room' },
  { url: 'https://images.unsplash.com/photo-1512290923902-8a9f81dc236c?auto=format&fit=crop&q=80&w=800', alt: 'Professional skincare products' },
  { url: 'https://images.unsplash.com/photo-1598440499033-547119f8c4c9?auto=format&fit=crop&q=80&w=800', alt: 'Facial treatment in progress' }
]

const faqs = [
  { q: 'What services does Aesthetic Studio offer?', a: 'We specialize in Hydra facials, laser hair removal, chemical peels, microneedling, PRP therapy, and aesthetic enhancements like lash lifts.' },
  { q: 'Where are you located?', a: `We are located at ${b.value?.address || 'St 23, D-12, Islamabad'}.` },
  { q: 'What are your opening hours?', a: 'We are open Monday to Saturday, 10:00 AM to 7:00 PM. We are closed on Sundays.' },
  { q: 'How can I book an appointment?', a: 'You can contact us via phone at ' + (b.value?.phone || 'our listed number') + ' or send an enquiry through our contact form.' }
]

// --- Contact Form ---
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})

const validateForm = () => {
  const errors: Record<string, string> = {}
  if (!form.value.name.trim()) errors.name = 'Name is required'
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) errors.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.message = 'Message is required'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

const handleContactSubmit = () => {
  if (form.value.website) {
    // Honeypot caught a bot
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'

  // Construct mailto
  const recipient = 'aestheticstudio.islamabad@gmail.com' // Fallback if no email in JSON
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  // Redirect to mailto
  window.location.href = mailtoUrl
  
  formStatus.value = 'success'
}

// --- Maps Link ---
const mapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})

const mapIframeUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  return `https://maps.google.com/maps?q=${encodeURIComponent(b.value?.address || '')}&z=15&output=embed`
})
</script>

<template>
  <div class="min-h-screen font-sans text-slate-900 bg-white selection:bg-(--brand-soft) selection:text-(--brand-ink) scroll-smooth"
    :style="{
      '--brand': '#2D6A6A',
      '--brand-dark': '#1F4D4D',
      '--brand-soft': '#E6F0F0',
      '--brand-ink': '#133333'
    }">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100 transition-shadow duration-300" :class="{ 'shadow-sm': isMenuOpen }">
      <div class="container mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white font-serif text-xl font-bold transition-transform group-hover:scale-105">
            A
          </div>
          <span class="font-serif text-xl font-bold tracking-tight group-hover:text-(--brand-ink)">{{ businessTitle }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Contact</a>
          <UButton 
            v-if="b?.phone" 
            :to="`tel:${b.phone.replace(/\s/g, '')}`" 
            variant="solid" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6 rounded-full font-semibold transition-all shadow-md hover:shadow-lg active:scale-95"
          >
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors outline-hidden focus:ring-2 focus:ring-(--brand-soft)"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav Overlay -->
      <transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="absolute top-20 inset-x-0 bg-white border-b border-slate-100 shadow-xl md:hidden py-6 px-4 flex flex-col gap-4 overflow-y-auto max-h-[calc(100vh-5rem)]"
        >
          <a @click="isMenuOpen = false" href="#about" class="px-4 py-3 text-lg font-medium text-slate-700 hover:bg-slate-50 rounded-xl transition-colors">About</a>
          <a @click="isMenuOpen = false" href="#services" class="px-4 py-3 text-lg font-medium text-slate-700 hover:bg-slate-50 rounded-xl transition-colors">Services</a>
          <a @click="isMenuOpen = false" href="#reviews" class="px-4 py-3 text-lg font-medium text-slate-700 hover:bg-slate-50 rounded-xl transition-colors">Reviews</a>
          <a @click="isMenuOpen = false" href="#location" class="px-4 py-3 text-lg font-medium text-slate-700 hover:bg-slate-50 rounded-xl transition-colors">Location</a>
          <a @click="isMenuOpen = false" href="#contact" class="px-4 py-3 text-lg font-medium text-slate-700 hover:bg-slate-50 rounded-xl transition-colors">Contact</a>
          <div class="pt-4 border-t border-slate-100">
            <UButton 
              v-if="b?.phone" 
              :to="`tel:${b.phone.replace(/\s/g, '')}`" 
              block 
              size="lg"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl"
            >
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-10 pb-20 md:pt-20 md:pb-32 overflow-hidden">
        <div class="container mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8 text-center lg:text-left motion-safe:animate-fade-in-up">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              <span class="relative flex size-2">
                <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-(--brand) opacity-75"></span>
                <span class="relative inline-flex rounded-full size-2 bg-(--brand)"></span>
              </span>
              {{ businessCategory }} in {{ businessCity }}
            </div>
            
            <h1 class="text-5xl md:text-6xl lg:text-7xl font-serif font-bold text-slate-900 leading-[1.1] text-balance">
              Refine Your Natural <span class="text-(--brand)">Radiance</span>
            </h1>
            
            <p class="text-lg md:text-xl text-slate-600 max-w-xl mx-auto lg:mx-0 text-pretty leading-relaxed">
              Experience Islamabad's premier aesthetic destination. Advanced skin treatments and personalized care in a clean, professional, and hygienic environment.
            </p>

            <div class="flex flex-col sm:flex-row items-center gap-4 justify-center lg:justify-start pt-4">
              <UButton 
                href="#contact" 
                size="xl" 
                class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-full px-10 py-4 shadow-xl hover:shadow-2xl transition-all hover:-translate-y-0.5 active:translate-y-0"
              >
                Book Consultation
              </UButton>
              <UButton 
                href="#services" 
                variant="outline" 
                size="xl"
                class="w-full sm:w-auto border-2 border-slate-200 hover:border-(--brand) text-slate-700 hover:text-(--brand) font-bold rounded-full px-10 py-4 transition-all"
              >
                View Services
              </UButton>
            </div>

            <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-4 pt-4">
              <div class="flex -space-x-2">
                <div v-for="i in 4" :key="i" class="size-10 rounded-full border-2 border-white bg-slate-100 flex items-center justify-center overflow-hidden">
                  <img :src="`https://i.pravatar.cc/100?u=${i}`" alt="" class="size-full object-cover" loading="lazy" />
                </div>
              </div>
              <div class="text-left">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-sm font-medium text-slate-600">
                  <span class="text-slate-900 font-bold">{{ b.review_rating }}</span>/5 rating from {{ b.review_count }} happy clients
                </p>
              </div>
            </div>
          </div>

          <div class="relative lg:h-[600px] flex items-center justify-center">
            <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -rotate-2 -z-10 opacity-50"></div>
            <div class="relative w-full aspect-square lg:aspect-auto lg:h-full rounded-2xl overflow-hidden shadow-2xl border-4 border-white motion-safe:animate-reveal">
              <img 
                src="https://images.unsplash.com/photo-1560750588-73207b1ef5b8?auto=format&fit=crop&q=80&w=1200" 
                alt="Aesthetic Studio - Professional Skincare Clinic" 
                class="size-full object-cover"
                fetchpriority="high"
                loading="eager"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent"></div>
              <div class="absolute bottom-6 left-6 right-6 p-6 bg-white/90 backdrop-blur-sm rounded-xl shadow-lg md:flex items-center justify-between hidden">
                <div>
                  <p class="text-xs font-bold text-(--brand) uppercase tracking-widest">Available Now</p>
                  <p class="text-sm font-semibold text-slate-900">Professional Consultations</p>
                </div>
                <div class="size-10 bg-(--brand) text-white rounded-full flex items-center justify-center">
                  <UIcon name="i-lucide-arrow-right" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="container mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-2">
              <div class="text-3xl md:text-4xl font-serif font-bold text-(--brand)">4.6</div>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Client Rating</p>
            </div>
            <div class="text-center space-y-2">
              <div class="text-3xl md:text-4xl font-serif font-bold text-(--brand)">5+</div>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Premium Services</p>
            </div>
            <div class="text-center space-y-2">
              <div class="text-3xl md:text-4xl font-serif font-bold text-(--brand)">Clean</div>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Hygienic Setup</p>
            </div>
            <div class="text-center space-y-2">
              <div class="text-3xl md:text-4xl font-serif font-bold text-(--brand)">Expert</div>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Professional Staff</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <img src="https://images.unsplash.com/photo-1570172619380-2126adbc894c?auto=format&fit=crop&q=80&w=600" alt="Clinic Interior" class="rounded-2xl shadow-md w-full aspect-[3/4] object-cover" loading="lazy" />
                  <div class="bg-(--brand) p-8 rounded-2xl text-white text-center">
                    <UIcon name="i-lucide-award" class="size-10 mx-auto mb-4" />
                    <p class="font-serif text-lg leading-tight">Professional Standards in D-12</p>
                  </div>
                </div>
                <div class="space-y-4">
                  <img src="https://images.unsplash.com/photo-1512290923902-8a9f81dc236c?auto=format&fit=crop&q=80&w=600" alt="Beauty Care" class="rounded-2xl shadow-md w-full aspect-[3/4] object-cover" loading="lazy" />
                  <img src="https://images.unsplash.com/photo-1598440499033-547119f8c4c9?auto=format&fit=crop&q=80&w=600" alt="Treatment Process" class="rounded-2xl shadow-md w-full aspect-square object-cover" loading="lazy" />
                </div>
              </div>
            </div>
            
            <div class="order-1 lg:order-2 space-y-8">
              <div class="space-y-4">
                <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em]">About Aesthetic Studio</h2>
                <h3 class="text-4xl md:text-5xl font-serif font-bold text-slate-900 leading-tight">Islamabad's Hub for Advanced Skincare</h3>
              </div>
              
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed text-pretty">
                <p>Located in the heart of D-12, Aesthetic Studio is dedicated to providing high-quality skincare and beauty treatments. We believe in a professional approach that combines medical-grade expertise with a tranquil, hygienic clinic environment.</p>
                <p>Our clients frequently highlight our clean facilities and polite staff. Whether you're visiting for a rejuvenating Hydra facial or advanced procedures like PRP therapy, your comfort and satisfaction are our primary goals.</p>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="text-(--brand) size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Expert Staff</h4>
                    <p class="text-sm text-slate-500">Qualified professionals for every treatment.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-shield-check" class="text-(--brand) size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Hygienic Setup</h4>
                    <p class="text-sm text-slate-500">Clinical-grade sterilization and cleanliness.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="max-w-3xl mx-auto text-center mb-16 space-y-6">
            <h2 class="text-sm font-bold text-(--brand-soft) uppercase tracking-[0.2em] opacity-80">Our Offerings</h2>
            <h3 class="text-4xl md:text-5xl font-serif font-bold">Premium Aesthetic Services</h3>
            <p class="text-slate-400 text-lg">We offer a range of clinically-proven treatments designed to enhance your natural beauty and improve skin health.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.name" class="group p-8 rounded-3xl bg-white/5 border border-white/10 hover:bg-white/10 hover:border-(--brand) transition-all duration-300">
              <div class="size-14 rounded-2xl bg-(--brand) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-sparkles" class="size-8 text-white" />
              </div>
              <h4 class="text-xl font-bold mb-4 font-serif">{{ service.name }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>

          <div class="mt-16 text-center">
            <p class="text-slate-400 mb-8 italic">Note: Prices and specific availability depend on initial consultation.</p>
            <UButton 
              href="#contact" 
              size="xl" 
              class="bg-white text-slate-900 hover:bg-slate-100 font-bold rounded-full px-10 py-4 shadow-xl"
            >
              Consult an Expert
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section class="py-24">
        <div class="container mx-auto px-4 text-center">
          <div class="max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em]">Our Gallery</h2>
            <h3 class="text-4xl md:text-5xl font-serif font-bold text-slate-900">A Look Inside the Studio</h3>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group aspect-square rounded-2xl overflow-hidden shadow-lg" :class="{ 'md:col-span-2 md:row-span-2': idx === 0 }">
              <img :src="img.url" :alt="img.alt" class="size-full object-cover transition-transform duration-700 group-hover:scale-110" loading="lazy" />
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity"></div>
            </div>
          </div>
          <p class="mt-8 text-slate-500 text-sm italic">Images shown are illustrative of our professional clinic environment.</p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="flex flex-col lg:flex-row gap-16 items-start">
            <div class="lg:w-1/3 sticky top-32 space-y-8">
              <div class="space-y-4">
                <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em]">Client Feedback</h2>
                <h3 class="text-4xl font-serif font-bold text-slate-900">Trusted by Our Community</h3>
              </div>
              
              <div class="bg-white p-8 rounded-3xl shadow-xl">
                <div class="flex items-center gap-4 mb-6">
                  <div class="text-5xl font-serif font-bold text-slate-900">{{ b.review_rating }}</div>
                  <div>
                    <div class="flex text-amber-500 mb-1">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                    </div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-wider">{{ b.review_count }} Reviews</p>
                  </div>
                </div>
                
                <div class="space-y-3">
                  <div v-for="i in [5, 4, 3, 2, 1]" :key="i" class="flex items-center gap-3">
                    <span class="text-xs font-bold text-slate-400 w-2">{{ i }}</span>
                    <div class="grow h-2 bg-slate-100 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-400" :style="{ width: i >= 4 ? (i === 5 ? '60%' : '40%') : '0%' }"></div>
                    </div>
                  </div>
                </div>
              </div>
              
              <UButton 
                v-if="b?.reviews_link"
                :to="b.reviews_link" 
                target="_blank" 
                variant="link" 
                class="text-(--brand) font-bold p-0 flex items-center gap-2 hover:translate-x-1 transition-transform"
              >
                Read all Google reviews <UIcon name="i-lucide-external-link" class="size-4" />
              </UButton>
            </div>

            <div class="lg:w-2/3 grid md:grid-cols-2 gap-6">
              <div v-for="review in safeArray(b.user_reviews).slice(0, 6)" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-md transition-shadow">
                <div class="flex items-center gap-4 mb-6">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-slate-100 ring-2 ring-slate-50" />
                  <div>
                    <h4 class="font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</h4>
                    <p class="text-xs text-slate-400 font-medium">{{ formatDate(review.published_at) || review.When }}</p>
                  </div>
                </div>
                <div class="flex text-amber-500 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="{ 'fill-current': i <= (review.Rating || 5) }" />
                </div>
                <p class="text-slate-600 leading-relaxed italic">"{{ review.text_original || review.Description }}"</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="container mx-auto px-4 max-w-4xl">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em]">Questions?</h2>
            <h3 class="text-4xl font-serif font-bold text-slate-900">Common Enquiries</h3>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, idx) in faqs" :key="idx" class="group bg-slate-50 rounded-2xl p-6 transition-all border border-transparent open:border-slate-200 open:bg-white open:shadow-md">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none text-lg">
                {{ faq.q }}
                <span class="size-8 bg-white rounded-full flex items-center justify-center text-slate-400 group-open:rotate-180 transition-transform shadow-sm">
                  <UIcon name="i-lucide-chevron-down" />
                </span>
              </summary>
              <div class="pt-6 text-slate-600 leading-relaxed text-pretty">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Location -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-12 bg-white rounded-[2.5rem] overflow-hidden shadow-2xl">
            <!-- Form Side -->
            <div class="p-8 md:p-16 space-y-10">
              <div class="space-y-4">
                <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em]">Get in Touch</h2>
                <h3 class="text-4xl font-serif font-bold text-slate-900">Send an Enquiry</h3>
                <p class="text-slate-500">Fill out the form below and we'll get back to you to discuss your aesthetic goals.</p>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-5 py-4 rounded-xl bg-slate-50 border border-slate-100 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all"
                      placeholder="Jane Doe"
                    />
                    <p v-if="formErrors.name" class="text-xs text-red-500 font-bold">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-5 py-4 rounded-xl bg-slate-50 border border-slate-100 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all"
                      placeholder="jane@example.com"
                    />
                    <p v-if="formErrors.email" class="text-xs text-red-500 font-bold">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-5 py-4 rounded-xl bg-slate-50 border border-slate-100 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all"
                    placeholder="03xx xxxxxxx"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-5 py-4 rounded-xl bg-slate-50 border border-slate-100 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"
                    placeholder="Tell us about the services you're interested in..."
                  ></textarea>
                  <p v-if="formErrors.message" class="text-xs text-red-500 font-bold">{{ formErrors.message }}</p>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-5 rounded-2xl shadow-lg transition-transform active:scale-95 disabled:opacity-50"
                  >
                    Open Email Application
                  </UButton>
                  <p class="mt-4 text-xs text-slate-400 text-center italic">
                    This form opens your default email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-6 bg-emerald-50 text-emerald-800 rounded-2xl border border-emerald-100">
                  <p class="font-bold mb-1">Form Prepared!</p>
                  <p class="text-sm">Your email application should have opened. If it did not, please contact us directly at aestheticstudio.islamabad@gmail.com</p>
                </div>
              </form>
            </div>

            <!-- Info & Map Side -->
            <div class="bg-slate-900 p-8 md:p-16 text-white space-y-12">
              <div class="space-y-8">
                <div class="flex items-start gap-6">
                  <div class="size-12 bg-white/10 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-soft)" />
                  </div>
                  <div>
                    <h4 class="font-bold mb-1">Our Location</h4>
                    <p class="text-slate-400">{{ b?.address || 'St 23, D-12, Islamabad, Pakistan' }}</p>
                    <UButton :to="mapsUrl" target="_blank" variant="link" class="p-0 text-(--brand-soft) hover:text-white mt-2 font-bold">
                      Get Directions <UIcon name="i-lucide-chevron-right" />
                    </UButton>
                  </div>
                </div>

                <div class="flex items-start gap-6">
                  <div class="size-12 bg-white/10 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-soft)" />
                  </div>
                  <div>
                    <h4 class="font-bold mb-1">Call Us</h4>
                    <p class="text-slate-400">{{ b?.phone || '0308 0888832' }}</p>
                    <p class="text-xs text-slate-500 mt-1 uppercase tracking-widest">Mon-Sat, 10am-7pm</p>
                  </div>
                </div>

                <div class="flex items-start gap-6">
                  <div class="size-12 bg-white/10 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand-soft)" />
                  </div>
                  <div class="grow">
                    <h4 class="font-bold mb-4">Opening Hours</h4>
                    <div class="space-y-2">
                      <div v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between text-sm py-1 border-b border-white/5" :class="{ 'text-white font-bold': day === todayDay }">
                        <span>{{ day }}</span>
                        <span :class="{ 'text-red-400': hours[0] === 'Closed' }">{{ hours[0] }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div id="location" class="relative h-64 rounded-3xl overflow-hidden bg-white/5 border border-white/10">
                <iframe 
                  :src="mapIframeUrl"
                  class="size-full"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white pt-24 pb-32 md:pb-12 border-t border-slate-100">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2 space-y-6">
            <a href="#" class="flex items-center gap-2">
              <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white font-serif text-xl font-bold">A</div>
              <span class="font-serif text-2xl font-bold tracking-tight">{{ businessTitle }}</span>
            </a>
            <p class="text-slate-500 max-w-sm text-pretty leading-relaxed">
              Premium skin care clinic in Islamabad offering advanced aesthetic treatments in a professional and hygienic environment.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b?.phone" :to="`tel:${b.phone}`" color="slate" variant="ghost" icon="i-lucide-phone" class="rounded-full" aria-label="Call" />
              <UButton :to="mapsUrl" target="_blank" color="slate" variant="ghost" icon="i-lucide-map" class="rounded-full" aria-label="Map" />
            </div>
          </div>
          
          <div class="space-y-6">
            <h4 class="font-bold text-slate-900 uppercase tracking-widest text-xs">Quick Links</h4>
            <nav class="flex flex-col gap-4">
              <a href="#about" class="text-slate-500 hover:text-(--brand) transition-colors font-medium">About Us</a>
              <a href="#services" class="text-slate-500 hover:text-(--brand) transition-colors font-medium">Our Services</a>
              <a href="#reviews" class="text-slate-500 hover:text-(--brand) transition-colors font-medium">Client Reviews</a>
              <a href="#contact" class="text-slate-500 hover:text-(--brand) transition-colors font-medium">Book Consultation</a>
            </nav>
          </div>

          <div class="space-y-6">
            <h4 class="font-bold text-slate-900 uppercase tracking-widest text-xs">Clinic Info</h4>
            <div class="space-y-4 text-sm text-slate-500">
              <p class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="shrink-0 size-4 mt-1" />
                {{ b?.address }}
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="shrink-0 size-4" />
                Mon-Sat: 10:00 - 19:00
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="shrink-0 size-4" />
                {{ b?.phone }}
              </p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-400 text-sm">
          <p>© {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span class="hover:text-slate-600 transition-colors cursor-default">Privacy Policy</span>
            <span class="hover:text-slate-600 transition-colors cursor-default">Terms of Service</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 inset-x-0 z-50 md:hidden bg-white border-t border-slate-100 p-4 pb-[max(1rem,env(safe-area-inset-bottom))] shadow-[0_-10px_30px_rgba(0,0,0,0.1)] flex gap-4">
      <UButton 
        v-if="b?.phone" 
        :to="`tel:${b.phone.replace(/\s/g, '')}`" 
        size="lg" 
        block 
        class="grow bg-(--brand) text-white font-bold rounded-2xl py-4 flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Now
      </UButton>
      <UButton 
        :to="mapsUrl" 
        target="_blank" 
        size="lg" 
        block 
        variant="outline" 
        class="grow border-2 border-slate-200 text-slate-700 font-bold rounded-2xl py-4 flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-map" class="size-5" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes reveal {
  from {
    clip-path: inset(0 100% 0 0);
  }
  to {
    clip-path: inset(0 0 0 0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.animate-reveal {
  animation: reveal 1.2s cubic-bezier(0.77, 0, 0.175, 1) forwards;
}

/* Hide scrollbar for mobile menu but keep scroll functionality */
#mobile-menu::-webkit-scrollbar {
  display: none;
}
#mobile-menu {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
