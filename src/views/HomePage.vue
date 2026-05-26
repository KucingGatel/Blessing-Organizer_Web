<script setup lang="ts">
import { ref, onMounted } from 'vue'

const heroVisible = ref(false)
onMounted(() => {
  setTimeout(() => { heroVisible.value = true }, 100)
})

// Unsplash wedding photos (free to use)
const heroPhotos = [
  {
    url: '/images/cov1.jpeg',
    caption: 'Benjamin & Livia'
  },
  {
    url: '/images/cov2.jpeg',
    caption: 'Benjamin & Livia'
  },
  {
    url: '/images/cov3.jpeg',
    caption: 'Cahya & Fika'
  },
  {
    url: '/images/cov5.jpeg',
    caption: 'Eko Bargo Wedding'
  },
]

const services = [
  { icon: '✦', title: 'Full Wedding Package', desc: 'Pengelolaan lengkap dari awal hingga akhir — dari konsep hingga pelaksanaan hari H.' },
  { icon: '✦', title: 'Partial Planning', desc: 'Kami membantu bagian-bagian tertentu dari pernikahan Anda sesuai kebutuhan.' },
  { icon: '✦', title: 'Dekorasi & Florals', desc: 'Dekorasi mewah dengan rangkaian bunga segar yang menawan dan personal.' },
  { icon: '✦', title: 'Wedding Day Coordination', desc: 'Tim kami hadir di lokasi memastikan seluruh acara berjalan mulus dan sempurna.' },
]

const testimonials = [
  {
    name: 'Ayu & Budi',
    date: 'Maret 2024',
    text: 'Tim Blossom luar biasa! Mereka mengurus semua detail dengan penuh cinta. Hari pernikahan kami berjalan lebih indah dari yang kami bayangkan.',
    img: 'https://images.unsplash.com/photo-1529636798458-92182e662485?w=200&q=80'
  },
  {
    name: 'Sari & Dika',
    date: 'Oktober 2023',
    text: 'Profesional, ramah, dan sangat detail oriented. Kami tidak perlu khawatir apapun di hari H karena semua sudah ditangani dengan sempurna.',
    img: 'https://images.unsplash.com/photo-1520854221256-17451cc331bf?w=200&q=80'
  },
  {
    name: 'Nina & Arif',
    date: 'Januari 2024',
    text: 'Dekorasi yang mereka buat benar-benar sesuai dengan impian kami. Semua tamu kagum dan terus bertanya siapa WO-nya. Terima kasih Blossom!',
    img: 'https://images.unsplash.com/photo-1544078751-58fee2d8a03b?w=200&q=80'
  },
]

const stats = [
  { num: '150+', label: 'Pernikahan Sukses' },
  { num: '8', label: 'Tahun Pengalaman' },
  { num: '99%', label: 'Kepuasan Klien' },
  { num: '20+', label: 'Tim Profesional' },
]
</script>

