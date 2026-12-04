<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: 'Islamabad decodot event planner',
  category: 'Event planner',
  categories: ['Event planner'],
  address: 'Bhittai Rd, F-7 Markaz F 7 Markaz F-7, Islamabad, 44000, Pakistan',
  complete_address: {
    borough: 'F-7 Markaz F 7 Markaz F-7',
    street: 'Bhittai Rd',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  phone: '+92 315 9406655',
  latitude: 33.7212148,
  longitude: 73.05915879999999,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLelKUKoSePnTrDhMfgknDoRXhe5tNQvjTnpk-6TMLoBPey659tK3jOSKSE1I2yz_PJhfmIUPUElf-XHvNnTiCKbJCEbWi-Q17yDNByRVC2czSoH5oe3IuYH1e8zd_XG2vYDtSBe2a32BUhd=w408-h725-k-no',
  timezone: 'Asia/Karachi',
  open_hours: {
    Monday: ['Closed'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Friday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours']
  },
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Assisted listening devices', enabled: true },
        { name: 'Assistive hearing loop', enabled: true },
        { name: 'Wheelchair accessible entrance', enabled: true },
        { name: 'Wheelchair accessible parking lot', enabled: true },
        { name: 'Wheelchair accessible restroom', enabled: true },
        { name: 'Wheelchair accessible seating', enabled: true }
      ]
    }
  ],
  link: 'https://www.google.com/maps/place/Islamabad+decodot+event+planner/data=!4m7!3m6!1s0x38dfbfc40adc6d95:0x3f1281e8eb858ba3!8m2!3d33.7212148!4d73.0591588!16s%2Fg%2F11yv736hll!19sChIJlW3cCsS_3zgRo4uF6-iBEj8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1'
}

const brandColors = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#134e4a'
}

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)
const imageError = ref(false)

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    })
    todayDayName.value = formatter.format(new Date())
  } catch {
    todayDayName.value = null
  }
})

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code
  ].filter(Boolean)
  return parts.join(', ') || business.address
})

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
})

const mapEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const enabledAccessibilityOptions = computed(() => {
  const group = business.about.find((g) => g.id === 'accessibility')
  if (!group) return []
  return group.options.filter((o) => o.enabled).map((o) => o.name)
})

