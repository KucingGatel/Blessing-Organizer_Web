<script setup lang="ts">
const packages = [
  {
    name: 'Silver',
    tagline: 'Paket Silver',
    price: 'Rp. 12.950.000',
    features: ['Wedding Planner', 'Full Day Wedding Organizer', 'Free Wedding Concept Consultation', 'Coordinator of Wedding Concept & Vendor', 'Vendor Recommendation', 'Progress Meeting With Couple & Family', 'Progress Meeting With Vendors',
      'Wedding Day Coordination', 'Emergency Kit', 'Wedding Day Timeline', 'Vendor Payment Reminder'],
    highlighted: false,
  },
  {
    name: 'Gold Wedding Package',
    tagline: 'Paket Gold',
    price: 'Rp. 15.950.000',
    features: ['Wedding Planner', 'Full Day Wedding Organizer', 'Free Wedding Concept Consultation', 'Coordinator of Wedding Concept & Vendor', 'Vendor Recommendation', 'Progress Meeting With Couple & Family', 'Progress Meeting With Vendors',
      'Wedding Day Coordination', 'Emergency Kit', 'Wedding Day Timeline', 'Vendor Payment Reminder', 'Wedding Day Setup & Breakdown'],
    highlighted: false,
  },
]
</script>

<template>
  <main class="pt-20">
    <!-- Header -->
    <section class="py-20 bg-[#2C2C2C] text-center relative overflow-hidden">
      <div class="absolute inset-0 opacity-5"
        style="background-image: radial-gradient(circle, #C9A96E 1px, transparent 1px); background-size: 40px 40px;">
      </div>
      <div class="relative">
        <p class="font-['Jost'] text-[10px] tracking-[0.4em] uppercase text-[#C9A96E] mb-4">What We Offer</p>
        <h1 class="font-['Cormorant_Garamond'] text-6xl font-light text-white">Layanan Kami</h1>
        <p class="font-['Cormorant_Garamond'] italic text-[#E8C4B0] text-xl mt-3">Pilih paket yang sesuai dengan impian
          Anda</p>
      </div>
    </section>

    <!-- Packages -->
    <section class="py-24 bg-[#FAF7F2] flex items-center justify-center">
      <div class="max-w-6xl mx-auto px-6">
        <div class="text-center mb-16">
          <h2 class="font-['Cormorant_Garamond'] text-4xl font-light text-[#2C2C2C]">Paket Wedding</h2>
        </div>
        <div class="gap-8 flex justify-items-center">
          <div v-for="pkg in packages" :key="pkg.name" :class="[
            'relative p-8 transition-all duration-300',
            pkg.highlighted
              ? 'bg-[#9B5A4A] text-white shadow-2xl scale-105'
              : 'bg-white border border-[#E8D5B0] hover:border-[#C9A96E] hover:shadow-lg'
          ]">
            <div v-if="pkg.highlighted" class="absolute -top-3 left-1/2 -translate-x-1/2 bg-[#C9A96E] px-5 py-1">
              <p class="font-['Jost'] text-xs text-white tracking-widest uppercase">{{ pkg.tagline }}</p>
            </div>
            <p
              :class="['font-[\'Jost\'] text-[10px] tracking-[0.3em] uppercase mb-2', pkg.highlighted ? 'text-[#E8C4B0]' : 'text-[#C9A96E]']">
              Paket</p>
            <h3
              :class="['font-[\'Cormorant_Garamond\'] text-4xl font-light', pkg.highlighted ? 'text-white' : 'text-[#2C2C2C]']">
              {{ pkg.name }}</h3>
            <p
              :class="['font-[\'Cormorant_Garamond\'] text-xl italic mt-1 mb-6', pkg.highlighted ? 'text-[#E8C4B0]' : 'text-[#9B5A4A]']">
              {{ pkg.price }}</p>
            <ul class="space-y-3 mb-8">
              <li v-for="f in pkg.features" :key="f"
                :class="['flex items-center gap-3 font-[\'Jost\'] text-sm', pkg.highlighted ? 'text-[#F2E8D9]' : 'text-[#6B6560]']">
                <span :class="['text-sm', pkg.highlighted ? 'text-[#E8C4B0]' : 'text-[#C9A96E]']">✓</span>
                {{ f }}
              </li>
            </ul>
            <a href="https://wa.me/628567751993" target="_blank" :class="[
              'block text-center py-3 font-[\'Jost\'] text-xs tracking-[0.2em] uppercase transition-all duration-300',
              pkg.highlighted
                ? 'bg-white text-[#9B5A4A] hover:bg-[#F2E8D9]'
                : 'border border-[#C9A96E] text-[#9B5A4A] hover:bg-[#9B5A4A] hover:text-white hover:border-[#9B5A4A]'
            ]">
              Pilih Paket
            </a>
          </div>
        </div>
        <!-- <p class="text-center font-['Jost'] text-xs text-[#6B6560] mt-8">* Harga dapat disesuaikan. <RouterLink to="/contact" class="text-[#9B5A4A] underline">Hubungi kami</RouterLink> untuk konsultasi gratis.</p> -->
      </div>
    </section>

    <!-- CTA -->
    <section class="py-16 bg-[#9B5A4A] text-center">
      <h2 class="font-['Cormorant_Garamond'] text-4xl text-white mb-4">Ada Pertanyaan?</h2>
      <p class="font-['Jost'] text-sm text-[#E8C4B0] mb-8">Konsultasi pertama kami gratis dan tanpa kewajiban.</p>
      <a href="https://wa.me/628567751993" target="_blank" class="px-10 py-4 bg-white text-[#9B5A4A] font-['Jost'] text-xs tracking-[0.25em] uppercase hover:bg-[#F2E8D9] transition-all duration-300">
        Hubungi Kami
      </a>
    </section>
  </main>
</template>