<template>
  <main class="bg-white">
    <!-- Hero Section -->
    <section class="relative h-screen bg-black overflow-hidden flex items-center justify-center">
      <div class="absolute inset-0 opacity-60">
        <img src="/images/img2.jpg" alt="Hero" class="w-full h-full object-cover" />
      </div>
      <div class="relative z-10 text-center text-white px-4 transition-opacity duration-1000"
        :class="heroVisible ? 'opacity-100' : 'opacity-0'">
        <img src="/logo.png" alt="Logo" class="w-16 h-16 mx-auto mb-4" />
        <p class="text-sm tracking-[0.3em] mb-4 uppercase font-light"></p>
        <h1 class="text-7xl md:text-8xl font-light tracking-widest mb-6">Blessing Organizer</h1>
        <p class="text-lg tracking-[0.15em] font-light">ELEGANT • TIMELESS • ROMANTIC</p>
      </div>
    </section>

    <!-- About Section -->
    <section class="py-20 px-4 md:px-12 max-w-6xl mx-auto">
      <div class="grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h2 class="text-3xl md:text-4xl font-light mb-6 tracking-wider">About Blessing Organizer</h2>
          <p class="text-gray-600 leading-relaxed mb-4 text-justify">
            Blessing Organizer adalah layanan wedding organizer premium yang menghadirkan keanggunan dan romantisme ke dalam
            setiap acara Anda. Dengan pengalaman lebih dari 8 tahun, kami memahami bahwa setiap pernikahan adalah cerita
            unik yang layak diceritakan dengan sempurna.
          </p>
          <p class="text-gray-600 leading-relaxed text-justify">
            Tim profesional kami berkomitmen untuk menciptakan momen tak terlupakan melalui perhatian detail,
            kreativitas, dan dedikasi yang mendalam. Kami tidak hanya merencanakan acara, kami menciptakan pengalaman
            yang akan dikenang selamanya.
          </p>
        </div>
        <div class="space-y-4">
          <img src="/images/img1.jpg" alt="Gallery" class="w-full h-80 object-cover" />
        </div>
      </div>
    </section>

    <!-- Gallery Section -->
    <section class="bg-gray-50 py-20 px-4 md:px-12">
      <div class="max-w-6xl mx-auto">
        <h2 class="text-4xl font-light mb-12 text-center tracking-wider">Our Portfolio</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="(photo, idx) in heroPhotos" :key="idx" class="overflow-hidden group">
            <img :src="photo.url" :alt="photo.caption"
              class="w-full h-96 object-cover transition-transform duration-500 group-hover:scale-105" />
            <p class="text-center mt-3 text-gray-700 font-light tracking-wide">{{ photo.caption }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Services Section -->
    <section class="py-20 px-4 md:px-12">
      <div class="max-w-6xl mx-auto">
        <h2 class="text-4xl font-light mb-4 text-center tracking-wider">Our Services</h2>
        <p class="text-center text-gray-600 mb-12 max-w-2xl mx-auto">
          Kami menyediakan paket lengkap untuk memenuhi kebutuhan pernikahan impian Anda
        </p>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="(service, idx) in services" :key="idx" class="border-l-2 border-gray-300 pl-6 py-4">
            <p class="text-2xl mb-2">{{ service.icon }}</p>
            <h3 class="text-xl font-light mb-2 tracking-wide">{{ service.title }}</h3>
            <p class="text-gray-600 text-sm leading-relaxed">{{ service.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Stats Section -->
    <section class="bg-black text-white py-16 px-4">
      <div class="max-w-6xl mx-auto">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
          <div v-for="(stat, idx) in stats" :key="idx">
            <p class="text-4xl md:text-5xl font-light mb-2">{{ stat.num }}</p>
            <p class="text-sm tracking-widest font-light">{{ stat.label }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials Section -->
    <section class="py-20 px-4 md:px-12 bg-gray-50">
      <div class="max-w-6xl mx-auto">
        <h2 class="text-4xl font-light mb-12 text-center tracking-wider">What Our Clients Say</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="(testimonial, idx) in testimonials" :key="idx" class="bg-white p-8 shadow-sm">
            <div class="flex items-center mb-4">
              <img :src="testimonial.img" :alt="testimonial.name" class="w-12 h-12 rounded-full object-cover mr-4" />
              <div>
                <p class="font-light tracking-wide">{{ testimonial.name }}</p>
                <p class="text-xs text-gray-500">{{ testimonial.date }}</p>
              </div>
            </div>
            <p class="text-gray-600 text-sm leading-relaxed italic">{{ testimonial.text }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="bg-black text-white py-20 px-4">
      <div class="max-w-4xl mx-auto text-center">
        <h2 class="text-4xl md:text-5xl font-light mb-6 tracking-wider">Wujudkan Pernikahan Impian Anda</h2>
        <p class="text-gray-300 mb-8 text-lg leading-relaxed">
          Hubungi kami hari ini untuk konsultasi gratis dan temukan bagaimana Blessing Organizer dapat membuat hari istimewa Anda
          menjadi sempurna.
        </p>
        <a href="https://wa.me/628567751993" target="_blank"
          class="px-8 py-3 border-2 border-white text-white hover:bg-white hover:text-black transition-all duration-300 tracking-widest font-light">
          HUBUNGI KAMI
        </a>
      </div>
    </section>
  </main>
</template>