const hoursList = computed(() => {
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return order.map((day) => {
    const slots = business.open_hours[day as keyof typeof business.open_hours] || ['Closed']
    return {
      day,
      times: slots.join(', '),
      isToday: todayDayName.value === day
    }
  })
})

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Hours', href: '#hours' },
  { label: 'Contact', href: '#contact' }
]

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: 'Professional event planning services in F-7 Markaz, Islamabad. Open 24 hours daily with fully accessible facilities. Contact us for your next event.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | ${business.category} in Islamabad`,
  twitterDescription: 'Professional event planning services in F-7 Markaz, Islamabad.'
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    url: business.link
  })
])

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
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-800 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="brandColors">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#" class="font-semibold text-zinc-900 tracking-tight text-lg sm:text-xl truncate max-w-[260px] sm:max-w-md">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
        </nav>

        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="telLink"
            class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs transition-all motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
          >
            Call Now
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          v-for="link in navLinks"
          :key="link.href"
          :href="link.href"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          {{ link.label }}
        </a>
        <div class="pt-2">
          <a
            :href="telLink"
            class="flex items-center justify-center w-full px-4 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs"
            @click="mobileMenuOpen = false"
          >
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative py-16 sm:py-24 lg:py-32 overflow-hidden bg-zinc-50 border-b border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-map-pin" class="size-3.5" />
                {{ business.complete_address.borough || business.complete_address.city }}
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-950 text-balance">
                {{ business.title }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 font-normal max-w-2xl text-pretty">
                Professional event planning and custom decoration services located in F-7 Markaz, Islamabad. Open 24 hours to assist with your celebrations and gatherings.
              </p>
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-sm transition-all motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3 text-base font-medium text-zinc-700 bg-white border border-zinc-200 hover:bg-zinc-50 rounded-xl shadow-xs transition-all motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-zinc-500" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-5 flex justify-center">
              <div v-if="business.thumbnail && !imageError" class="relative w-full max-w-md aspect-4/5 rounded-2xl overflow-hidden shadow-xl bg-zinc-200">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="408"
                  height="725"
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  class="w-full h-full object-cover"
                  @error="imageError = true"
                />
              </div>
              <div v-else class="w-full max-w-md aspect-4/5 rounded-2xl bg-zinc-100 border border-zinc-200 flex flex-col items-center justify-center p-8 text-center text-zinc-400">
                <UIcon name="i-lucide-globe" class="size-16 mb-4 stroke-1" />
                <span class="text-sm font-medium text-zinc-500">Islamabad Decodot Event Planner</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-zinc-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-zinc-100">
            <div class="space-y-1 pt-4 md:pt-0">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Category</div>
              <div class="text-base font-semibold text-zinc-900">{{ business.category }}</div>
            </div>
            <div class="space-y-1 pt-4 md:pt-0">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Location</div>
              <div class="text-base font-semibold text-zinc-900">F-7 Markaz, Islamabad</div>
            </div>
            <div class="space-y-1 pt-4 md:pt-0">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Availability</div>
              <div class="text-base font-semibold text-zinc-900">Open 24 Hours</div>
            </div>
            <div class="space-y-1 pt-4 md:pt-0">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Accessibility</div>
              <div class="text-base font-semibold text-zinc-900">Fully Wheelchair Accessible</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900 sm:text-4xl">About Our Services</h2>
            <p class="text-lg text-zinc-600">
              Based on Bhittai Road in F-7 Markaz, Islamabad, Islamabad decodot event planner specializes in comprehensive event planning and decorative setups tailored to your exact requirements.
            </p>
          </div>

          <div v-if="enabledAccessibilityOptions.length > 0" class="max-w-4xl mx-auto bg-zinc-50 border border-zinc-200/80 rounded-2xl p-8">
            <h3 class="text-lg font-semibold text-zinc-900 mb-4 flex items-center gap-2">
              <UIcon name="i-lucide-star" class="size-5 text-(--brand)" />
              Accessibility & Guest Accommodations
            </h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
              <div v-for="option in enabledAccessibilityOptions" :key="option" class="flex items-center gap-3 text-sm text-zinc-700 bg-white p-3 rounded-xl border border-zinc-100 shadow-2xs">
                <span class="size-2 rounded-full bg-(--brand)" />
                <span>{{ option }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Categories Section -->
      <section id="services" class="py-20 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900 sm:text-4xl">Event Planning Specialties</h2>
            <p class="text-lg text-zinc-600">
              Professional coordination for events, parties, and celebrations in Islamabad.
            </p>
          </div>

          <div class="max-w-md mx-auto">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs text-center space-y-4">
              <div class="size-12 mx-auto rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-globe" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Event Planner</h3>
              <p class="text-sm text-zinc-600">
                Full-service event planning and decorative conceptualization for personal and corporate functions.
              </p>
              <div class="pt-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center w-full py-2.5 px-4 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs"
                >
                  Inquire Now
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900 sm:text-4xl">Opening Hours</h2>
            <p class="text-zinc-600">We are open 24 hours most days to accommodate your event schedule.</p>
          </div>

          <div class="bg-zinc-50 border border-zinc-200/80 rounded-2xl overflow-hidden shadow-2xs">
            <div class="divide-y divide-zinc-200/60">
              <div
                v-for="item in hoursList"
                :key="item.day"
                class="flex items-center justify-between px-6 py-4 text-sm"
                :class="{ 'bg-(--brand-soft)/60 font-semibold text-(--brand-ink)': item.isToday, 'text-zinc-700': !item.isToday }"
              >
                <div class="flex items-center gap-3">
                  <span>{{ item.day }}</span>
                  <span v-if="item.isToday" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full font-normal">Today</span>
                </div>
                <span :class="item.times === 'Closed' ? 'text-rose-600 font-medium' : 'text-zinc-900'">
                  {{ item.times }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us Section -->
      <section id="contact" class="py-20 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 space-y-8">
              <div>
                <h2 class="text-3xl font-bold tracking-tight text-zinc-900 sm:text-4xl mb-4">Visit Us</h2>
                <p class="text-zinc-600">Stop by our office or get in touch directly to discuss your upcoming event details.</p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-zinc-900">Address</div>
                    <div class="text-sm text-zinc-600 mt-0.5">{{ cleanAddress }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-zinc-900">Phone</div>
                    <a :href="telLink" class="text-sm text-(--brand) hover:underline mt-0.5 block">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-[400px] rounded-2xl overflow-hidden border border-zinc-200 shadow-sm bg-white">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  :title="`Map showing ${business.title}`"
                  referrerpolicy="no-referrer-when-downgrade"
                />
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-12 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-12 border-b border-zinc-800">
          <div class="space-y-4">
            <div class="text-lg font-bold text-white tracking-tight">{{ business.title }}</div>
            <p class="text-sm text-zinc-400 max-w-sm">
              Professional event planning services in F-7 Markaz, Islamabad.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Contact & Location</div>
            <p class="text-sm text-zinc-400">{{ cleanAddress }}</p>
            <p class="text-sm text-zinc-400"><a :href="telLink" class="hover:text-white">{{ business.phone }}</a></p>
            <p class="text-sm pt-2">
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-(--brand) hover:underline">
                View on Google Maps
              </a>
            </p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Powered by local business data.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
