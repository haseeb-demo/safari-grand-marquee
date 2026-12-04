<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Safari Grand Marquee",
  category: "Event venue",
  address: "Marquee zone, Main Islamabad Expy, Islamabad, Pakistan",
  phone: "+92 345 5555594",
  rating: 4.7,
  review_count: 1161,
  reviews_per_rating: { "1": 53, "2": 11, "3": 18, "4": 44, "5": 1035 },
  reviews: [
    { name: "Nauman Rafi Khan", rating: 5, date: "2026-11-17", text: "Had a wonderful experience at Safari Banquet! The venue is beautifully maintained, with an elegant atmosphere and excellent arrangements. The food was delicious, fresh, and served with great presentation. The overall management was impressive, and everything was well organised.\n\nThe staff deserves special appreciation for their professionalism, cooperation, and outstanding hospitality. They were attentive, polite, and always ready to assist, making the entire experience comfortable and memorable.\n\nA perfect place for weddings, family functions, and special celebrations. Highly recommended for anyone looking for a beautiful venue, quality food, and excellent service. Keep up the great work!", avatar: "https://lh3.googleusercontent.com/a-/ALV-UjXZq2AQTdinnKPrX0o7SSCJekXdj0t8BARposzBNBMSt0R3gYZR=s120-c-rp-mo-ba12-br100" },
    { name: "The Guide (‫راہ نما‬‎)", rating: 3, date: "2026-08-17", text: "Location is super\nFood is good\nServices are acceptable, should be improved. Staff is in hurry.\n\nBathrooms are not well maintained. Showers are broken. No toilet papers. Wash basin are chocked. Soap is diluted with water.\n\nNo facilities for disabled.", avatar: "https://lh3.googleusercontent.com/a-/ALV-UjW40YlK_Vg_s2s295MDXvE21gsyxhL5S_9X3d9lhaQe_TlYcj_V=s120-c-rp-mo-ba12-br100" },
    { name: "noor aslam", rating: 5, date: "2026-10-27", text: "Everything here is very good. The whole situation looks really good.We really like the decoration of the hall.Masha Allah, the setting arrangement is also very good, the decorations of the hall are also very good, the stage is also very well prepared.We liked everything very much. We also liked the DJ songs very much. We haven't listened to them yet, but then", avatar: "https://lh3.googleusercontent.com/a/ACg8ocLUD0Bx-OUIG1GSLYohWPVyrCsTDo_onfn7SmCqWhlzquhxUA=s120-c-rp-mo-br100" },
    { name: "Nida Baig", rating: 5, date: "2026-10-25", text: "Beautiful embiance and Location,  and also their staff is very friendly and cooperative, I recommend this marquee for events such a professional management and setup is also perfect.", avatar: "https://lh3.googleusercontent.com/a-/ALV-UjU61xuE0n158gAcU7TgapRK-2TAP1cyzRdGASGoQ-1IcYYimPOT=s120-c-rp-mo-ba12-br100" },
    { name: "Irfan Najam Sheen", rating: 4, date: "2026-01-16", text: "It's a nice place to arrange an event. It's approach is quite easy and parking space is ample. Inside it was pretty cold because of insufficient heating arrangements. The staff is agile and service is good. The ambiance is good and the stage was decorated very well.", avatar: "https://lh3.googleusercontent.com/a-/ALV-UjUpXbTDyeV6wqL-P7FWUI0aJfIad2qeJVWrKPta3blXK6HmH-cyMw=s120-c-rp-mo-ba12-br100" }
  ],
  accessibility: ["Wheelchair accessible entrance", "Wheelchair accessible parking lot", "Wheelchair accessible restroom"],
  lat: 33.6225683,
  lng: 73.1149784,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcWSPnkpAQMkPGqPPwye5OwhrDGwkXAH0lRFjW_nmA2dVUta4PCmNNwtke3W_V9QZc_ZlX2Vf1G1kfFBFP98mT46lzm2NktSC6UDqqMh1hZGqezHVB0_yBdH6NGRPVqH36IzWZYcvyEoxnC=w1200-k-no"
}

