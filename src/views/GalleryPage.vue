<script setup lang="ts">
import { ref } from 'vue'

const activeFilter = ref('All')
const filters = ['All', 'Garden', 'Ballroom', 'Beach', 'Traditional']

const photos = [
  { url: '/images/gallery/1.jpg', couple: 'Name + Name', category: 'category1', size: 'large' },
  { url: '/images/gallery/2.jpg', couple: 'Name + Name', category: 'category2', size: 'normal' },
  { url: '/images/gallery/3.jpg', couple: 'Name + Name', category: 'category3', size: 'normal' },
  { url: '/images/gallery/4.jpg', couple: 'Name + Name', category: 'category4', size: 'large' },
  { url: '/images/gallery/5.jpg', couple: 'Name + Name', category: 'category5', size: 'normal' },
  { url: '/images/gallery/6.jpg', couple: 'Name + Name', category: 'category2', size: 'normal' },
  { url: '/images/gallery/7.jpg', couple: 'Name + Name', category: 'category1', size: 'large' },
  { url: '/images/gallery/8.jpg', couple: 'Name + Name', category: 'category4', size: 'normal' },
  { url: '/images/gallery/9.jpg', couple: 'Name + Name', category: 'category5', size: 'normal' },
  { url: '/images/gallery/10.jpg', couple: 'Name + Name', category: 'category5', size: 'normal' },
  { url: '/images/gallery/11.jpg', couple: 'Name + Name', category: 'category5', size: 'normal' },
  { url: '/images/gallery/12.jpg', couple: 'Name + Name', category: 'category5', size: 'normal' },
  { url: '/images/gallery/13.jpg', couple: 'Name + Name', category: 'category5', size: 'normal' },
  { url: '/images/gallery/14.jpg', couple: 'Name + Name', category: 'category5', size: 'normal' },
  { url: '/images/gallery/15.jpg', couple: 'Name + Name', category: 'category5', size: 'normal' },
  { url: '/images/gallery/16.jpg', couple: 'Name + Name', category: 'category5', size: 'normal' },
  { url: '/images/gallery/17.jpg', couple: 'Name + Name', category: 'category1', size: 'normal' },
  { url: '/images/gallery/18.jpg', couple: 'Name + Name', category: 'category2', size: 'normal' },
  { url: '/images/gallery/19.jpg', couple: 'Name + Name', category: 'category3', size: 'normal' },
  { url: '/images/gallery/20.jpg', couple: 'Name + Name', category: 'category4', size: 'normal' },
]

const filtered = ref(photos)

const setFilter = (f: string) => {
  activeFilter.value = f
  filtered.value = f === 'All' ? photos : photos.filter(p => p.category === f)
}

const lightbox = ref<null | typeof photos[0]>(null)
</script>

<template>
  <main class="pt-20">
    <!-- Header -->
    <section class="py-20 bg-[#F2E8D9] text-center">
      <p class="font-['Jost'] text-[10px] tracking-[0.4em] uppercase text-[#C9A96E] mb-4">Our Work</p>
      <h1 class="font-['Cormorant_Garamond'] text-6xl font-light text-[#2C2C2C]">Galeri</h1>
      <p class="font-['Cormorant_Garamond'] italic text-[#9B5A4A] text-xl mt-3">Setiap foto menyimpan satu kisah cinta</p>
    </section>

    <!-- Filters -->
    <div class="bg-white border-b border-[#E8D5B0] sticky top-16 z-30">
      <div class="max-w-6xl mx-auto px-6 py-4 flex gap-2 overflow-x-auto">
        <button
          v-for="f in filters"
          :key="f"
          @click="setFilter(f)"
          :class="[
            'px-5 py-2 font-[\'Jost\'] text-xs tracking-[0.2em] uppercase whitespace-nowrap transition-all duration-300 flex-shrink-0',
            activeFilter === f
              ? 'bg-[#9B5A4A] text-white'
              : 'border border-[#E8D5B0] text-[#6B6560] hover:border-[#C9A96E] hover:text-[#9B5A4A]'
          ]"
        >
          {{ f }}
        </button>
      </div>
    </div>

    <!-- Masonry Grid -->
    <section class="py-16 bg-[#FAF7F2]">
      <div class="max-w-6xl mx-auto px-6">
        <div class="columns-1 sm:columns-2 lg:columns-3 gap-4 space-y-4">
          <div
            v-for="photo in filtered"
            :key="photo.url"
            class="break-inside-avoid group relative overflow-hidden cursor-pointer"
            @click="lightbox = photo"
          >
            <img :src="photo.url" :alt="photo.couple" class="w-full object-cover transition-transform duration-500 group-hover:scale-105" />
            <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-all duration-300 flex items-end p-5">
              <div>
                <p class="font-['Cormorant_Garamond'] text-white text-lg">{{ photo.couple }}</p>
                <p class="font-['Jost'] text-[10px] tracking-widest uppercase text-[#C9A96E]">{{ photo.category }}</p>
              </div>
            </div>
            <div class="absolute top-3 left-3 w-5 h-5 border-t border-l border-[#C9A96E] opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
            <div class="absolute bottom-3 right-3 w-5 h-5 border-b border-r border-[#C9A96E] opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- Lightbox -->
    <Transition name="fade">
      <div v-if="lightbox" class="fixed inset-0 bg-black/90 z-50 flex items-center justify-center p-6" @click.self="lightbox = null">
        <button @click="lightbox = null" class="absolute top-6 right-6 text-white font-['Jost'] text-sm tracking-widest hover:text-[#C9A96E] transition-colors">✕ CLOSE</button>
        <div class="max-w-3xl w-full">
          <img :src="lightbox.url" :alt="lightbox.couple" class="w-full max-h-[80vh] object-contain" />
          <div class="text-center mt-4">
            <p class="font-['Cormorant_Garamond'] text-white text-2xl italic">{{ lightbox.couple }}</p>
            <p class="font-['Jost'] text-xs tracking-widest uppercase text-[#C9A96E] mt-1">{{ lightbox.category }}</p>
          </div>
        </div>
      </div>
    </Transition>

    <!-- CTA -->
    <section class="py-16 bg-[#F2E8D9] text-center">
      <p class="font-['Cormorant_Garamond'] text-3xl text-[#2C2C2C] mb-4">Ingin pernikahan Anda di sini?</p>
      <a href="https://wa.me/628567751993" target="_blank" class="inline-block px-10 py-4 bg-[#9B5A4A] text-white font-['Jost'] text-xs tracking-[0.25em] uppercase hover:bg-[#7A4438] transition-all duration-300">
        Hubungi Kami Sekarang
      </a>
    </section>
  </main>
</template>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>
