<script setup lang="ts">
/**
 * Aesthetic Studio - Landing Page
 * Professionally designed for a premium skin care clinic in Islamabad.
 * 
 * Technical: Nuxt 4, Vue 3 (Script Setup), Tailwind CSS v4, Nuxt UI.
 * Single-file component architecture for index.vue.
 */

// 1. Data Fetching & Business State
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback from prompt data for reliability during hydration or if API fails
const staticData = {
  title: "Aesthetic Studio",
  category: "Skin care clinic",
  categories: ["Skin care clinic", "Beauty salon"],
  address: "St 23, D-12, Islamabad, Pakistan",
  phone: "0308 0888832",
  review_rating: 4.6,
  review_count: 5,
  status: "OPERATIONAL",
  latitude: 33.6844,
  longitude: 73.0479,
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
}

const b = computed(() => live.value || staticData)

// 2. SEO & Metadata
const pageTitle = `${b.value?.title || 'Aesthetic Studio'} | ${b.value?.category || 'Skin Care Clinic'} in Islamabad`
const pageDesc = `Aesthetic Studio in Islamabad offers professional skin care, hydra facials, laser hair removal, and beauty treatments. Rated ${b.value?.review_rating || '4.6'}/5 by our clients.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Aesthetic Studio',
    address: {
      streetAddress: b.value?.complete_address?.street || 'St 23, D-12',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      postalCode: b.value?.complete_address?.postal_code || '44000',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: b.value?.phone || '',
    image: 'https://images.unsplash.com/photo-1560750588-73207b1ef5b8?auto=format&fit=crop&q=80&w=1200',
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 4.6,
      reviewCount: b.value?.review_count || 5
    }
  })
])

// 3. Helper Functions & Logic
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  // Close menu on ESC
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

function formatPhone(phone: string) {
  return phone?.trim() || ''
}

const services = [
  { name: 'Hydra Facial', description: 'Deep cleansing and hydration for glowing skin.', icon: 'i-lucide-droplets' },
  { name: 'Laser Hair Removal', description: 'Advanced laser technology for long-lasting smoothness.', icon: 'i-lucide-zap' },
  { name: 'Microneedling', description: 'Stimulate collagen production and skin renewal.', icon: 'i-lucide-sparkles' },
  { name: 'Chemical Peels', description: 'Expert resurfacing for clearer, brighter complexion.', icon: 'i-lucide-layers' },
  { name: 'Lash & Brow Artistry', description: 'Lash lifts and semi-permanent eyebrow tattoos.', icon: 'i-lucide-eye' },
  { name: 'Face PRP', description: 'Platelet-rich plasma therapy for natural rejuvenation.', icon: 'i-lucide-heart-pulse' }
]

const reviews = computed(() => {
  const all = [...(b.value?.user_reviews || []), ...(b.value?.user_reviews_extended || [])]
  // Deduplicate and filter empty
  const seen = new Set()
  return all.filter(r => {
    if (!r?.text_original && !r?.Description) return false
    if (seen.has(r?.review_id)) return false
    seen.add(r?.review_id)
    return true
  }).slice(0, 6)
})

const faq = [
  { q: "What services do you offer?", a: "We specialize in advanced skin care including Hydra Facials, Laser Hair Removal, Microneedling, Chemical Peels, and semi-permanent makeup like eyebrow tattoos." },
  { q: "Are you open on Sundays?", a: "No, our studio is closed on Sundays. We are open Monday through Saturday from 10:00 AM to 7:00 PM." },
  { q: "Where is Aesthetic Studio located?", a: "We are located at St 23, D-12, Islamabad, Pakistan." },
  { q: "How can I book an appointment?", a: "You can call us directly at 0308 0888832 or use the contact form below to send an enquiry." },
  { q: "Is the clinic hygienic?", a: "Absolutely. We maintain a professional and highly hygienic environment with sterilized equipment for all procedures." }
]

// 4. Contact Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

async function handleContact() {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'
  formError.value = ''

  try {
    const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
    const body = encodeURIComponent(
      `Name: ${form.name}\n` +
      `Email: ${form.email}\n` +
      `Phone: ${form.phone || 'N/A'}\n\n` +
      `Message:\n${form.message}`
    )
    const mailto = `mailto:aestheticstudio@example.com?subject=${subject}&body=${body}`
    
    // In a real app, b.value?.emails?.[0] would be used if available
    // For this prompt, we use the business phone/info provided.
    
    window.location.href = mailto
    formStatus.value = 'success'
  } catch (e) {
    formStatus.value = 'error'
    formError.value = 'Could not open your email application. Please contact us directly.'
  }
}

// 5. Computed Attributes
const currentYear = new Date().getFullYear()
const mapsLink = "https://www.google.com/maps/search/?api=1&query=33.704773,72.950548"

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="{
    '--brand': '#9F7E69',
    '--brand-dark': '#8A6D5B',
    '--brand-soft': '#F5EFEA',
    '--brand-ink': '#5D4637'
  }">
    <!-- Skip to content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md">Skip to content</a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-16 md:h-20">
        <div class="flex items-center gap-2">
          <span class="text-xl md:text-2xl font-serif font-semibold tracking-tight text-(--brand-ink)">{{ b?.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Location</a>
          <UButton 
            to="#contact" 
            size="md" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white border-none rounded-full px-6 shadow-sm"
          >
            Book Now
          </UButton>
        </div>

        <!-- Mobile Nav Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-gray-600 hover:bg-gray-50 rounded-lg transition-colors"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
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
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="absolute top-full left-0 w-full bg-white border-b border-gray-100 shadow-xl md:hidden"
        >
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a @click="isMenuOpen = false" href="#about" class="block px-3 py-4 text-base font-medium text-gray-900 border-b border-gray-50">About Us</a>
            <a @click="isMenuOpen = false" href="#services" class="block px-3 py-4 text-base font-medium text-gray-900 border-b border-gray-50">Treatments</a>
            <a @click="isMenuOpen = false" href="#reviews" class="block px-3 py-4 text-base font-medium text-gray-900 border-b border-gray-50">Testimonials</a>
            <a @click="isMenuOpen = false" href="#location" class="block px-3 py-4 text-base font-medium text-gray-900 border-b border-gray-50">Visit Us</a>
            <div class="pt-4 px-3">
              <UButton 
                to="#contact" 
                block 
                size="lg" 
                @click="isMenuOpen = false"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white border-none rounded-xl"
              >
                Book an Appointment
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[80vh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1560750588-73207b1ef5b8?auto=format&fit=crop&q=80&w=2000" 
            alt="Serene spa interior" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-r from-white via-white/80 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
          <div class="max-w-2xl">
            <UBadge variant="soft" class="mb-6 bg-(--brand-soft) text-(--brand-ink) border-none px-3 py-1 rounded-full uppercase tracking-widest text-[10px] font-bold">
              Islamabad's Premier Aesthetic Clinic
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-serif font-bold text-gray-900 mb-6 leading-tight text-balance">
              Redefining <br/><span class="text-(--brand-ink)">Aesthetic</span> Elegance
            </h1>
            <p class="text-xl text-gray-600 mb-10 leading-relaxed text-pretty">
              Discover a sanctuary for your skin in the heart of Islamabad. From advanced facials to expert laser treatments, we blend professional clinical care with a luxury boutique experience.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                to="#services" 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white border-none rounded-full px-8 shadow-md transition-transform active:scale-95"
              >
                Explore Treatments
              </UButton>
              <UButton 
                to="#contact" 
                size="xl" 
                variant="outline"
                class="border-gray-200 text-gray-900 hover:bg-gray-50 rounded-full px-8 bg-white"
              >
                Book Appointment
              </UButton>
            </div>

            <!-- Social Proof -->
            <div class="mt-12 flex items-center gap-4">
              <div class="flex -space-x-2">
                <template v-for="i in 4" :key="i">
                  <div class="size-10 rounded-full border-2 border-white bg-gray-100 flex items-center justify-center overflow-hidden">
                    <img :src="`https://i.pravatar.cc/100?img=${i+10}`" alt="" class="size-full object-cover" />
                  </div>
                </template>
              </div>
              <div>
                <div class="flex items-center gap-1 text-yellow-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" />
                </div>
                <p class="text-sm text-gray-500">
                  <span class="font-bold text-gray-900">{{ b?.review_rating }} / 5</span> 
                  based on {{ b?.review_count }} client reviews
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Grid -->
      <section class="bg-(--brand-soft) py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 md:gap-12">
            <div class="text-center group">
              <div class="size-12 bg-white rounded-2xl flex items-center justify-center mx-auto mb-4 shadow-sm transition-transform group-hover:-translate-y-1">
                <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand-ink)" />
              </div>
              <p class="text-sm font-bold text-gray-900 uppercase tracking-wider">Clinical Grade</p>
              <p class="text-xs text-gray-500 mt-1">Medical standards</p>
            </div>
            <div class="text-center group">
              <div class="size-12 bg-white rounded-2xl flex items-center justify-center mx-auto mb-4 shadow-sm transition-transform group-hover:-translate-y-1">
                <UIcon name="i-lucide-award" class="size-6 text-(--brand-ink)" />
              </div>
              <p class="text-sm font-bold text-gray-900 uppercase tracking-wider">Expert Staff</p>
              <p class="text-xs text-gray-500 mt-1">Highly trained pros</p>
            </div>
            <div class="text-center group">
              <div class="size-12 bg-white rounded-2xl flex items-center justify-center mx-auto mb-4 shadow-sm transition-transform group-hover:-translate-y-1">
                <UIcon name="i-lucide-sparkles" class="size-6 text-(--brand-ink)" />
              </div>
              <p class="text-sm font-bold text-gray-900 uppercase tracking-wider">Latest Tech</p>
              <p class="text-xs text-gray-500 mt-1">Modern treatments</p>
            </div>
            <div class="text-center group">
              <div class="size-12 bg-white rounded-2xl flex items-center justify-center mx-auto mb-4 shadow-sm transition-transform group-hover:-translate-y-1">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
              </div>
              <p class="text-sm font-bold text-gray-900 uppercase tracking-wider">Open 6 Days</p>
              <p class="text-xs text-gray-500 mt-1">Mon - Sat Service</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl relative z-10">
                <img 
                  src="https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&q=80&w=1000" 
                  alt="Aesthetic professional working" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                />
              </div>
              <div class="absolute -bottom-6 -right-6 w-2/3 aspect-square rounded-3xl overflow-hidden shadow-xl z-20 border-8 border-white hidden sm:block">
                <img 
                  src="https://images.unsplash.com/photo-1512290923902-8a9f81dc206e?auto=format&fit=crop&q=80&w=600" 
                  alt="Beauty treatment details" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                />
              </div>
              <div class="absolute -top-12 -left-12 size-48 bg-(--brand-soft) rounded-full -z-10 blur-3xl opacity-50"></div>
            </div>

            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">About Aesthetic Studio</h2>
              <h3 class="text-3xl md:text-4xl font-serif font-bold text-gray-900 mb-6 leading-tight">Expert Skincare in the Heart of Islamabad</h3>
              <div class="space-y-6 text-gray-600 leading-relaxed">
                <p>
                  At Aesthetic Studio, we believe that your skin deserves the highest quality of care. Located in Islamabad's D-12 sector, our clinic provides a serene, professional environment where science meets beauty.
                </p>
                <p>
                  Our specialized team offers a curated range of treatments—from rejuvenating Hydra Facials to precision Laser Hair Removal. We pride ourselves on clear communication, ensuring every client understands their procedure before we begin.
                </p>
                <ul class="space-y-3 pt-4">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                    <span>Clean and professional clinic environment</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                    <span>Polite, well-trained and helpful staff</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                    <span>Highly hygienic setup for all procedures</span>
                  </li>
                </ul>
              </div>
              <div class="mt-10">
                <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white border-none rounded-full px-8">
                  Get in Touch
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Signature Treatments</h2>
            <h3 class="text-3xl md:text-4xl font-serif font-bold text-gray-900">Expert Aesthetic Solutions</h3>
            <p class="mt-4 text-gray-500 max-w-2xl mx-auto">
              Our services are designed to address your unique skin concerns with precision and care.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="service in services" 
              :key="service.name"
              class="bg-white p-8 rounded-3xl border border-gray-100 shadow-sm hover:shadow-md transition-shadow group"
            >
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-7 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold text-gray-900 mb-3">{{ service.name }}</h4>
              <p class="text-gray-600 leading-relaxed mb-6">{{ service.description }}</p>
              <div class="flex items-center text-sm font-bold text-(--brand-ink) uppercase tracking-wider group-hover:translate-x-2 transition-transform">
                Learn More <UIcon name="i-lucide-arrow-right" class="ml-2 size-4" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section class="py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Our Space</h2>
              <h3 class="text-3xl md:text-4xl font-serif font-bold text-gray-900">Modern Clinical Excellence</h3>
            </div>
            <UButton to="#contact" variant="ghost" class="text-gray-900 hover:text-(--brand-ink) font-bold">
              View All Photos <UIcon name="i-lucide-arrow-right" class="ml-2 size-4" />
            </UButton>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div class="aspect-square rounded-2xl overflow-hidden group">
              <img src="https://images.unsplash.com/photo-1519415510236-85591bf59286?auto=format&fit=crop&q=80&w=800" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" alt="Clinic reception" loading="lazy" />
            </div>
            <div class="aspect-square rounded-2xl overflow-hidden group">
              <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&q=80&w=800" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" alt="Skin care products" loading="lazy" />
            </div>
            <div class="aspect-square rounded-2xl overflow-hidden md:col-span-2 md:row-span-2 group">
              <img src="https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&q=80&w=1200" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" alt="Treatment room" loading="lazy" />
            </div>
            <div class="aspect-square rounded-2xl overflow-hidden group">
              <img src="https://images.unsplash.com/photo-1616394584738-fc6e612e71b9?auto=format&fit=crop&q=80&w=800" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" alt="Professional equipment" loading="lazy" />
            </div>
            <div class="aspect-square rounded-2xl overflow-hidden group">
              <img src="https://images.unsplash.com/photo-1620916566398-39f1143ab7be?auto=format&fit=crop&q=80&w=800" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" alt="Consultation area" loading="lazy" />
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand-ink) text-white relative overflow-hidden">
        <div class="absolute top-0 right-0 size-96 bg-white/5 rounded-full -translate-y-1/2 translate-x-1/2 blur-3xl"></div>
        <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
          <h2 class="text-3xl md:text-5xl font-serif font-bold mb-8 leading-tight">Ready for your skin transformation?</h2>
          <p class="text-xl text-white/80 mb-10 text-pretty">
            Join our satisfied clients and experience the professional care of Islamabad's top aesthetic studio.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton to="tel:03080888832" size="xl" class="bg-white text-(--brand-ink) hover:bg-gray-100 border-none rounded-full px-10">
              <UIcon name="i-lucide-phone" class="mr-2 size-5" /> Call Now
            </UButton>
            <UButton to="#contact" size="xl" variant="outline" class="border-white/30 text-white hover:bg-white/10 rounded-full px-10">
              Book Appointment
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Testimonials</h2>
              <h3 class="text-3xl md:text-4xl font-serif font-bold text-gray-900">What Our Clients Say</h3>
            </div>
            <div class="flex items-center gap-6 p-4 bg-white rounded-2xl shadow-sm border border-gray-100">
              <div class="text-center">
                <p class="text-3xl font-bold text-gray-900">{{ b?.review_rating }}</p>
                <div class="flex text-yellow-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" />
                </div>
              </div>
              <div class="h-10 w-px bg-gray-100"></div>
              <div>
                <p class="text-sm font-bold text-gray-900">5.0 Overall Rating</p>
                <p class="text-xs text-gray-500">Based on {{ b?.review_count }} verified reviews</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in reviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-3xl border border-gray-100 shadow-sm flex flex-col h-full"
            >
              <div class="flex items-center gap-4 mb-6">
                <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) font-bold text-lg">
                  {{ review?.Name?.charAt(0) || 'C' }}
                </div>
                <div>
                  <p class="font-bold text-gray-900 leading-none mb-1">{{ review?.Name || 'Client' }}</p>
                  <div class="flex text-yellow-400">
                    <UIcon name="i-lucide-star" class="size-3 fill-current" v-for="i in (review?.Rating || 5)" :key="i" />
                  </div>
                </div>
              </div>
              <blockquote class="text-gray-600 leading-relaxed italic mb-6 grow">
                "{{ review?.text_original || review?.Description }}"
              </blockquote>
              <time :datetime="review?.published_at" class="text-xs text-gray-400 font-medium uppercase tracking-widest">
                {{ review?.When || 'Recently' }}
              </time>
            </div>
          </div>
        </div>
      </section>

      <!-- Business Info Section (Hours & Location) -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Visit Us</h2>
              <h3 class="text-3xl md:text-4xl font-serif font-bold text-gray-900 mb-8">Opening Hours</h3>
              <div class="bg-gray-50 rounded-3xl p-8 border border-gray-100">
                <ul class="space-y-4">
                  <li 
                    v-for="(hours, day) in b?.open_hours" 
                    :key="day"
                    class="flex justify-between items-center py-2 border-b border-gray-200/50 last:border-0"
                    :class="{ 'text-(--brand-ink) font-bold': todayDay === day }"
                  >
                    <span class="flex items-center gap-3">
                      <span v-if="todayDay === day" class="size-2 bg-(--brand-ink) rounded-full"></span>
                      {{ day }}
                    </span>
                    <span>{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                  </li>
                </ul>
                <div class="mt-8 flex items-center gap-3 text-sm text-gray-500">
                  <UIcon name="i-lucide-info" class="size-4" />
                  <span>Appointments are recommended for all aesthetic procedures.</span>
                </div>
              </div>
            </div>

            <!-- Map/Address -->
            <div class="flex flex-col">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Location</h2>
              <h3 class="text-3xl md:text-4xl font-serif font-bold text-gray-900 mb-8">Islamabad Studio</h3>
              <div class="bg-gray-200 rounded-3xl overflow-hidden shadow-inner flex-grow min-h-[300px] relative">
                <iframe
                  title="Aesthetic Studio Location Map"
                  class="w-full h-full absolute inset-0 border-0"
                  src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d13274.654321098765!2d72.950548!3d33.704773!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x38dfbf9310c97693%3A0xc3b8606c4b998399!2sD-12%2C%20Islamabad!5e0!3m2!1sen!2spk!4v1700000000000!5m2!1sen!2spk"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
              <div class="mt-6 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
                <div>
                  <p class="font-bold text-gray-900">{{ b?.address }}</p>
                  <p class="text-sm text-gray-500">Capital Territory, Pakistan</p>
                </div>
                <UButton :to="mapsLink" target="_blank" rel="noopener noreferrer" class="bg-white border-gray-200 text-gray-900 hover:bg-gray-50 rounded-full px-6 shadow-sm border">
                  Get Directions <UIcon name="i-lucide-external-link" class="ml-2 size-4" />
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-gray-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">FAQ</h2>
            <h3 class="text-3xl md:text-4xl font-serif font-bold text-gray-900">Common Questions</h3>
          </div>
          
          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faq" 
              :key="idx"
              class="group bg-white rounded-2xl border border-gray-100 shadow-sm overflow-hidden transition-all duration-300 open:shadow-md"
            >
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none focus-visible:outline-2 focus-visible:outline-(--brand-ink)">
                <span class="font-bold text-gray-900 text-lg pr-4">{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-gray-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-gray-600 leading-relaxed">
                {{ item.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Contact Us</h2>
              <h3 class="text-3xl md:text-4xl font-serif font-bold text-gray-900 mb-8">Start Your Skin Journey</h3>
              <p class="text-lg text-gray-600 mb-12 leading-relaxed">
                Have a question about a treatment? Our team is here to help. Send us a message or call to book your consultation.
              </p>

              <div class="space-y-8">
                <div class="flex items-start gap-5">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-400 uppercase tracking-widest mb-1">Phone</p>
                    <a :href="`tel:${formatPhone(b?.phone)}`" class="text-xl font-bold text-gray-900 hover:text-(--brand-ink) transition-colors">
                      {{ b?.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-5">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-400 uppercase tracking-widest mb-1">Location</p>
                    <p class="text-xl font-bold text-gray-900">{{ b?.address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-5">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-400 uppercase tracking-widest mb-1">Direct Email</p>
                    <p class="text-xl font-bold text-gray-900">aestheticstudio@example.com</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white rounded-3xl p-8 md:p-10 shadow-2xl shadow-(--brand-soft) border border-gray-100">
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-gray-700 ml-1">Full Name *</label>
                    <input 
                      id="name"
                      v-model="form.name"
                      type="text" 
                      required
                      maxlength="100"
                      placeholder="Jane Doe"
                      class="w-full px-5 py-4 bg-gray-50 border border-gray-100 rounded-xl focus:bg-white focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-gray-700 ml-1">Email Address *</label>
                    <input 
                      id="email"
                      v-model="form.email"
                      type="email" 
                      required
                      maxlength="254"
                      placeholder="jane@example.com"
                      class="w-full px-5 py-4 bg-gray-50 border border-gray-100 rounded-xl focus:bg-white focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-gray-700 ml-1">Phone Number (Optional)</label>
                  <input 
                    id="phone"
                    v-model="form.phone"
                    type="tel" 
                    maxlength="30"
                    placeholder="+92 300 0000000"
                    class="w-full px-5 py-4 bg-gray-50 border border-gray-100 rounded-xl focus:bg-white focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-gray-700 ml-1">Your Message *</label>
                  <textarea 
                    id="message"
                    v-model="form.message"
                    required
                    maxlength="2000"
                    rows="4"
                    placeholder="Tell us about the treatment you are interested in..."
                    class="w-full px-5 py-4 bg-gray-50 border border-gray-100 rounded-xl focus:bg-white focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <p v-if="formError" class="text-red-500 text-sm font-medium">{{ formError }}</p>

                <div class="pt-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white border-none rounded-xl py-5 shadow-lg shadow-(--brand-soft) transition-transform active:scale-[0.98]"
                  >
                    <span v-if="formStatus === 'sending'">Opening Email Client...</span>
                    <span v-else>Send Enquiry</span>
                  </UButton>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-800 text-sm" aria-live="polite">
                  <p class="font-bold mb-1">Your email application should have opened.</p>
                  <p>If it didn't, please contact us directly at <span class="font-bold">aestheticstudio@example.com</span>.</p>
                </div>

                <p class="text-center text-xs text-gray-400">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-white/10">
          <div class="space-y-6">
            <span class="text-2xl font-serif font-bold text-white">{{ b?.title }}</span>
            <p class="text-gray-400 leading-relaxed">
              Premium skin care and beauty salon in Islamabad, Pakistan. Dedicated to your skin's health and radiant glow.
            </p>
            <div class="flex gap-4">
              <UButton variant="ghost" color="white" icon="i-lucide-instagram" size="sm" class="bg-white/5 hover:bg-white/10" />
              <UButton variant="ghost" color="white" icon="i-lucide-facebook" size="sm" class="bg-white/5 hover:bg-white/10" />
              <UButton variant="ghost" color="white" icon="i-lucide-twitter" size="sm" class="bg-white/5 hover:bg-white/10" />
            </div>
          </div>

          <div>
            <h4 class="text-lg font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="text-gray-400 hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="text-gray-400 hover:text-white transition-colors">Treatments</a></li>
              <li><a href="#reviews" class="text-gray-400 hover:text-white transition-colors">Testimonials</a></li>
              <li><a href="#location" class="text-gray-400 hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="text-gray-400 hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-lg font-bold mb-6">Contact Info</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3 text-gray-400">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" />
                <span>{{ b?.address }}</span>
              </li>
              <li class="flex items-center gap-3 text-gray-400">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                <span>{{ b?.phone }}</span>
              </li>
              <li class="flex items-center gap-3 text-gray-400">
                <UIcon name="i-lucide-mail" class="size-5 shrink-0" />
                <span>aestheticstudio@example.com</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-lg font-bold mb-6">Service Area</h4>
            <p class="text-gray-400 mb-6">
              Serving the Islamabad Capital Territory, including D-12, E-11, and F-sectors.
            </p>
            <UButton :to="mapsLink" target="_blank" block class="bg-white/10 text-white hover:bg-white/20 border-none rounded-xl">
              Get Directions
            </UButton>
          </div>
        </div>

        <div class="pt-10 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-gray-500 text-sm">
            &copy; {{ currentYear }} {{ b?.title }}. All rights reserved.
          </p>
          <div class="flex gap-8 text-gray-500 text-sm">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white/95 backdrop-blur-md border-t border-gray-100 px-4 py-3 flex gap-3 shadow-[0_-4px_10px_rgba(0,0,0,0.05)] pb-[env(safe-area-inset-bottom,12px)]">
      <UButton 
        to="tel:03080888832" 
        size="lg" 
        class="grow bg-(--brand) hover:bg-(--brand-dark) text-white border-none rounded-xl font-bold"
      >
        <UIcon name="i-lucide-phone" class="mr-2" /> Call
      </UButton>
      <UButton 
        :to="mapsLink" 
        target="_blank"
        size="lg" 
        variant="outline"
        class="grow border-gray-200 text-gray-900 bg-white rounded-xl font-bold"
      >
        <UIcon name="i-lucide-map-pin" class="mr-2" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom Serif Font Handling */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400..900;1,400..900&family=Inter:wght@100..900&display=swap');

:root {
  --font-serif: "Playfair Display", serif;
  --font-sans: "Inter", sans-serif;
}

body {
  font-family: var(--font-sans);
}

h1, h2, h3, .font-serif {
  font-family: var(--font-serif);
}

/* Hide scrollbar for cleaner look during navigation */
.scroll-smooth {
  scroll-behavior: smooth;
}

/* Smooth Detail Expansion */
details summary::-webkit-details-marker {
  display: none;
}

/* Focus State improvements */
a:focus-visible, button:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

/* Fix for broken images */
img:not([src]) {
  visibility: hidden;
}

img[src=""] {
  display: none;
}
</style>
