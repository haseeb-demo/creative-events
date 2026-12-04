<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Creative events",
  category: "Event planner",
  address: "House 923 Street 27, I-10/4, Islamabad, 44000, Pakistan",
  phone: "+92 333 0514743",
  reviews_count: 15,
  reviews_rating: 5,
  reviews_distribution: { "5": 15, "4": 0, "3": 0, "2": 0, "1": 0 },
  lat: 33.6445921,
  lng: 73.0481309,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcuBbV7zURxZex72rCkMPP0rjIyPXV0YoSG3OE4fgT8Q9UDj7G059RfVHXPY3aSS16KhcM84tkqLPPa1mXAC3fdGhC6lbiERFOShcKPJAek5Ys-BnXflBkx_9BdkN_YpqHhqug=w1200-k-no",
  hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  reviews: [
    { name: "Minahil Nazar X-F", rating: 5, text: "The decor was supreb and just as shown in the inspo..I was actually worried that the colours of the drapes won't be same as the pic but they were exactly and the workers were comparative throughout all the process they replied very quick and and overall the experience was 10/10", date: "October 2026" },
    { name: "Ibrahim Saeed", rating: 5, text: "Very cooperative staff and excellent work. The decor was beautiful, elegant, and exactly what I wanted. Highly recommended!", date: "August 2026" },
    { name: "tayyebah sehar", rating: 5, text: "Wonderful, so cooperative and efficient team work", date: "July 2026" },
    { name: "Asma Abbas", rating: 5, text: "The decoration was good and looked nice overall. The team was cooperative and managed the event well. There is some room for improvement in attention to detail, but we appreciate their efforts in making our bat pakki event special.", date: "June 2026" },
    { name: "Hafsa Janny", rating: 5, text: "Excellent service their management is outstanding…. They made my event  more beautiful through their services. Highlt recommended 👍🏼staff is so cooperative", date: "December 2024" }
  ]
}

const theme = {
  brand: '#8b5cf6',
  brandDark: '#7c3aed',
  brandSoft: '#f5f3ff',
  brandInk: '#5b21b6'
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional ${business.category} in Islamabad. Experience beautiful, elegant decor and cooperative management for your special occasions. Rated ${business.reviews_rating}/5 by our clients.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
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

const nav = [
  { label: 'Home', href: '#home' },
  { label: 'About', href: '#about' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

const isMobileMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="`--brand: ${theme.brand}; --brand-dark: ${theme.brandDark}; --brand-soft: ${theme.brandSoft}; --brand-ink: ${theme.brandInk};`">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-stone-100">
      <nav class="max-w-7xl mx-auto px-4 lg:px-8 h-16 flex items-center justify-between">
        <a href="#home" class="font-bold text-xl tracking-tight text-stone-950">{{ business.title }}</a>
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in nav" :key="link.href" :href="link.href" class="text-sm font-medium hover:text-(--brand-ink)">{{ link.label }}</a>
          <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="px-4 py-2 text-sm font-semibold text-white bg-(--brand) rounded-full hover:bg-(--brand-dark) transition-colors">Call Now</a>
        </div>
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu" aria-controls="mobile-menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden border-t border-stone-100 bg-white p-4 flex flex-col gap-4">
        <a v-for="link in nav" :key="link.href" :href="link.href" class="text-lg font-medium" @click="isMobileMenuOpen = false">{{ link.label }}</a>
      </div>
    </header>

    <main>
      <section id="home" class="max-w-7xl mx-auto px-4 lg:px-8 py-12 lg:py-20 scroll-mt-24">
        <div class="grid lg:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-5xl lg:text-6xl font-bold text-stone-950 mb-6 text-balance">Professional {{ business.category }} in Islamabad</h1>
            <p class="text-lg text-stone-600 mb-8 max-w-lg">Dedicated to creating elegant, beautiful events with outstanding management and cooperative staff. Your vision, perfectly realized.</p>
            <div class="flex flex-wrap gap-4">
              <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="px-6 py-3 font-semibold text-white bg-(--brand) rounded-full hover:bg-(--brand-dark) transition-colors">Call {{ business.phone }}</a>
            </div>
            <div class="mt-8 flex items-center gap-4 text-sm text-stone-500">
              <div class="flex items-center gap-1 text-(--brand-ink)">
                <UIcon name="i-lucide-star" />
                <span class="font-bold">{{ business.reviews_rating }}</span>
              </div>
              <span>Based on {{ business.reviews_count }} Google reviews</span>
            </div>
          </div>
          <div class="aspect-[4/3] rounded-2xl overflow-hidden bg-stone-100">
            <img :src="business.thumbnail" :alt="`${business.title} – ${business.category}`" class="w-full h-full object-cover" width="1200" height="900" loading="eager" fetchpriority="high" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-16 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 lg:px-8">
          <div class="max-w-3xl">
            <h2 class="text-3xl font-bold text-stone-950 mb-6">About Our Services</h2>
            <p class="text-lg text-stone-700 leading-relaxed">
              We specialize in providing high-quality event planning services in Islamabad. Our team is committed to making your special events truly beautiful, elegant, and memorable. Clients consistently highlight our outstanding management, cooperative staff, and efficiency in delivering exactly the decor they envisioned.
            </p>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-16 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 lg:px-8">
          <h2 class="text-3xl font-bold text-stone-950 mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in business.reviews" :key="review.name" class="bg-white border border-stone-100 p-6 rounded-xl shadow-sm">
              <div class="flex items-center gap-2 mb-4">
                <div class="flex text-(--brand-ink)">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
                </div>
                <span class="text-xs text-stone-400">{{ review.date }}</span>
              </div>
              <p class="text-stone-700 text-sm mb-4 line-clamp-4 whitespace-pre-line">{{ review.text }}</p>
              <div class="font-semibold text-stone-950">{{ review.name }}</div>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-16 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 lg:px-8">
          <div class="bg-stone-950 text-white rounded-2xl p-8 lg:p-12">
            <h2 class="text-3xl font-bold mb-8">Get In Touch</h2>
            <div class="grid md:grid-cols-2 gap-8">
              <div class="space-y-4">
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="text-(--brand)" />
                  <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="hover:underline">{{ business.phone }}</a>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="text-(--brand) mt-1" />
                  <span>{{ business.address }}</span>
                </div>
              </div>
              <div class="aspect-video w-full rounded-lg overflow-hidden">
                <iframe 
                  width="100%" height="100%" frameborder="0" style="border:0" 
                  :src="`https://www.google.com/maps?q=${business.lat},${business.lng}&output=embed`" 
                  allowfullscreen 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Map showing Creative events location"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-stone-50 border-t border-stone-100 py-12">
      <div class="max-w-7xl mx-auto px-4 lg:px-8 text-center text-stone-500 text-sm">
        <p class="font-bold text-stone-900 mb-2">{{ business.title }}</p>
        <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style>
  html {
    -webkit-text-size-adjust: 100%;
    tab-size: 4;
  }
  body {
    margin: 0;
    line-height: 1.5;
    -webkit-font-smoothing: antialiased;
  }
</style>
