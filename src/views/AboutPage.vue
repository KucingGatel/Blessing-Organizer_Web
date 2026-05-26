<script setup lang="ts">

const values = [
  { title: 'Dedikasi Penuh', desc: 'Setiap pernikahan mendapat perhatian dan dedikasi setinggi mungkin dari seluruh tim kami.' },
  { title: 'Detail Oriented', desc: 'Kami percaya keindahan ada di detail. Tidak ada hal kecil yang kami abaikan.' },
  { title: 'Personal Touch', desc: 'Setiap pasangan unik, dan kami merancang pengalaman yang benar-benar personal.' },
]
</script>

<template>
  <main class="pt-20">
    <!-- Page Header -->
    <section class="py-20 bg-[#F2E8D9] text-center relative overflow-hidden">
      <div class="absolute top-10 left-1/2 -translate-x-1/2 w-px h-10 bg-[#C9A96E]"></div>
      <p class="font-['Jost'] text-[10px] tracking-[0.4em] uppercase text-[#C9A96E] mb-4">Who We Are</p>
      <h1 class="font-['Cormorant_Garamond'] text-6xl font-light text-[#2C2C2C]">Tentang Kami</h1>
      <p class="font-['Cormorant_Garamond'] italic text-[#9B5A4A] text-xl mt-3">Passion, Love & Elegance</p>
    </section>

    <!-- Story -->
    <section class="py-24 max-w-6xl mx-auto px-6 grid lg:grid-cols-2 gap-16 items-center">
      <div>
        <p class="font-['Jost'] text-[10px] tracking-[0.4em] uppercase text-[#C9A96E] mb-4">Our Journey</p>
        <h2 class="font-['Cormorant_Garamond'] text-4xl font-light text-[#2C2C2C] mb-6 leading-tight">Berawal dari Sebuah<br><em>Impian Sederhana</em></h2>
        <p class="font-['Jost'] text-[#6B6560] text-sm leading-relaxed mb-4">
          Blossom Wedding Organizer didirikan pada tahun 2017 oleh Amara Putri, seorang wedding planner muda dengan visi sederhana: menjadikan setiap pernikahan sebagai momen yang benar-benar istimewa dan tak terlupakan.
        </p>
        <p class="font-['Jost'] text-[#6B6560] text-sm leading-relaxed mb-4">
          Berawal dari tim kecil beranggotakan 3 orang, kini Blossom telah berkembang menjadi salah satu wedding organizer terpercaya di Bali dengan tim profesional lebih dari 20 orang.
        </p>
        <p class="font-['Jost'] text-[#6B6560] text-sm leading-relaxed">
          Kami tidak sekadar mengorganisir pernikahan — kami menciptakan pengalaman yang bermakna, dipenuhi cinta, dan dirancang khusus untuk Anda.
        </p>
      </div>
      <div class="relative">
        <img src="/images/img1.jpg" alt="Our team" class="w-full object-cover" style="height: 450px" />
        <div class="absolute -top-4 -left-4 w-full h-full border border-[#C9A96E] -z-10"></div>
      </div>
    </section>

    <!-- Values -->
    <section class="py-16 bg-[#FAF7F2] border-t border-[#E8D5B0]">
      <div class="max-w-5xl mx-auto px-6">
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="v in values" :key="v.title" class="text-center p-8">
            <div class="w-12 h-px bg-[#C9A96E] mx-auto mb-6"></div>
            <h3 class="font-['Cormorant_Garamond'] text-2xl font-light text-[#2C2C2C] mb-3">{{ v.title }}</h3>
            <p class="font-['Jost'] text-sm text-[#6B6560] leading-relaxed">{{ v.desc }}</p>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>
