<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'Dr. Sameer Quraeshi & Associates',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'Office 402, 4th floor, Plot 33-C Lane 10, Khayaban-e-Muslim, D.H.A Phase 6 Bukhari Commercial Area Phase 6 Defence Housing Authority, Karachi, 75500, Pakistan',
  open_hours: {
    Friday: ['3–8 PM'],
    Monday: ['3–8 PM'],
    Saturday: ['3–8 PM'],
    Sunday: ['Closed'],
    Thursday: ['3–8 PM'],
    Tuesday: ['3–8 PM'],
    Wednesday: ['3–8 PM']
  },
  phone: '+92 21 35243522',
  review_count: 47,
  review_rating: 5,
  latitude: 24.792295,
  longitude: 67.0656665,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLe3oIs8Shvd6AH-AlSQjpFhB-EbsmfvstJNNdpIs0ITjLGJxBnhpmrbhfs1Y8ZBi7tVXEUrjUoM72vF6VihLdfeFUTCuICSV43f5y8uUQ2rpOWJeusskp3DGThCY0hKrLl3uwn3JepuMX2Y=w408-h307-k-no',
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'D.H.A Phase 6 Bukhari Commercial Area',
    street: 'Office 402, 4th floor, Plot 33-C Lane 10, Khayaban-e-Muslim',
    city: 'Karachi',
    postal_code: '75500',
    country: 'PK'
  },
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Wheelchair accessible entrance', enabled: true },
        { name: 'Wheelchair accessible seating', enabled: true }
      ]
    }
  ],
  user_reviews: []
})