useSeoMeta({
  title: `${business.title} | Event venue in Islamabad`,
  description: `Experience elegant events at ${business.title}, a top-rated event venue in Islamabad. With a ${business.rating} star rating from over ${business.review_count} visitors, we specialize in weddings and special celebrations.`,
  ogTitle: `${business.title} | Event venue in Islamabad`,
  ogDescription: `Experience elegant events at ${business.title}, a top-rated event venue in Islamabad. With a ${business.rating} star rating from over ${business.review_count} visitors, we specialize in weddings and special celebrations.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const formatPhoneNumber = (phone: string) => phone.replace(/\s+/g, '')
const telLink = `tel:${formatPhoneNumber(business.phone)}`

const isMenuOpen = ref(false)
const sections = [
  { id: 'about', label: 'About' },
  { id: 'reviews', label: 'Reviews' },
  { id: 'visit', label: 'Visit' }
]

useHead({ htmlAttrs: { lang: 'en', class: 'scroll-smooth' } })
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 selection:bg-orange-100" style="--brand: #f97316; --brand-dark: #ea580c; --brand-soft: #fff7ed; --brand-ink: #c2410c;">
    <header class="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="font-bold text-lg tracking-tight">{{ business.title }}</span>
        
        <div class="hidden md:flex gap-6 items-center">
          <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="text-sm font-medium hover:text-(--brand-ink)">{{ s.label }}</a>
          <a :href="telLink" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-4 py-2 rounded-sm text-sm font-semibold transition-colors">Call Now</a>
        </div>
        
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden border-t border-stone-100 bg-white p-4 flex flex-col gap-4">
        <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="block font-medium" @click="isMenuOpen = false">{{ s.label }}</a>
        <a :href="telLink" class="bg-(--brand) text-center text-white p-3 rounded-sm font-semibold">Call Now</a>
      </div>
    </header>

    <main id="skip">
      <section class="max-w-7xl mx-auto px-4 sm:px-6 py-12 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h1 class="text-4xl md:text-5xl font-bold tracking-tight mb-6">{{ business.title }}</h1>
          <p class="text-lg text-stone-600 mb-8">An elegant and professionally managed event venue in Islamabad, perfect for weddings and family celebrations. Rated 4.7 stars by our guests.</p>
          <div class="flex gap-4">
            <a :href="telLink" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6 py-3 rounded-sm font-semibold transition-colors">Call to Book</a>
            <a href="#visit" class="border border-stone-300 px-6 py-3 rounded-sm font-semibold hover:bg-stone-50">View Location</a>
          </div>
        </div>
        <img :src="business.thumbnail" :alt="`${business.title} - ${business.category}`" class="rounded-sm shadow-xl aspect-video object-cover" loading="eager" fetchpriority="high" referrerpolicy="no-referrer">
      </section>

      <section id="about" class="bg-(--brand-soft) py-16 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 text-center">
          <h2 class="text-2xl font-bold mb-8">About Our Venue</h2>
          <p class="text-lg text-stone-700 mb-12">Safari Grand Marquee offers a beautifully maintained, elegant atmosphere for your special occasions. Our professional management and friendly staff ensure every event is perfectly organized.</p>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
            <div v-for="attr in business.accessibility" :key="attr" class="bg-white p-6 rounded-sm border border-stone-100 shadow-sm">
              <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand-ink) mb-3" />
              <p class="text-sm font-medium">{{ attr }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="max-w-7xl mx-auto px-4 sm:px-6 py-16 scroll-mt-24">
        <h2 class="text-2xl font-bold mb-12 text-center">What Our Guests Say</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="r in business.reviews" :key="r.name" class="p-6 border border-stone-200 rounded-sm hover:border-(--brand) transition-colors">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="r.avatar" :alt="r.name" size="lg" />
              <div>
                <p class="font-bold">{{ r.name }}</p>
                <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= r.rating ? 'text-amber-400' : 'text-stone-300'" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-stone-600 text-sm whitespace-pre-line line-clamp-4">{{ r.text }}</p>
          </div>
        </div>
      </section>

      <section id="visit" class="max-w-7xl mx-auto px-4 sm:px-6 py-16 scroll-mt-24">
        <h2 class="text-2xl font-bold mb-12 text-center">Visit Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div class="space-y-6">
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0" />
              <p>{{ business.address }}</p>
            </div>
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) shrink-0" />
              <a :href="telLink" class="hover:text-(--brand-ink)">{{ business.phone }}</a>
            </div>
            <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.lat},${business.lng}`" target="_blank" rel="noopener noreferrer" class="inline-block bg-(--brand) text-white px-6 py-3 rounded-sm font-semibold">Get Directions</a>
          </div>
          <div class="h-64 rounded-sm overflow-hidden border border-stone-200">
            <iframe :src="`https://www.google.com/maps?q=${business.lat},${business.lng}&output=embed`" class="size-full" title="Map of Safari Grand Marquee" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-stone-900 text-stone-400 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 text-center text-sm">
        <p class="text-white font-bold text-lg mb-2">{{ business.title }}</p>
        <p>&copy; {{ new Date().getFullYear() }} Safari Grand Marquee. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>