useSeoMeta({
  title: `${b.value?.title || 'Dr. Sameer Quraeshi & Associates'} | Dental Clinic in Karachi`,
  description: 'Experience professional, modern dental care with a gentle touch at Dr. Sameer Quraeshi & Associates in D.H.A Phase 6, Karachi. 5-star rated patient care.',
  ogTitle: `${b.value?.title || 'Dr. Sameer Quraeshi & Associates'} | Dental Clinic`,
  ogDescription: 'Professional, modern dental care in D.H.A Phase 6, Karachi. Highly rated by patients for implants, surgery, and family dentistry.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dr. Sameer Quraeshi & Associates'}`,
  twitterDescription: 'Professional, modern dental care in D.H.A Phase 6, Karachi.'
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

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Dr. Sameer Quraeshi & Associates',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      postalCode: b.value?.complete_address?.postal_code || '75500',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '15:00',
        closes: '20:00'
      }
    ],
    priceRange: '$$'
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (form.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been noted.'
    return
  }

  const name = form.value.name.trim().slice(0, 100)
  const email = form.value.email.trim().slice(0, 254)
  const phone = form.value.phone.trim().slice(0, 30)
  const message = form.value.message.trim().slice(0, 2000)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields correctly.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'info@drsameerquraeshi.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)
  
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email application should have opened. If it did not, contact us directly at ${recipient}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = `Could not open email application. Please email us directly at ${recipient}.`
  }
}

const currentDayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDayName.value = formatter.format(new Date())
  } catch {
    currentDayName.value = days[new Date().getDay()]
  }
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-800 antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) font-semibold text-lg border border-teal-100/50">
            {{ (b?.title?.[0]) || 'D' }}
          </div>
          <div>
            <span class="font-semibold text-zinc-900 tracking-tight block text-sm sm:text-base leading-tight">
              {{ b?.title || 'Dr. Sameer Quraeshi & Associates' }}
            </span>
            <span class="text-xs text-zinc-500 font-medium">
              {{ b?.category || 'Dental Clinic' }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <template v-if="b?.phone">
            <a :href="`tel:${b.phone}`" class="text-sm font-semibold text-zinc-900 hover:text-(--brand) flex items-center gap-2">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              {{ b.phone }}
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-all shadow-xs">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-xl text-zinc-700 hover:bg-zinc-100 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-show="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-zinc-700">
          <a href="#about" @click="closeMobileMenu" class="px-2 py-1 rounded-lg hover:bg-zinc-50">About</a>
          <a href="#services" @click="closeMobileMenu" class="px-2 py-1 rounded-lg hover:bg-zinc-50">Services</a>
          <a href="#gallery" @click="closeMobileMenu" class="px-2 py-1 rounded-lg hover:bg-zinc-50">Gallery</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-2 py-1 rounded-lg hover:bg-zinc-50">Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="px-2 py-1 rounded-lg hover:bg-zinc-50">Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-2 py-1 rounded-lg hover:bg-zinc-50">Location</a>
          <a href="#faq" @click="closeMobileMenu" class="px-2 py-1 rounded-lg hover:bg-zinc-50">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="px-2 py-1 rounded-lg hover:bg-zinc-50">Contact Us</a>
        </nav>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <template v-if="b?.phone">
            <a :href="`tel:${b.phone}`" class="flex items-center gap-2 text-sm font-semibold text-zinc-900 px-2">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              {{ b.phone }}
            </a>
          </template>
          <a 
            href="#contact" 
            @click="closeMobileMenu"
            class="w-full text-center py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs"
          >
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 sm:py-24 lg:py-32 bg-(--brand-soft)/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="size-4" />
                Rated {{ b?.review_rating || 5 }}.0 by {{ b?.review_count || 47 }} Patients
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ b?.title || 'Dr. Sameer Quraeshi & Associates' }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty font-normal leading-relaxed">
                Experience modern dentistry with a gentle touch in {{ b?.complete_address?.borough || 'D.H.A Phase 6' }}, Karachi. Delivering exceptional patient care, uncompromising hygiene, and precision treatments in a warm environment.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-2xl shadow-sm transition-all"
                >
                  Book an Appointment
                </a>
                <template v-if="b?.phone">
                  <a 
                    :href="`tel:${b.phone}`" 
                    class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-zinc-700 bg-white hover:bg-zinc-50 border border-zinc-200 rounded-2xl shadow-xs transition-all gap-2"
                  >
                    <UIcon name="i-lucide-phone-call" class="size-4 text-(--brand)" />
                    Call {{ b.phone }}
                  </a>
                </template>
              </div>

              <!-- Quick Highlights Bar -->
              <div class="pt-8 border-t border-zinc-200/60 grid grid-cols-2 sm:grid-cols-3 gap-4 text-left">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand) mt-0.5">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-zinc-900 uppercase tracking-wider">Hygiene</h3>
                    <p class="text-xs text-zinc-600 mt-0.5">Spotless & Sterilized</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand) mt-0.5">
                    <UIcon name="i-lucide-sparkles" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-zinc-900 uppercase tracking-wider">Technology</h3>
                    <p class="text-xs text-zinc-600 mt-0.5">Modern Dental Equipment</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 col-span-2 sm:col-span-1">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand) mt-0.5">
                    <UIcon name="i-lucide-heart-handshake" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-zinc-900 uppercase tracking-wider">Care</h3>
                    <p class="text-xs text-zinc-600 mt-0.5">Gentle & Reassuring</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -z-10 transform rotate-1"></div>
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-zinc-100 border border-zinc-200/60">
                  <template v-if="b?.thumbnail">
                    <img 
                      :src="b.thumbnail" 
                      :alt="b?.title || 'Clinic Thumbnail'" 
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      decoding="async"
                    />
                  </template>
                  <template v-else>
                    <div class="w-full h-full flex items-center justify-center text-zinc-400">
                      <UIcon name="i-lucide-image" class="size-12" />
                    </div>
                  </template>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">About Our Practice</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                A welcoming atmosphere dedicated to your oral health and comfort.
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Located in the heart of Defence Housing Authority, Karachi, Dr. Sameer Quraeshi & Associates combines clinical excellence with genuine patient care. Whether you are visiting for routine maintenance, restorative procedures, or surgical extractions, our dedicated team ensures every visit is comfortable and stress-free.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">✓</div>
                  <p class="text-sm text-zinc-700"><strong class="font-semibold text-zinc-900">Patient-Centric Approach:</strong> Transparent advice, clear explanations, and a calm environment designed to ease dental anxiety.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">✓</div>
                  <p class="text-sm text-zinc-700"><strong class="font-semibold text-zinc-900">Advanced Hygiene:</strong> Strict sanitation protocols and modern diagnostic technology ensuring safety and precision.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">✓</div>
                  <p class="text-sm text-zinc-700"><strong class="font-semibold text-zinc-900">Convenient Scheduling:</strong> Thoughtful appointment reminders that respect your busy schedule.</p>
                </div>
              </div>

              <template v-if="b?.about?.[0]?.options?.length">
                <div class="pt-4 flex flex-wrap gap-2">
                  <template v-for="opt in b.about[0].options" :key="opt.name">
                    <span v-if="opt.enabled" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-zinc-100 text-zinc-700 text-xs font-medium">
                      <UIcon name="i-lucide-check" class="size-3.5 text-(--brand)" />
                      {{ opt.name }}
                    </span>
                  </template>
                </div>
              </template>
            </div>

            <div class="lg:col-span-6 bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-xs space-y-6">
              <div class="flex items-center justify-between border-b border-zinc-200/80 pb-6">
                <div>
                  <span class="text-3xl sm:text-4xl font-extrabold text-zinc-900">5.0</span>
                  <div class="flex items-center gap-1 text-amber-500 mt-1">
                    <template v-for="i in 5" :key="i">
                      <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    </template>
                  </div>
                </div>
                <div class="text-right">
                  <span class="text-sm font-semibold text-zinc-900 block">47 Google Reviews</span>
                  <span class="text-xs text-zinc-500">Consistently rated excellent</span>
                </div>
              </div>

              <blockquote class="text-sm text-zinc-600 italic leading-relaxed">
                "The moment you walk in, you are welcomed by a pleasant fragrance and a beautifully designed, warm, and inviting interior... Overall, it is a place where professionalism, modern dentistry, hygiene, and genuine patient care come together."
              </blockquote>

              <div class="flex items-center gap-3 pt-2">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-sm">
                  SB
                </div>
                <div>
                  <span class="text-sm font-semibold text-zinc-900 block">Shehnaz Babar</span>
                  <span class="text-xs text-zinc-500">Verified Patient</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 sm:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Comprehensive Dental Care</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Specialized treatments tailored to your smile
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Our clinic offers a complete suite of professional dental procedures delivered with precision and care.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-4 hover:border-teal-600/50 transition-all">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Consultations & Checkups</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Comprehensive oral examinations, diagnostic assessments, and personalized treatment planning with thorough explanations.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-4 hover:border-teal-600/50 transition-all">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Dental Implants</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                State-of-the-art restorative implant procedures for missing teeth, performed with expert precision and modern equipment.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-4 hover:border-teal-600/50 transition-all">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Surgical Extractions</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Painless, comfortable wisdom tooth and surgical extractions performed with accurate anesthesia and meticulous aftercare.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-4 hover:border-teal-600/50 transition-all">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Orthodontic Braces</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Long-term orthodontic care and alignment solutions ensuring a healthy, beautiful, and confident smile.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-4 hover:border-teal-600/50 transition-all">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-sparkle" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Hygiene & Cleanliness</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Immaculate clinic environment adhering to the highest international sterilization and hygiene standards.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-4 hover:border-teal-600/50 transition-all">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Patient Reminders</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Attentive support staff and an organized reminder system ensuring your treatments stay on track effortlessly.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Clinic Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              A glimpse inside our clinic
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Designed for your comfort, warmth, and complete peace of mind.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-sm bg-zinc-100 border border-zinc-200">
              <template v-if="b?.thumbnail">
                <img 
                  :src="b.thumbnail" 
                  alt="Clinic Interior Thumbnail" 
                  class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  decoding="async"
                />
              </template>
            </div>

            <!-- Review image if available -->
            <template v-for="rev in (b?.user_reviews || [])" :key="rev.review_id">
              <template v-if="Array.isArray(rev.Images) && rev.Images.length">
                <template v-for="(img, idx) in rev.Images" :key="idx">
                  <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-sm bg-zinc-100 border border-zinc-200 relative group">
                    <img 
                      :src="img" 
                      alt="Patient shared photo" 
                      class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      decoding="async"
                    />
                    <div class="absolute bottom-2 left-2 px-2.5 py-1 rounded-md bg-black/60 backdrop-blur-xs text-white text-xs font-medium">
                      Shared by Patient
                    </div>
                  </div>
                </template>
              </template>
            </template>

            <!-- Supplementary professional placeholders if needed -->
            <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-sm bg-zinc-100 border border-zinc-200 flex flex-col items-center justify-center p-6 text-center text-zinc-500">
              <UIcon name="i-lucide-shield-check" class="size-10 text-(--brand) mb-2" />
              <span class="text-sm font-semibold text-zinc-800">Advanced Sterilization</span>
              <span class="text-xs text-zinc-500 mt-1">Medical grade equipment</span>
            </div>

            <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-sm bg-zinc-100 border border-zinc-200 flex flex-col items-center justify-center p-6 text-center text-zinc-500">
              <UIcon name="i-lucide-stethoscope" class="size-10 text-(--brand) mb-2" />
              <span class="text-sm font-semibold text-zinc-800">Professional Consultation</span>
              <span class="text-xs text-zinc-500 mt-1">Dedicated expert care</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 sm:py-28 bg-(--brand-soft)/20 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Why Patients Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Excellence trusted by overseas and local patients alike
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                From overseas Pakistanis visiting Karachi to lifelong local residents, our patients consistently highlight our dedication, cleanliness, and painless procedures.
              </p>
              <div>
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs">
                  Schedule Your Visit
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
              <div class="bg-white p-6 rounded-2xl border border-zinc-200/80 shadow-xs space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900">Expert Leadership</h3>
                <p class="text-sm text-zinc-600">
                  Led by Dr. Sameer Quraeshi, known for his calm, humble, and reassuring communication with anxious patients.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-zinc-200/80 shadow-xs space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900">Pleasant Ambiance</h3>
                <p class="text-sm text-zinc-600">
                  Welcomed by a pleasant fragrance and a beautifully designed, warm interior that creates an inviting atmosphere.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-zinc-200/80 shadow-xs space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900">Valuing Your Time</h3>
                <p class="text-sm text-zinc-600">
                  Reliable reminder systems and prompt consultations reflecting utmost respect for patient schedules.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-zinc-200/80 shadow-xs space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-accessibility" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900">Fully Accessible</h3>
                <p class="text-sm text-zinc-600">
                  Wheelchair accessible entrance and seating ensuring every patient is comfortably accommodated.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-zinc-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-bold tracking-tight">Ready for exceptional dental care?</h2>
          <p class="text-zinc-400 max-w-xl mx-auto text-sm sm:text-base">
            Contact us today to schedule your consultation at Office 402, Bukhari Commercial Area, DHA Phase 6, Karachi.
          </p>
          <div class="flex flex-wrap justify-center gap-4">
            <a href="#contact" class="px-6 py-3 rounded-xl bg-(--brand) hover:bg-teal-700 text-white font-semibold text-sm shadow-sm transition-colors">
              Book Appointment Now
            </a>
            <template v-if="b?.phone">
              <a :href="`tel:${b.phone}`" class="px-6 py-3 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white font-semibold text-sm border border-zinc-700 transition-colors">
                Call {{ b.phone }}
              </a>
            </template>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Selected Reviews</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              What our patients are saying
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Read authentic feedback from patients who trust us with their dental health.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <template v-for="review in (b?.user_reviews || [])" :key="review.review_id">
              <div class="bg-zinc-50 p-8 rounded-3xl border border-zinc-200/80 shadow-xs flex flex-col justify-between space-y-6">
                <div class="space-y-4">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-1 text-amber-500">
                      <template v-for="i in (review.Rating || 5)" :key="i">
                        <UIcon name="i-lucide-star" class="size-4 fill-current" />
                      </template>
                    </div>
                    <span class="text-xs text-zinc-400">{{ review.When || 'Recently' }}</span>
                  </div>

                  <p class="text-sm text-zinc-700 leading-relaxed italic">
                    "{{ review.Description || review.text_original }}"
                  </p>
                </div>

                <div class="flex items-center gap-3 pt-4 border-t border-zinc-200/60">
                  <template v-if="review.ProfilePicture">
                    <img 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'" 
                      class="size-10 rounded-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      decoding="async"
                    />
                  </template>
                  <template v-else>
                    <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xs">
                      {{ (review.Name?.[0]) || 'P' }}
                    </div>
                  </template>
                  <div>
                    <span class="text-sm font-semibold text-zinc-900 block">{{ review.Name || 'Verified Patient' }}</span>
                    <span class="text-xs text-zinc-500">Google Review</span>
                  </div>
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 sm:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Clinic Timings</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Opening hours
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                We are open six days a week to accommodate your dental consultations and procedures. Please schedule an appointment in advance.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs">
                  Book Appointment
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-xs">
              <div class="space-y-4">
                <template v-for="(times, day) in (b?.open_hours || {})" :key="day">
                  <div 
                    class="flex items-center justify-between py-3 border-b border-zinc-100 text-sm"
                    :class="{ 'font-bold text-(--brand)': currentDayName === day }"
                  >
                    <span class="text-zinc-800 flex items-center gap-2">
                      {{ day }}
                      <span v-if="currentDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand-ink)">Today</span>
                    </span>
                    <span class="font-medium text-zinc-600">
                      {{ Array.isArray(times) ? times.join(', ') : times }}
                    </span>
                  </div>
                </template>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Visit our clinic in Karachi
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Conveniently located in DHA Phase 6 Bukhari Commercial Area.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-stretch">
            <div class="lg:col-span-5 bg-zinc-50 p-8 rounded-3xl border border-zinc-200/80 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Clinic Address</h3>
                
                <div class="flex items-start gap-4">
                  <div class="p-2.5 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-sm font-semibold text-zinc-900 block">Location Details</span>
                    <p class="text-sm text-zinc-600 mt-1 leading-relaxed">
                      {{ b?.address || 'Office 402, 4th floor, Plot 33-C Lane 10, Khayaban-e-Muslim, D.H.A Phase 6 Bukhari Commercial Area, Karachi, 75500, Pakistan' }}
                    </p>
                  </div>
                </div>

                <template v-if="b?.phone">
                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0 mt-0.5">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="text-sm font-semibold text-zinc-900 block">Phone Number</span>
                      <a :href="`tel:${b.phone}`" class="text-sm text-(--brand) hover:underline mt-1 block font-medium">
                        {{ b.phone }}
                      </a>
                    </div>
                  </div>
                </template>
              </div>

              <div class="pt-6 border-t border-zinc-200">
                <template v-if="b?.link">
                  <a 
                    :href="b.link" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center px-5 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-all gap-2"
                  >
                    <UIcon name="i-lucide-external-link" class="size-4" />
                    Open in Google Maps
                  </a>
                </template>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-3xl overflow-hidden border border-zinc-200 shadow-xs min-h-[350px] bg-zinc-100">
              <iframe
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full min-h-[350px] border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=16&output=embed`"
                title="Clinic Map Location"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-zinc-400 p-6 text-center">
                Map coordinates currently unavailable. Please check address details above.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 sm:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently asked questions
            </h2>
            <p class="text-zinc-600 text-base">
              Find quick answers about our clinic, appointments, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-zinc-200/80 shadow-xs open:ring-1 open:ring-teal-600/50">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                What are your clinic operating hours?
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="text-sm text-zinc-600 mt-4 leading-relaxed">
                We are open Monday through Saturday from 3 PM to 8 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-zinc-200/80 shadow-xs open:ring-1 open:ring-teal-600/50">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                Where is the clinic located?
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="text-sm text-zinc-600 mt-4 leading-relaxed">
                Our clinic is located at Office 402, 4th floor, Plot 33-C Lane 10, Khayaban-e-Muslim, D.H.A Phase 6 Bukhari Commercial Area, Karachi.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-zinc-200/80 shadow-xs open:ring-1 open:ring-teal-600/50">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                How can I book an appointment?
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="text-sm text-zinc-600 mt-4 leading-relaxed">
                You can easily book an appointment by calling us directly at {{ b?.phone || '+92 21 35243522' }} or by submitting the contact form on this page.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-zinc-200/80 shadow-xs open:ring-1 open:ring-teal-600/50">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                Is the clinic wheelchair accessible?
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="text-sm text-zinc-600 mt-4 leading-relaxed">
                Yes, our clinic features a wheelchair accessible entrance and wheelchair accessible seating to ensure comfortable visits for all patients.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Book your appointment or send an enquiry
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              We look forward to welcoming you to our clinic.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 space-y-8 bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-xs">
              <div class="space-y-2">
                <h3 class="text-xl font-bold text-zinc-900">Contact Information</h3>
                <p class="text-sm text-zinc-600">Reach out to us directly or visit our DHA Phase 6 location.</p>
              </div>

              <div class="space-y-6">
                <template v-if="b?.phone">
                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-2xl bg-(--brand-soft) text-(--brand) shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="text-xs font-semibold uppercase tracking-wider text-zinc-400 block">Phone</span>
                      <a :href="`tel:${b.phone}`" class="text-sm font-medium text-zinc-900 hover:text-(--brand) mt-0.5 block">
                        {{ b.phone }}
                      </a>
                    </div>
                  </div>
                </template>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-2xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold uppercase tracking-wider text-zinc-400 block">Address</span>
                    <p class="text-sm font-medium text-zinc-900 mt-0.5 leading-relaxed">
                      {{ b?.address || 'Office 402, 4th floor, Plot 33-C Lane 10, Khayaban-e-Muslim, D.H.A Phase 6 Bukhari Commercial Area, Karachi, 75500, Pakistan' }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-2xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold uppercase tracking-wider text-zinc-400 block">Hours</span>
                    <p class="text-sm font-medium text-zinc-900 mt-0.5">
                      Mon - Sat: 3:00 PM – 8:00 PM
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your name" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-teal-600/50 text-sm text-zinc-900 bg-zinc-50/50"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="you@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-teal-600/50 text-sm text-zinc-900 bg-zinc-50/50"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="form.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..." 
                    class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-teal-600/50 text-sm text-zinc-900 bg-zinc-50/50"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-zinc-900">Message / Appointment Request <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Tell us about your dental needs or preferred appointment time..." 
                    class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-teal-600/50 text-sm text-zinc-900 bg-zinc-50/50 resize-y"
                  ></textarea>
                </div>

                <div class="space-y-4">
                  <button 
                    type="submit" 
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-sm transition-all min-h-[44px]"
                  >
                    Send Message via Email App
                  </button>

                  <p class="text-xs text-zinc-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>

                  <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'success' ? 'bg-teal-50 text-teal-900 border border-teal-100' : 'bg-red-50 text-red-900 border border-red-100'">
                    {{ formMessage }}
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="space-y-4">
            <span class="text-white font-bold text-lg block">
              {{ b?.title || 'Dr. Sameer Quraeshi & Associates' }}
            </span>
            <p class="text-sm text-zinc-400 leading-relaxed">
              Professional dental clinic offering advanced dentistry, hygiene, and patient-centered care in Karachi.
            </p>
          </div>

          <div class="space-y-4">
            <span class="text-white font-semibold text-sm block uppercase tracking-wider">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="text-white font-semibold text-sm block uppercase tracking-wider">Information</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="text-white font-semibold text-sm block uppercase tracking-wider">Contact</span>
            <p class="text-sm text-zinc-400 leading-relaxed">
              {{ b?.address || 'Office 402, 4th floor, Plot 33-C Lane 10, Khayaban-e-Muslim, D.H.A Phase 6 Bukhari Commercial Area, Karachi' }}
            </p>
            <template v-if="b?.phone">
              <p class="text-sm">
                <a :href="`tel:${b.phone}`" class="text-teal-400 hover:underline font-semibold">{{ b.phone }}</a>
              </p>
            </template>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 text-center text-xs text-zinc-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dr. Sameer Quraeshi & Associates' }}. All rights reserved.</p>
          <p>Dental Clinic in Karachi, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <template v-if="b?.phone">
        <a 
          :href="`tel:${b.phone}`" 
          class="flex-1 py-3 px-4 text-center font-semibold text-sm text-zinc-800 bg-zinc-100 hover:bg-zinc-200 rounded-xl transition-all flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
          Call Now
        </a>
      </template>
      <a 
        href="#contact" 
        class="flex-1 py-3 px-4 text-center font-semibold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-all flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        Book Visit
      </a>
    </div>
  </div>
</template>
